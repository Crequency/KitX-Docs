# KitX 设计讨论 08：Node 内核、统一执行模型与重启路线

> 2026-12-17 · 跨子系统讨论稿 · 汇总对 [01–06 与宏观架构图](architecture/kitx-macro-architecture.md) 的首轮优化建议，纳入 [07 本地账户自治](07-distributed-account.md)。本篇给出设计方向和验收场景，未冻结接口、技术栈、仓库边界或排期。

## 1. 产品目标与保留的原则

KitX 以能力为功能单元，以设备网络为运行环境，以 AI 为主要交互方式。用户描述意图，开发者实现能力，运行时管理执行与资源。

例如「挑几张手机里今天拍的照片，在工作站上用本地模型处理，再到客厅电视播放」。用户关心照片范围、选择标准、处理位置和播放目标；平台负责找到实现、检查权限、安排计算和传递数据。若「好看」没有可用的排序能力，就保留人工选择，不把主观判断伪装成确定性步骤。

沿用前几轮已经明确的方向：

- 用户主要理解 **Capability / Workflow / Node**。插件是能力实现的交付方式，内建与第三方实现遵循同一调用规则。
- Workflow IR 是唯一事实来源，蓝图、文本、AI 是不同创作入口。复用旧版 V6 的设计经验，旧代码仅供参考。
- Node 可脱离 UI 运行；Console、Harness、CLI、Mobile 的交互层与 OS 入口都经 Node API 访问。
- 设备认证与能力授权分离；路径表示位置，资源引用表示版本。AI 和普通程序共享权限、路由、取消与审计。

本轮要补齐的是这些子系统之间的约定：谁发起了调用、锁定了什么、数据可以去哪里、执行中断后如何知道结果。

## 2. 缩小 Node 内核

```text
Console / Harness / CLI / Mobile UI / OS 入口
                       │
                   Node API
                       │
     Workflow Runtime · Agent Runtime · AI Gateway
     FS Service · Package Manager · 本地账户协调
                       │
                  KitX Kernel
     身份与会话 · 权限 · 能力目录与路由 · Invocation
     资源引用与生命周期 · 事件 · 模块生命周期
                       │
     平台适配 · 传输适配 · Provider Runtime 适配
```

Kernel 是逻辑边界，不要求单独进程。内核只依赖稳定接口，负责识别主体、发现与选择能力、判定访问、跟踪调用与资源；模块通过这些接口执行。没有模型、蓝图、文件挂载或市场时，Node 仍能完成一次受授权的调用。07 的 LAP 是可选协调角色，基本身份验证和本机副本访问不能依赖 LAP 存活。

按模块组合出完整桌面、受后台限制的移动、无头服务器、轻量设备和 GPU 计算节点。它们共享协议和调用语义，通过能力协商表达差异，不维护五套核心实现。

## 3. Invocation：一次调用的完整语义

用户按钮、CLI、触发器、Workflow、Agent、其他设备与 Provider 子调用都进入同一执行模型。`Invocation` 是内部运行实体，不增加用户必须学习的概念。

```text
Invocation {
  invocationId, parentInvocationId?, traceId, principal,
  requirement, resolvedBinding?, input, executionContext,
  deadline, budget, idempotencyKey?, status, result?
}

Created → Resolving → Authorizing ⇄ WaitingForApproval
                          ↓
                      Scheduled → Running → Succeeded / Failed / Cancelled
```

各阶段都可能拒绝、超时或中断。区分调用方的等待结果和执行方的最终状态：`TimedOut` 表示等待期限已到；若可能已经产生副作用而又拿不到权威结果，标记 `Unknown`，允许后续对账。取消是请求，只有执行方确认后才能报告已取消；取消不承诺回滚。

例如远端已完成 `payment.submit@1`，响应却在网络中丢失。此时直接重试可能重复扣款。建议：

1. 执行前记录调用 ID、实际绑定和经授权的请求摘要；重试沿用同一业务幂等键，区分每次传输尝试。
2. 执行端限定去重主体、能力和保留窗口；同键不同参数拒绝。恢复后优先向原执行端查询，不能换一个 Provider 假装仍有相同去重记录。
3. 只有契约与实现都保证可安全重试时才自动重试。无法确认外部系统结果时保留未知状态，提示人工核实或走显式补偿能力。
4. 客户端统一订阅进度、审批、取消、费用和结果事件；子调用继承收窄的权限、期限、深度和预算。审计记录实际目标和脱敏摘要。

第一版调用规范应覆盖错误分类、去重窗口、查询与恢复、取消竞态和补偿边界。仅靠网络重试无法保证外部副作用恰好发生一次。

## 4. 契约、实现与实时状态分开

以 `kitx.image.resize@1` 为例：

- **Capability Contract**：`{ image: ResourceRef<Image>, width: UInt32, height: UInt32 } → { image: ResourceRef<Image> }`，定义语义、错误、副作用和可依赖的幂等、取消等行为保证。
- **Provider Manifest**：实现 `example.image.gpu@1.2.0`，声明契约修订摘要、平台、运行时、GPU 与显存要求、权限和实现限制。按 04，一个 KXP Release 可包含多个 Provider。
- **Provider Availability**：某台工作站上实例的就绪状态、队列长度、可用显存、预估时延及采样时间。设备休眠会影响可用性，不改变契约摘要。

并发度、成本与性能应分别标明契约承诺、实现上限或当前观测，不能用一份易变描述同时承担三种职责。

### 机器可读的 KitX Standard

建议以语言无关、受约束的 IDL 为规范源，评估 Protobuf、JSON Schema、WIT 等对下列模型的适配程度：

```text
Unit / Bool / Int32 / Int64 / UInt32 / UInt64
Float32 / Float64 / Decimal / String / Bytes
DateTime / Duration / UUID
Record / Enum / Union / List<T> / Map<K,V> / Optional<T>
Result<T,E> / Stream<T> / ResourceRef<T> / Handle<T> / FsPath
```

从同一来源生成 C#、Rust、Dart、TypeScript、Python 等语言绑定、编解码、AI Tool Schema、蓝图引脚和测试夹具。明确缺省与空值、大整数、时间精度、未知字段、摘要规范化和版本兼容规则。跨语言使用同一组正反样例验证；语义、副作用及授权行为仍需独立一致性测试。

## 5. 从能力发现到跨设备调度

```text
Requirement → 发现候选 → 过滤契约与平台 → 过滤权限与隐私
            → 候选排序 → 确认绑定 → 调度 → 执行端复核
```

硬约束先排除不合格候选，例如只允许家庭设备处理照片、禁止发送云端、最高费用、指定输出设备。合格候选再按数据位置、传输量、延迟、负载、电池、价格等排序。设备已认证不意味着能力已就绪；移动端可能需要回到前台或再次取得 OS 授权。

针对 01 的「绑定锁定」与 04 的「版本钉死」，建议区分工作流保存的**选择策略**和每次运行的**实际绑定**：

- `Pinned`：严格锁定契约修订、设备、Provider、版本和包摘要，作为默认保守选项，适合财务处理。
- `Compatible`：明确允许在已批准的契约、实现与升级范围内替换，适合普通图片缩放。
- `Dynamic`：每次运行按已批准约束选取候选，适合 GPU 推理。不能因此绕过隐私、授权和费用上限。

每次运行都记录具体绑定并核验摘要。没有合格实现时返回 `Unavailable` 或 `NeedsRebind`。策略允许重新选择也不意味着能重放结果未知的操作。

## 6. 从权限声明到实际隔离

若原生插件可直接读取任意宿主目录或联网，单靠 Router 的权限检查无法落实 manifest。建议让安装和审批界面明确展示执行信任等级：

- **Restricted**：例如受限的 WASM/WASI 环境，仅通过允许的宿主接口访问资源，并限制资源消耗。
- **Isolated**：独立进程叠加 OS 沙盒、受限身份和资源控制，适配原生库、Python、GPU。独立进程本身不构成权限隔离。
- **Trusted**：驱动、窗口管理等确需直接使用宿主能力的组件，明确展示额外信任范围。缺少所需隔离能力时不静默降级到此级别。

授权主体从账户与设备扩展到组织角色、本地用户、Provider 实例、Workflow 实例和 Agent 会话。调用链同时记录发起方、代理方和实际执行方。有效范围取适用的用户权限、设备 Grant、组件限制、任务授权和当前上下文的交集。电脑获准读取目录，并不意味着其上任意插件和 AI 会话都能读取。

## 7. AI：规划、执行与经验沉淀

1. **语义理解**：模型理解意图、检索契约、提出安装建议和候选计划。优先采用 06 的确定性 Capability Index，组合 ID、类型、全文、标签和可选向量检索。将图片转 PDF 时先按输入输出类型缩小候选，再加载完整 schema。常驻模型可辅助整理卡片，不能编造工具或授予权限。
2. **执行**：Node 完成类型检查、绑定、权限复核、预算、持久化和恢复。保留 `Forbidden / Ask / ModelDecides` 三档；模型只在已获授权范围内决定是否询问。计划中需要临场判断的步骤显式表示为 Agent 节点。
3. **经验沉淀**：从脱敏 Trace 提取参数、用户偏好和重复步骤，生成 IR 草稿；用户预览、试运行、确认后保存。记录执行过程不等于允许自动复用敏感输入。

对于删除、覆盖等操作，建议在副作用之外声明可用的恢复机制。运行时可提供变更清单、回收站、快照或补偿动作；执行前验证空间和支持情况，明确哪些操作不可逆。不要把「操作前备份」的提示词当成恢复保证。

## 8. Resource System 与 VFS

延续 03 的区分：VFS 管 `FsPath`、目录、挂载、句柄、锁和驱动；Resource System 管不可变版本、内容摘要、临时授权、存储位置、传输、缓存和回收。01 的 `BlobRef` 按 03 统一为 `ResourceRef`。小型结构化值仍可直接传递。

资源可承载图片、音视频帧、模型结果或大型结构化数据。存储后端可逐步支持本机内存、共享内存、磁盘、远端 Node、对象存储；设备专有的 GPU 对象需协商能否导出，不能直接把本机句柄传给远端。每种传输都受同一授权约束。

例：照片引用 10 分钟后过期，工作流却等待用户选图 30 分钟。引入 `Lease`、`Pin`、`Release`、配额与垃圾回收。工作流可向 owner 请求有期限的保留或续租；若不获批准，应提示重新取材。保留字节不延长读取权限，撤销仍然有效。

## 9. 网络与云端边界

- 第一版建议优先评估 **TLS 1.3 mTLS**，由标准实现负责握手、派生与记录加密。KitX Session 规定 Node 身份映射、协议协商、调用、流、取消、授权上下文和错误。跨会话证明、离线操作、委托等需要独立验证的记录再做应用层签名。相对 02 的逐调用签名方案，此取舍仍待 ADR。
- 分开表达 `Discovered`、`Reachable`、`Authenticated`、`Authorized`、`Available`。发现 TTL、会话、对某资源的授权和能力就绪度不能相互替代。离线窗口与撤销边界见 07。
- 账户身份控制、计费、模型请求、设备间调用分清数据路径。普通设备调用不经过账户服务；本地模型请求直达模型 Node；选择云端 AI Gateway 时，网关可能接触 Prompt、附件与输出，即使与账户服务同部署也需单独说明数据边界。

## 10. 工程重启与 Cheese

针对旧工程的相对路径、跨语言漂移和 CI 不同步，提议将频繁协同修改的核心工程放在一个 Monorepo 内：

```text
standard/        schemas · protocols · capabilities · conformance
runtime/         kernel · node · invocation · workflow · agent · network · resources
adapters/        platform · transport · providers
clients/         console · mobile · harness · cli
sdk/             各语言绑定与开发工具
infrastructure/  account · registry · marketplace · gateway
tests/  examples/  tools/
```

Docs、Cheese、官网、插件集合及有独立许可或发布节奏的服务可独立维护。保留旧仓历史和归档标签，需要合并时保留历史提交。沿用 05 的全新重写决定，不迁移旧用户数据或旧 KXP。上述目录为讨论用，不代表已经迁仓。

Cheese 与 KitX 同步开发，负责通用工具链版本、脚手架、构建编排、依赖检查、生成任务、测试、制品和 CI 复用。候选命令：`cheese bootstrap / restore / generate / build / test / check / package / release`。KitX 专用契约检查、插件签名与发布作为扩展任务接入，避免通用工具依赖 KitX 业务模型。

## 11. 用可运行场景验证架构

1. **P0 规范与工程基础**：确定仓库、工具链、类型模型、调用和错误语义；用 Cheese 与 CI 跑通跨语言契约样例。对外协议走 RFC，对内取舍走 ADR。
2. **P1 单机运行时**：Kernel、Node、CLI、本地 IPC、内建与最小 KXP v2 Provider、授权和资源引用。无 UI 完成能力枚举、截图、写入剪贴板，能解释拒绝原因。
3. **P2 跨设备**：最小账户实例、注册与证书、发现、加密会话、授权、资源传输和移动 Node。从电脑调用手机拍照并保存；再按 07 验证断网、LAP 切换与云端双向同步。
4. **P3 Workflow 与 AI**：IR、执行引擎、索引、模型网关、Agent、审批和最小交互界面。将手机照片处理为电脑壁纸，再从 Trace 保存自动化；验证等待选图时的资源过期、远端断线和安全重试。
5. **P4 平台完善**：完整 Console、蓝图、VFS 与挂载、多语言 SDK、市场、分发更新及 WAN。先验证受权资源交接，再承担完整 OS 文件系统语义。
6. **P5 生态与运营**：组织管理、企业策略、发布者认证、商业插件、计费订阅、自部署交付与开发者平台。

建议优先分别细化 **Kernel 模块边界、Standard 类型系统、Invocation 状态机**；随后确定 Provider 隔离、绑定与调度、资源生命周期、工程组织与 Cheese 的具体方案。每份决策都应用上述场景验证，尤其覆盖断网、撤销、审批等待和结果未知。
