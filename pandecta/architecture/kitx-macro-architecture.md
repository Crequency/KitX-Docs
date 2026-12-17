# KitX 宏观架构图

> 2026-12-17 · 设计快照 · 目标设计（讨论稿，非当前实现）

![KitX 宏观架构](kitx-macro-architecture.svg)

矢量原图：[kitx-macro-architecture.svg](kitx-macro-architecture.svg)

> 图中保留讨论 01–06 的快照。后续 [07](../07-distributed-account.md) 在 Node 侧增加账户副本与可选的局域网协调角色，云端仍是信任根；[08](../08-kernel-execution-roadmap.md) 进一步划分 Node 内核、运行时模块和适配层。设备间能力调用无需经过本地账户协调者。

## 读法

- **实线箭头**：调用 / 数据流。
- **橙色虚线箭头**：控制 / 信任 / 签发（证书、契约、包、更新等）。
- 标题为「提议」或文档中标注「待确认」的内容尚未最终拍板；其余为设计讨论已达成的方向。

## 层次

1. **应用面**：KitX Console（桌面三系统统一为一个桌面端）、Mobile Console（独立实现，同时是 Node）、KitX Harness（AI 原生工作台/客户端）、CLI、Website 门户、OS 原生入口（托盘 / 热键 / 通知 / kitx-fs 挂载）。它们只做呈现与交互，业务逻辑在 Node（前后端分离）。
2. **KitX Node**：身份 · 发现 · 加密会话；Agent Runtime、Workflow Engine、Permission Engine；Capability Router 与本地 Capability Index；Built-in 原生能力 + 插件 Provider（KXP v2 多语言 runtime）；融合文件系统（kitx-fs / kitx-tmpfs / OS FS Driver）与 Node 数据目录（会话 / 记忆，会话锁为 host Node 单写者）；本地模型设备的 AI Gateway。
3. **KitX Network · 数据面**：Node ↔ Node 的直接加密会话（TLS 1.3 mTLS 或 Noise；X25519 ECDHE → HKDF → AEAD；前向保密、防重放、rekey）；签名发现仅为线索；账户服务不在数据路径。
4. **控制面 · 云服务**：Account Service（含 AI API Gateway / 计费配额）、Capability Registry、Package Registry API、Artifact Store / CDN、Update Service、官方 Marketplace、Presence / Rendezvous · Relay、Push Gateway、Conformance / Publisher Identity。官方实例与自部署实例同协议同 API；公开市场只有官方，自部署内核用于内部 / 私有。
5. **横切基础**：Capability Contract、Workflow IR、KXP v2、DeviceCertificate、Grant、ResourceRef、KitX Session Protocol。

## 依据文档

- [01 能力、插件与工作流](../capability-and-workflow.md)
- [02 KitX Network](../network.md)
- [03 融合文件系统](../fusion-filesystem.md)
- [04 客户端形态、插件包格式与基础设施](../04-clients-packages-infrastructure.md)
- [05 产品定位、AI 角色、组织与生态治理](../05-product-positioning-governance.md)
- [06 AI 原生运行时](../06-ai-native-runtime.md)
