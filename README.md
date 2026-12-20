# 🚀 Mihomo 内核自动编译、裁剪与极限压缩工作流

本项目内置基于 GitHub Actions 的自动化构建脚本（`.github/workflows/build-meta.yml`），用于按**指定版本 Tag** 拉取 Mihomo 源码，执行 **Go AST 协议裁剪**、**多架构交叉编译**、**UPX 5.3.1 极限压缩**与确定性打包，并将产物自动回推至仓库的 `mihomo/` 目录。

整体方案专为 **Flash 闪存空间紧张的 OpenWrt / 嵌入式路由器**优化，在不牺牲转发吞吐性能（保留 Go 默认函数内联）的前提下尽可能压低落盘体积，生成的标准 `.tar.gz` 压缩包可直接用于 OpenClash、ShellCrash 等面板的内核更新。

---

## 🎯 手动指定 Mihomo 版本（核心配置）

> **重要说明：** 本工作流**不会**自动跟踪上游浮动分支（如 `Meta`），而是严格按照 `.github/workflows/build-meta.yml` 中 `env.MIHOMO_VERSION` 指定的 **Release Tag** 拉取源码并注入内核版本号。如需切换或锁定特定版本，请按以下 3 步手动操作：

### 1. 修改工作流中的目标版本号

打开 `.github/workflows/build-meta.yml`，修改文件顶部的 `MIHOMO_VERSION` 字段（必须与 [MetaCubeX/mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 中的完整 Tag 一致，保留 `v` 前缀）：

```yaml
env:
  MIHOMO_VERSION: v1.19.30   # 👈 手动修改此处即可切换编译版本（如 v1.19.30）
  UPX_VERSION: 5.3.1
```

### 2. 提交修改到目标分支

将更改提交并推送到你的分支（例如 `main`）。

### 3. 手动触发构建

1. 进入仓库顶部的 **Actions** 页面；
2. 在左侧选择 **Compile, Compress and Push Meta Core**；
3. 点击右侧 **Run workflow**，确认 **Use workflow from** 选择的是**分支**（非 Tag），点击运行即可。

> **跨版本切换提示：** 当前工作流为追求最小原始二进制体积，默认锁定 `go-version: '1.22'` 并启用了针对 `v1.19.30` 的 AST 协议裁剪。如果日后手动切换到更高版本的 Mihomo 且上游 `go.mod` 要求更新的 Go 工具链，请同步调整 `Setup Go` 中的 `go-version`（或改为 `go-version-file: 'go.mod'`），并在构建日志中确认裁剪与依赖核验步骤正常通过。

---

## ✨ 核心特性

### ✂️ Go AST 源码级协议裁剪（大幅瘦身 + 订阅防崩盘）

在编译前自动运行 Go 官方 AST 工具（`go/parser` + `go/ast`），精准摘除路由器场景极少使用但依赖庞大的重型协议栈，零转发性能损耗：

* **已裁剪协议（7 项）：** `shadowquic`、`zerotier`、`wireguard`、`masque`、`mieru`、`ssh`、`openvpn`（`openvpn` 与 `wireguard` 共用底层 `newIPStack`/`mipstack`，联动裁剪以彻底剥离重型依赖）。
* **已保留主流协议：** `vless`（含 Reality / XHTTP 等）、`hysteria2`、`ss`（Shadowsocks / SS-2022）、`trojan`、`vmess`、`tuic`、`anytls`、`http`、`socks5` 及核心路由模块。
* **订阅防崩盘机制：** `adapter/parser.go` 中被裁剪的出站协议不会被粗暴删除，而是重定向为保留原节点名称的原生 `Reject` 代理；即使第三方机场订阅中混入上述协议节点，内核也能正常启动且不会导致订阅解析失败。
* **依赖图核验：** 裁剪后自动执行 `go list -deps .`，验证 `jls-quic-go`、`zerotier-go`、`wireguard-go`、`amneziawg-go`、`mipstack`、`enfein/mieru`、`metacubex/ssh` 等重型依赖已彻底脱离编译产物。

### 📦 极限落盘体积优化（Go 1.22 + UPX 5.3.1 + 确定性打包）

* **精简编译组合：** 使用 `Go 1.22`（`CGO_ENABLED=0`、`-trimpath`、`-ldflags="-s -w -buildid="`）控制原始二进制基础体积，同时保留默认函数内联以确保千兆级转发吞吐不受影响；**不包含 `-tags with_gvisor`**，额外省下约 1–1.5 MB 压缩后空间。
* **UPX 5.3.1 极限压缩与容错：** 从官方 Release 拉取 UPX 5.3.1 并校验 SHA256，全架构（含 `mipsle`）采用三级压缩回退策略：
  1. 优先执行 `upx --best --lzma --all-filters`（带 `480s` 超时兜底）；
  2. 异常或超时自动回退至 `upx --best --lzma`；
  3. 仍失败则回退至 `upx --best`。
* **完整性自检：** 所有架构加壳后均执行 `upx -t clash` 校验，`linux/amd64` 额外执行 `./clash -v` 验证实际可运行性。
* **兼容路由器解包：** 外层以 `tar --format=ustar` 归零时间戳与属主、固定 `0755` 可执行权限，再经 `gzip -9n` 确定性打包，完美兼容精简版 BusyBox `tar`，且在产物无变化时避免产生无意义的重复提交。

### ⚡ 全自动跨平台矩阵编译

基于 `ubuntu-26.04` 并发构建 4 种常见路由器与软路由架构：

| 目标架构 | 适用设备 | 产物文件名 |
| :--- | :--- | :--- |
| `linux/amd64` | x86_64 软路由 / 虚拟机 | `clash-linux-amd64.tar.gz` |
| `linux/arm64` | ARMv8 路由器 / 树莓派 / R2S / R4S | `clash-linux-arm64.tar.gz` |
| `linux/armv7` | 常见 32 位 ARM 硬路由 | `clash-linux-armv7.tar.gz` |
| `linux/mipsle-softfloat` | 常见 MIPS 架构老款硬路由（如 MTK 平台） | `clash-linux-mipsle-softfloat.tar.gz` |

### 🤖 安全自动化回推仓库

* **最小权限与并发控制：** 顶层默认仅授予 `contents: read`，仅推送阶段申请 `contents: write`；通过 `concurrency` 避免多次触发产生并发写冲突，并禁止在非分支引用上触发构建与推送。
* **产物完整性把关：** 推送前先清空 `mihomo/` 下旧压缩包，仅拉取本次 `core-*` 产物，逐一校验 4 个 `.tar.gz` 均存在且非空后再执行常规提交推送（不使用 `--force` 强推）。

---

## ⚙️ 工作流程总览

1. **手动触发：** 在 Actions 页面对指定分支运行 `Compile, Compress and Push Meta Core`。
2. **拉取源码：** 按 `env.MIHOMO_VERSION` 检出 `MetaCubeX/mihomo` 对应 Release Tag（禁用凭证持久化）。
3. **准备环境与裁剪：** 配置 Go 1.22，运行 Go AST 裁剪脚本移除 7 个重型协议并清理入站引用，校验 SHA256 后安装 UPX 5.3.1。
4. **编译、压缩与自检：** 核验依赖图 -> 交叉编译 -> UPX 极限压缩与 `upx -t` 校验 -> 打包为 `clash-linux-*.tar.gz` 并打印体积变化日志。
5. **校验与回推：** 汇总 4 个架构产物至 `mihomo/` 目录，校验无缺失后由 `github-actions[bot]` 自动提交并推送回当前分支。

---

## ⚠️ 使用前提与注意事项

* **TUN 模式请使用 `System` 堆栈：** 由于移除了 `-tags with_gvisor`，本内核适用于 **Redirect / TProxy** 以及 **TUN (`stack: system`)** 模式；请勿将配置文件或面板中的 TUN 堆栈切换为 `gVisor` 或 `Mixed`，否则启动会报缺少 gVisor 支持。
* **不支持已裁剪协议：** 若你的节点强依赖 WireGuard、Cloudflare Warp (MASQUE)、ZeroTier、Mieru、ShadowQUIC、SSH 或 OpenVPN，请勿直接使用本裁剪版，或按需从工作流的 `targets` 列表中移除对应协议名后再重新构建。
* **低内存老设备提示：** UPX 加壳可显著节省路由器闪存（Flash）占用，但进程启动时需将可执行文件完整解压至内存（RAM）。剩余内存充裕的 `arm64`/`amd64` 设备可直接替换；若用于 64–128 MB 内存的 `mipsle`/`armv7` 旧设备，建议替换后实机运行 `./clash -v` 并观察内存占用确认无 OOM。
* **面板适配说明：** 压缩包内唯一可执行文件固定命名为 `clash`（权限 `0755`），符合 OpenClash、ShellCrash 等工具的内核包结构，下载对应架构的 `mihomo/clash-linux-*.tar.gz` 即可直接上传或拉取更新。
