---
title: B-Link Tree 详解：结构不变量、并发协议与工业级实现
date: 2025-04-22 06:24:00
tags:
  - 2025
  - 数据结构
  - 算法
categories:
    - 数据结构
mathjax: true
---

> **B-Link Tree（B-Link 树）** 是由 Philip L. Lehman 与 S. Bing Yao 于 1981 年提出的高并发 $B^+$-Tree 变体（ACM TODS, *Efficient Locking for Concurrent Operations on B-Trees*）。它通过在树中**每一层**的每个节点上增加 **High Key（高键）** 与 **Right-Link Pointer（右兄弟指针）**，将节点分裂的中间态（Half-Split）合法化，从而彻底消除传统并发 $B^+$-Tree 的**锁耦合（Lock Coupling / Latch Crabbing）**，使读操作在任意时刻最多仅持有 **1 个节点 Latch**。

{% note info %}
核心设计哲学：用“**结构上的瞬态松弛**”换取“**并发上的极简锁协议**”。父节点指针允许短暂滞后于子节点的分裂；任何撞上陈旧下行指针的并发线程，只需依据 `high_key` 判断越界并沿 `right_link` 执行 **Move-Right** 即可无阻塞自愈。
{% endnote %}

------

## 一、关键概念定义

* **Latch 与 Lock（物理锁 vs 逻辑锁）**：**Latch** 是保护内存/缓冲池中数据结构（如 B-Tree 页面字节布局）短暂一致性的读写锁，持续时间仅为微秒级；**Lock** 是事务级逻辑锁，持续到事务提交/回滚。B-Link Tree 并发算法解决的是 **Latch** 竞争问题。
* **Latch Coupling（锁耦合 / Lock Crabbing）**：传统并发 $B^+$-Tree 协议。线程向下遍历时必须**先获取子节点 Latch，再释放父节点 Latch**；悲观写路径在遇到不安全节点时需持有整条祖先链路的排他 Latch。
* **High Key（高键）**：节点内部维护的上界键，用于界定当前节点负责的键空间上限。非最右节点均携带有效的 `high_key`；每层最右节点逻辑上满足 $\text{high\\\_key} = +\infty$。
* **Right-Link Pointer（右兄弟指针）**：同层每个非最右节点持有的指向其紧邻右兄弟节点的物理指针（内存地址或 PageID）。与普通 $B^+$-Tree 仅链接叶子层不同，**B-Link Tree 在所有层级（含内部节点）均维护 `right_link`**。
* **Half-Split（半分裂 / Incomplete Split）**：子节点分裂已完成且左兄弟的 `right_link` 已指向新右兄弟，但父节点中尚未插入指向新右兄弟的下行指针（Downlink）的中间状态。在 B-Link Tree 中，该状态对所有并发读者完全合法且透明。
* **Move-Right（向右追踪）**：访问节点 $u$ 时，若目标键越过 $u.\text{high\\\_key}$，先释放 $u$ 的 Latch，再沿 $u.\text{right\\\_link}$ 加锁追踪右兄弟节点，直至目标键落入当前节点覆盖区间。
* **Safe Node（安全节点）**：不会因当前修改而触发分裂或合并的节点（如插入场景中键数满足 $|u.\text{keys}| < M$ 的节点）。

------

## 二、传统并发 $B^+$-Tree 的核心瓶颈

传统 $B^+$-Tree 在高并发 OLTP 场景下面临三类结构性争用：

1. **高层热点串行化**：悲观锁耦合在写入前一路申请排他 Latch，一旦接近树根的节点处于“不安全”状态，整棵树的读写流量都会在根节点处排队串行化。
2. **乐观重试风暴**：即便改用“先一路共享 Latch（S-Latch）下行，遇满叶子再释放重走排他路径”的乐观策略，在热点区间高并发插入时仍会反复回退重试，显著劣化尾延迟（P99）。
3. **跨层加锁引发死锁**：父子双向操作若在持有子节点 Latch 时阻塞申请父节点 Latch，同时另一线程持有父节点 Latch 阻塞申请子节点 Latch，就会形成经典的 **AB-BA 死锁**。

B-Link Tree 的突破在于将树从“严格同步的树形结构”扩展为“**带同层有向无环链表的分层 DAG**”，使陈旧父指针不再意味着错误路由，而仅意味着多执行一次局部的 `move_right` 跳转。

------

## 三、节点布局与形式化不变量

### 3.1 分层结构示意图

{% mermaid %}
flowchart LR
    subgraph L2["内部层 (Level 1) — 同样维护 right_link"]
        direction LR
        I0["P0 | 15 | P1 | 30 | P2<br/>high_key = 30"] -->|right_link| I1["P3 | 50 | P4<br/>high_key = +∞"]
    end

    subgraph L1["叶子层 (Level 0)"]
        direction LR
        A["10, 15<br/>high_key = 15"] -->|right_link| B["20, 30<br/>high_key = 30"]
        B -->|right_link| C["40, 50<br/>high_key = 50"]
        C -->|right_link| D["60, 70<br/>high_key = +∞"]
    end

    I0 --> A
    I0 --> B
    I1 --> C
    I1 --> D
{% endmermaid %}

假设节点阶数上限为 $M$（最多 $M$ 个键），内部节点 $u$ 保存有序分隔键 $[k_0, k_1, \dots, k_{c-1}]$ 与子指针 $[p_0, p_1, \dots, p_c]$（满足 $k_0 < k_1 < \dots < k_{c-1}$）：
* $p_0$ 覆盖键区间 $(-\infty, k_0]$（或在同层中受左兄弟 `high_key` 约束）；
* $p_i\ (1 \le i \le c-1)$ 覆盖键区间 $(k_{i-1}, k_i]$；
* $p_c$ 覆盖键区间 $(k_{c-1}, u.\text{high\\\_key}]$（若 $u$ 为最右节点，则为 $(k_{c-1}, +\infty)$）。

### 3.2 四条核心不变量

在任意并发交错时刻（包括 Half-Split 尚未向上补全期间），B-Link Tree 必须严格满足：

1. **键上界不变量**：对任意非最右节点 $u$ 及 $u$ 内任意键 $k$：
   $$k \le u.\text{high\\\_key}$$
   若 $u$ 为内部节点，其所有分隔键严格满足 $k_i < u.\text{high\\\_key}$。
2. **同层单调与全连通不变量**：若 $v = u.\text{right\\\_link} \ne \text{nil}$，则对 $v$ 内任意键 $k_v$ 均满足：
   $$u.\text{high\\\_key} < k_v \le v.\text{high\\\_key}$$
   且从任意层的最左节点出发，沿 `right_link` 可完整遍历该层所有未回收节点。
3. **跨层可达性不变量（Half-Split 容错基石）**：对于任意存在于树中的节点 $w$（即便其父节点尚未包含指向 $w$ 的 Downlink），必定存在某个已被父节点指向的同层左侧节点 $u$，使得沿 `right_link` 从 $u$ 有限步可达 $w$，且途中所有节点的 `high_key` 严格小于 $w$ 内的任意目标键。
4. **单向发布顺序（Write Ordering）**：将节点 $A$ 分裂为 $(A, B)$ 时，必须严格遵守：
   1. 先完整初始化新右节点 $B$（拷贝右半部分数据，置 $B.\text{high\\\_key} = A.\text{high\\\_key}$、$B.\text{right\\\_link} = A.\text{right\\\_link}$）并确保其对所有线程可见/落盘；
   2. 再更新左节点 $A$（截断右半数据，置 $A.\text{high\\\_key} = \text{splitKey}$、$A.\text{right\\\_link} = B$）。

### 3.3 `high_key` 边界约定对比

工程实现中存在两种等价但绝不能混用的 `high_key` 语义：

| 边界约定 | 语义定义 | `Search(k)` 向右判定条件 | 代表实现 |
| :--- | :--- | :--- | :--- |
| **包含式（Inclusive）** | 节点内所有键满足 $k \le \text{high\\\_key}$ | `k > node.high_key` | 经典 Lehman-Yao（1981）论文 |
| **排除式（Exclusive）** | 节点内所有键满足 $k < \text{high\\\_key}$（唯一键语义） | `k >= node.high_key` | **PostgreSQL `nbtree`** |

{% note info %}
在包含式 `high_key` 约定下，**向下查找键 `k`** 与 **向上补插新右兄弟 `splitKey`** 的 `move_right` 判定不同：前者使用 `k > high_key`，而后者因新右兄弟覆盖的键**严格大于** `splitKey`，必须使用 **`splitKey >= high_key`**。
{% endnote %}

------

## 四、并发操作协议与死锁自由性证明

### 4.1 Search（零锁耦合读取）

1. 读取根指针并对根节点加 S-Latch（读取根指针本身需受极短的 `rootMu` 保护，防止根指针切换竞争）；
2. 执行 `move_right`：若目标 `key > curr.high_key`，**先释放 `curr` 的 S-Latch**，再对 `curr.right_link` 加 S-Latch 并循环判断；
3. 若到达叶子层，二分查找 `key`，拷贝结果后释放 S-Latch；
4. 若为内部层，定位子指针 `child`，**先释放 `curr` 的 S-Latch**，再对 `child` 加 S-Latch 并继续循环。

{% mermaid %}
sequenceDiagram
    participant R as Reader (Search key=25)
    participant P as Parent (旧指针仍指向 A)
    participant A as Leaf A
    participant B as Leaf B (新分裂右兄弟)
    participant W as Writer (并发分裂 A)

    R->>P: 1. RLock(P) 读取子指针 A
    R->>P: 2. RUnlock(P)（不持父锁！）
    Note over W,B: 并发窗口: A 分裂为 A([10,15], hk=15) -> B([20,25], hk=30)<br/>此时 P 中尚未插入 B 的 Downlink
    W->>A: 3. Lock(A), 写入并发布 B, 更新 A.hk=15 / A.right=B, Unlock(A)
    R->>A: 4. RLock(A)
    R->>A: 5. 判定 25 > A.hk(15) → 触发 move_right
    R->>A: 6. 记录 next=B, RUnlock(A)
    R->>B: 7. RLock(B), 判定 25 <= B.hk(30)
    R->>B: 8. 在 B 中二分命中 key=25, RUnlock(B)
{% endmermaid %}

### 4.2 Insert 与并发 Half-Split 传播

1. **乐观下行记录栈**：与 `Search` 相同，一路 S-Latch 向下遍历（零锁耦合），将每层经过 `move_right` 修正后的父节点压入本地 `stack`。
2. **叶子写锁与再次追右**：释放叶子 S-Latch，获取叶子 X-Latch，**立刻再次执行 `move_right`**（吸收锁升级窗口内发生的并发分裂）。
3. **快速路径**：若键已存在则原地更新；若节点未满则有序插入并解锁返回。
4. **叶子半分裂（Half-Split）**：节点满时（键数 $= M + 1$），设 `mid = len / 2`：
   * 叶子分裂采用**复制上推（Copy-Up）**：`splitKey = keys[mid-1]` 留在左节点作为 `A.high_key`，右半部分 `keys[mid:]` 移入 `B`；
   * 先完整构造 `B` 并发布，再更新 `A` 的 `keys / high_key / right_link`。
5. **内部节点上推**：内部节点分裂采用**移位上推（Move-Up）**：`promoteKey = keys[mid]` 从左右子节点同时移除，作为 `A.high_key` 并上推至父节点。
6. **并发双分裂的顺序无关性**：假设旧节点 $A$（覆盖区间上限 $30$）先后在 `15` 处分裂为 $(A, B_1)$、在 `12` 处分裂为 $(A, B_2)$。无论哪个线程先抵达父节点，按 `pos = min{ i | splitKey < parent.keys[i] }` 插入后，父节点均收敛为唯一合法状态 `keys = [12, 15, 30], children = [A, B2, B1, ...]`。

### 4.3 死锁自由性（Wait-For Graph 无环证明）

构建锁等待图 $G = (V, E)$，若线程持节点 $u$ 的 Latch 并阻塞申请节点 $v$ 的 Latch，则添加有向边 $u \to v$。为每个节点赋予层级编号 $\text{level}(u)$（叶子为 $0$，向上递增）。

考察所有并发操作可能产生的等待边：
* **下行遍历**：线程先释放父节点 Latch，再申请子节点 Latch → **不产生任何等待边**；
* **`move_right` 横向追踪**：线程先释放当前节点 Latch，再申请 `right_link` 节点 Latch → **不产生任何等待边**；
* **向上分裂传播**：
  * **Sagiv（1986）单锁方案**：先释放子节点再锁父节点 → **同时最多持有 1 把 Latch，绝对不可能成环**；
  * **Lehman-Yao（1981）/ PostgreSQL `nbtree` 方案**：分裂时保持子节点 Latch 再申请父节点 Latch → 所有等待边严格满足 $\text{level}(u) < \text{level}(v)$。

因此等待图 $G$ 为严格按层级递增的有向无环图（DAG），**不存在循环等待条件，理论上绝对死锁自由**。

### 4.4 复杂度分析

设树中总键数为 $N$、节点平均扇出为 $f$，则树高为：
$$h = \left\lceil \log_f N \right\rceil$$

* **读操作并发度**：任意时刻最多持有 **1 个** S-Latch；无分裂竞争时总加锁次数为 $h$。
* **写操作（无分裂）**：总加锁次数为 $h$，其中仅叶子层需 1 次 X-Latch。
* **写入并发分裂时**：每发生 1 次并发越界分裂，读者/写者仅额外付出 **1 次同层 `move_right` 的 S/X-Latch 跳转**（摊还 $O(1)$）。

------

## 五、Go 语言核心实现

下面给出一个完整的内存态并发 B-Link Tree 核心实现（包含 `high_key`、`right_link`、零锁耦合 `Search`、以及**能正确处理根在并发窗口内连续增长多层**的 `level`-aware `insertParent`）：

```go
package blink

import (
	"sort"
	"sync"
)

// Node 表示 B-Link Tree 节点。
// 采用包含式 High Key 约定（Lehman-Yao 1981）：
//   - 若 hasHighKey == true：节点内所有键 <= highKey，且 rightLink != nil。
//   - 内部节点：len(children) == len(keys) + 1；
//     children[i] 覆盖 (keys[i-1], keys[i]]。
type Node struct {
	mu         sync.RWMutex
	level      int // 叶子层为 0，每向上一层 +1
	keys       []int
	vals       []any   // 仅 level == 0 使用
	children   []*Node // 仅 level > 0 使用
	hasHighKey bool
	highKey    int
	rightLink  *Node
}

type Tree struct {
	rootMu  sync.RWMutex
	root    *Node
	maxKeys int
}

func NewTree(maxKeys int) *Tree {
	if maxKeys < 3 {
		maxKeys = 3
	}
	return &Tree{
		root:    &Node{level: 0},
		maxKeys: maxKeys,
	}
}

func (n *Node) isLeaf() bool { return n.level == 0 }

// findChildIndex 定位涵盖 target 的子节点（inclusive=true 使用 <=，false 使用 <）。
func (n *Node) findChildIndex(target int, inclusive bool) int {
	if inclusive {
		return sort.Search(len(n.keys), func(i int) bool {
			return target <= n.keys[i]
		})
	}
	return sort.Search(len(n.keys), func(i int) bool {
		return target < n.keys[i]
	})
}

// moveRight 沿 rightLink 追踪至覆盖 target 的节点。
// 调用前提：调用者已持有 n 的读锁（writeLock=false）或写锁（writeLock=true）。
func moveRight(n *Node, target int, inclusive bool, writeLock bool) *Node {
	for n.hasHighKey {
		needMove := target > n.highKey
		if !inclusive {
			// 用于向上插入新右兄弟 splitKey：右兄弟的键严格大于 splitKey
			needMove = target >= n.highKey
		}
		if !needMove {
			break
		}
		next := n.rightLink
		if writeLock {
			n.mu.Unlock()
			next.mu.Lock()
		} else {
			n.mu.RUnlock()
			next.mu.RLock()
		}
		n = next
	}
	return n
}

func (t *Tree) getRootRLocked() *Node {
	t.rootMu.RLock()
	r := t.root
	r.mu.RLock()
	t.rootMu.RUnlock()
	return r
}

// Search 零锁耦合读取：任意时刻最多持有 1 个节点读锁。
func (t *Tree) Search(key int) (any, bool) {
	curr := t.getRootRLocked()
	for {
		curr = moveRight(curr, key, true, false)
		if curr.isLeaf() {
			idx := sort.SearchInts(curr.keys, key)
			if idx < len(curr.keys) && curr.keys[idx] == key {
				val := curr.vals[idx]
				curr.mu.RUnlock()
				return val, true
			}
			curr.mu.RUnlock()
			return nil, false
		}
		next := curr.children[curr.findChildIndex(key, true)]
		curr.mu.RUnlock() // 先释放父锁，再获取子锁
		next.mu.RLock()
		curr = next
	}
}

// Insert 并发插入或更新键值（采用 Sagiv 风格单锁向上传播）。
func (t *Tree) Insert(key int, val any) {
	var stack []*Node
	curr := t.getRootRLocked()

	// 1. 乐观读锁下行至叶子，沿途记录每层修正后的父节点
	for !curr.isLeaf() {
		curr = moveRight(curr, key, true, false)
		stack = append(stack, curr)
		next := curr.children[curr.findChildIndex(key, true)]
		curr.mu.RUnlock()
		next.mu.RLock()
		curr = next
	}

	// 2. 叶子读锁切换为写锁，并再次执行 moveRight 吸收升级窗口内的分裂
	curr.mu.RUnlock()
	curr.mu.Lock()
	curr = moveRight(curr, key, true, true)

	idx := sort.SearchInts(curr.keys, key)
	if idx < len(curr.keys) && curr.keys[idx] == key {
		curr.vals[idx] = val
		curr.mu.Unlock()
		return
	}

	curr.keys = insertAt(curr.keys, idx, key)
	curr.vals = insertAt(curr.vals, idx, val)

	if len(curr.keys) <= t.maxKeys {
		curr.mu.Unlock()
		return
	}

	// 3. 叶子 Half-Split（Copy-Up）：先完整构造 right，再更新 left 挂载 rightLink
	mid := len(curr.keys) / 2
	right := &Node{
		level:      0,
		keys:       append([]int(nil), curr.keys[mid:]...),
		vals:       append([]any(nil), curr.vals[mid:]...),
		hasHighKey: curr.hasHighKey,
		highKey:    curr.highKey,
		rightLink:  curr.rightLink,
	}
	curr.keys = append([]int(nil), curr.keys[:mid]...)
	curr.vals = append([]any(nil), curr.vals[:mid]...)
	splitKey := curr.keys[len(curr.keys)-1]
	curr.highKey = splitKey
	curr.hasHighKey = true
	curr.rightLink = right

	left := curr
	curr.mu.Unlock()

	// 4. 自底向上补插 Downlink (splitKey, right)
	t.insertParent(stack, left, right, splitKey)
}

// acquireParentLocked 获取位于 targetLevel = left.level + 1 的父节点并持有写锁。
// 若 stack 已空且并发窗口内树根已被其他线程抬升多层，则从新根重新下行定位至 targetLevel，
// 避免误将低层 Downlink 插入更高层级节点而破坏树高不变量。
func (t *Tree) acquireParentLocked(stack []*Node, left, right *Node, splitKey int) ([]*Node, *Node, bool) {
	if len(stack) > 0 {
		parent := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		parent.mu.Lock()
		parent = moveRight(parent, splitKey, false, true)
		return stack, parent, false
	}

	targetLevel := left.level + 1
	t.rootMu.Lock()
	if t.root == left {
		t.root = &Node{
			level:    targetLevel,
			keys:     []int{splitKey},
			children: []*Node{left, right},
		}
		t.rootMu.Unlock()
		return stack, nil, true // 已成功创建新根，传播结束
	}
	curr := t.root
	curr.mu.RLock()
	t.rootMu.Unlock()

	// 自新根下行至 targetLevel，按 splitKey+ε（inclusive=false）定位分支
	for curr.level > targetLevel {
		curr = moveRight(curr, splitKey, false, false)
		next := curr.children[curr.findChildIndex(splitKey, false)]
		curr.mu.RUnlock()
		next.mu.RLock()
		curr = next
	}

	curr.mu.RUnlock()
	curr.mu.Lock()
	curr = moveRight(curr, splitKey, false, true)
	return stack, curr, false
}

func (t *Tree) insertParent(stack []*Node, left, right *Node, splitKey int) {
	for {
		var (
			parent *Node
			done   bool
		)
		stack, parent, done = t.acquireParentLocked(stack, left, right, splitKey)
		if done {
			return
		}

		// 插入位置满足 splitKey < parent.keys[pos]，保证并发双分裂顺序无关
		pos := parent.findChildIndex(splitKey, false)
		parent.keys = insertAt(parent.keys, pos, splitKey)
		parent.children = insertAt(parent.children, pos+1, right)

		if len(parent.keys) <= t.maxKeys {
			parent.mu.Unlock()
			return
		}

		// 内部节点 Half-Split（Move-Up）：提升中间键 promoteKey
		mid := len(parent.keys) / 2
		promoteKey := parent.keys[mid]
		newRight := &Node{
			level:      parent.level,
			keys:       append([]int(nil), parent.keys[mid+1:]...),
			children:   append([]*Node(nil), parent.children[mid+1:]...),
			hasHighKey: parent.hasHighKey,
			highKey:    parent.highKey,
			rightLink:  parent.rightLink,
		}
		parent.keys = append([]int(nil), parent.keys[:mid]...)
		parent.children = append([]*Node(nil), parent.children[:mid+1]...)
		parent.highKey = promoteKey
		parent.hasHighKey = true
		parent.rightLink = newRight

		left = parent
		right = newRight
		splitKey = promoteKey
		parent.mu.Unlock()
	}
}

func insertAt[T any](s []T, idx int, val T) []T {
	s = append(s, val)
	copy(s[idx+1:], s[idx:])
	s[idx] = val
	return s
}
```

{% note info %}
**并发安全性要点**：上述实现在 GC 语言中天然免除了物理页提前释放导致的悬垂指针问题；同时通过 `acquireParentLocked` 中的 `level` 校验，彻底修复了“栈空后树高并发暴涨 2 层以上导致层级错乱”的经典隐患。
{% endnote %}

------

## 六、删除、页面回收与崩溃恢复

原始 Lehman-Yao（1981）论文仅定义了键级原地删除，未提供在线物理合并与页回收。原因是**悬垂指针（Dangling Pointer）问题**：一旦将空页 $B$ 立刻释放复用，刚释放父锁但手里握着指向 $B$ 的慢读者仍会跳入错误数据页。

工业级存储引擎（以 PostgreSQL `nbtree` 为代表）采用以下完整闭环解决该问题：

1. **键级逻辑删除**：常规 `DELETE` 仅在叶子页将元组标记为死元组（LP_DEAD），不立即触发结构重平衡，避免高频震荡。
2. **两阶段物理删页（VACUUM）**：
   * 阶段一（标记 `half-dead`）：确认目标页完全为空，从父节点摘除其 Downlink，保留其 `right_link`（防止正在路过的读者断链）；
   * 阶段二（标记 `dead`）：将其左兄弟的 `right_link` 旁路指向其右兄弟，并将本页标记为 `dead`。
3. **延迟页复用（Epoch / MVCC 屏障）**：仅当全局最老并发索引扫描与事务快照水位（如 `GlobalXmin` / Epoch Counter）越过删页时刻，确保**绝无任何活跃线程持有指向该页的旧指针**后，才将该页投入 Free Space Map（FSM）重新分配。
4. **半分裂崩溃恢复（`BTP_INCOMPLETE_SPLIT`）**：在磁盘引擎中，子页分裂与父页插入 Downlink 无法靠单页原子写完成。PostgreSQL 在分裂时于左页打上 `BTP_INCOMPLETE_SPLIT` 标志并写 WAL；即便在插入父指针前突然断电，重启后任何后续修改线程（或 `VACUUM`）遇到该标志时都会自动调用 `_bt_finish_split` 补齐父节点指针，使结构完全自愈。

------

## 七、演进与工业对比

| 维度 | Lehman-Yao（1981） | Sagiv（1986）改进 | PostgreSQL `nbtree` |
| :--- | :--- | :--- | :--- |
| **`high_key` 约定** | 包含式（`>`） | 包含式（`>`） | 排除式（`>=`） |
| **分裂传播锁策略** | 保持子锁再锁父锁（底向上锁耦合） | 先放子锁再锁父锁（单锁传播） | 保持左右子页锁向上锁父页（简化恢复与删页交互） |
| **反向扫描支持** | 仅 `right_link` | 仅 `right_link` | 增加 **`left_link`** 双向链 + 非阻塞防死锁回退 |
| **重复键处理** | 假定键唯一 | 假定键唯一 | 内部拼接 `(key, heap TID)` 强制唯一 + Posting List 去重压缩 |
| **删页与回收** | 仅原地键删 | 仅逻辑压缩与异步回收思路 | 两阶段删页（`half-dead` → `dead`）+ MVCC 安全屏障 |

------

## 八、常见工程陷阱（Pitfalls）

{% note warning %}
1. **引入 `left_link` 反向扫描引发 AB-BA 死锁**：右向追踪（`A -> B`）与左向扫描（`B -> A`）锁序相反。反向扫描向左移动时绝不能阻塞等待 `left_link` 锁，必须采用**非阻塞尝试加锁（`ConditionalLock`）**，失败后释放当前页锁并重新自顶向下定位或退避重试。
2. **分裂写入顺序错误导致“瞬态数据黑洞”**：若先更新了 `left.high_key = splitKey` 并释放锁，而 `right` 尚未完成构造或 `left.right_link` 尚未指向 `right`，并发读线程会沿错误链表跳过目标键或空指针崩溃。**必须先让 `right` 完整可见，再更新 `left`**。
3. **根并发多层暴涨时的栈失配 Bug**：在无锁耦合的向上传播中，若某线程因 `stack` 为空回退去锁 `root`，却发现 `t.root` 已不是 `left` 且树高已被其他线程连升 2 层以上，直接往新 `root` 插入低层指针会立刻破坏树高不变量。必须像前文 `acquireParentLocked` 一样校验 `level` 并重新下行至 `left.level + 1`。
4. **混淆 `>` 与 `>=` 边界判断**：在包含式 `high_key` 下，`Search` 判定使用 `key > high_key`，而向上插 `splitKey` 必须使用 `splitKey >= high_key`。一旦混用，边界分裂键会插错兄弟父节点，引发后续查询永久丢键。
5. **忽略最右页单点自增热点**：B-Link Tree 消除了父子锁耦合，但严格单调递增的主键（如 `SERIAL` / 雪花 ID）仍会全部竞争同一张**最右叶子页**。工程上需结合 **Fastpath 最右页缓存**、合理 `fillfactor` 或哈希分桶键缓解争用。
6. **在非 GC 语言中跳过延迟回收直接复用已删页**：C / C++ / Rust 实现物理删页时，缺少 **Epoch-Based Reclamation / Hazard Pointer / MVCC 屏障** 保护会导致极难复现的 Use-After-Free 与静默数据损坏。
{% endnote %}

------

## 九、总结

B-Link Tree 是并发数据结构设计中“**用微小空间换取极高并发自由度**”的典范：仅通过为每层节点增加 `high_key` 与 `right_link`，并在语义上允许合法的 `Half-Split` 瞬态，就彻底解耦了父子节点的 Latch 生命周期，将读路径持锁上限压缩至 **1 把锁**。在工程落地中，只要严格守住**单向发布顺序、`high_key` 边界一致性、跨层 `level` 校验、反向扫描防死锁、半分裂 WAL 自愈与延迟页回收**六条底线，就能构建出如 PostgreSQL `nbtree` 般稳健的工业级并发索引。