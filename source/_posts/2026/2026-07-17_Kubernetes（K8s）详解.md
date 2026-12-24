---
title: Kubernetes（K8s）详解：核心架构、调谐循环、编排机制与生产实践
date: 2026-07-17 06:24:00
tags:
  - 2026
  - 云服务
  - Docker
categories:
  - Docker
---

> **Kubernetes（简称 K8s）** 是一个开源的容器编排与云原生操作系统，最初源于 Google 的内部系统 Borg，现由 CNCF（云原生计算基金会）托管。它负责自动化容器化应用的**部署、调度、弹性伸缩、服务发现、自愈恢复与滚动升级**，将分散的底层计算、网络与存储资源抽象为一个统一的声明式集群资源池。

{% note info %}
核心思想：**声明式 API（Declarative API）+ 调谐控制循环（Reconciliation Loop）**。用户只需描述系统的**期望状态（Desired State）**，而无需编写“先停 A、再启 B”的命令式脚本；K8s 内部的各个控制器持续观测**实际状态（Actual State）**，并不断采取动作将实际状态收敛至期望状态。
{% endnote %}

------

## 一、关键概念定义

* **Cluster（集群）**：由至少一个控制平面（Control Plane）和若干工作节点（Worker Nodes）组成的计算资源集合。
* **Pod（容器组）**：Kubernetes 中**最小的可调度与部署单元**。一个 Pod 封装一个或多个紧密耦合的容器（主容器与 Sidecar 容器），它们共享同一个 **Network Namespace**（相同的 IP 与端口空间）、IPC 命名空间以及挂载的存储卷（Volume）。
* **Controller（控制器）**：后台持续运行的控制循环，监听特定资源的 `spec`（期望状态）与 `status`（实际状态），通过创建、更新或删除下级对象消除二者差异。
* **Deployment**：面向无状态应用的声明式控制器，通过管理 **ReplicaSet** 实现副本维持、滚动更新（Rolling Update）与版本回滚（Rollback）。
* **Service**：为一组动态变化的 Pod（通过 Label Selector 匹配）提供**稳定的虚拟 IP（ClusterIP）与 DNS 域名**，屏蔽 Pod 扩缩容与重建导致的 IP 漂移。
* **Namespace（命名空间）**：集群内部的逻辑资源隔离边界，用于划分团队、环境或项目，常与 **ResourceQuota**（资源配额）和 **RBAC**（访问控制）配合使用。
* **Label / Selector（标签与选择器）**：附加在 K8s 对象上的键值对（Label），是集群内**最核心的松耦合关联机制**——Service 借此路由流量，Deployment 借此认领 Pod，NetworkPolicy 借此圈定隔离范围。
* **ConfigMap / Secret**：用于将配置项与敏感凭证（如密码、TLS 证书、Token）从容器镜像中解耦的对象，支持以环境变量或文件卷的方式注入 Pod。
* **PV / PVC / StorageClass**：将底层存储抽象为持久化卷（**PV**）、用户的存储声明（**PVC**）以及按需动态创建 PV 的存储模板（**StorageClass**）。

------

## 二、Kubernetes 核心架构

Kubernetes 严格遵循**控制平面（Control Plane）与数据平面（Worker Node）分离**的分布式架构：

{% mermaid %}
flowchart TB
    User["kubectl / Helm / GitOps"] -->|HTTPS REST + RBAC| API

    subgraph CP["控制平面 (Control Plane)"]
        API["kube-apiserver<br/>(唯一入口 / 认证鉴权 / 准入控制)"]
        ETCD[("etcd<br/>(Raft 强一致 KV 存储)")]
        SCH["kube-scheduler<br/>(Filtering & Scoring 调度器)"]
        KCM["kube-controller-manager<br/>(Deployment/Node/Endpoint 等控制器)"]
        CCM["cloud-controller-manager<br/>(对接云厂商 LB/存储/节点)"]

        API <--> ETCD
        SCH <-->|List-Watch| API
        KCM <-->|List-Watch| API
        CCM <-->|List-Watch| API
    end

    subgraph N1["工作节点 (Worker Node)"]
        Kubelet["kubelet<br/>(Pod 生命周期管理 / 探针)"]
        KP["kube-proxy<br/>(Service 转发规则维护)"]
        CRI["Container Runtime<br/>(containerd / CRI-O)"]
        CNI["CNI 网络插件<br/>(Cilium / Calico / Flannel)"]
        Pods["Pods (业务容器 + Sidecar)"]

        Kubelet --> CRI
        CRI --> Pods
        CRI --> CNI
        KP --> CNI
    end

    API <-->|Watch / 心跳 / 状态上报| Kubelet
    API <-->|Watch Service/EndpointSlice| KP
{% endmermaid %}

### 核心组件职责

| 所属平面 | 组件 | 核心职责 |
| :--- | :--- | :--- |
| **控制平面** | **`kube-apiserver`** | 集群**唯一对外与对内的数据总线**。负责 REST 请求校验、认证（AuthN）、鉴权（AuthZ）、准入控制（Admission Control）以及与 `etcd` 的直接交互。 |
| **控制平面** | **`etcd`** | 基于 **Raft** 协议的强一致分布式键值数据库，持久化集群全部元数据与期望/实际状态。集群内只有 `kube-apiserver` 直接读写 `etcd`。 |
| **控制平面** | **`kube-scheduler`** | 监听未绑定节点（`spec.nodeName` 为空）的新建 Pod，通过**过滤与打分**算法为其选出最优工作节点并写回绑定结果。 |
| **控制平面** | **`kube-controller-manager`** | 聚合运行各类核心控制器（ReplicaSet、Deployment、StatefulSet、Node、Job、EndpointSlice 等），维护集群自愈与终态收敛。 |
| **控制平面** | **`cloud-controller-manager`** | 解耦云厂商特定 API，负责节点状态同步、LoadBalancer 自动申请与云盘/路由管理。 |
| **工作节点** | **`kubelet`** | 节点代理进程。监听分配到本节点的 PodSpec，通过 **CRI**（容器运行时接口）拉起容器、通过 **CNI** 配置网络、通过 **CSI** 挂载卷，并定期执行健康探针与状态上报。 |
| **工作节点** | **`kube-proxy`** | 监听 Service 与 EndpointSlice 变更，在节点上维护 **iptables** 或 **IPVS** 转发规则（使用 Cilium 等方案时可由 **eBPF** 直接替代）。 |
| **工作节点** | **Container Runtime** | 实际运行容器的底层引擎，通过 **CRI** 接入（现代集群主流为 `containerd` 或 `CRI-O`；Dockershim 已于 K8s 1.24 移除）。 |

------

## 三、声明式 API 与调谐控制循环

Kubernetes 内部所有组件协作都建立在 **List-Watch 异步事件机制**与**电平触发（Level-Triggered）**的调谐循环之上：

{% mermaid %}
flowchart LR
    Write["1. 提交 YAML<br/>写入期望状态 (spec)"] --> APIServer["kube-apiserver<br/>校验并持久化至 etcd"]
    APIServer -->|2. Watch 事件推送| Informer["控制器 Informer<br/>(本地缓存 + 工作队列)"]
    Informer --> Reconcile["3. Reconcile 调谐函数<br/>对比 spec vs status"]
    Reconcile -->|4. 差异驱动动作<br/>(创建/更新/删除对象)| APIServer
    Reconcile -->|若无差异| Idle["收敛完成，等待下次事件"]
{% endmermaid %}

* **List-Watch 与 `resourceVersion`**：组件启动时先执行一次 `List` 获取全量快照及当前的 `resourceVersion`，随后发起长连接 `Watch` 仅接收增量变更，避免高频轮询压垮 `etcd` 与 `kube-apiserver`。
* **电平触发（Level-Triggered）**：控制器不依赖单次事件不丢失，而是每次触发都重新读取最新全量状态对比差异，因此即使网络短暂中断或控制器重启，也能最终收敛到正确状态。
* **资源对象通用结构**：几乎所有 K8s 对象都包含 `apiVersion`、`kind`、`metadata`（名称、命名空间、标签、注解）、`spec`（用户声明的期望状态）与 `status`（系统回写的当前实际状态）。

------

## 四、核心资源对象与编排机制

### 4.1 五类核心工作负载控制器对比

| 控制器 | 适用场景 | 网络标识与存储 | 启停与升级顺序 |
| :--- | :--- | :--- | :--- |
| **`Deployment`** | 无状态 Web、API 微服务 | Pod 名称随机，共享 PVC 或无持久状态 | 无序并发，支持按 `maxSurge`/`maxUnavailable` 滚动更新 |
| **`StatefulSet`** | 数据库、Kafka、ZooKeeper、etcd | **稳定有序的 DNS 域名**（`app-0`、`app-1`）+ **独立持久卷（`volumeClaimTemplates`）** | 严格按序号启动/逆序销毁（可配置 Parallel） |
| **`DaemonSet`** | 日志采集（Fluent Bit）、监控（node-exporter）、CNI | 每个符合条件的 Node 上精确运行 **1 个** Pod | 随节点增减自动部署或回收 |
| **`Job`** | 一次性离线任务、数据库迁移 | 运行至指定成功次数（`completions`）后结束 | 支持失败重试（`backoffLimit`）与并发控制 |
| **`CronJob`** | 定时报表、定期备份与清理 | 按 Cron 表达式周期性创建 `Job` | 支持 `concurrencyPolicy`（Allow/Forbid/Replace） |

### 4.2 Pod 生命周期、三大探针与优雅停机

1. **三类健康探针**：
   * **`startupProbe`（启动探针）**：保护启动缓慢的应用（如大型 JVM 服务）。启动探针通过之前，**屏蔽** `livenessProbe` 与 `readinessProbe`，避免刚启动就被误杀。
   * **`readinessProbe`（就绪探针）**：决定 Pod 是否可以接收流量。探测失败时，将其 IP 从对应 Service 的 `EndpointSlice` 中摘除，但**不会重启**容器。
   * **`livenessProbe`（存活探针）**：判断容器是否陷入死锁/假死。探测失败达到阈值后，kubelet 会**杀死并重启**该容器。

2. **优雅停机（Graceful Shutdown）时序**：
   当 Pod 被删除（如滚动更新或缩容）时，以下两步**并行发生**：
   * 控制平面将 Pod IP 从 Service 的 `EndpointSlice` 移除，`kube-proxy` 同步刷新节点规则；
   * `kubelet` 向容器执行 `preStop` 钩子（如有），随后发送 `SIGTERM` 信号并等待 `terminationGracePeriodSeconds`（默认 30s）；超时仍未退出则发送 `SIGKILL` 强制终止。
   * **工程最佳实践**：由于 `kube-proxy` 规则刷新存在数百毫秒至数秒的异步传播延迟，通常需要在 `preStop` 中加入短暂休眠（如 `sleep 5`），确保新流量彻底不再路由过来后再由进程响应 `SIGTERM` 关闭监听并排空存量请求。

### 4.3 资源管理（requests / limits）与 QoS 等级

| QoS 等级 | 判定条件 | OOM 驱逐优先级 |
| :--- | :--- | :--- |
| **`Guaranteed`** | Pod 内**所有容器**均设置了 CPU/内存的 `requests` 与 `limits`，且严格相等 | 最低（最后被杀，**核心有状态/关键服务首选**） |
| **`Burstable`** | 不满足 Guaranteed，但至少有一个容器设置了 `requests` 或 `limits` | 中等（优先驱逐内存超出 requests 比例最大的 Pod） |
| **`BestEffort`** | 所有容器均**未设置**任何 CPU 与内存的 `requests` / `limits` | 最高（节点资源紧张时**最先被杀**） |

> **关键区分**：CPU 是**可压缩资源**（超过 `limits` 不会被杀死，但会被 Linux CFS 强行节流限速，引发长尾延迟毛刺）；内存是**不可压缩资源**（超过 `limits` 会被内核直接触发 **OOMKilled（Exit Code 137）**）。

### 4.4 生产级 Deployment 与 Service 声明示例

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
  namespace: prod
  labels:
    app: order-api
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # 保证更新期间始终至少有 3 个就绪副本
      maxSurge: 1         # 每次最多额外启动 1 个新副本
  selector:
    matchLabels:
      app: order-api
  template:
    metadata:
      labels:
        app: order-api
    spec:
      terminationGracePeriodSeconds: 45
      # 跨可用区/节点打散，防止单节点宕机影响全部副本
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: order-api
      containers:
        - name: server
          image: registry.example.com/order-api:v2.4.1  # 严禁使用 :latest
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              memory: "1Gi"   # 内存必须设上限；CPU 按需权衡是否设 limit
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                # 留出 EndpointSlice 摘流传播窗口，避免滚动发布瞬时 502
                command: ["sh", "-c", "sleep 5"]
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
---
apiVersion: v1
kind: Service
metadata:
  name: order-api
  namespace: prod
spec:
  type: ClusterIP
  selector:
    app: order-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

------

## 五、调度机制与弹性伸缩

### 5.1 调度两阶段与高级策略

`kube-scheduler` 为待调度 Pod 选择节点经历两个核心阶段：
1. **过滤（Filtering / Predicates）**：剔除不满足硬性条件的节点（如资源不足、端口冲突、不满足 `nodeSelector` / 硬亲和性、存在未容忍的污点 `Taint` 等）。
2. **打分（Scoring / Priorities）**：对通过过滤的候选节点按均衡分布、镜像局部性、资源利用率等插件打分，选出最高分节点绑定（`Bind`）。

常用调度控制手段：
* **`nodeAffinity`（节点亲和）**：约束 Pod 运行在特定标签节点（如 GPU、高主频或 SSD 节点），区分硬限制（`requiredDuringScheduling...`）与软偏好（`preferredDuringScheduling...`）。
* **`podAntiAffinity` / `topologySpreadConstraints`（反亲和与拓扑分布）**：将同服务的不同副本分散到不同节点或可用区（AZ），提升容灾能力。
* **`Taint`（污点）与 `Toleration`（容忍）**：由节点主动排斥无关 Pod（如 GPU 专用节点、Master 节点），只有携带匹配容忍度的 Pod 才允许被调度上来。

### 5.2 HPA 水平自动扩缩容原理

**HPA（HorizontalPodAutoscaler）** 定期从 Metrics Server（CPU/内存）或自定义指标适配器（QPS、队列积压量）拉取指标，按以下公式计算目标副本数：

$$\text{desiredReplicas} = \left\lceil \text{currentReplicas} \times \frac{\text{currentMetricValue}}{\text{desiredMetricValue}} \right\rceil$$

* 为防止指标抖动引起频繁扩缩容（Thrashing），HPA 内置容忍度区间（默认 **10%**：即比值落在 $[0.9, 1.1]$ 时不触发调整）与缩容稳定窗口（`scaleDown.stabilizationWindowSeconds`，默认 **300 秒**）。
* 针对集群底层节点容量不足导致的 `Pending` Pod，通常与 **Cluster Autoscaler** 或 **Karpenter** 联动自动增删云主机节点。

------

## 六、网络模型与服务暴露

### 6.1 Kubernetes 网络模型三原则

K8s 要求任意 CNI 网络插件必须满足平坦的通信语义（无 NAT 干扰）：
1. 集群内每个 Pod 都拥有**集群内唯一可路由的 IP**，Pod 间可直接跨节点通信，无需端口映射；
2. 任意节点上的进程都可以与该节点上及跨节点的所有 Pod 直接通信；
3. Pod 内部看到的自身 IP 与外部组件看到的该 Pod IP **完全一致**。

### 6.2 Service 类型与集群外流量入口

| Service 类型 | 访问范围 | 实现原理与适用场景 |
| :--- | :--- | :--- |
| **`ClusterIP`**（默认） | 仅集群内部 | 分配集群内虚拟 IP（VIP），微服务内部互调首选 |
| **`Headless Service`** | 仅集群内部 | `clusterIP: None`，不分配 VIP，DNS 直接解析返回所有后端 Pod 的 IP 列表（配合 `StatefulSet` 与直连客户端负载均衡） |
| **`NodePort`** | 集群外部 | 在所有节点上开放固定高位端口（默认 `30000–32767`）转发至后端 |
| **`LoadBalancer`** | 集群外部 | 向云厂商申请外部 LB 绑定到 NodePort/Pod（四层 TCP/UDP） |
| **`ExternalName`** | 集群内部 | 通过 DNS `CNAME` 将服务名映射至集群外域名 |

**七层 HTTP/gRPC 入口：Ingress vs Gateway API**
* **Ingress**：传统七层路由规范（如 `ingress-nginx`），配置简单但功能扩展高度依赖各厂商自定义 `annotation`，且缺乏清晰的角色职责分离。
* **Gateway API**：Kubernetes 官方新一代网络路由标准，将资源拆分为 **`GatewayClass`**（基础设施层）、**`Gateway`**（运维/安全/TLS 层）与 **`HTTPRoute` / `GRPCRoute`**（业务开发路由层），原生支持灰度权重分流、请求头改写、跨 Namespace 引用与 gRPC，是新建集群的推荐方向。

> **关于 Service 转发实现性能**：当集群内 Service 数量达到数千级别时，`kube-proxy` 的默认 `iptables` 模式因 $O(N)$ 链式线性匹配会出现规则刷新与转发延迟抖动；生产大规模集群推荐切换为 **`IPVS`**（基于哈希表 $O(1)$ 查表）或直接采用 **Cilium eBPF** 方案跳过 netfilter。

------

## 七、持久化存储与配置管理

* **ConfigMap vs Secret**：两者在注入机制上几乎一致（支持 `env`、`envFrom`、`volume`），但 `Secret` 仅做了 **Base64 编码而非默认加密**。生产环境务必在 `kube-apiserver` 中启用 **Encryption at Rest**（`EncryptionConfiguration` 结合 KMS 加密 `etcd`），或引入 **External Secrets Operator / Vault** 对接外部密钥管理中心。
* **PV / PVC / StorageClass 与 CSI**：业务 Pod 只声明对容量与访问模式（`ReadWriteOnce`、`ReadOnlyMany`、`ReadWriteMany`）的抽象诉求（PVC），由集群管理员预设的 `StorageClass` 通过 **CSI（Container Storage Interface）** 驱动动态向底层云盘、Ceph 或 NFS 申请真实存储卷（PV）并自动完成挂盘与格式化。

------

## 八、安全与多租户基石

1. **RBAC（基于角色的访问控制）**：遵循最小权限原则，通过 **`Role` / `ClusterRole`** 定义“对哪些 API 资源的哪些动词（get/list/watch/create/delete）有权限”，再通过 **`RoleBinding` / `ClusterRoleBinding`** 绑定到用户、组或 Pod 的 **`ServiceAccount`**。切勿给普通业务 Pod 绑定 `cluster-admin` 或默认开启不必要的 `automountServiceAccountToken`。
2. **NetworkPolicy（网络策略）**：默认情况下 K8s 集群内**所有 Pod 网络完全互通（Flat Network）**。需借助支持策略执行的 CNI 插件（如 Calico、Cilium），通过类似防火墙的白名单规则（`Ingress` / `Egress`）按 Namespace 与 Label 限制微服务间的东西向流量。
3. **PDB（PodDisruptionBudget，中断预算）**：保护核心服务在节点主动排空（`kubectl drain`）、集群升级时维持最低可用副本数（如 `minAvailable: 2`），防止并发驱逐导致业务中断。

------

## 九、常用排查命令速查

```bash
# 查看集群资源概况与异常事件（排查调度失败、拉镜像失败首选）
kubectl get pods -n prod -o wide
kubectl describe pod <pod-name> -n prod
kubectl get events -n prod --sort-by='.lastTimestamp'

# 查看日志（-p 可查看上次崩溃重启前容器的遗言日志）
kubectl logs -f <pod-name> -c <container> -n prod
kubectl logs -p <pod-name> -n prod

# 查看节点与 Pod 实时 CPU/内存消耗
kubectl top nodes
kubectl top pods -n prod --sort-by=memory

# 查看滚动发布状态与一键回滚
kubectl rollout status deployment/order-api -n prod
kubectl rollout undo deployment/order-api -n prod
```

------

## 十、常见工程陷阱（Pitfalls）

{% note warning %}
1. **混用 `livenessProbe` 与 `readinessProbe`**：如果在 `livenessProbe` 中探测了下游数据库或外部依赖，一旦数据库短暂抖动，集群会把所有业务 Pod **同时判定为假死并疯狂重启**，瞬间演变为级联雪崩。原则上：`readinessProbe` 负责摘流（可适度检查强依赖），`livenessProbe` 只检查进程自身是否死锁。
2. **不设 `requests` / `limits` 或盲目设置过低 CPU `limits`**：不设内存限制可能导致单一内存泄漏 Pod 拖垮整台宿主机触发内核 OOM；而给延迟敏感型微服务设置过紧的 CPU `limits` 极易触发 Linux CFS 配额节流（CPU Throttling），即使节点整体 CPU 只有 20% 利用率也会出现 P99 毛刺。
3. **忽略 `preStop` 与 `SIGTERM` 优雅停机**：发布更新时直接硬杀进程或进程退出快于 `EndpointSlice` 摘流传播，会导致每一次 CI/CD 发布都伴随一批瞬时 `502` / `Connection Reset`。
4. **使用 `:latest` 镜像标签**：镜像标签可变导致 `IfNotPresent` 策略下不同节点运行不同版本代码、无法准确回滚。生产环境务必使用**不可变版本标签或镜像 Digest（`@sha256:...`）**。
5. **把 `Secret` 当成天然加密存储**：Base64 只是编码，任何人拥有 `get secrets` RBAC 权限或直接读到未加密的 `etcd` 快照都能瞬间还原明文。
6. **忽视无状态服务单点与 PDB 配置**：即便配置了 `replicas: 3`，若未配置反亲和/`topologySpreadConstraints` 且未配置 `PodDisruptionBudget`，节点维护或故障仍可能导致所有副本同时不可用。
{% endnote %}

------

## 十一、总结

Kubernetes 的本质不是“容器管理工具”，而是一套**可扩展的声明式分布式控制框架**。掌握 K8s 的核心主线非常清晰：**理解控制平面与 `kube-apiserver` / `etcd` 的 List-Watch 调谐循环，根据状态特征选对 `Deployment`/`StatefulSet`/`DaemonSet`，做好 Pod 探针、优雅停机、资源 QoS 与拓扑打散，利用 `Service` + `Gateway API` 理顺南北与东西向流量，并以 RBAC、NetworkPolicy 和 PDB 筑牢生产高可用与安全底线。**