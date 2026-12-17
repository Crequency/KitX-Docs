# KitX 设计讨论 02：KitX Network

> 2026-12-15 讨论整理 · v0.1 草案 · 承接 [KitX 设计讨论 01：能力、插件与工作流](capability-and-workflow.md)

> 2026-12-17 补充：[07 分布式账户系统](07-distributed-account.md) 将单机证书缓存扩展为局域网账户服务。本文的「即时撤销」以执行节点已获知撤销为边界；离线操作、同步冲突和信任新鲜度以 07 的细化讨论为准。

## 1. 结论摘要

KitX Network 负责 Node 之间「找到彼此、验证身份、建立加密会话、按权限调用能力」的全部链路。它建立在 Capability / Workflow / Node 模型之上：

- **账户服务（KitX Account Service）是身份与信任的根**：设备通过账户实例登记并取得设备证书；同账户设备在传输层自动互认。
- **所有设备都必须入账**：不提供无账户的本地配对模式；官方实例与家庭/企业自部署实例是同一种服务的不同实例，客户端只差连接地址与信任根。
- **认证与授权分离**：认证自动；能力授权由 Permission Engine 按 Grants 检查。同账户默认授权策略属于实现期参数，此处不拍板。
- **不自己造密码学**：使用标准握手与密码学原语（证书、Ed25519、X25519、HKDF、AEAD、TLS 1.3 / Noise 等）组合出纵深防御。
- **本地优先**：数据走设备到设备的直连会话，账户服务只在控制面；WAN 的 rendezvous / 中继是后续阶段。

## 2. 身份与账户信任

### 2.1 KitX Account Service（可自部署的账户实例）

- 对客户端只有一种 `KitX Account Service` 协议/语义；区别只是连接**官方实例**还是**家庭/企业自部署实例**（配置一个 `baseUrl` 与信任根）。
- **实例（issuer）就是信任域**：设备证书携带 issuer 标识，`accountId` 按 issuer 限定（如 `issuerId/accountId`），不同实例的同名账户不能混淆。客户端首次配置实例时固定该实例的根公钥。
- 账户服务只做控制面：登录 / 账户身份、设备登记、DeviceCertificate 签发 / 续期 / 吊销、设备列表、可选的策略同步、可选的 presence / rendezvous。
- 账户服务**不保存设备私钥、不保存业务数据、不在数据路径上**。账户登录凭据与设备间会话完全分离。
- **取消无账户的本地配对模式**：新设备注册（入账）必须经某个账户实例；已入账设备在账户服务暂时离线时，按证书有效期与离线策略在局域网直连。注册、长期证书续期、全局权限扩张需要权威实例确认；本地可先收紧权限。
- 跨实例 / 跨账户共享：必须显式邀请或授权，授予具体能力范围，不因为「某个账户」自动开放。

### 2.2 Node 身份

- 每个 Node 首次启动生成自己的长期密钥对：**Ed25519（签名 / 身份）** 与 **X25519（密钥协商）**（建议分开用途）。
- `NodeId` = Ed25519 公钥的指纹（如 `SHA-256("kitx-node-v1" || Ed25519 公钥)` 的 Base64URL 形式）。**NodeId 不是 MAC、IP 或设备名**；DeviceName、IP、MAC 只是元数据。
- 私钥存放于 OS 安全存储（Windows DPAPI / CNG、macOS Keychain、Android Keystore、iOS Keychain 等），不写进仓库的 JSON 配置。
- 账户登录后，设备向账户服务提交公钥与持有证明；账户服务签发 **DeviceCertificate**：

```text
DeviceCertificate {
  certId, issuerId, accountId, nodeId,
  signingPublicKey, keyAgreementPublicKey,
  issuedAt, expiresAt,
  // 由 issuer 根密钥签名
}
```

- 同账户（同 issuer + 同 accountId）设备：本地验证证书签名与有效期后，在传输层**自动互认**，不需要人工输临时密码。这解决的是「你是谁」，不等于「你能做什么」。
- 跨账户设备：需通过账户服务（或由账户签发的邀请凭据）显式分享，并落到具体能力授权上。

### 2.3 吊销与信任状态

- 设备证书可续期、可吊销；授权（Grant）可撤销；两者是独立机制。
- 账户服务是设备注册表与吊销信息的权威来源；本地缓存证书与吊销信息，离线时在有效期内继续使用。
- 证书有效期、吊销同步频率、离线宽限时长等是实现期参数，现在不拍板。
- 设备信任状态建议：`discovered`（仅发现）/ `verified`（证书通过）/ `shared`（经显式授权）/ `blocked`、`revoked`。

## 3. 自发现（Discovery）

- **发现只负责找到，不负责信任**。局域网保留 UDP 组播，但报文改为签名 Announce：

```text
Announce { protocolVersion, nodeId, endpoints(ip/port), seq, timestamp, signature(Ed25519) }
```

- 接收方可验签与做时间窗防重放，但**不因收到一条公告就信任对端**；必须完成后续加密握手与证书验证。
- 发现表按 `nodeId` 合并；IP / 端口变化只是地址更新。设备名等未验证字段在身份确认前显示为「未验证」。
- 离线/在线：TTL 只反映最后发现时间；会话存在与否才是连接状态。
- 后续可加 mDNS 作为 LAN 补充；WAN 的 presence / rendezvous 由账户服务或可选服务提供，帮助取得地址，不参与数据传输；NAT 穿透 / 中继是更后面的阶段。
- Announce 不放账户隐私信息；身份与账户归属通过证书验证得到。

## 4. 会话、密钥交换与加密通信

### 4.1 统一 Session 层

- 节点间所有能力 RPC 都跑在认证加密的 **KitX Session** 上，取代明文 HTTP + bearer token。
- 采用成熟标准构造，二选其一作为主通道：**TLS 1.3（mTLS，账户签发的设备证书）** 或 **Noise（XX/IK 模式）**；具体在实现时选，不自己设计密码学协议。
- 无论哪种，握手都提供：
  - 基于账户签发证书 / 设备身份的**双向认证**；
  - **临时 X25519 ECDHE** 密钥协商 → 前向保密；
  - `HKDF-SHA256(salt=transcript hash, info="kitx/session/v1" + role)` → 两个方向的会话密钥；
  - **AEAD**（AES-256-GCM 或 ChaCha20-Poly1305）加密与完整性；
  - 握手 transcript 绑定双方 NodeId、证书、协议版本、nonce，防 MITM / 降级；
  - 计数器 nonce、防重放、定期 rekey。
- 长期密钥只用于签名 / 认证；不再用 RSA 直接加密 payload，也不再拿 GUID 当会话凭证。

### 4.2 分层组合（「多者结合」）

安全靠各层互补，而不是同一段链路叠两套等价加密：

| 层 | 机制 |
|---|---|
| 身份 | 账户签发的 DeviceCertificate + Ed25519 签名 |
| 通道 | TLS 1.3 mTLS 或 Noise（X25519 ECDHE + HKDF + AEAD） |
| 应用 | Capability 调用信封的 Ed25519 签名、session / nonce / deadline 绑定、授权票据 |
| 存储 | OS 安全存储、密钥轮换 |
| 长期 | 算法套件协商与升级位，预留后量子混合密钥交换 |
| 供应链 | Provider 包签名与内容摘要校验 |

- 如果将来经过不可信中继：端到端加密必须终止在 Node，而不是中继；中继只能看到必要的路由元数据。
- 账户登录使用独立的短时 access + refresh token，存 OS 安全存储，只用于账户服务；取消 `?token=` 这类 query 传参。
- 旧链路（8 位临时密码 + PBKDF2 + AES-CBC 交换 RSA 公钥、`Guid` 会话 token、明文 HTTP `/Api/V1/*`）只做兼容过渡，逐步退出。

## 5. 权限系统

- **认证 ≠ 授权**。每个 Node 有 **Permission Engine**，在能力路由前、每一跳调用检查授权。
- 能力契约声明所需权限（如 `screen.capture`、`fs.read`）；权限与资源范围以契约和 Grant 为准。
- Grant 记录至少包含：

```text
Grant {
  subject: accountId / nodeId,
  capability: kitx.screen.capture@1,
  resource: display:* 或 path ~/Documents/**,
  constraints: time window / max calls / concurrency,
  expiresAt, delegable
}
```

- **同账户设备**：传输层认证自动完成；授权默认策略留到实现时定（本设计不预设「全部放行」或「全部拒绝」）。
- **跨账户**：一律显式 grant（可经账户服务发出的邀请 / 分享流程），范围具体、可过期、可撤销。
- **转授权（后续补充）**：允许但默认不允许；受让方只能获得原授予的子集，保留来源链，原授予方可随时撤销。
- Workflow / 预设安装时，把该流程需要的所有权限汇总给用户一次性确认（例如「读取我的屏幕」「写入此目录」）；运行时由 Node 对每次调用检查，不再反复弹窗。
- 未授权返回结构化 `PermissionDenied / PermissionRequired { scopes }`；用户批准后重试。
- **子调用衰减**：调用上下文携带授权票据，scope ⊆ 父 scope、deadline、最大深度 / 调用预算；每跳校验，不能提权；trace 贯穿全链。
- 审计：记录谁（账户 / 节点）何时调用了哪个能力与结果摘要，可查询、可撤销；限流 / 额度作为约束的一部分。
- 撤销：执行节点获知 Grant 撤销、设备吊销或会话失效后立即拒绝相关后续调用；无法取得足够新的信任信息时按操作风险限制离线使用。

### 一条完整调用链（目标形态）

1. 设备登录账户实例 → 提交公钥与持有证明 → 获得 DeviceCertificate。
2. 节点通过签名 Announce 发现对方 → 建立会话 → 双向验证证书；同账户自动通过，跨账户需已有分享授权。
3. 调用方发起 Capability 调用 → 本端/对端 Node 的 Permission Engine 按 Grant 检查 → 路由到 Provider 执行。
4. Provider 内的子调用继承衰减后的授权上下文 → 结果 / 进度 / 错误经会话返回；全程记审计。

## 6. 当前实现对照（2026-12-15 快照）

| 维度 | 当前实现（旧网络栈） | 目标设计 |
|---|---|---|
| 设备身份 | `DeviceLocator`：DeviceName + IPv4/IPv6 + MAC；匹配靠名称 + MAC；已有 `GetLocalFingerprint()` 但只用于 ToolKit Initiator | NodeId = Ed25519 公钥指纹；名称 / IP / MAC 只是元数据 |
| 密钥与存储 | 每设备生成 RSA-2048；`SecurityConfig.DeviceKeys` 经 JSON 配置持久化（含 RSA 私钥 PEM 字段）；Config 文件被 git 跟踪 | Ed25519 + X25519，私钥存 OS 安全存储，仓库不含密钥 |
| 账户体系 | 无：Core / Standard 没有 Account 模型，Dashboard 账户页为空，Website AccountsModule 是骨架 | 可自部署的 Account Service；DeviceCertificate 签发 / 续期 / 吊销；issuer 即信任域 |
| 发现 | UDP 组播默认 `224.0.0.0`（本地端口 23404，目标端口 24040），每秒一次，TTL 7 秒；明文 JSON `DeviceInfo` 无签名，收到即入列表；Mobile 复制一套 | 签名 Announce 仅作线索 → 握手验证；按 nodeId 合并；可选 mDNS / presence |
| 配对 | 8 位数字临时密码（约 25.5 bit 熵）→ PBKDF2-SHA256(100000)+AES-CBC 包 RSA 公钥 → 明文 HTTP；人工确认；无 PAKE / MAC | 取消手动配对：账户入账 + 证书；同账户自动互认 |
| 会话 / 认证 | RSA-OAEP 加密 GUID session token；HTTP 明文 + `Authorization: Bearer`（另有 `X-Device-Token` 与 `?token=`）；token 存内存、无过期 / 轮换；Connect 用 RSA 签名 `DeviceName` 证明私钥 | TLS 1.3 mTLS 或 Noise 会话；ECDHE + HKDF + AEAD；前向保密、防重放、rekey、transcript 绑定 |
| 权限 | 无权限模型；有效 token 可 `GET /Api/V1/Device` 并可 `POST /Api/V1/Plugin/Invoke` 调用任意 `PluginConnectionId`；只校验 target | Permission Engine + 能力 / 资源级 Grant + scope / 过期 + 衰减委托 + 审计 + 撤销 |
| 传输 | 明文 HTTP（0.0.0.0）+ WebSocket 插件服务器，LAN 为主 | 统一加密 Session 上跑能力 RPC；LAN 直连；后续 WAN rendezvous / 中继 |

可保留的资产：基本发现流程与 DeviceInfo 形态、签名挑战思路、超时 / 限流、并发测试。

## 7. 建议的落地顺序

1. **身份先行**：Node 密钥对 + OS 安全存储 + NodeId = 公钥指纹；所有映射从 MAC / IP 改为 nodeId。
2. **Secure Session**：用标准 TLS 1.3 mTLS 或 Noise 取代 HTTP bearer token；发现公告签名化；旧 `/Api/V1/*` 桥接后删除。
3. **Permission Engine**：能力契约声明 permissions；Node 在调用前检查 Grant；提示、审计、撤销。
4. **Account Service**：登录、设备注册、证书签发 / 续期 / 吊销、同账户互认、跨账户分享；支持官方与自部署实例。
5. **WAN**：presence / rendezvous、NAT 穿透、中继（E2E 加密保持端到端）。

## 8. 留到实现时再定的参数

- 同账户设备的默认授权策略；
- 设备证书有效期、续期与吊销同步频率、离线宽限；
- 主通道最终选型（TLS 1.3 mTLS / Noise）与算法套件；
- 速率限制、调用额度、nonce 窗口等数值；
- presence / rendezvous / 中继的协议与部署形态。
