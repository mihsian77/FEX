# FEX fork 说明

面向 Winlator 的 FEX 移植，跟随上游 `FEX-Emu/FEX` main 的发布基线。上游代码保持原样，只叠加 Android / WOW64 与移植兼容补丁。

## 基线

- 上游：`FEX-Emu/FEX`
- 基线：`1a5f14aa0`（tag `FEX-2612.1` 之后的 main 快照）
- 上游最新 tag 与基线的差距记在 `ci/upstream-baseline.json`，巡检 workflow 会比对

## 分支

| 分支 | 用途 |
|---|---|
| `main` | 默认分支，只放 CI 与说明 |
| `patches` | 移植线，含构建配方与补丁原件 |

## 补丁

原件在 `patches/original/`，按 commit 逐笔导出，可直接 `git apply`：

- `UnixLib`：Android 上构建 guest 侧 SO 时跳过 librt
- `WOW64`：FEX 线程初始化前保护异常处理路径
- `WIN`：不可访问的软件中断门报成访问违规，不再直接崩
- `Config`：应用配置无法解析时忽略，不致命退出
- 其余补丁：上游 PR 移植（inline SMC 方向标志、处理器数量、代码缓存重定位等）、Windows 线程与地址空间收敛、离线编译器修复，按 `patches` 分支提交记录为准

构建配方见 `patches/BUILD-RECIPE.md`。

## 构建

llvm-mingw 交叉编译，x86_64 宿主 → aarch64 目标。wow64：

```
cmake -DCMAKE_TOOLCHAIN_FILE=<llvm-mingw>/llvm-mingw.cmake \
  -DMINGW_TRIPLE=aarch64-w64-mingw32 \
  -DENABLE_LTO=False -DENABLE_ASSERTIONS=False \
  -DENABLE_JEMALLOC_GLIBC_ALLOC=False -DBUILD_TESTING=False \
  -DTUNE_ARCH=generic -DTUNE_CPU=none -DRANGES_NATIVE=OFF
cmake --build . --target wow64fex
```

arm64ec 把 `-DMINGW_TRIPLE` 换成 `arm64ec-w64-mingw32`，target 换成 `arm64ecfex`。

## CI

- `fex-build`：push `patches` 或手动 dispatch，wow64 / arm64ec 两个 job 并行
- `release`：tag `fex-*` 触发
- `upstream-watch`：每天比对上游最新 tag，前进时开 issue

workflow 文件不能叫 `build-fex.yml`。上游 `.gitignore` 的 `[Bb]uild*` 会把它当构建目录静默忽略，`git add` 不报错但文件进不了仓。

## 产物

- `libwow64fex.dll`
- `libarm64ecfex.dll`

## 已知限制

- 未在真机验证
- 上游 `mingw_build.yml` 依赖自托管 ARM64 runner，本仓改用托管 x86_64 runner 交叉编译
