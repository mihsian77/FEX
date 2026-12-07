# FEXCore 构建配方

基线 `FEX-2612` = `76adaa0f69d5534cd4d6978983d3a165ae39242c`。

两份产物，两次独立 CMake 配置，配置参数照官方 `wine_build/action.yml`。

## 依赖

llvm-mingw，需要 `aarch64-w64-mingw32` 与 `arm64ec-w64-mingw32` 两套 triplet。
submodule 必须完整：`git submodule update --init --depth 1`。

## WOW64（libwow64fex.dll，给 wowbox64 路径用）

```
cmake -S . -B build-wow64 \
  -DCMAKE_TOOLCHAIN_FILE=Data/CMake/toolchain_mingw.cmake \
  -DMINGW_TRIPLE=aarch64-w64-mingw32 \
  -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_LTO=False -DENABLE_ASSERTIONS=False \
  -DENABLE_JEMALLOC_GLIBC_ALLOC=False -DBUILD_TESTING=False \
  -DTUNE_ARCH=generic -DTUNE_CPU=none -DRANGES_NATIVE=OFF
cmake --build build-wow64 --target wow64fex
```

## ARM64EC（libarm64ecfex.dll，给 arm64ec Wine 用）

同上，只换 triplet 和目标名：

```
-MINGW_TRIPLE=aarch64-w64-mingw32  →  -DMINGW_TRIPLE=arm64ec-w64-mingw32
--target wow64fex                   →  --target arm64ecfex
```

## 必须显式传的参数及原因

这四个默认值跟官方生产构建不一致，不传就会编出不合格的产物：

- `TUNE_CPU` 默认 `native` → 必须 `none`。`native` 会让编译器针对构建机 CPU 生成指令，交叉编译时行为不可控。
- `RANGES_NATIVE` 默认 `ON` → 必须 `OFF`。
- `ENABLE_JEMALLOC_GLIBC_ALLOC` 默认 `ON` → 必须 `False`。
- `ENABLE_LTO` 默认 `ON`（官方用 `False`）→ 传 `False`。

`TUNE_ARCH` 默认已是 `generic`，与官方一致，显式写一遍只为留痕。

## 产物

| 目标 | 大小 | 形态 | 导出数 |
|---|---|---|---|
`wow64fex` | 5,021,696 | PE32+ Aarch64 | 23 |
`arm64ecfex` | 5,603,328 | PE32+ x86-64（ARM64EC） | 20 |

大小为 `FEX-2612` 基线加本分支补丁的 Release 产物实测值。

`libarm64ecfex.dll` 的 PE 头 Machine 是 x86-64，这是 ARM64EC 的标准特征，不是编错了。

## 与 2601 版本的关系

现有 `fexcore-2601.tzst` 里两份 dll 分别为 8.7M / 9.2M，比本次产物大约 3MB，差别全在 `.debug_*` 段（现成包带调试符号）。`.text` 段两者只差 2%。

导出对照：

- `libwow64fex.dll`：新 23、旧 22，多出 `BTCpuNotifyProcessExecuteFlagsChange`，无缺失。
- `libarm64ecfex.dll`：新 20、旧 20，完全一致。

## 已知问题

`Source/Windows/ARM64EC/Module.S` 第 76-81 行使用 `X23` / `W23`，编译器报 `register X23 is disallowed on ARM64EC`。这是上游代码问题，编译可过（仅 warning）。运行时是否受影响未验证，需真机确认。若 EC 模式启动即崩，优先查此处。

## 与上游补丁的关系

patches 分支 README 登记了 6 条，全部评估过，逐条裁决：

| PR | 内容 | 规模 | 裁决 |
|---|---|---|---|
| `#6072` | WOW64 路径 offline code cache 修复 | +79-16 | 不纳入。本项目未启用 `FEX_ENABLECODECACHINGWIP`（`fexcore_env_vars.json` 无此项，源码无引用） |
| `#5873` | `mmap` MAP_32BIT 地址提示 | +31-15 | 不纳入。改 `LinuxEmulation/LinuxAllocator.cpp`，Linux 侧 |
| `#6081` | 多线程同时未命中时只编译一次 guest 入口 | 核心 +11 | **候选**，在 2611.1 上 `apply --check` 通过，2612 上未复验，未打入。理由是并发锁改动未经真机验证，按 MVP 原则先跑通现有版本 |
| `#5500` | CodeCache `SaveData` 接受多线程 | +814-265 | 不纳入。同 `#6072`，不用 code cache |
| `#6040` | `LookupCache` 按 `RLIMIT_DATA` 按需提交 | +98-12 | 不纳入。`RLIMIT_DATA` 在本项目场景不设限 |
| `#5025` | x87 quiet/signalling NaN 传播重实现 | +10006-2390 | 不纳入。万行级重构，上游未合，风险不可控 |
| `#4729` | x87 F64 invalid operation 位 | +34883-626 | 不纳入。三万行级重构，同上 |

`#6081` 的具体改动：`Context.h` 增加 `std::array<WritePriorityMutex::Mutex, 1024> EntryCompileLocks`（单个 lock 是 `std::atomic<uint32_t>`，合计约 4KB），`Core.cpp` 的 `CompileBlock` 加锁后二次查 `LookupCache`。解决的是多线程同 miss 同一入口时各自编译、填满代码缓冲、触发 clear、再次全 miss 的循环。
