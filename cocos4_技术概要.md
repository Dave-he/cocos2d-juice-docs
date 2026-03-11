# Cocos4 概要技术文档

## 1. 项目定位
Cocos4 是“TypeScript + Native(C++)”混合实现的实时游戏引擎：
- 上层：TypeScript 提供开发者 API、场景系统、资源系统、组件系统。
- 下层：Native 提供平台抽象、渲染后端、绑定层、系统能力。
- 目标：跨平台实时渲染与交互，不是传统 Web 服务端架构。

## 2. 技术栈与代码版图

### 2.1 语言与运行时
- TypeScript（核心 API 与逻辑框架）
- C++17（Native runtime）
- Node.js（构建与测试工具链）

### 2.2 顶层目录职责
- `cocos/`：TS 引擎核心（game/scene-graph/asset/rendering/physics 等）
- `native/cocos/`：C++ 原生实现（renderer/platform/bindings/storage 等）
- `exports/`：对用户公开的模块入口
- `cc.config.json`：Feature -> module 裁剪配置
- `tests/`：TS 单测
- `native/tests/`：Native 单测与模块测试

### 2.3 核心子系统（TS）
- 启动与生命周期：`cocos/game/game.ts`
- 导演与帧调度：`cocos/game/director.ts`
- 渲染根节点与帧渲染：`cocos/root.ts`
- 场景图与组件：`cocos/scene-graph/*`
- 资源系统：`cocos/asset/asset-manager/*`
- 序列化：`cocos/serialization/*`
- 监控与日志：`cocos/profiler/profiler.ts`, `cocos/core/platform/debug.ts`

## 3. 启动链路总览

```mermaid
flowchart TD
    A[game.init(config)] --> B[Base: sys/settings/log]
    B --> C[Infrastructure: macro/screen/device/assetManager]
    C --> D[Subsystem: rendering/physics/animation/tween]
    D --> E[Project: preloadBundles + preloadAssets + scripts]
    E --> F[Game.EVENT_GAME_INITED]
    F --> G[game.run/onStart]
    G --> H[director.tick per frame]
```

启动阶段与关键调用点：
1. Base：`sys.init()`、`settings.init()`
2. Infrastructure：`deviceManager.init()`、`assetManager.init()`、`builtinResMgr.init()`
3. Subsystem：`director.init()`、渲染管线初始化、`builtinResMgr.loadBuiltinAssets()`
4. Project：`_loadProjectBundles()`、`_loadPreloadAssets()`、启动场景准备
5. Runtime：`director.tick(dt)` 驱动每帧

## 4. 每帧主循环（Frame Loop）

`director.tick(dt)` 的固定顺序：
1. `BEGIN_FRAME`
2. 输入分发：`input._frameDispatchEvents()`
3. 逻辑更新（未暂停时）：
   - `BEFORE_UPDATE`
   - `ComponentScheduler.startPhase()`
   - `ComponentScheduler.updatePhase(dt)`
   - 各系统 `System.update(dt)`
   - `ComponentScheduler.lateUpdatePhase(dt)`
   - `AFTER_UPDATE`
   - `CCObject._deferredDestroy()`
   - 各系统 `System.postUpdate(dt)`
4. 渲染：
   - `BEFORE_DRAW`
   - `root.frameMove(dt)`
   - `AFTER_DRAW`
5. 结束：`END_FRAME`

## 5. 运行时关键数据结构
- Scene Graph：`Scene -> Node[] -> Component[]`
- 资源缓存：`assets/files/parsed/bundles`（`Cache`）
- 依赖图：`dependMap: WeakMap<Asset, IDependProp[]>`
- 原生依赖标记：`nativeDependMap: WeakSet<Asset>`
- 任务模型：`Task(input/output/options/progress)`

## 6. 使用方式（开发与集成）

### 6.1 本地开发
- 安装：`npm install`
- 构建：`npm run build`
- 开发构建：`npm run build:dev`
- 清理：`npm run clear`

### 6.2 Feature 裁剪
- 通过 `cc.config.json` 的 `features` 选择模块集合（如 `2d`、`3d`、`physics-*`、`audio`、`xr`）。
- 公开 API 由 `exports/*` 决定，模块 `cc` 是聚合导出。

### 6.3 Native 侧说明
- `native/CMakeLists.txt` 负责功能开关（`USE_AUDIO`、`USE_SPINE`、`USE_PHYSICS_PHYSX` 等）与平台后端（Vulkan/Metal/GLES）。
- 原生第三方库由 `native/external-config.json` 指向 `cocos-engine-external` 仓库。

## 7. 测试方式

### 7.1 TS 测试
- 命令：`npm test`
- 覆盖：`tests/animation`、`tests/asset-manager`、`tests/scene-graph`、`tests/physics*` 等。

### 7.2 Native 测试
- 单元测试：`native/tests/unit-test`
  - `mkdir build && cd build && cmake .. && make && ./src/CocosTest`
- 模块测试：`native/tests/module-tests`
  - mac/iOS：`run-test-mac.sh`
  - win/android/ohos：`run-test-windows.sh`

## 8. 结论
- Cocos4 的“业务主线”是“初始化 -> 帧循环 -> 资源与场景调度 -> 渲染提交”。
- 文档中的“数据关系模型”应重点看运行时数据图与资源 DTO，而不是后端多表数据库。
- 深入细节请继续阅读同目录下四份专题文档。
