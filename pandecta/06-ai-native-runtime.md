# KitX 设计讨论 06：AI 原生运行时

> 2026-12-17 讨论整理 · 承接 [01 能力、插件与工作流](capability-and-workflow.md)、[02 KitX Network](network.md)、[05 产品定位、AI 角色、组织与生态治理](05-product-positioning-governance.md)

## 1. 定位与总体结构

AI 原生是 KitX 的核心卖点。**KitX Harness** 是 KitX Project 的另一个应用面：它基于 KitX Network 能力，是 AI 原生交互客户端；**Agent Runtime 在 Node 内，Harness 只是访问客户端**，遵循前后端分离。

```text
KitX Harness / Console / CLI
        │ 会话、消息、审批、任务
        ▼
KitX Node — Agent Runtime
  ├─ Model Client ──▶ AI Gateway（账户服务 Gateway 或节点上的本地模型 Gateway）
  ├─ Tool Bridge ──▶ Capability Router（权限、绑定、跨设备调用）
  ├─ Autonomy / Approval
  ├─ Context & Memory Store（本地；可经 kitx-fs 跨设备读取）
  └─ Trace → Workflow
```

- Agent Runtime 归 Node；Harness / Console / CLI 不各自持有模型密钥、记忆或权限。
- Agent 的工具调用**一律走 Node 的 Capability Router**，经过权限、绑定、取消、审计；与普通能力调用同一语义。
- 设计提议（方向）：Agent 本身也可作为内建能力（如 `kitx.agent.*`）对外，使 Console、Harness、Workflow 与其他 Agent 都能通过统一路由使用它；Workflow 中的 `agent.run@1` 节点是有模型参与的显式节点，不让整个 Workflow 隐式变成不确定黑盒。

## 2. 模型访问：分布式 AI Gateway

- **运行本地模型的设备也通过 KitX Network 暴露 AI Gateway**；访问本地模型时由 KitX Network 的拓扑求解（能力路由 / 解析）直接解析到本地模型所在设备的 AI Gateway。
- 账户服务（官方 / 自部署实例）内的 AI Gateway 负责云端模型与用户额度、计费；账户服务的本地模块同时作为 AI API Gateway 存在。
- Gateway 职责：模型目录、路由、供应商凭据、用户额度、计费、限流、usage 统计。
- 统一抽象（提案）：`ModelRequirement`（模型家族、模态、上下文、是否支持工具调用、隐私、成本）、`ModelRef`；模型网关作为标准能力契约提供（如 `kitx.ai.chat@1`、`kitx.ai.listModels@1`），协议本身仍是能力模型。
- 数据路径：本地模型的 prompt 经 KitX Session 到模型所在设备的 AI Gateway，不离开该设备；账户服务只做控制面 / 计费 / 用量，不在数据路径上。
- 自部署账户实例的 AI Gateway 也是同一模块，用自己的模型供应商配置与计费。
- 待明确：用户自带云供应商 key 的直连或经网关、用量上报格式、模型级配额等实现细节。

## 3. 工具发现与动态 schema

用户提出的设计：

- 本地有一个**常驻会话**，初始化时加载并分析本地工具能力，监听能力变动，并做一定程度的缓存以节省 context；
- 它不知道工具具体 schema，只根据自然语言描述的场景，把一批相关工具的 schema 交给任务会话；
- 任务会话按任务目的询问常驻会话该用什么工具，动态加载具体工具 schema。

进一步提出的方案（待确认）：

```text
Capability Contract + Provider Manifest（事实源）
              ▼
     本地 Capability Index（确定性索引）
     id / 短描述 / tags / I-O 类型摘要 / effects / permissions / 成本 / 平台 / 可用 Provider / 契约 revision
              │ 事件：provider 安装 / 移除、节点上下线、契约更新
              ▼
search_capabilities(query) → CapabilityCard[]
              ▼
get_capability_schema(id) → 完整 schema
              ▼
capability.invoke(...)
```

- 索引键是**能力契约**而不是 Provider 实例；同契约多实现只列一次，Provider 与节点可用性是另一层。
- 任务会话用元工具按需检索：搜索 → 看简短卡片 → 取完整 schema（或动态注入成原生 tool，用完卸载）→ 调用；可为每轮维护 `ToolSet`。
- “常驻会话”可作为可选的语义索引器 / Curator：维护便于模型理解的卡片、同义词与检索向量，监听变更刷新缓存；产出只是缓存，不能编造能力，不能充当权限依据；按 `契约 revision + provider 版本` 失效。核心路径不应依赖一个常驻 LLM 会话的冷启动、延迟、成本与幻觉。
- 描述 / 类型来自签名契约；Provider 自述只是补充；第三方描述可能包含 prompt injection，不能当指令。
- 返回前以当前 Agent 可见、可授权、在线能力过滤。

## 4. 自主性：AutonomyLevel（已定）

```text
enum AutonomyLevel {
  Forbidden      // 一律禁止
  Ask            // 一律询问（默认）
  ModelDecides   // 由 AI 根据预设提示词自行判断
}
```

- 按**动作类别**设置，例如“安装插件”“有副作用操作”各自一个档位；每类默认 `Ask`；UI 只需三个单选（可加提示词预设用于 `ModelDecides`）。
- `Forbidden`：Agent Runtime 直接阻断，连尝试都不发生，返回 `BlockedByAutonomyPolicy` 之类明确错误。
- `Ask`：调用挂起并显示审批卡（动作、插件/能力、节点、权限、副作用、费用），用户批准后执行；可一次 / 本会话 / 始终。
- `ModelDecides`：不弹窗，模型拿保存的预设提示词 + 插件 manifest / 权限 / 来源 / 成本等事实自行判断是否安装 / 执行；不确定时也可以反问用户；每次自动决定都写审计（决策、理由、动作、结果），用户可查看、可撤销 / 卸载。
- 三件事必须分开：
  1. **Permission / Grant**：这个主体有没有资格做；`ModelDecides` 不等于自动发权限，AI 不能给自己发 Grant。
  2. **AutonomyLevel**：已有资格下，要不要先问人。
  3. **系统底线**：签名有效、来源未吊销、平台兼容、权限清单可解析等——无论哪档都必须满足。
- 提示词不是安全边界；`ModelDecides` 是用户明确把判断权委托给模型，UI 要明示信任级别；自动决定留痕。
- 先前讨论的 AutonomyPolicy 规则 DSL / 匹配表达式不进入核心模型；对外只呈现三档。

## 5. 会话、记忆与会话锁

### 5.1 存储位置

- Node 数据目录下**单独划出对话 / 记忆目录**；
- 通过 `kitx-fs://` 支持跨设备读取；
- 会话数据由宿主（host）Node 负责，其他设备可读不可写。

### 5.2 会话锁 / 单写者

- 每个会话有唯一 **host Node**；写操作只能由 host Node 的 Agent Runtime 执行；
- A 设备不允许写入位于 B 设备的会话；但 A 可以作为前端透传 B 会话的界面——消息发送、审批、取消等操作全部经 KitX Session 转发给 B，由 B 执行并写入；
- 这是服务 / 所有权层的约束，不是仅靠文件系统锁：`kitx-fs` 默认只读暴露会话；不能“挂载后直接写文件”。
- 可实现为 host 归属 + 单写者 + revision / CAS + active turn lease；多个前端同时查看时由 host 序列化；断线、重启后恢复租约。
- 会话跨设备迁移应是显式的 host 转移，不做并发写。
- 记忆（Memory）与会话（Session）是不同数据：Memory 可长期保存、可检索；具体格式与写模型留到开工阶段。

## 6. 从对话轨迹到可复用 Workflow（方向）

- Agent Runtime 记录结构化 trace：capability、输入、输出、结果、耗时、审批、费用；
- “把这次流程保存为 Workflow”：从 trace 提炼候选图——自由参数提炼为 Workflow inputs，去掉纯聊天内容，不确定部分保留 `agent.run@1` 节点，做类型检查与脱敏，生成 Workflow IR 草稿；用户预览 / 试运行后保存；
- 自动生成的是草稿，不绕过权限确认直接变成常驻自动化。

## 7. 留到开工阶段再定

- Agent 的具体实现：循环、状态机、工具调用策略、上下文管理、持久化格式、流式细节等；届时参考现有产品（例如 DeepSeek Harness）。
- 工具索引与检索的具体实现、记忆数据格式、模型网关 API 细节、用量上报协议等实现级设计。
- Harness / Console 的详细交互与视觉设计。
