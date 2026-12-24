---
title: Python Fernet 加密详解：规范结构、EtM 机制、密钥轮换与安全边界
date: 2026-07-05 06:24:00
tags:
  - 2026
  - Python
  - 计算机网络
  - 加密算法
categories:
  - 计算机网络
  - 加密算法
mathjax: true
---

> **Fernet** 是一种规范化的**对称认证加密（Authenticated Encryption）方案**，在 Python 生态中由权威密码学库 `pyca/cryptography` 的 `cryptography.fernet` 模块提供参考实现。它并非一种新的底层密码算法，而是一套**严格固化参数、防误用（Misuse-Resistant）的密码学配方（Recipe）**：组合 **AES-128-CBC**、**PKCS#7 填充**、**HMAC-SHA256** 与**时间戳**，并严格遵循 **Encrypt-then-MAC（EtM）** 构造，确保密文在未经密钥持有者篡改的前提下才能被解密。

{% note info %}
核心设计哲学：**零密码学决策负担**。在传统底层 API 中，开发者往往需要自行选择加密模式、填充方式、IV 生成器、MAC 组合顺序和比较函数，极易引入 Padding Oracle 或 IV 复用等致命漏洞；Fernet 将所有安全参数固定死，只暴露密钥生成、加密、解密、TTL 验证与多密钥轮换等极简高层接口。
{% endnote %}

------

## 一、关键概念定义

* **对称加密（Symmetric Encryption）**：加密与解密使用同一把密钥（或由同一主密钥派生的一组固定子密钥）的密码体制，加解密吞吐高，适合敏感字段、会话令牌与配置文件保护。
* **Encrypt-then-MAC（EtM，先加密后认证）**：一种可证明安全的认证加密组合范式——先对明文加密得到密文，再对密文及公开元数据（版本号、时间戳、IV）计算消息认证码（MAC）。解密时必须**先验证 MAC 通过，再执行解密与去填充**，从根本上阻断密文篡改与填充预言机（Padding Oracle）攻击。
* **AES-128-CBC**：密钥长度为 128 位、分组长度为 128 位（16 字节）的高级加密标准密码块链接模式。每个明文块在加密前先与前一密文块异或，首块则与随机初始化向量（IV）异或。
* **PKCS#7 填充（Padding）**：由于 CBC 模式要求输入长度必须是分组大小（16 字节）的整数倍，PKCS#7 在明文末尾追加 $k$ 个值为 $k$ 的字节（$1 \le k \le 16$）；即使明文长度本身已是 16 的倍数，仍会额外追加一个完整的 16 字节填充块（每字节值为 `0x10`）。
* **HMAC-SHA256**：基于 SHA-256 哈希函数的带密钥消息认证码，输出长度为 256 位（32 字节），同时保证数据的**完整性（Integrity）**与**来源真实性（Authenticity）**。
* **IV（Initialization Vector，初始化向量）**：长度为 128 位（16 字节）的随机值，每次加密都必须由**密码学安全伪随机数生成器（CSPRNG）**（如操作系统 `os.urandom`）重新生成，确保相同明文多次加密产生完全不同的密文。
* **恒定时间比较（Constant-Time Comparison）**：校验 HMAC 标签时使用无分支耗时差异的字节比对（如 `hmac.compare_digest`），防止攻击者通过微秒级响应延迟逐字节猜测合法标签（时序侧信道攻击）。
* **Base64url 编码**：RFC 4648 定义的 URL 安全 Base64 变体，使用 `-` 和 `_` 替代 `+` 和 `/`，保留末尾填充符 `=`，使 Fernet 密钥和令牌可安全地嵌入 HTTP 参数、Cookie、URL 或 JSON 字符串中。
* **KDF（Key Derivation Function，密钥派生函数）**：将低熵用户口令（Password）或主密钥通过盐值（Salt）与可控计算成本（内存/迭代次数）转换为高熵、定长加密密钥的算法（如 Argon2id、scrypt、PBKDF2-HMAC-SHA256）。

------

## 二、Fernet 规范与令牌二进制结构

### 2.1 密钥结构（256 位 / 32 字节）

一个合法的 Fernet 密钥本质上是 **32 字节（256 位）密码学随机字节**的 Base64url 编码字符串（固定 **44 个 ASCII 字符**，末尾带一个 `=`）。这 32 字节在内部被**严格切分为两个独立的 128 位子密钥**，实现密钥分离（Key Separation），避免同一密钥同时用于加密与签名：

* **前 16 字节（0～15）**：`Signing Key`（128 位），仅用于计算与校验 HMAC-SHA256；
* **后 16 字节（16～31）**：`Encryption Key`（128 位），仅用于 AES-128-CBC 加解密。

> **安全边界提示**：尽管 Fernet 密钥总长度是 32 字节（256 位），但其**对称加密强度为 AES-128**（而非 AES-256），因为其中一半字节分配给了 HMAC 签名密钥。

### 2.2 Token 二进制布局（Wire Format）

Fernet 令牌在最终执行 Base64url 编码之前的原始字节流，由五个严格定序的字段拼接而成：

{% mermaid %}
flowchart LR
    V["<b>Version</b><br/>1 byte<br/>固定 0x80"] --> T["<b>Timestamp</b><br/>8 bytes<br/>大端无符号 64 位 Unix 秒"]
    T --> I["<b>IV</b><br/>16 bytes<br/>CSPRNG 随机值"]
    I --> C["<b>Ciphertext</b><br/>16 × N bytes<br/>AES-128-CBC + PKCS#7"]
    C --> H["<b>HMAC</b><br/>32 bytes<br/>HMAC-SHA256"]

    classDef header fill:#3b82f626,stroke:#60a5fa,stroke-width:1.5px,color:inherit
    classDef cipher fill:#f59e0b26,stroke:#fbbf24,stroke-width:1.5px,color:inherit
    classDef hmac   fill:#10b98126,stroke:#34d399,stroke-width:1.5px,color:inherit

    class V,T,I header
    class C cipher
    class H hmac

{% endmermaid %}

各字段技术规格如下：

| 字段 | 字节偏移 | 长度（字节） | 编码与语义 | 是否受 HMAC 保护 |
| :--- | :--- | :--- | :--- | :--- |
| **Version** | `0` | `1` | 规范版本号，当前固定为 `0x80`（十进制 `128`） | 是 |
| **Timestamp** | `1..8` | `8` | 加密时的 Unix 时间戳（秒），大端序 `uint64`（**明文传输，未加密**） | 是 |
| **IV** | `9..24` | `16` | AES-128-CBC 初始化向量，每次加密独立随机生成 | 是 |
| **Ciphertext** | `25..(25+L_ct-1)` | $16 \cdot N$（$N \ge 1$） | PKCS#7 填充后经 AES-128-CBC 加密的密文块 | 是 |
| **HMAC** | 末尾 `32` 字节 | `32` | 对 `Version ‖ Timestamp ‖ IV ‖ Ciphertext` 计算的 HMAC-SHA256 | —（标签本身） |

### 2.3 令牌膨胀与精确长度公式

设原始明文字节长度为 $L_{\text{pt}}$（单位：byte），由于 PKCS#7 必然填充至下一个 16 字节边界，密文长度 $L_{\text{ct}}$ 为：

$$L_{\text{ct}} = 16 \cdot \left( \left\lfloor \frac{L_{\text{pt}}}{16} \right\rfloor + 1 \right)$$

加上固定头部与认证标签开销（$1 + 8 + 16 + 32 = 57$ 字节），解码后的原始二进制总长度 $L_{\text{raw}}$ 与 Base64url 编码后的最终令牌长度 $L_{\text{token}}$（字符数）分别为：

$$L_{\text{raw}} = 57 + 16 \cdot \left( \left\lfloor \frac{L_{\text{pt}}}{16} \right\rfloor + 1 \right)$$

$$L_{\text{token}} = 4 \cdot \left\lceil \frac{L_{\text{raw}}}{3} \right\rceil$$

代入典型值可见 Fernet 在短文本场景下的显著元数据膨胀：
* **空明文**（$L_{\text{pt}} = 0$）：$L_{\text{raw}} = 57 + 16 = 73$ 字节 $\implies L_{\text{token}} = 100$ 字符（最小合法 Fernet 令牌长度）；
* **16 字节明文**（$L_{\text{pt}} = 16$）：$L_{\text{raw}} = 57 + 32 = 89$ 字节 $\implies L_{\text{token}} = 120$ 字符；
* **1 KiB 明文**（$L_{\text{pt}} = 1024$）：$L_{\text{raw}} = 57 + 1040 = 1097$ 字节 $\implies L_{\text{token}} = 1464$ 字符（相对膨胀率约 **43%**，主要来自 Base64 的 $4/3$ 编码放大）。

------

## 三、加密与解密校验流程

Fernet 严格执行 **先加密后认证（EtM）** 与 **先验签后解密**。解密阶段的任何一步失败（Base64 格式错误、版本号非 `0x80`、HMAC 不匹配、超过 TTL、时间戳超前超过时钟偏移阈值或 PKCS#7 填充非法），均统一抛出 `InvalidToken` 异常，避免向外部泄漏具体失败原因。

{% mermaid %}
flowchart TB
    subgraph Enc["<b>加密路径 encrypt(plaintext)</b>"]
        direction TB
        E1["获取当前 Unix 秒级 Timestamp (uint64)"] --> E2["CSPRNG 生成 16 字节随机 IV"]
        E2 --> E3["对 plaintext 执行 PKCS#7 填充"]
        E3 --> E4["AES-128-CBC(encryption_key, IV) 加密得 Ciphertext"]
        E4 --> E5["拼接 basic = 0x80 ‖ Timestamp ‖ IV ‖ Ciphertext"]
        E5 --> E6["HMAC-SHA256(signing_key, basic) 得 HMAC"]
        E6 --> E7["Base64url(basic ‖ HMAC) 输出 Token"]
    end

    subgraph Dec["<b>解密路径 decrypt(token, ttl)</b>"]
        direction TB
        D1["Base64url 解码 + 校验首字节 == 0x80 且长度合规"] --> D2["拆分 basic (含 Timestamp/IV/CT) 与 HMAC"]
        D2 --> D3{"恒定时间校验<br/>HMAC-SHA256"}
        D3 -- 失败 --> ERR["统一抛出 InvalidToken"]
        D3 -- 通过 --> D4{"若指定 ttl:<br/>是否过期或超前 >60s?"}
        D4 -- 失败 --> ERR
        D4 -- 通过 --> D5["AES-128-CBC 解密并移除 PKCS#7 填充"]
        D5 --> OK["返回原始明文 bytes"]
    end

    classDef encNode  fill:#3b82f626,stroke:#60a5fa,stroke-width:1.5px,color:inherit
    classDef decNode  fill:#64748b26,stroke:#94a3b8,stroke-width:1.5px,color:inherit
    classDef decision fill:#f59e0b26,stroke:#fbbf24,stroke-width:1.5px,color:inherit
    classDef success  fill:#10b98126,stroke:#34d399,stroke-width:1.5px,color:inherit
    classDef error    fill:#ef444426,stroke:#f87171,stroke-width:1.5px,color:inherit

    class E1,E2,E3,E4,E5,E6,E7 encNode
    class D1,D2,D5 decNode
    class D3,D4 decision
    class OK success
    class ERR error

    style Enc fill:#3b82f60d,stroke:#60a5fa80,stroke-dasharray: 4 4,color:inherit
    style Dec fill:#10b9810d,stroke:#34d39980,stroke-dasharray: 4 4,color:inherit

{% endmermaid %}

{% note info %}
**关键安全细节（时钟校验顺序与偏移容忍）**：
1. **`cryptography` 严格在校验 HMAC 之后才信任 Timestamp 执行 TTL 检查**，防止攻击者伪造时间戳探测校验逻辑；
2. 当传入 `ttl` 时，除检查过期条件 `timestamp + ttl < current_time` 外，源码还会强制检查未来时钟偏移 `current_time + _MAX_CLOCK_SKEW < timestamp`（其中 `_MAX_CLOCK_SKEW = 60` 秒）。若加密机时钟比解密机快超过 60 秒，即使未过期也会被判定为 `InvalidToken`；
3. 调用 `f.extract_timestamp(token)` 同样会**先完成 HMAC 验签**，通过后才返回可信的加密 Unix 时间戳。
{% endnote %}

------

## 四、Python `cryptography.fernet` 核心用法

### 4.1 基础加解密与统一异常处理

```python
from cryptography.fernet import Fernet, InvalidToken

# 1. 生成 32 字节（Base64url 编码后 44 字符）随机密钥，生产环境应持久化至 KMS / 环境变量
key: bytes = Fernet.generate_key()
fernet = Fernet(key)

# 2. 加密：输入与输出均为 bytes
plaintext = "user_id=1001&role=admin".encode("utf-8")
token: bytes = fernet.encrypt(plaintext)

# 3. 解密并强制校验 TTL（单位：秒）
try:
    decrypted: bytes = fernet.decrypt(token, ttl=300)
    print(decrypted.decode("utf-8"))
except InvalidToken:
    # 涵盖密钥错误、令牌被篡改、格式非法、已过期或未来时钟偏移超 60s
    print("Token is invalid or expired.")
```

> **类型提醒**：`encrypt()` 只接受 `bytes`（不接受 `str`）；`decrypt()` 同时兼容 `bytes` 与 ASCII `str`，但返回值始终为 `bytes`。

### 4.2 可控时间加解密（用于单元测试与自定义时钟源）

在自动化测试或使用外部单调时钟源时，可直接使用 `encrypt_at_time()` 与 `decrypt_at_time()` 显式注入时间戳，无需借助 `time.sleep()` 或 monkey-patch 系统时间：

```python
from cryptography.fernet import Fernet, InvalidToken

fernet = Fernet(Fernet.generate_key())

issued_at = 1_700_000_000
token = fernet.encrypt_at_time(b"sensitive payload", current_time=issued_at)

# 60 秒后解密（在 300 秒 TTL 内）-> 成功
assert fernet.decrypt_at_time(token, ttl=300, current_time=issued_at + 60) == b"sensitive payload"

# 提取经 HMAC 验签后的时间戳
assert fernet.extract_timestamp(token) == issued_at

# 301 秒后解密 -> 抛出 InvalidToken
try:
    fernet.decrypt_at_time(token, ttl=300, current_time=issued_at + 301)
except InvalidToken:
    print("Correctly rejected expired token.")
```

### 4.3 `MultiFernet` 实现零停机密钥轮换

生产环境中，定期轮换对称密钥必须做到**平滑过渡**：新数据使用新密钥加密，存量数据仍可被旧密钥解密并逐步重加密。`MultiFernet` 原生实现了该模式：

```python
from cryptography.fernet import Fernet, MultiFernet

# 列表索引 0 必须是最新的主密钥，后续依次为待退役的旧密钥
key_old = Fernet(Fernet.generate_key())
key_new = Fernet(Fernet.generate_key())

# 第一阶段：仅使用旧密钥签发的历史密文
legacy_token = key_old.encrypt(b"db_password=old_secret")

# 第二阶段：上线 MultiFernet（新密钥在前，旧密钥在后）
mf = MultiFernet([key_new, key_old])

# 新加密的数据强制使用列表首位 key_new
fresh_token = mf.encrypt(b"db_password=new_secret")

# 解密时按列表顺序依次尝试，直到验签解密成功
assert mf.decrypt(legacy_token) == b"db_password=old_secret"
assert mf.decrypt(fresh_token) == b"db_password=new_secret"

# 第三阶段：批量轮换存量密文（使用 key_new 重新加密，生成新 IV，但保留原始 Timestamp）
rotated_token = mf.rotate(legacy_token)

# 第四阶段：确认全部存量数据轮换完成后，下线 key_old，仅保留 key_new
assert key_new.decrypt(rotated_token) == b"db_password=old_secret"
```

> **`rotate()` 行为细节**：`MultiFernet.rotate(token)` 在内部会**保留原令牌的 `Timestamp`** 并生成**全新的随机 `IV`** 重新封装；且该方法在解密旧令牌时**不校验 `ttl`**，这意味着即使一个令牌在业务逻辑上已经过期，只要它仍能通过列表中某个密钥的 HMAC 校验，`rotate()` 依然会用最新密钥将其重加密（若需同时淘汰过期数据，应先调用 `decrypt(token, ttl=...)` 再 `encrypt()`）。

### 4.4 从用户口令派生 Fernet 密钥（KDF）

**严禁**将明文密码或单次 `hashlib.sha256(password).digest()` 直接作为 Fernet 密钥（熵低且极易被 GPU 暴力彩虹表/字典破解）。必须使用抗暴力破解的慢哈希 KDF（生产新项目优先推荐 **Argon2id**，如标准依赖受限则可使用高迭代次数的 **PBKDF2-HMAC-SHA256**），并为每条主记录保存独立随机盐值：

```python
import base64
import os
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC


def derive_fernet_key(password: str, salt: bytes, iterations: int = 600_000) -> bytes:
    """使用 PBKDF2-HMAC-SHA256 从口令派生 32 字节 Fernet 密钥。"""
    kdf = PBKDF2HMAC(
        algorithm=hashes.SHA256(),
        length=32,  # Fernet 严格要求 32 字节原始密钥
        salt=salt,
        iterations=iterations,  # 参考 OWASP 对 PBKDF2-HMAC-SHA256 的基线建议
    )
    return base64.urlsafe_b64encode(kdf.derive(password.encode("utf-8")))


# salt 并非秘密，可与密文一同明文存储，但必须全局随机且唯一（至少 16 字节）
salt = os.urandom(16)
key = derive_fernet_key("correct horse battery staple", salt)

f = Fernet(key)
token = f.encrypt(b"vault secret")
assert f.decrypt(token) == b"vault secret"
```

------

## 五、技术选型对比：Fernet vs AES-GCM vs ChaCha20-Poly1305

在 `cryptography` 库中，除高层 `Fernet` 外，还提供原生 AEAD（Authenticated Encryption with Associated Data）原语 `AESGCM` 与 `ChaCha20Poly1305`。选型对照如下：

| 对比维度 | `Fernet` | `AES-256-GCM` | `ChaCha20-Poly1305` |
| :--- | :--- | :--- | :--- |
| **底层算法** | AES-128-CBC + HMAC-SHA256（EtM） | AES-256-CTR + GHASH | ChaCha20 流密码 + Poly1305 |
| **加密密钥强度** | **128 位**（总密钥 256 位对半拆分） | **256 位** | **256 位** |
| **支持关联数据（AAD）** | **不支持** | 支持（可绑定 `user_id`/表名/主键防上下文替换） | 支持 |
| **随机 Nonce 碰撞风险** | 极低（128 位随机 IV） | **高敏感**（96 位 Nonce 严禁重复；随机生成在约 $2^{32}$ 次加密后需关注碰撞概率） | 96 位 Nonce 同左（扩展变体 XChaCha20 为 192 位） |
| **时间戳与 TTL** | **内置**（明文 64 位 Unix 秒） | 无（需业务自行封装） | 无（需业务自行封装） |
| **硬件加速与性能** | 需两遍扫描（加密 + HMAC） | 有 AES-NI / ARMv8 Crypto 指令集时**极快** | 无 AES 硬件加速的移动端/嵌入式设备上极快 |
| **密文格式封装** | 内置版本号 + Base64url 文本格式 | 仅输出原始字节流，需自行设计信封格式 | 仅输出原始字节流，需自行设计信封格式 |
| **最适场景** | **数据库敏感字段加密、带 TTL 令牌、配置加解密、通用业务防误用加密** | 高性能网络协议、需要 AAD 上下文绑定、合规要求 AES-256 | 无 AES-NI 设备、移动端、高性能隧道通信 |

------

## 六、安全边界、常见误区与生产最佳实践

1. **时间戳明文泄露元信息**：Fernet 令牌中的 8 字节 `Timestamp` **并未加密**，任何截获密文的人只需 Base64url 解码读取字节 `[1:9]` 即可获知该数据的精确加密时间（秒级）。若业务对“数据创建时间”本身高度敏感，需在协议层自行混淆或改用不含时间戳的 AEAD 信封。
2. **缺少 AAD 导致的“跨上下文密文搬运攻击”**：由于 Fernet 不支持 AAD（Associated Authenticated Data），如果数据库表 `users` 中行 A 与行 B 的手机号字段共用同一个 Fernet 密钥加密，具备写权限的攻击者可将行 A 的密文直接复制到行 B——解密校验依然会成功。若需抵御此类**密文替换/混用攻击**，应在明文 JSON 载荷内包含绑定字段（如 `{"uid": 1001, "phone": "..."}`）并在解密后显式比对，或迁移至 `AESGCM` / `ChaCha20Poly1305` 将 `uid` 填入 AAD。
3. **不适合流式加密超大文件**：Fernet 要求将完整明文或密文一次性读入内存，才能计算/验证覆盖全消息的 HMAC-SHA256。对于数百 MB 乃至 GB 级的文件归档加密，不应直接使用 Fernet，而应采用**分块流式 AEAD 协议**（如 `age`、Tink Streaming AEAD 或 `libsodium` `secretstream`）。
4. **TTL 不是“自动销毁”机制**：`decrypt(token, ttl=...)` 仅在解密时由应用代码判定有效期，不会从物理层面消除旧密钥对密文的可解性；同时跨服务校验 TTL 时必须配置 **NTP 时钟同步**，避免节点漂移超过 60 秒引发大面积合法令牌误拒。
5. **杜绝硬编码与弱密钥管理**：绝对禁止将密钥提交至 Git 仓库、镜像层或日志中。生产部署应采用**信封加密（Envelope Encryption）**——用云 KMS / HashiCorp Vault 托管主密钥（KEK）去加密并下发内存中的 Fernet 数据密钥（DEK），并制定定期（如每季度或事件响应时）基于 `MultiFernet` 的密钥轮换 SOP。
6. **避免“双重嵌套”与自行截断**：不要用自定义逻辑截断 Fernet token 的 `=` 填充符或随意拼接非 Base64 字符（除非在收发两端严格对称还原），更不要以 `Fernet(key).encrypt(zlib.compress(data))` 处理**攻击者可控内容与机密混合**的数据——先压缩后加密存在 **CRIME / BREACH 风格的长度侧信道泄露风险**。

------

## 七、总结

`Fernet` 通过将密码学中易错的底层细节（AES-128-CBC、PKCS#7、随机 IV、密钥分离、Encrypt-then-MAC、恒定时间 HMAC-SHA256 校验、版本号与 Base64url 编码）打包为不可随意篡改的严格规范，成为了 Python 业务开发中最稳健的通用对称加密工具之一。在理解其 **128 位加密强度**、**无 AAD**、**时间戳明文可见** 及 **全量内存处理** 这四条物理边界的前提下，配合 `MultiFernet` 轮换机制与规范的 KDF/KMS 密钥托管，即可在绝大多数 Web 与后端敏感数据保护场景中安全可靠地落地。