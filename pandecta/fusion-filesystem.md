# KitX 设计讨论 03：融合文件系统

> 2026-12-15 讨论整理 · v0.1 草案 · 承接 [01 能力、插件与工作流](capability-and-workflow.md)、[02 KitX Network](network.md)

## 1. 定位

融合文件系统把「文件」提升为 KitX 网络的一等资源，由 Node 统一提供两个职责不同的命名空间：

- **`kitx-fs://`：路径寻址的跨设备虚拟文件系统（VFS）**。用于浏览、搜索、目录、读写等基础文件系统功能，把各设备导出的文件系统虚拟化到同一命名空间。
- **`kitx-tmpfs://`：对象寻址的网络共享临时存储**。用于跨设备插件调用、工作流数据传递与预览；资源有所有者、版本、不可变性与 TTL 等元数据。

两者共享 Node 的会话、身份与权限模型，但语义不同：**路径是位置，资源是版本**。URI 只是地址，**不是权限凭证**；能不能访问始终由 Node 的 Permission Engine 判定。

操作系统上的虚拟磁盘驱动器是 `kitx-fs://` 在本机的投影，不引入第二套网络协议或鉴权体系。

## 2. `kitx-fs://`：路径寻址的虚拟文件系统

### 2.1 地址

```text
kitx-fs://<nodeId>/<virtual-path>
```

- `<nodeId>` 就是 KitX Network 中的 NodeId（Ed25519 公钥指纹），不另起游离的 device UUID。
- 路径是 **KitX 导出的虚拟根 + 挂载点**，不是宿主绝对路径：

```text
kitx-fs://<nodeId>/mnt/<mount-id>/reports/a.pdf
```

  Node 把 `mount-id` 映射到本机目录；目录移动或换盘只改映射，链接不变，也避免 Windows 盘符 / Linux `/` 的跨 OS 差异。
- 使用正常的 URI path segment + percent-encoding，**不用 Base64 作为主形式**（Base64 不保密也不抽象，反而妨碍日志、调试与工具链）；只有确实需要编码任意字节路径时才用 base64url。
- 如确实要暴露原生绝对路径，仅放在受限的本机 API / `NativePath` 类型，不作为跨设备协议的主形式。
- 路径表示「当前位置」，因此按文件系统语义是可变的：**同一条 `kitx-fs` 路径不保证永远指向同一版内容**。需要稳定快照 / 异步交接的，用 `ResourceRef`（`kitx-tmpfs`）。

### 2.2 访问与安全

- 路径规范化：拒绝 `..` 逃逸与越界符号链接；对每个路径操作做规范化后再做权限判定。
- 权限按挂载点 / 路径前缀 / 操作类型授予；**能构造 URI ≠ 能读**。
- 由 Node 导出显式配置的挂载点（exported mounts），不是整台设备的根目录。

## 3. `kitx-tmpfs://`：对象寻址的共享临时存储

### 3.1 地址与 ResourceRef

```text
kitx-tmpfs://<owner>/<fileId>@<revision>
```

- `<owner>` = `(issuer-scoped account, device)` 的稳定身份：文件属于某个账户下的某台设备。
- `<fileId>` 是文件 UUID；`revision` 标识某个具体版本。
- `kitx-tmpfs` 是 KitX 网络**全局可寻址**的命名空间，**不是公共可读**：权限由上传方（owner）决定。
- URI 只是字符串表示。能力接口中传的是结构化类型 **`ResourceRef`**，不再传裸字符串：

```text
ResourceRef {
  owner, fileId, revision, digest, size, mediaType,
  immutable, uploadedAt, expiresAt
}
```

- 之前设计中的 `BlobRef` 统一为 `ResourceRef`；`kitx-tmpfs://...` 是它的 URI 形式。
- 不带版本的 URI 只表示「跟随最新版」，不适合异步交接；规范交接必须携带 `revision` / `digest`，接收方据此确认拿到的是哪一版。

### 3.2 所有权与生命周期

- **owner 与 storage 分离**：owner 是权限与生命周期策略的责任主体；storage 只是字节的存放者（owner 节点、另一个存储节点或对象存储）。URI 不编码存储位置，由 Node 解析。同一个 Node 同时充当 owner 和 storage 是合法部署，但两者在模型中独立。
- owner 有权决定文件发布后存在多久（TTL）、是否可修改、谁能访问。
- 生命周期：草稿创建 / 写入 → `publish(policy)` 原子发布 → 可重复读取 → 过期 / 撤销。发布前不可见，别人不会读到半截文件。
- **不可变性**：建议默认 `immutable: true`；若 owner 允许修改，每次修改生成新 revision，已发出的 `ResourceRef` 仍指向那个版本。
- 元数据（`immutable`、`uploadedAt`、`expiresAt`、`digest` 等）随 `ResourceRef` 同步给接收方，并且应由 owner 签名或经认证会话权威返回，不能只听存储节点自称。
- **TTL**：用绝对时间（`uploadedAt` + `expiresAt`）表达；到期后读取返回明确的过期错误。TTL 是可用性承诺，不是安全擦除承诺。
- 可多次获取：在 TTL 内且授权有效时可重复下载 / 流式读取 / 按范围读取；摘要用于校验完整性。
- 接收方自行做策略：按自己的规则校验大小、类型、摘要、来源；不要因为来自 KitX 就无条件信任文件内容。

### 3.3 权限与访问控制

- 上传方（owner）决定发布权限与 ACL：授予哪个 Node / 账户 / 调用上下文，读还是写，有效期等。
- **URI 不是授权凭证**；读取仍经 KitX Session 的身份 + Node 的 Permission Engine + Grant 检查。
- 可以按场景授予临时读权限；可撤销；到期后访问被拒绝。

## 4. 与 Capability / Workflow 的接法

- 类型系统中区分两种类型：`FsPath`（`kitx-fs` 路径）与 `ResourceRef`（对象引用），不要都用裸 string。
- Built-in Provider 提供 `kitx.fs.*` 与 `kitx.tmpfs.*` 能力，遵循统一的 Capability 契约、权限与调用协议。
- 截图链路：`kitx.screen.capture@1` 返回 `ResourceRef`（URI 形如 `kitx-tmpfs://<owner>/<fileId>@<rev>`）→ 接收方校验 Grant 后重复获取 → 预览插件按 `digest / mediaType / immutable / expiresAt` 处理。原图被覆盖或下架也不会改变已经发出的那个版本的引用（只要该版本未过期 / 未被撤销）。
- Workflow 中跨设备传递文件用 `ResourceRef`；只有确实按路径操作文件时才用 `kitx-fs` 路径。
- 权限继续由每个 Node 的 Permission Engine 在能力调用时检查，沿用 [02 KitX Network](network.md) 的 Grant / 衰减委托 / 审计模型。

## 5. 基于 `kitx-fs://` 的操作系统虚拟磁盘

### 5.1 总体结构

```text
Windows Explorer / Linux shell / macOS Finder / 普通应用
        │ 原生文件系统 API
        ▼
KitX FS Driver（WinFsp / FUSE3 / macOS 对应机制 / Android DocumentsProvider / iOS FileProvider）
        │ 本机 RPC —— 仍是 Node 的客户端，仍鉴权
        ▼
KitX Node — Permission Engine — Capability Router
        │ 加密会话
        ▼
目标 Node — kitx.fs.* 内建能力 Provider — 导出的挂载点 — 本地存储
```

FS Driver **不直连远端，也不绕过 Node**：它只把 OS 的 `open / read / write / stat` 翻译成 `kitx.fs.*` 能力调用；会话、权限、路由全部复用 KitX Network。

### 5.2 挂载模型

```text
Mount {
  mountPoint: "K:\"                       // 或 /mnt/kitx/phone
  target:     "kitx-fs://<nodeId>/mnt/phone-photos"
  access:     readOnly | readWrite
  grant:      ...
}
```

- 只有目标 Node 显式导出的挂载点才能挂载，不是整台设备的根目录。
- 挂载是本机配置：`K:\reports\a.pdf` ↔ `kitx-fs://<nodeId>/mnt/phone-photos/reports/a.pdf`。盘符只在当前机器有意义；Workflow 中保存的永远是 `kitx-fs://` URI。
- 可以同时挂多个设备 / 多个导出点；也可以提供按 NodeId 组织的网络邻居汇总视图，本质仍是同一命名空间的树。
- `kitx-tmpfs://` 不挂成盘：它是对象寻址的交接层；OS 挂载只面向路径语义的 `kitx-fs`。

### 5.3 文件系统能力契约

内建 FS Provider 暴露一组 `kitx.fs.*` 能力：

- 元数据 / 目录：`stat`、`list`、`statfs`；
- 打开与读写：`open` → `FileHandle`（绑定 session + principal）、`read(handle, offset, length)`、`write(...)`、`close`；
- 命名空间：`create`、`mkdir`、`rename`、`remove`、`setattr`；
- 扩展：`watch`（变更通知）、文件锁（byte-range lock）。

`FileHandle` 属于会话，会话断开即失效。每个操作都经过 Permission Engine，按挂载点 / 路径前缀 / 读写类型检查。错误要映射成 OS 能理解的状态（权限拒绝、对象不存在、空间不足等），不能把网络错误伪装成空文件。

### 5.4 权限映射

- 挂载绑定到一个本机主体（登录用户 / 用户会话）；远端 Node 的 Grant 决定该主体在此挂载内能做什么。
- 只读挂载、可写挂载是两种明确授权；写操作还需要远端的能力级 / 路径级 Grant。
- **URI、盘符、本机 ACL 都不是授权**。本地进程能打开 `K:\a.pdf` 只说明 OS 允许它访问这个挂载；远端仍会检查会话身份与 Grant。
- Grant 被撤销或会话失效：驱动收到权限拒绝 → 后续 I/O 失败并通知用户卸载；不能靠缓存继续读取敏感内容。

### 5.5 一致性与写入语义

- 每个导出的挂载由唯一的权威 Node 维护，不做多主复制，不需要分布式冲突合并。
- 写入经过目标 Node：先写临时区，关闭 / 提交时原子替换，避免别人读到半截文件；`fsync` 要能表达「确实落盘」。随机写、truncate 等 OS 语义由远端文件系统 Provider 实现。
- 缓存要谨慎：元数据 TTL + `watch` 变更通知失效；会话断开时挂载进入离线状态，默认返回 I/O 错误，而不是用过期缓存假装成功。
- 文件锁（应用编辑文档时尤其需要）通过能力协商；不支持锁的挂载要明确报告，不能让应用误以为锁生效。
- 跨 OS 差异要显式处理：大小写敏感性、Unicode 规范化、非法文件名字符、符号链接、权限位、ACL；目标是导出普通文件与目录，特殊文件不默认暴露。

### 5.6 OS 侧适配

| 平台 | 机制 |
|---|---|
| Windows | WinFsp 用户态文件系统，映射为盘符或目录挂载点 |
| Linux | FUSE3 |
| macOS | macFUSE / FSKit 或 File Provider |
| Android | DocumentsProvider（SAF），让 KitX 卷出现在系统文件选择器中 |
| iOS | File Provider extension |

驱动崩溃或卸载不能留下悬挂的 OS I/O；Node 断线时挂载应可识别地变为离线 / 尽快返回错误。

### 5.7 性能形态

- 持久加密会话 + 请求多路复用 + 批处理；读预取 / 写合并 / 分块流式传输；
- 句柄缓存、目录缓存、元数据缓存都要带失效机制；内核层 read-ahead / write-back 与远端一致性之间要诚实划线；
- 大量小文件 / 小 IO 的延迟是远程盘的天然成本，可通过本地缓存、预取与合并缓解，但不假装它是本地 NVMe。

## 6. 设计原则小结

- 地址不是授权：`kitx-fs://`、`kitx-tmpfs://`、盘符都只是地址；权限始终由 Node 判定。
- 路径是位置，资源是版本：同步路径操作走 `kitx-fs`，稳定交接走 `ResourceRef`。
- owner 与 storage 分离：谁拥有 / 定策略，与字节存在哪里是两件事。
- OS 挂载是投影，不是新协议：FS Driver 只是 Node 的本地客户端，所有能力调用走同一条链。
- 一切文件访问都在会话、鉴权、审计之内；TTL 是可用性承诺，不是安全擦除承诺。
