# KitX 设计讨论 04：客户端形态、插件包格式与基础设施

> 2026-12-15 / 12-16 讨论，2026-12-17 整理 · 承接 [01 能力、插件与工作流](capability-and-workflow.md)、[02 KitX Network](network.md)、[03 融合文件系统](fusion-filesystem.md)

## 1. 用户接触面与客户端形态

### 1.1 已确定的客户端决议

- **桌面端**：Windows / macOS / Linux 统一为一个桌面 Console（一个产品、一套 UI 代码）；系统差异只放在适配层（托盘、文件对话框、kitx-fs 挂载方式、系统服务 / 自启动等）。
- **移动端**：独立实现，不与桌面共享 UI 层；只共享协议类型（由 schema 生成）、Capability / Workflow 语义、设计语言、账户与授权模型。Mobile 同时也是 Node（见 [05](05-product-positioning-governance.md) 的平台范围）。
- **Website**：官网、下载、文档、账户与市场入口；不做 Console，不承载 KitX 运行时。其后端拆分承担 Account / Marketplace 等基础设施服务。
- **KitX Harness**：新的 AI 原生应用面，基于 KitX Network 能力；它是 Node 的客户端（见 [06](06-ai-native-runtime.md)），不是第二套运行时。
- **CLI**：一等开发者与自动化客户端（如 `kitx`：能力列表 / 调用、Workflow 运行、挂载管理、日志、登录）。
- **Installer**：收敛为 Node 的引导安装器（安装 Node、FS Driver、Console、系统集成）；自身更新交给统一更新服务。
- **OS 原生入口**：托盘 / 菜单栏状态、全局热键、文件管理器右键、分享目标、深链、通知、`kitx-fs` 虚拟磁盘——这些与 Console 一样是实际接触面。

### 1.2 KitX Console 信息架构

- **工作台**：设备在线状态、正在运行 / 最近完成的 Workflow、最近能力调用、快捷操作；
- **设备**：账户下的 Node、会话、挂载、连接状态；
- **能力**：已安装 Provider / Capability、启停、权限、更新；
- **Workflow**：列表、运行历史、AI 生成入口、蓝图（Blueprint）查看与编辑；
- **市场**：按能力契约搜索（不是按插件名），显示认证、权限、版本与兼容性；
- **文件**：`kitx-fs` 挂载与 `kitx-tmpfs` 资源；
- **活动**：调用记录、错误、审计；
- **设置**：账户、Node 配置、权限、外观。

**AI 输入框是主创作入口**：用户描述想要什么 → 生成计划与 Workflow → 展示将调用的能力、需安装的 Provider 与权限 → 试运行 / 预览 → 批准并保存。蓝图编辑器是进阶的查看与修改手段，不是必经之路。

账户设置 / Node 配置 / UI 偏好的归属必须分开：账户数据归账户服务，Node 配置走本机 Node API，界面偏好只留在客户端。

### 1.3 现有客户端重定位

| 现有客户端 | 新角色 |
|---|---|
| **Dashboard** | 桌面 Console 外壳：移除内嵌 Core、网络服务器、插件管理逻辑，只通过本地 Node API 通信；保留 Avalonia 与设计资产 |
| **Mobile** | 独立移动端 Console + 移动 Node（相机、传感器、文件系统等能力）；不再另起内部插件 / 自发现体系 |
| **Website** | 官网、下载、文档、账户与市场门户；ASP.NET Core 后端拆出 Account / Marketplace 等基础设施服务；不是 Node 运行时 |
| **Installer** | Node 的引导安装器 / 更新入口；不承载业务逻辑 |
| **Docs** | 文档站与规范（`pandecta/` 为新的设计文档根目录） |

## 2. 插件包格式：KXP v2

### 2.1 四个版本维度分开

| 版本 | 含义 |
|---|---|
| 包格式版本 | KXP 容器与 manifest schema 的版本（如 `format: kitx.package/v2`） |
| 包发布版本 | 一次不可变分发集合的版本（Package → Release） |
| Provider 版本 | 某个实现组件的版本（语义化版本） |
| Capability 契约版本 | `id@major` + 契约 revision 摘要；语义破坏性变化升 major 或换能力 |

### 2.2 包的形态

一个 KXP v2 包是不可变归档，含 1..N 个 Provider 组件与共享资源：

```text
manifest.json        # 包身份、版本、发布者、兼容性要求、组件清单、文件摘要
providers/
  <provider-id>/<version>/...
schemas/             # 包内自定义契约的 schema（标准契约引用注册表摘要）
assets/
signatures/          # 发布者签名
```

- 单插件包 = 只有一个 Provider 的包；多插件包是共享资源的**分发集合**，不是新的能力命名空间；
- 每个 Provider 仍以 `(providerId, version)` 独立存在，可单独启用 / 禁用 / 授权 / 升级；
- manifest 要表达：包 ID / 版本 / 发布者 / 日期 / changelog；KitX 协议与 Node 版本范围、runtime adapter 版本、平台 / 架构；组件（Provider ID、版本、入口、runtime、平台、提供的 Capability 及其契约 revision 摘要、依赖）；文件表的 `sha256` 与大小；权限 / 副作用汇总；弃用 / 替代说明。

### 2.3 版本、兼容与更新

- **所有发布不可变**，以内容摘要标识；更新 = 安装并激活新版本；旧版本留在内容寻址存储中，可回滚。
- 多版本可并存；Workflow 绑定钉死 Provider 版本与包摘要，不被静默升级；升级策略由绑定 / 渠道决定。
- 契约修订以摘要标识；Provider 只能声明实现它通过一致性测试的契约修订。
- 兼容规则：格式 / 协议 minor 只新增可选字段，解码器忽略未知字段；major 不兼容拒绝加载；弃用要有 deprecation 标记与替代说明。
- 内容寻址可让更新仅下载变化的文件 / 块，但不改变版本与不可变语义；渠道（stable / beta）、版本列表属于更新服务，不是包格式本体。
- 包格式不存旧 KXP 的迁移兼容：旧格式弃用，旧用户数据不迁移（见 [05](05-product-positioning-governance.md)）。

### 2.4 校验与安全

- 发布者签名（Ed25519），对规范化的 manifest 签名；所有文件摘要（SHA-256）验证通过后才解包执行；
- 防 zip-slip / 路径穿越 / 解压炸弹；未声明的安装脚本不自动执行。

## 3. 周边支持基建

| 类别 | 组件 | 职责 |
|---|---|---|
| **身份** | KitX Account Service（官方 + 自部署实例） | 登录、账户、设备登记、DeviceCertificate 签发 / 续期 / 吊销、策略与设置同步；可提供 presence / rendezvous；含 AI API Gateway（见 06） |
| **标准** | Capability Registry（能力契约注册表） | 规范定义 Capability ID、schema、语义、版本、一致性测试套件；标准契约与认证的权威 |
| **市场** | Marketplace / Provider Registry | 搜索、列表、发布者信息、版本与兼容性、评分 / 评论、审核与下架；展示合格的能力实现 |
| **分发** | Package Store + CDN / 镜像 | 内容寻址的不可变包存储、签名、下载、镜像、统计 |
| **更新** | Release / Update Service | Node / Console / FS Driver / Provider 更新 feed、渠道、灰度、回滚、发布公告 |
| **连通** | Presence / Rendezvous + Relay / NAT 穿透 | 不同网络设备找到地址并建立连接；中继只转发，端到端加密终止在 Node |
| **推送** | Push Gateway | 移动端唤醒、事件通知（可接 FCM / APNs 等）；尽量减少元数据暴露 |
| **认证** | Conformance / Certification + Publisher Identity | 一致性测试、认证凭据、发布者密钥管理 / 轮换 / 吊销 |
| **开发者** | Developer Portal + SDK / CLI / 模板 | API 文档、发布工具、模板、测试夹具、参考实现 |
| **运营** | Telemetry / Crash Reporting（可关闭）、状态页、监控 | 质量与故障定位，默认隐私最小化 |
| **治理** | 审核、滥用举报、安全响应、吊销 | 市场内容治理、安全事件处置、风险公告 |
| **可选商业** | 支付、许可、订阅 / 打赏 | 付费插件、订阅、打赏等账务授权 |

**官方云最基本的闭环** = Account Service + Capability Registry + Marketplace / Package Store + Update Service。跨局域网 / WAN 需要 Presence / Rendezvous + Relay + Push。长期运转离不开 Conformance、发布者签名管理、开发者门户与治理。

### 3.1 市场治理（已定）

- **公开插件市场只保留官方一个入口**；搜索、发布、审核、评分、版本分发等公开入口都由官方实例承担。
- **开源自部署内核**供企业内部或极客自部署（同 API 的服务端实现：Account、私有包注册表 / 镜像、包存储、必要的更新服务等）；实例数据、证书、发布者与官方隔离。
- **禁止第三方公开运营**（公开 marketplace / account SaaS / 公开镜像服务）；自部署可拥有私有包目录或内部镜像，但公开市场只有官方。
- `source-available` 语义：带“禁止第三方公开运营”限制的许可证严格来说不是 OSI 定义的 open source；许可证细节待定（见 05），届时要配商标与使用条款。

### 3.2 Package Registry：领域专用 API

使用专用 API，不照搬 OCI。核心资源：

```text
Publisher                发布者、签名公钥、验证状态
Capability               能力契约（id@major、schema 摘要、一致性测试、版本）
Package                  家族/项目（稳定 ID）
Release                  不可变发布：包版本、manifest 摘要、兼容范围、渠道
ProviderComponent        包内 Provider 的版本与能力实现声明
Channel                  发布渠道（stable / beta …）
Attestation              发布者签名、一致性测试结果、认证
Advisory / Deprecation   安全公告、弃用与替代说明
```

接口方向（示意）：

```text
GET  /v1/capabilities/{id}
GET  /v1/packages/{id}/releases
GET  /v1/packages/{id}/channels/{channel}
POST /v1/packages/{id}/releases          创建发布（不可变）
POST /v1/resolve                         按能力 / 平台 / Node 协议版本 / 约束解析合格发布
GET  /v1/updates                         已安装版本的更新与兼容性判断
GET  /v1/search                          基于能力契约的检索
POST /v1/attestations                    提交签名 / 一致性认证
GET  /v1/advisories                      安全公告 / 吊销信息
```

- **Blob 运输与元数据分离**：`GET /v1/blobs/{sha256}`，上传用可恢复的 upload session；支持 Range、分块、并发、断点续传；内容寻址可支持增量更新。
- 发布流程：上传 blob → 校验 → 创建不可变 Release → 签名 / 认证 → 审核 / 发布；发布后的版本不可变，只有弃用 / 公告等元数据可更新。
- 认证：用户操作走账户服务 access token；发布完整性靠发布者签名；短时上传 URL 不授予读取授权。
- 专用 API 让后续可以基于基础设施做能力驱动搜索、兼容求解、渠道 / 灰度、弃用迁移、认证、依赖图、统计等；客户端与官方市场、自部署内核共用同一套 OpenAPI / schema。

## 4. 相关后续项

- 许可证与商用条款、数据同步 / 备份的具体实现、更新与计费的数值参数等：留到对应阶段再定。
- 本轮尚未规定具体的编程语言 / 构建方案，归属“工程重启与仓库 / 工具链规划”。
