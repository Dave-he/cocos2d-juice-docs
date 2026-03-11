# cocos2d/cocos2d-x vs cocos/cocos4 对比报告（含使用与测试）

更新时间：2026-03-11（Asia/Shanghai）

## 1. 一句话结论

- 如果你维护的是既有 C++ 2D 项目、追求稳定维护成本，优先看 `cocos2d-x`（v4）。
- 如果你要做新项目，尤其需要 3D、现代渲染管线和 TypeScript 工作流，优先看 `cocos4`。

## 2. 核心对比

| 维度 | cocos2d/cocos2d-x | cocos/cocos4 |
| --- | --- | --- |
| 定位 | 经典 C++ 跨平台 2D 引擎 | 新一代 COCOS 4 引擎（引擎与编辑器能力逐步解耦） |
| 主要语言 | C++（支持 Lua/JS 绑定） | C++ + TypeScript（用户层 API 以 TS 为主） |
| 图形后端 | OpenGL ES/OpenGL/Metal（v4 README） | Vulkan（Win/Android）+ Metal（macOS/iOS）+ WebGL（Web） |
| 渲染能力 | 以 2D 工作流为主 | 3D/PBR/可定制渲染管线能力更强 |
| 工具链 | `setup.py` + `cocos` 命令 + CMake | Node/npm 构建链 + Cocos Creator 定制引擎工作流 |
| 项目活跃度（近期） | 默认分支 `v4`，最近提交较早（2024-11） | 默认分支 `v4.0.0`，近期持续更新（2026-03） |
| 发布节奏（近期） | 最新正式大版本仍是 `cocos2d-x-4.0` | 近期持续 alpha 发布（如 `4.0.0-alpha.7`） |
| 适配建议 | 老项目延续、纯 C++ 2D 优先 | 新项目、TS 工作流、3D/多平台一致渲染优先 |

补充：`cocos2d-x` README 已明确建议新用户优先考虑 Cocos Creator/新一代路线。

## 3. cocos2d-x：如何使用

以下步骤基于官方 `v4` 分支文档。

### 3.1 环境准备

```bash
git clone https://github.com/cocos2d/cocos2d-x.git
cd cocos2d-x
python download-deps.py
git submodule update --init
./setup.py
# 按 setup.py 输出，source 对应环境变量脚本
source <setup.py 生成的环境脚本>
```

说明：官方 README 中构建工具链包含 Python 2.7（非 Python 3）、CMake、各平台 SDK（Xcode/VS/NDK 等）。

### 3.2 新建并运行项目（C++）

```bash
cocos new MyGame -p com.example.mygame -l cpp -d /path/to/projects
cd /path/to/projects/MyGame
mkdir build && cd build
cocos run --proj-dir .. -p [mac|win32|android|linux|ios]
```

## 4. cocos2d-x：如何测试

官方推荐通过 `cpp-tests` 做功能回归验证。

### 4.1 快速跑官方测试

```bash
cd cocos2d-x
mkdir build && cd build
cocos run --proj-dir .. -p [mac|win32|android|linux|ios]
```

### 4.2 CMake 方式（按平台生成工程）

```bash
cd cocos2d-x
mkdir linux-build && cd linux-build
cmake ..
cmake --build .
```

说明：`tests/cpp-tests/CMakeLists.txt` 中测试目标为 `cpp-tests`，可在生成工程后按平台执行该目标。

## 5. cocos4：如何使用

以下步骤基于 `v4.0.0` 分支 README 与仓库脚本。

### 5.1 环境准备

```bash
git clone https://github.com/cocos/cocos4.git
cd cocos4
npm install
```

说明：
- README 提示 Node.js `>= 9.11.2`，仓库 `.nvmrc` 当前为 `18.17.0`，实操建议对齐 `.nvmrc`。
- 引擎外部构建命令为 `npm run build`。

### 5.2 构建

```bash
npm run build
```

可用于：
- 作为独立引擎开发构建
- 或接入 Cocos Creator 的“自定义引擎”工作流

## 6. cocos4：如何测试

### 6.1 单元测试（TS + Jest）

`package.json` 的 `test` 脚本为：`tsc --noEmit && jest`

```bash
npm test
```

### 6.2 声明文件测试

```bash
npm run test:dts
```

### 6.3 场景级回归

官方 README 指向以下仓库做模块级/场景级验证：
- `cocos/cocos-test-projects`
- `cocos/cocos-example-projects`

## 7. 选型建议（工程视角）

1. 你有大量既有 `cocos2d-x` C++ 代码和工具链沉淀：先继续 `cocos2d-x`，并把迁移评估单独立项。
2. 你是新项目，且需要现代 3D 渲染能力 + TypeScript 生态：优先 `cocos4`。
3. 你重视“发布稳定性”：`cocos2d-x` 更稳，但演进慢；`cocos4` 迭代快，需接受 alpha 阶段变化。

## 8. 参考来源

- https://github.com/cocos2d/cocos2d-x
- https://raw.githubusercontent.com/cocos2d/cocos2d-x/v4/README.md
- https://raw.githubusercontent.com/cocos2d/cocos2d-x/v4/cmake/README.md
- https://raw.githubusercontent.com/cocos2d/cocos2d-x/v4/tests/cpp-tests/CMakeLists.txt
- https://github.com/cocos/cocos4
- https://raw.githubusercontent.com/cocos/cocos4/v4.0.0/README.md
- https://raw.githubusercontent.com/cocos/cocos4/v4.0.0/README.zh-CN.md
- https://github.com/cocos/cocos4/releases/latest
