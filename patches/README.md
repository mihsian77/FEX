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
