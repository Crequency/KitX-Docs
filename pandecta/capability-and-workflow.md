# KitX 设计讨论 01：能力、插件与工作流

> 2026-12-15 讨论整理 · v0.1 草案 · 供标准与后续实现讨论

## 1. 结论摘要

对外只保留三个概念：

- **Capability（能力）**：唯一的功能原语，形状是「类型化输入 → 类型化输出」的原子动作。
- **Workflow（工作流）**：唯一的组合原语，类型化的数据流图（蓝图式连线），由 AI 或用户搭建。
- **Node（节点）**：执行与网络层，负责发现能力、解析绑定、调用本地或远程实现、鉴权与传输。

**Provider、Package、插件市场、绑定、认证**都是内部机制或元数据。上一轮提出的 Scenario / Preset 不单独成层：一个带参数、触发器与绑定的已保存 Workflow 就是预设。

核心原则：**Workflow 只引用能力契约，不引用具体插件或设备；Provider 是实现，不是用户可见的功能单位。**

## 2. Capability：形状像函数，但不一定是纯函数

### 2.1 定义

- 一个 Capability 表达**一个语义动作**：接口极简，内部可以极复杂（本地模型、GPU 管线、外部服务、甚至内部调用其他能力）。
- 「原子」指语义原子，不是实现简单。反例：`截图并发送到剪贴板` 是复合动作，应拆为 `screen.capture` + `clipboard.writeImage`。正例：`image.styleTransfer` 输入图片与风格参数、输出图片。
- 能力标识 = 命名空间 + 名称 + 主版本，例如 `kitx.screen.capture@1`；标准能力由 KitX 注册表定义，第三方用自己命名空间。
- **形状**：`Input → Output`，其中输入输出是结构化 record（或 `Unit`），不是任意 `any`。蓝图可以把记录字段展开成独立 pin 连线。
- **能力契约**必须写清：
  - 语义描述、输入 / 输出 schema（含示例）；
  - 错误类型与标准错误码；
  - 副作用（读 / 写 / 网络等）及其行为；
  - 所需宿主权限与资源范围；
  - 执行特性：是否幂等、可取消、流式、长时运行、并发度；
  - 一致性测试样例（conformance fixtures）。

```yaml
id: kitx.image.styleTransfer@1
input:  { image: Image, style: Style, strength: Float? }
output: { image: Image }
effects: []                    # 声明副作用；纯计算可为空
permissions: []               # 读的是传入的 ImageBlob
traits: { cancellable: true, streaming: false, concurrency: 2 }
```

### 2.2 与纯函数比喻的差异

- 真实能力有副作用（截屏、写文件、发通知）；函数式编程的类比只约束外形：**单输入、单输出、显式依赖**；副作用必须声明而不是隐藏。
- 状态优先显式放进输入输出；长生命周期资源（如相机会话）可返回不透明句柄，由 Node 管生命周期。
- v1 先做单次调用（unary）+ 进度 + 取消；`Stream<T>` / 事件订阅作为 output 类型的扩展位，不为早期能力强行引入。

### 2.3 内建（Built-In）原生能力

- KitX Node 自带一组原生基础能力，由 **Built-in Provider** 提供，如设备信息、文件、剪贴板、屏幕、通知、窗口/进程等（清单待定）。
- 它们与第三方能力**遵循完全相同的 Capability 契约、调用协议与权限模型**；区别仅在来源可信（Node 自带）与可标记 `origin: builtin`。
- 不需要在 Workflow 里为原生能力开后门或特殊语法；能力目录中可优先解析到内建实现，也可以被体验更好的第三方实现替换（取决于绑定策略）。

### 2.4 Provider / Provider Package（对外隐藏）

- **Provider**：一组能力的实现与分发单位（一个包、一个版本）。**ProviderInstance**：它在某 Node 上的运行实例。
- 一个 Provider 包（KXP v2）包含 manifest + schema + 代码 + 资源；内容寻址、发布者签名，安装前校验。
- manifest 声明：实现的契约及不可变 revision 摘要、runtime（.NET / Python / WASM…）、平台、所需权限、对外提供的能力、依赖的其他能力、traits。
- 单个 `.dll` / 某个 MEF 导出不再是能力边界；运行时适配器把插件接入统一的 Node 调用协议。

## 3. Workflow：类型化数据流图

### 3.1 图模型

- 节点 = 能力实例（能力引用 + 参数常量）或少量内建控制节点。
- 连线 = 输出字段 → 输入字段；编译期按 schema 做类型检查。类型不匹配要么不能连，要么必须显式插入转换能力节点，不做隐式转换。
- 触发器是 Workflow 的入口：手动、热键、定时、事件；不算能力。
- 除纯管道外需要控制节点：条件 / 分支、map / 遍历 `List<T>`、并行与汇聚、重试 / 降级 / 超时、人工确认。
- **Workflow IR 是唯一真相**；蓝图只是 IR 的一个可视化 Lens，可选纯文本 DSL；AI 生成的是同一个 IR。
- 大对象用 `BlobRef { digest, size, mediaType }` 在节点间传递，二进制不塞进 JSON。

### 3.2 跨设备

- 工作流只描述能力需求，不写 IP / 端口 / 节点。调用时 Node 把每个能力解析到本地或远程的 Provider。
- 绑定（Binding）记录：能力契约摘要、节点、Provider 与版本、包摘要。解析一次后锁定；Provider 升级仍符合同一契约修订与策略则可用，否则 `needs rebind` / `unavailable`，不静默换成语义不同的实现。
- 调用时携带期望的契约摘要，Node 核验 Provider 的 manifest；输出按 schema 校验并记录实际执行的实现。

### 3.3 预设

「场景预设」不再作为独立概念：**预设 = 已保存的 Workflow + 参数默认值 + 触发器 + 绑定策略 / 已确认绑定**。

## 4. AI 作为 Workflow 的主要作者

AI 是从自然语言意图到类型化 IR 的「编译器」：

1. 理解用户意图，生成候选计划；
2. 在能力注册表中检索能力**契约**（语义 + input/output schema），不是按插件名字做关键词搜索；
3. 按平台、权限、隐私、成本、质量等约束筛选合格 Provider；
4. 组合 Workflow、做类型检查、解析绑定；
5. 试运行或展示样例结果，说明要安装什么、需要哪些权限、可能花费多少；
6. 用户批准后保存为 Workflow，附带锁定的绑定与版本摘要；之后执行是确定性的，不再让 AI 临场发挥。

边界：

- AI **不能虚构能力**；注册表没有就是「能力缺口」。
- 自动搜索插件 ≠ 自动信任并安装：包签名、沙盒执行，安装与权限授权仍需用户 / 组织策略确认。
- 类型正确不等于结果正确：要有试运行、预览与用户反馈环节。「好看的」这类主观标准不能假装是确定性函数，要么变成显式排序能力，要么变成人工选择点。
- 若确实需要运行时动态规划，把它做成显式能力（如 `agent.run@1`）作为 Workflow 里的普通节点，声明成本与权限；默认自动化仍落在稳定的 Workflow IR 上。

### 示例：手机照片 → 吉卜力风格 → 电脑壁纸

用户说：「把我手机刚拍的照片做成吉卜力风格，选一张好看的当电脑壁纸。」

```text
gallery.latestImage@1（手机）
    → image.styleTransfer@1 { style: "ghibli" }（PC 上的合格 Provider）
    → image.rank@1 或 人工选择
    → desktop.setWallpaper@1（PC）
```

AI 在能力注册表里找到这些契约，筛出候选 Provider，生成图并检查类型；「选一张好看的」被明确化为排序能力或人工选择点；Provider 跑在手机还是 PC 由绑定策略与候选决定，用户确认一次权限与绑定。

## 5. 解析与「调用方想要的能力」

- 语义一致：能力名有唯一语义，Provider 通过契约一致性测试与认证；不能随便声称实现标准能力。
- 意图表达：Workflow 写 `Requirement { contract, constraints }`，不是 Provider 名；调用方在意的实现细节用显式 pin / selector 表达。
- 绑定锁定：解析一次后记录 `(契约摘要, node, provider, version, package digest)`；只在预设显式允许时自动重绑。
- 运行时核验：契约版本 / 摘要不匹配就拒绝；输出 schema 校验；审计记录实际目标。
- 用户 / AI 只在 authoring 与 setup 阶段参与（写意图、选一次绑定、批准权限）；正常调用不需要编辑 Workflow。

## 6. 待继续讨论

- Capability Schema 的具体语法与版本兼容规则；
- Built-In 能力清单与实现边界；
- Workflow IR 的控制节点与 schema；模板 / 预设的打包格式；
- 能力注册表、一致性测试与认证机制；AI 生成的预览与批准 UX；
- **下一步：KitX Network** —— 设备自发现、基于账户的信任体系、非对称加密与密钥派生交换、权限系统。
