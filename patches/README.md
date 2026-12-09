# FEX 补丁登记

本分支只放 FEX 侧补丁与登记，不改代码。

## 基线

`FEX-2612` = `76adaa0f69`（2026-12-04），官方 release tag。

主线自带 `Source/Windows/ARM64EC` 与 `Source/Windows/WOW64`，arm64ec 支持不需要第三方。

## 目录

- `experimental/` — 已收集，FEX 仓进入实际出库阶段前不启用

## 已打入

| 提交 | 内容 | 来源 |
|---|---|---|
| `Config: ignore unparsable application config instead of dying` | 坏 JSON 只记日志、不再中止 guest；零长度读按无配置处理 | `nicholasx417/WinNative-Components` 的 `patch/fex-appconfig-nonfatal.patch`，上游未采纳 |
| `Windows: arm and untrap SMC write traps per host page` | 16K 宿主页下写陷阱按宿主页武装/解除，写错误按宿主页失效并逐页解除，防 SMC 跑旧翻译；宿主页大小由 `TRAP_HOST_PAGE_SIZE` 编译期定义（如 `-DTRAP_HOST_PAGE_SIZE=16384`），不定义就是 4K 旧行为 | 问题分析参考 `willfaust/Madeira` 的 `build/fex-patches/0001-windows-ios-smc-traps-per-16k-host-page.patch`（GPL-3.0），代码按本仓结构独立实现 |

## 已收集

| 补丁 | 来源 | 上游状态 | 说明 |
|---|---|---|---|
| `fex-codecache-wow64.patch` | `#6072` (utkarshdalal) | 未合并 | wow64 代码缓存修复，`CodeCache.cpp` +21-13、`WOW64/Module.cpp` |
| `fex-map32bit-hint.patch` | `#5873` (mcfi) | 未合并 | 让 `mmap(address_hint, ..., MAP_32BIT)` 的 hint 真被尊重，`LinuxAllocator` +31-15 |
| `fex-concurrent-entry.patch` | `#6081` (jgoyvaerts) | 未合并 | 多线程同时未命中时只编译一次 guest 入口 |
| `fex-cache-savedata-mt.patch` | `#5500` (bylaws) | 未合并 | `CodeCache::SaveData` 接受多线程 |
| `fex-rlimit-data.patch` | `#6040` (javelina-pkwy) | 未合并 | `LookupCache` 在 `RLIMIT_DATA` 下按需提交后备内存 |
| `fex-x87-nan.patch` | `#5025`/`#4729` (pmatos) | 未合并 | x87 NaN 传播与 invalid operation 位 |

## 不收

`GameNative/FEX` 是独立初始化历史，对任意分支 compare 都返回 "No common ancestor"，只能当参考实现，不能当基线也不能 cherry-pick。
