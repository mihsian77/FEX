# 转译层补丁登记

本分支只放补丁文件与登记表，不改代码。按目标分支分组，每条标明来源、上游是否已收、基线约束。

## 目录

- `bionic/` — Android ELF 构建用
- `wow64/` — mingw PE 构建用
- `experimental/` — 已收集、暂不启用

## 基线约束

bionic 支跟随上游 `main`，每轮同步把当时的 sha 记进 moonlator 侧 `notes/DECISIONS.md`。

wow64 支固定在 `9d0e5b1c0`（2026-11-24）。上游 2026-11-26（`9cca30eb`）引入 `cmake/LibcChecks.cmake` 后，mingw 平台配置会因为 libc 探测落在宿主 glibc 上而全部判 false，直接 `FATAL_ERROR`。

## bionic

| 补丁 | 来源 | 上游状态 | 说明 |
|---|---|---|---|
| `epoll-vla.patch` | as14725836 / `d290606544` | 未修 | `my_epoll_wait`/`pwait`/`pwait2` 的 VLA 由 guest 控制，负数会让 GCC 栈探测循环约 2^48 次；wineserver 启动的 `epoll_pwait2(-1, events, 0, NULL, NULL)` 正好触发 |
| `android-wx.patch` | as14725836 / `39bdcbb7bd` | 未修 | Android 10+ 拒绝 `mprotect(PROT_EXEC)`；剥 host 侧 exec 位，保留 `BOX64_ANDROID_WX=0` 退回 |
| `fex-2505-2507-box64.patch` | as14725836 | 未修 | Wine unix 侧 native 写文件不触发 fault，box64 的 fault-based SMC 看不到，加解密型 packer 会跑到失效 dynablock |
| `fillblock-guard.patch` | FrontMage / `210fa083e743` | 未合并 | `dynarec_native_pass.c` FillBlock 越界防护 |
| `signal-frame-x86_64.patch` | ptitSeb/box64 `#4469` (ksco) | 未合并 | x86_64 信号帧布局与 fp 恢复语义 |
| `errno-across-blocks.patch` | ptitSeb/box64 `#4705` (white-cod) | 未合并 | guest errno 跨 dynarec 块与 host signal handler 保真 |
| `deferred-signal-boundary.patch` | ptitSeb/box64 `#4637` (TwinbornPlate75) | 未合并 | 指令边界的延迟信号投递 |
| `fprem-partial-remainder.patch` | ptitSeb/box64 `#4741` (mstan) | 未合并 | x87 FPREM/FPREM1 状态位与部分余数 |
| `wrapper-libav63-aaudio.patch` | moze30 / `a2948cc273` | 未合并 | libavcodec63/libavformat63/libavutil61/libaaudio wrapper |
| `wrapper-wayland-egl.patch` | moze30 / `d0b8c2fc90` | 未合并 | wayland-egl / wayland-client wrapper |

## wow64

| 补丁 | 来源 | 上游状态 | 说明 |
|---|---|---|---|
| `wowbox64-rcfile-init.patch` | ptitSeb/box64 `#4285` (airidosas252) | 未合并 | `init_custommem_helper()` 必须早于 `InitializeEnvFiles()`，否则读 `.box64rc` 时 custommem 未初始化就 hang；只影响 `BTCpuProcessInit` 路径 |
| `ulongtoptr-truncate.patch` | butilly | 未合并 | PE 下 `ULongToPtr(ctx->Pc)` 做 32 位转换，host JIT 地址超 4GiB 时截断 |
| `fs-segment-base.patch` | butilly | 未合并 | `_FS` 段基址从 `BOX64EC` 分支挪进 `_WIN32` 分支 |
| `arch-nt-context.patch` | butilly | 未合并 | `adjust_arch()` 加 `ARM64_NT_CONTEXT` 分支，手工搬 `__uint128_t vregs[32]` |
| `readable-end-ntquery.patch` | butilly | 未合并 | `dynarec_readable_end()` 走 `NtQueryVirtualMemory`，Linux memprot 树对 Wine 的映射不具权威性 |
| `wow-exception-3.patch` | FrontMage / `ee425d368cbb`+`e05b72729b67`+`7a1e18349586` | 未合并 | WOW64 exception 诊断与 trap 对齐；基于 2026-06 旧树，移植到 `9d0e5b1c0` 需解冲突 |

## experimental

已收集但首批不启用。都是改默认行为或失败模式难定位的类型。

| 补丁 | 来源 | 不收进首批的原因 |
|---|---|---|
| `native-flag-carry.patch` | `#4154` (jserv) | 改 dynarec 默认生成路径，失败表现是偶发算错而非崩溃，无真机无法定位 |
| `ldacq-ranges.patch` | `#4345` (Ericky14) | 选择性内存序，需要先有明确的强内存序场景 |
| `nodynarec-multi-range.patch` | `#4456` (xor2k) | 多段禁 dynarec，属于调试便利性，非正确性 |
| `fastnan-2.patch` | `#4559` (ksco) | fastnan 变体，只在特定浮点场景有意义 |
| `fex-codecache-wow64.patch` | FEX `#6072` (utkarshdalal) | 待 FEX 仓进入实际出库阶段 |
| `fex-map32bit-hint.patch` | FEX `#5873` (mcfi) | 同上 |
| `fex-concurrent-entry.patch` | FEX `#6081` (jgoyvaerts) | 同上 |
| `fex-cache-savedata-mt.patch` | FEX `#5500` (bylaws) | 同上 |
| `fex-rlimit-data.patch` | FEX `#6040` (javelina-pkwy) | 同上 |
| `fex-x87-nan.patch` | FEX `#5025`/`#4729` (pmatos) | 同上 |

## 不收

- `olddf-newfixes.patch`（as14725836）：是"旧底座该补哪些上游提交"的清单，修复本身都已在上游
- `box64-dfnone-old-v040.patch`：v0.4.0 专用
- `libmvec_stub.py`：构建期生成桩的脚本，不是补丁
- FrontMage 的 `521b3784`（`#3513`）：已进上游
</content>
