# KitX Project 现状

> 快照：2026-12-15（Asia/Hong_Kong）｜依据：全部 10 个仓库强制同步到远端 `dev=main` 后的代码与 git 历史（只读调研，未编译、未运行）｜初期讨论稿

## 1. 总览

KitX（Crequency）是「跨设备、跨语言的原子化工具平台」：把设备与程序能力封装成可发现、可调用、可编排的插件/函数，通过契约、加载器与工作流组合起来。当前处于**契约与工作流骨架已成形、端侧实现不同步、仍在高活跃重构、尚未形成稳定发布**的阶段。

- 10 个 Git 仓库：`KitX` superproject（同时直接承载 `KitX Core`、`KitX Workflow`（WorkflowV6 / ToolKit）源码）+ 7 个一级子模块 + `KitX SDK` 下 2 个嵌套子模块（Loaders、Plugins）。
- 2026 年的主要投入：WorkflowV6 重构（IR 单一真相 + Lens）、Core/ToolKit 重构、.NET 10 升级、Dashboard 的 V6 蓝图编辑器、Loader 通信修复、Kscript 退场。
- 没有稳定发布：各仓无统一的版本/Tag/CHANGELOG 节奏；`origin/HEAD` 大多指向陈旧的 `main`，事实开发线是 `dev=main`；CI 对构建/测试覆盖很弱。

## 2. 仓库版图

| 仓库 | 角色 | 技术栈 | dev=main HEAD（日期） |
|---|---|---|---|
| `KitX` | superproject / 总成层；直属 `KitX Clients/KitX Core` 与 `KitX Clients/KitX Workflow`（WorkflowV6、ToolKit） | .NET 10、Avalonia、Roslyn Scripting 5.3、Fleck、LiteDB、SharpHook、xUnit | `82292f6`（2026-11-04） |
| `KitX-Standard` | 契约、共享模型、文件格式、Core 服务契约、工作流 IR 模型 | C#（netstandard2.0/2.1 与 net10.0）、Java 19、C++20、Dart | `ec5e156`（2026-11-04） |
| `KitX-SDK` | SDK 聚合仓：Loaders + Plugins 两个子模块 + 已弃用 C# 源生成器 | .NET（生成器 netstandard2.0，子模块 net10.0） | `00d03b9`（2026-11-04） |
| `KitX-Loaders` | 插件宿主集合（MEF 加载 + WebSocket 通讯） | .NET 10：C# 控制台核心、WPF.Core、Winform.Core；Python.Self 占位 | `1d480f0`（2026-11-04） |
| `KitX-Plugins` | 示例/测试插件集合（非正式插件） | .NET 10：TestPlugin.CSharp / WPF.Core / Winform.Core | `ebec49f`（2026-11-04） |
| `KitX-Dashboard` | 桌面客户端：插件、工作流 V6 蓝图编辑器、ToolKit 的 UI 宿主 | .NET 10、Avalonia 11.3.13、ReactiveUI、DI、Serilog、LiteDB、AvaloniaEdit、Nodify | `bbccc6c`（2026-09-17） |
| `KitX-Mobile` | 移动端（Android 为主，iOS 未适配）：局域网发现 + 内部插件 | Flutter 3.47.7 / Dart 3.13.5、GetX、sensors_plus、flutter_blue_plus、awesome_notifications | `e81c660`（2026-10-14） |
| `KitX-Website` | 官网与下载入口（Flutter Web）；附带 ASP.NET Core 后端骨架 | Flutter Web / Dart ≥3.3.0；ASP.NET Core net8.0、MongoDB.Driver | `6093141`（2025-06-10） |
| `KitX-Installer` | Dashboard 在线安装器 + 二进制 Patcher | Rust 2021、eframe/egui 0.27.2、reqwest 0.12、tokio 1.38 | `94bdca7`（2024-06-29） |
| `KitX-Docs` | 文档仓库：旧 VuePress 2 + Plume 站已归档，`pandecta/` 为新文档根 | Markdown | `6c6be6b`（2026-12-15，本地 2 个新提交） |

## 3. 架构分层与主链路

```text
KitX-Standard  契约 · 共享模型 · 文件格式 · Core 服务契约 · Workflow/KCS IR 模型
      ▲ 项目引用 / NuGet
KitX Core / WorkflowV6 / ToolKit（根仓直属）
      ▲ DI 装配
KitX Dashboard（Avalonia UI）
      │ 启动 Loader 进程；WebSocket + JSON
KitX-Loaders ── MEF ── KitX-Plugins / 第三方插件
KitX-Mobile ── kitx_shared_dart ── Standard
KitX-Website ── 官网/下载入口；Installer ── Release 的 kitx-<profile>.7z ── Dashboard
KitX-Docs ── pandecta/（新文档根）
```

- **插件模型**：`IIdentityInterface`（MEF `[InheritedExport]`）返回 `GetPluginInfo()` / `GetController()` / `GetMarketPluginContract()`；`IController` 提供 `Start/Pause/End/Execute(Command)/SetSendCommandAction/SetWorkingDetail`。Dashboard 通过 `--load "<dll>" --connect ws://127.0.0.1:<port>/<connectionId>/` 启动 Loader；Loader 用 MEF `DirectoryCatalog` 载入插件，`RegisterPlugin` 后 `Start()`。消息为 JSON `Request`/`Command` 两级信封；响应用 `Tags["RequestId"]` 关联，触发器用 `TriggerFired` + `Tags["TriggerName"]`（纯信号）。
- **工作流 / V6**：根仓 `KitX Workflow` 以不可变 Workflow IR（`IrVersion` v6）为唯一真相；`ILens<TView,TDelta>` 的 `KsTextLens` / `BpGraphLens` 做双向投影（`BpGraphLens.Diff`、`SyncService.ApplyBpEdits` 等仍属延期的 P2）；`IExecutionBackend` 默认 `StructuredRoslynBackend`（IR → 结构化 C# → 可回收 ALC）；`BuiltinFunctionRegistry` 内置约 37 个函数，`AddBuiltinFunction<T>` 与 `IExecutionGlobalsFactory` 为扩展口；`ToolKit` 在其上加 DataStore、PanelRuntime、触发源（Manual/PluginEvent/UIEvent 骨架/WorkflowCompletion/Timer）、ToolkitInstanceManager 与 ToolkitStore（`Data/Toolkits/{id}/workflows/*.kcs`）。
- **网络与设备**：Core 的 `DevicesDiscoveryServer`（UDP 23404/24040）、`DevicesServer`（HTTP）、`DeviceConnectionClient` 构成跨设备链路；`PluginsServer`（Fleck WebSocket）负责插件会话。Standard 提供 `INetworkService`、`IDeviceConnectionClient`（临时密码换钥）与 Security 模型。Mobile 自行实现 UDP 组播发现（本地绑定 23404，组播发往 224.0.0.0:24040，1 秒一次，TTL 7 秒），并复用 `kitx_shared_dart` 3.24.10+6829-patch-1 的共享类型（built_value、PascalCase wireName、ISO8601）。
- **脚本层**：Kscript 的 Parser/Compiler/VM/编辑器已于 2026-08-05 归档并删除，仅留 `Kscript.Runtime`（net10.0，沿用旧命名空间）；文本能力并入 WorkflowV6 的 `KsTextLens`。
- **文件格式**：`KitX.FileFormats.CSharp` 负责 `.kxp` 编解码（16 字节 ASCII 头、16 字节 MD5、UTF-8 的 Loader/Plugin 结构、文件表、内容）；`KCS`（工作流信封，v2）在 Core.Contract 中，不在 FileFormats。

## 4. 各仓库现状要点

### KitX（superproject）

- 根仓不只是元数据：388 个受控文件中直接含 `KitX Clients/KitX Core`（90 文件）与 `KitX Clients/KitX Workflow`（247 文件，含 WorkflowV6 / ToolKit）；`KitX.sln` 37 项目、`KitX.slnx` 29 项目（`.code-workspace` 默认指向 `.slnx`），8 个 CI workflow。
- Core：`App` 装配 `AddCoreServices()` 提供配置/安全/插件/活动/统计/任务/文件监控/热键/事件/设备/公告等服务，并含 Fleck WebSocket `PluginsServer`、UDP 设备发现、HTTP `DevicesServer`、`DeviceConnectionClient`。
- 现状：2026 年 496 次提交，集中在 6–8 月（Workflow V5.1 归档、V6 成为唯一 pipeline、旧独立 workflow 存储/触发器退役并迁入 ToolKit）；最新 tag 仍是 2023-03 的 `v3.23.04.6488`，ChangeLog 止于 23.04，README 仍写 .NET 8。
- 风险：默认 `KitX.slnx` 未覆盖 Core、Core.Contract、WorkflowV6、ToolKit 与多数测试，解决方案含指向不存在项目的引用（如 OfficialPlugins 下若干插件、`KitX SDK/Utils/SyncCodes`、`Reference/NodifyM.Avalonia`）；CI 只在 `main`/PR→main 触发却 `ref: dev=main`、setup-dotnet 仍 8.0.x 而项目是 net10.0、全套 CI 无 `dotnet test`；`publish-packages.yml` 引用的 `KitX SDK/Cheese` 已不存在；`Config/AnnouncementConfig.json`、`MarketConfig.json` 含本机绝对路径与生成态。
- 分支：`origin/main` 比 `dev=main` 多 15 个提交（2026-11-19，README 刷新、CI 安全修复），`dev=main` 独有 507 个；`origin/dev=toolkit` 2026-11-22 更新、领先 82 提交未并入。

### KitX-Standard

- 5 个 C# csproj：`KitX.Shared.CSharp`（netstandard2.0/2.1）、`KitX.Contract.CSharp`（同 TFM，MEF）、`KitX.FileFormats.CSharp`（netstandard2.1）、`KitX.Core.Contract`（net10.0）、`Kscript.Runtime`（net10.0）；Java 19 / Maven、C++20 / CMake、Dart（SDK `^3.3.0`）并行。
- 结构：Shared 放 Device / Plugin / Loader / Security / WebCommand 模型；Contract 是插件 ABI；Core.Contract 是 UI 与实现解耦的 Core 服务接口 + Workflow IR（v6）/ KCS v2；FileFormats 是 KXP 编解码；Kscript.Runtime 经 `IPluginServiceProvider` + Connector 与插件通信。
- 依赖：`Contract.CSharp → Shared.CSharp`；`Core.Contract → Shared.CSharp + 根仓 Reference/Common.BasicHelper`；`Kscript.Runtime → Shared.CSharp`。Core.Contract 单独 clone Standard 时依赖本地 `Reference/`（可回退 NuGet）。
- 现状/风险：C# 是事实参考实现；Java 的 `DeviceInfoStruct` 仍是扁平字段，与 C# 嵌套 `DeviceLocator`/复数端口不一致；C++ 只有前向声明、引用缺失的 `lib/CppEnhanced`，基本不可构建；Dart 只移植了 3 个 device 模型。KXP 用 MD5 且在写出文件后才校验；`CompressionInfo` 为空占位；CI 仅 mirror，无构建/测试。

### KitX-SDK / Loaders / Plugins

- SDK：README 仍列 Cheese（子模块 2024-03 已移除）；实际只有 Loaders、Plugins 两个子模块 + 已 `[Obsolete]` 的空源生成器（2026-08-05 弃用，函数信息改由 `PluginInfo.Functions` 手工提供）。跨仓依赖写死为 `../../../KitX Standard/...` 的相对 ProjectReference，单独 clone 无法构建。
- Loaders：25 个受控文件。真正的 3 个工程：`KitX.Loader.CSharp`（net10.0，控制台核心：通信 + 插件管理）、`WPF.Core` / `Winform.Core`（net10.0-windows 薄壳）；`KitX.Loader.Python.Self` 仅 README。流程：`--load/--connect` → `DirectoryCatalog` 发现 `IIdentityInterface` → RegisterPlugin → Start → WebSocket 文本 JSON（`Request` 内嵌 `Command`）；`SetSendCommandAction` 向上发命令。Console 用事件保持存活；WPF 已有 `LoadWithoutBlockingAsync`。
- Loaders 风险：WebSocket 单 10MB 缓冲、未按 `EndOfMessage` 重组分片；连接/注册异常被静默吞掉、无重连；Winform 入口把含 exe 路径的 argv 传给 CommandLineParser（疑似缺陷，未运行验证）；WPF debug 脚本仍指 `net8.0-windows` 路径；无 CI / 测试。
- Plugins：仅 3 个 TestPlugin（CSharp / WPF.Core / Winform.Core），不是正式插件；有 `UserInput` 触发示例。漂移：`TestPlugin.CSharp` 的 `GetFunctions()` 已不在现行 C# `IController`；WPF 的 `Functions.cs` 与 `GetPluginInfo().Functions` 不一致；`LoaderStruct.json` 的 `LoaderRunType: 2` 与 `LoaderFramework: WPF.Core` 疑似矛盾；生命周期实现不一致（Winform `Start` 阻塞 `Application.Run`，`End` 调 `Environment.Exit`）。

### KitX-Dashboard

- .NET 10 + Avalonia 11.3.13 的桌面客户端。组合根 `App.axaml.cs`：`AddCoreServices()` → `AddKitXWorkflowV6()` → `AddKitXToolKit()` → Dashboard 单例（`IGlobalDataStore`/`IWindowService`/`IFileDialogService`/`IDeviceKeyExchangeUi`）→ 瞬态 VM → `ServiceHost.Initialize`。MVVM 用 ReactiveUI + `ViewLocator`；`IGlobalDataStore` / `IWindowService` 取代旧 `UIStateService`；`App.GetService` 仍有约 75 处（服务定位器残留）。
- 插件：`IPluginService.ImportPluginAsync` 导入 `.kxp`；`PluginBarViewModel.LaunchCommand` 以 `--load` + `--connect ws://127.0.0.1:{port}/{connectionId}/` 启动 Loader（`SelfLoad` 或 Loaders.InstallPath）。
- WorkflowV6：`WorkflowEditorWindowV6` / `BlueprintEditorViewModelV6` 编辑蓝图/IR；`Bench*` 为 ToolKit 设计器，`ToolkitPageViewModel` / `PanelHostViewModel` 宿主 View 面板；依赖 Core.Contract / Core / WorkflowV6 / ToolKit / Shared / FileFormats 等。
- 现状：HEAD 2026-09-17 的 PR #40（WorkflowV6: v6 蓝图编辑器 + 前后端分离适配，217 文件，+26015/−6026）；`origin/dev=toolkit` 2026-11-22 领先 82 提交未并入；更新页 `Settings_UpdateViewModel` 的增量更新（新文件下载、已删文件清理、`Update()`）尚未实现。测试项目 17 文件、约 67 个 Fact/Theory，不在 sln；CI 仅周日定时 / 手动 windows 构建，setup-dotnet 8.0.x 对 net10.0；`Config/SecurityConfig.json`、`Data/*.db`、`UseCount.json` 等运行期数据入库。

### KitX-Mobile

- Flutter 3.47.7 / Dart 3.13.5、GetX；两个包：`kitx_mobile`（应用）+ `kitx_mobile_internal_plugins`（内部插件库），89 个 Dart 文件、约 6000 行；版本 `24.10.286+11518`。
- 服务：`Service<T>` + `ServiceStatus` 统一生命周期；四个服务 `DevicesDiscoveryService`（本地绑定 23404，组播发往 224.0.0.0:24040，1 秒一次；TTL 7 秒剔除）、`DeviceService`、`NotificationService`、`PluginsService`。共享类型来自 pub.dev 的 `kitx_shared_dart 3.24.10+6829-patch-1`（源自 Standard 的 KitX.Shared.Dart，built_value / PascalCase）。
- 内部插件：`InternalPlugin`（name/version/author/description/executeInterval/isEnabled + authorize/initialize/execute/dispose/getSettings）。4 个插件中 3 个（Native Async、Notification Service Provider、Sensors Data Provider）只有元数据与设置页、没有 `execute()`；仅 `TestPlugin` 有真实实现。原生桥仅一条 MethodChannel `com.crequency.kitx.mobile/channel`（getMAC / toastText）。
- 现状：2026-10-14 最新（迁移 Flutter 3.47.7、自研聊天组件等）；未完成：`AccountPage` 仍为 `Developing ...`；`DeviceChatPage` 只把消息加进本地 list、没有任何发送通道；iOS AppDelegate 是模板、NotificationService 有 iOS TODO。CI `build_apk.yml` 只在 `main` 与 `v*` tag 触发（事实开发线 dev=main 不触发）；版本脚本 `major_version = "24.10"` 硬编码两年未变。

### KitX-Website

- 前端 Flutter Web（Dart ≥3.3.0 <4.0.0，包版本 1.2.2；GetX）：页面 Home / Plugins / Milestones / Settings；下载页直接 `web.window.open` 拼 GitHub Release（`https://github.com/Crequency/KitX/releases/latest/download/...`）或 `https://dl.catrol.cn/kitx/latest/...`；**前端未调用后端**（无 HTTP client 依赖）；插件页只有写死的 Test Plugin，里程碑数据硬编码，docs 页整个被注释。
- 后端 `KitX Website Backend/Api`（ASP.NET Core net8.0）：`ModulesManager` + DataBase/Accounts/Kxp 模块 + `MongoDbConnector`；唯一 API 是 `KxpController` 的 `GET /Kxp`，返回 5 个占位 `PluginInfo`；Kxp/Review、Kxp/Storage Manager 为空；DI 未注册 Mongo 连接串、`IsConnected` 语义反了（静态阅读推断，未运行）。
- 分支：`dev=main` 集成线；`gh-pages` 是 GitHub Pages 预览（`preview.yml`：push dev=main 且改 Flutter → 构建部署）；`deploy` 存构建产物；`server` remote（`git@git.catrol.cn:Crequency/kitx.apps.catrol.cn.git`）是生产部署远端，本次 DNS 解析失败，只有旧缓存 refs。
- 现状：最后提交 2025-06-10；后端最后 2024-09-23；大量 `To be continued ...` / `Under developing ...` / TODO（Gitee 下载、Installer 页面等）；CI 仅预览发布，无 build/test；无 lockfile。
- 本次强同步丢弃了本地 10 个未推送提交（AboutPage、新下载页组件、loading manager、wasm 错误页等，36 文件 +1631/−1265）及 3 个已修改文件 + 4 个未跟踪 CSS。Lead 已在本地打标签 `backup/pre-force-sync-2026-12-15`（→ `e6070ec`）保留这 10 个提交，未 push。

### KitX-Installer

- Rust edition 2021，两个独立 crate：`KitX_Installer_Egui` 0.2.0（eframe/egui 0.27.2、reqwest 0.12.5、tokio 1.38、native-dialog、winreg、image，内嵌 7zr）与 `KitX_Installer_Egui_Patcher` 0.1.0（替换 exe 中占位符注入 version/profile）。
- 流程：egui 5 步状态机（欢迎→许可→配置→安装→完成）；Windows 线程下载 GitHub Release 的 `kitx-<profile>.7z` → 7z 解压 → 授权 / 快捷方式 / 注册表（App Paths、Uninstall、`.kxp` 文件关联 `--import-plugin`）→ 自身复制到 `C:\Windows\Installer\KitX Installer.exe` 作为卸载器 → 启动 Dashboard。与 Dashboard 只有产物约定（文件名、目录、可执行文件名、注册表），无代码依赖。
- 现状：Windows 可用程度最高；Linux/macOS 的 installer 文件为空，`run_cli` 只打印版本；无构建/测试 CI；最后提交 2024-06-29，版本 0.2.0，无 tag / CHANGELOG。
- 风险（静态阅读）：下载内容无完整性/签名校验；UI 线程阻塞拉取 LICENSE；大量 `unwrap()/expect()`；Patcher 只替换第一次匹配且假定长度；取消可能对既有安装目录执行 `remove_dir_all`；7z 子进程未 wait 仅 sleep 3s。

### KitX-Docs

- 旧站 VuePress 2.0.0-rc.26 + Plume 1.0.0-rc.129，中英双语，82 个跟踪文件（`docs/` 69）。已于 2026-12-15 归档：标签 `archive/legacy-docs-2026-12-15` → `d83a6b0`；commit `c4fe4fd` 删除全部旧内容（82 files，22781 deletions）；commit `6c6be6b` 新建 `pandecta/README.md`。两次提交均 GPG Good signature。
- 当前只跟踪 `pandecta/`；工作树干净；本地 dev=main 领先 origin/dev=main 2 个提交（未 push）。

## 5. 共性问题与风险

1. **分支与发布治理**：事实主线是 `dev=main`，但 `origin/HEAD` → `main`，`main` 多半停在 2024–2025 或与 dev=main 分叉（根仓 main 甚至另有 15 个 2026-11-19 提交；Dashboard 有 `dev=toolkit` 领先 82）；CI 常只在 main 触发、无构建/测试关，setup-dotnet 8 对 net10；无统一版本 / tag / CHANGELOG 节奏。
2. **可构建性弱**：跨仓相对路径 ProjectReference、sln/slnx 缺项与失效引用、部分测试不在 sln、NuGet 包与项目引用并存。单仓 clone 往往不能构建。
3. **契约漂移 / 单一事实源缺失**：C# 是事实标准；Java/C++/Dart 滞后或不可构建；插件元数据至少三套（手写 PluginInfo、特性、Plugin/loader struct.json）且已漂移；`GetFunctions` 等已废接口仍在旧代码；Kscript 已退场但命名残留。
4. **安全与隐私基线缺失**：KXP 用 MD5 且在写盘后校验、无签名；`Config/SecurityConfig.json`、`Data/*.db`、含本机绝对路径的 Config 被提交进仓库；Installer 下载无签名/哈希校验；WebSocket / 设备连接流程的鉴权与错误语义缺少文档。
5. **占位与文档漂移**：大量 developing / TODO / To be continued（Python Loader、3/4 移动内部插件、Website 后端与页面、Dashboard 更新器、Installer 非 Windows）；README / ChangeLog / 架构文档滞后于代码（.NET 8→10、Avalonia 11.0→11.3、已删项目仍在文档/解决方案、Core README 链的阶段报告不存在）。
6. **活跃度两极**：根仓 / Standard / SDK / Loaders / Plugins（2026-11）、Mobile（2026-10）、Dashboard（2026-09）在动；Website（2025-06）、Installer（2024-06）基本停更。

## 6. 对标准文档 v1 的讨论起点

把 v1 定为**规范源**，代码只做参考实现：

1. **范围与规范所有权**：Standard 的五块（Shared / Contract / Core.Contract / FileFormats / Workflow+KCS）与 Kscript.Runtime；C# 现行实现是基线，其他语言按逐项一致性矩阵对齐。
2. **插件与 Loader 规范**：`IIdentityInterface` / `IController` 的生命周期与线程语义、Loader CLI（`--load` / `--connect` / `--working-directory`）、MEF 发现、PluginInfo / LoaderInfo 单一事实源、状态（可用 / 占位 / 弃用）、触发（`TriggerFired` + `TriggerName`）。
3. **传输与信任**：Dashboard↔Loader WebSocket URL、文本帧、JSON 信封、`Request`/`Command` 字段、RequestId 应答关联、分片 / 上限 / 超时 / 重连 / 错误码；设备 UDP 发现（组播地址、端口、TTL、字段）、HTTP `DevicesServer`、`IDeviceConnectionClient` 临时密码换钥、DeviceKeys / SecurityConfig。
4. **版本与兼容**：RequestVersions V1、KCS v2、IrVersion v6、KXP 版本、TFM 矩阵（netstandard2.0/2.1 vs net10.0）、废弃策略（Kscript、旧 GetFunctions、代码生成器）、分支 / Tag / 发布规则。
5. **文件格式**：KXP 字节布局（16 字节头、MD5、长度、编码）、端序、校验（建议 SHA-256 + 先校验后解包）、KCS / Workflow IR schema；Workflow 的 Lens / ExecutionBackend 扩展点。
6. **工程基线**：构建 / 测试 CI、解决方案一致性、契约包化（替代兄弟目录相对引用）、不提交运行期 Config/Data、文档与实现对齐。

### 需要讨论 / 拍板的问题

- v1 的边界：只覆盖 Standard（契约 / DTO / 格式），还是连 Loader、通信、工作流、工程规范一起覆盖？
- 权威分支与发布模型：把 `dev=main` 设为默认并废弃旧 `main`，还是吸收分叉后统一？
- 信任模型：v1 是如实写入现有 DeviceKeys / 临时密码换钥实现，还是先设计目标模型再改代码？
- Kscript 的定位：彻底废弃，还是保留 Runtime 作为兼容层？
- WorkflowV6 的「IR 单一真相」是否升格为规范核心？

## 7. 本次同步记录

全部仓库已同步到远端 `dev=main`，upstream=`origin/dev=main`，未 push。各仓的远端分支 / tag 均已 fetch；Website 的 `server` remote 因 DNS 解析失败未能更新，仅保留旧缓存 refs。

| 仓库 | 同步前 → 同步后（dev=main） | 同步前本地改动（已授权丢弃） | 备注 |
|---|---|---|---|
| KitX | `39ad3d8` → `82292f6` | 无文件级改动（仅子模块指针状态） | fetch 首次 Dashboard 子模块报 `not our ref`，重试成功；12 个远端 heads 已对齐；同步后 status 仅 Website / Docs 两个子模块指针差异 |
| KitX-Dashboard | `6493ce1` → `bbccc6c` | 暂存：csproj 删 1 行（Kscript.CSharp ProjectReference） | fetch 超时 120s 后重试成功；10 heads、9 tag |
| KitX-Installer | `94bdca7` → `94bdca7` | 无 | 3 heads |
| KitX-Mobile | `e81c660` → `e81c660` | 无（clean 删除了未跟踪的 `.kotlin/sessions/` 缓存） | 7 heads |
| KitX-Website | `e6070ec` → `6093141` | 3 个修改文件 + 4 个未跟踪 CSS；另有 10 个未推送本地提交被丢弃 | origin 首次 fetch early EOF，重试成功；8 heads；`server` remote DNS 失败；10 个提交已用本地标签 `backup/pre-force-sync-2026-12-15` 保留 |
| KitX-Docs | main `0179e7e` / dev=main `bde9ffe` → `d83a6b0` → `c4fe4fd` → `6c6be6b` | 暂存 `deploy.ps1` | 本地领先 origin 2 个新提交（未 push）；归档 tag `archive/legacy-docs-2026-12-15` → `d83a6b0` |
| KitX-SDK | `f82e010` → `00d03b9` | 暂存 2 个生成器文件（版本号 + 增量化生成器改动） | 5 heads；子模块指针与子模块最新一致 |
| KitX-Standard | `bd9a2c0` → `ec5e156` | 无 | 10 heads（fetch 新增 6 个） |
| KitX-Loaders | `eaa65f6` → `1d480f0` | 无 | 4 heads（新增 `origin/dev=UI-separate-SI`） |
| KitX-Plugins | `db86a46` → `ebec49f` | 无 | 4 heads（新增 `origin/dev=UI-separate-SI`） |

补充：

- 最终验收：10 个仓库均在 `dev=main`；9 个仓库的 HEAD == `origin/dev=main`；`KitX-Docs` 本地领先 origin（归档/初始化提交 + 本文件提交）。除根仓因并行同步显示 2 个 submodule pointer modified 外，所有工作树干净。
- 根仓 gitlink 落后：Website 记录的 `0615941` 对当前 `6093141`；Docs 记录的 `bde9ffe` 对当前 `6c6be6b`（归档前最新已是 `d83a6b0`）。未擅自提交根仓指针更新。
- 过程问题：根仓 fetch 首次报子模块 `not our ref`、Dashboard fetch 首次 120s 超时、Website fetch 首次 `early EOF`，重试均成功；Website 的 `server` remote（`git.catrol.cn`）两次均 DNS 解析失败，无法确认其远端最新，`server/*` refs 为旧缓存。

## 8. 设计讨论

- [KitX 设计讨论 01：能力、插件与工作流](capability-and-workflow.md)（2026-12-15）
- [KitX 设计讨论 02：KitX Network](network.md)（2026-12-15）
- [KitX 设计讨论 03：融合文件系统](fusion-filesystem.md)（2026-12-15）
- [KitX 设计讨论 04：客户端形态、插件包格式与基础设施](04-clients-packages-infrastructure.md)（2026-12-17 整理）
- [KitX 设计讨论 05：产品定位、AI 角色、组织与生态治理](05-product-positioning-governance.md)（2026-12-17 整理）
- [KitX 设计讨论 06：AI 原生运行时](06-ai-native-runtime.md)（2026-12-17 整理）
- [KitX 设计讨论 07：分布式账户系统、本地自治与离线同步](07-distributed-account.md)（2026-12-17）
- [KitX 设计讨论 08：Node 内核、统一执行模型与重启路线](08-kernel-execution-roadmap.md)（2026-12-17）
- [KitX 宏观架构图（2026-12-17 设计快照）](architecture/kitx-macro-architecture.md)

阅读提示：第 1–7 节是旧工程调研快照。目标设计从讨论 01 开始；宏观图覆盖 01–06，07–08 记录后续讨论。07 细化了 02 的离线策略与撤销边界，08 汇总跨子系统优化提案。文中的接口、算法和工程划分示例仍待 RFC / ADR 确认。

## 9. 工程提案（待评估）

- [KitX 工程提案与公约索引](engineering/README.md)
- [RFC-0001：KitX Rust 核心开发与多模型协作工程公约](engineering/rfc-0001-rust-core-multimodel-conventions.md)（提案 · 待评估，2026-12-18）——贡献者提案的中文归纳整理版：Rust 核心的四条架构公约、安全与质量机械护栏、强弱模型三层协作与两阶段派单、性能自检、与当前实现的关系及渐进落地步骤。Henosis 是另一个仓库正在开发的自主编程语言，不是 Workflow Engine 的代号。

以上为待评估提案，不代表已批准或已生效。
