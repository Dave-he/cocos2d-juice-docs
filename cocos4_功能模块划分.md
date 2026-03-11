# Cocos4 功能模块划分

## 1. 外部依赖全扫描（满足你要求第 1 点）

## 1.1 JavaScript/TypeScript 依赖（`cocos4/package.json`）

### 运行时依赖（6）
- `@babel/plugin-proposal-class-properties`
- `@cocos/box2d`
- `@cocos/cannon`
- `@cocos/ccbuild`
- `@cocos/dragonbones-js`
- `@types/jest`

### 开发依赖（40，完整名单）
- `@babel/core`
- `@babel/plugin-proposal-export-default-from`
- `@babel/preset-env`
- `@cocos/babel-preset-cc`
- `@types/fs-extra`
- `@types/yargs`
- `@typescript-eslint/eslint-plugin`
- `@typescript-eslint/parser`
- `async`
- `axios`
- `babelify`
- `browserify`
- `chalk`
- `del`
- `eslint`
- `eslint-config-airbnb-base`
- `eslint-plugin-import`
- `fs`
- `fs-extra`
- `ftp`
- `gulp`
- `gulp-rename`
- `gulp-uglify`
- `jest`
- `jest-environment-jsdom`
- `jest-extended`
- `jest-matcher-deep-close-to`
- `node-fetch`
- `pngjs`
- `progress`
- `tar`
- `tmp`
- `tree-kill`
- `ts-jest`
- `tslib`
- `typescript`
- `vinyl-buffer`
- `vinyl-source-stream`
- `which`
- `yargs`

### 传递依赖规模
- `package-lock.json` 中 `packages` 数量：**1547**（完整传递依赖集合）

## 1.2 Native 工程依赖（`cocos4/native/package.json`）
- dependencies（1）：`@types/node`
- devDependencies（8）：`gulp`, `@types/fs-extra`, `async`, `del`, `fs-extra`, `tmp`, `yargs`, `which`

## 1.3 Native 三方库与外部仓
- `native/external-config.json` 指向：`cocos/cocos-engine-external@v4.0.0-3`
- `native/CMakeLists.txt` 要求 `native/external/CMakeLists.txt` 存在；若缺失会报错并提示下载 external。
- 该仓原生代码中可见特性开关：`USE_AUDIO`, `USE_SPINE`, `USE_DRAGONBONES`, `USE_PHYSICS_PHYSX`, `USE_BOX2D_JSB`, `USE_WEBP`, `USE_XR` 等。
- `native/vendor/google/*`：Google Play Games / Billing 相关接入代码。

## 1.4 平台后端依赖
- 图形后端选择（CMake 逻辑）：
  - Android/Windows/OHOS：优先 GLES3（可配置 Vulkan）
  - macOS/iOS：Metal
  - Web：WebGL/WebGL2/WebGPU（TS 模块侧）

---

## 2. 模块划分与职责

## 2.1 一级模块图
```mermaid
flowchart LR
  A[game] --> B[director]
  B --> C[scene-graph]
  B --> D[root/rendering/gfx]
  B --> E[asset-manager]
  E --> F[serialization]
  B --> G[physics/animation/tween]
  B --> H[input/ui]
  I[exports/*] --> A
  I --> C
  I --> D
  I --> E
  I --> G
```

## 2.2 Feature -> Module 裁剪
- `cc.config.json` 中 `features` 数量：55。
- 典型 feature：
  - `base`, `2d`, `3d`, `ui`, `audio`, `physics-*`, `tween`, `xr`, `terrain`, `spine-*`, `dragon-bones`。
- 对外生效方式：feature 选择对应 `exports/*` 模块，最终聚合到 `cc` 模块。

## 2.3 模块全量扫描（目录级）
### TS 侧（`cocos/*`）
- `game`, `scene-graph`, `asset`, `serialization`, `rendering`, `render-scene`, `gfx`, `core`, `input`
- `2d`, `3d`, `ui`, `audio`, `video`, `physics`, `physics-2d`, `animation`, `tween`
- `particle`, `particle-2d`, `terrain`, `tiledmap`, `spine`, `dragon-bones`, `xr`, `gi`
- `native-binding`, `primitive`, `sorting`, `web-view`, `webgpu`, `profiler`, `misc`

### Native 侧（`native/cocos/*`）
- `engine`, `main`, `application`, `base`, `core`, `platform`, `bindings`, `renderer`, `scene`
- `2d`, `3d`, `ui`, `audio`, `physics`, `network`, `storage`, `math`, `primitive`, `profiler`
- `gi`, `xr`, `plugins`, `editor-support`

---

## 3. 模块交互关系（满足你要求第 2 点）

## 3.1 启动期交互
```mermaid
sequenceDiagram
  participant App as game.init
  participant Sys as sys/settings
  participant Infra as device/assetManager/layers
  participant Sub as director + subsystems
  participant Proj as bundles/assets/scripts

  App->>Sys: Base init
  App->>Infra: Infrastructure init
  App->>Sub: director.init + builtin assets
  App->>Proj: preloadBundles/preloadAssets
  Proj-->>App: GAME_INITED
```

## 3.2 帧循环交互
```mermaid
sequenceDiagram
  participant G as game._updateCallback
  participant D as director.tick
  participant C as ComponentScheduler
  participant S as Systems
  participant R as root.frameMove

  G->>D: tick(dt)
  D->>C: start/update/lateUpdate
  D->>S: update/postUpdate
  D->>R: frameMove(dt)
  R-->>D: render finished
```

## 3.3 资源加载交互
`AssetManager.loadAny`：
- `preprocess`（拆分选项 + transform）
- `url-transformer`（uuid/path/scene/url -> RequestItem）
- `fetch/load`（下载、解析、递归依赖）
- `parser + deserialize`（生成 Asset）
- `dependUtil/releaseManager`（依赖图与回收）

---

## 4. API / RPC 对外接口说明（满足你要求第 3 点）

## 4.1 TS 对外 API（公开模块）
- 公开入口：`exports/*`
- 聚合入口：模块 `cc`
- 典型 API 域：
  - 生命周期与场景：`game`, `director`, `Scene`, `Node`, `Component`
  - 资源：`assetManager`, `Asset`, `Bundle`, `Prefab`, `SceneAsset`
  - 渲染：`rendering`, `gfx`, `Camera`, `Material`
  - 物理：`PhysicsSystem`, `PhysicsSystem2D`
  - UI/输入：`view`, `input`, `NodeEventType`

## 4.2 Native 绑定接口
- `cocos/native-binding/index.ts` 导出 `native` 对象（替代全局 `jsb`）
- 典型接口：
  - `native.reflection`（Java/ObjC/ArkTS 反射桥）
  - `native.bridge` / `native.jsbBridgeWrapper`（事件双向桥）
  - `native.fileUtils`, `native.zipUtils`, `native.AssetsManager`

## 4.3 RPC 说明
- **本仓无 HTTP/gRPC 风格服务端 RPC。**
- 若把“跨边界调用”视为 RPC，则主要是：
  - TS <-> Native JSB Bridge
  - 资源远程下载（`assetManager.loadRemote`）

---

## 5. 功能 -> 实现类映射（满足你要求第 4 点）

| 功能域 | 核心实现类 | 作用 |
|---|---|---|
| 引擎启动 | `Game` | 分阶段初始化（Base/Infrastructure/Subsystem/Project） |
| 导演循环 | `Director` | 场景管理、系统调度、每帧主循环 |
| 渲染根 | `Root` | 窗口/场景/相机管理，渲染提交流程 |
| 场景对象 | `Scene`, `Node` | 层级结构、激活态、组件容器 |
| 组件基类 | `Component` | 生命周期定义、启停状态控制 |
| 组件激活 | `NodeActivator` | 递归激活/反激活节点与组件 |
| 生命周期调度 | `ComponentScheduler` | `start/update/lateUpdate` 调度与排序 |
| 资源管理 | `AssetManager` | 统一加载/预加载/远程加载/释放 |
| 资源请求实体 | `RequestItem`, `Task` | 管线请求实体与执行上下文 |
| 资源配置 | `Config`, `IAssetInfo` | bundle 配置、资源索引与版本信息 |
| 资源管线 | `Pipeline`, `preprocess/fetch/load` | 分阶段处理任务 |
| URL 转换 | `url-transformer.parse/combine` | 请求解析与最终 URL 生成 |
| 依赖建模 | `deserializeAsset`, `DependUtil` | 依赖提取、依赖缓存 |
| 资源回收 | `ReleaseManager` | 引用计数、场景切换自动释放 |
| 序列化 | `deserialize`, `Details`, `CCON` | JSON/CCON -> 运行时对象 |
| 物理 3D | `PhysicsSystem` | 3D 物理世界、查询、步进 |
| 物理 2D | `PhysicsSystem2D` | 2D 物理步进与查询 |
| 动画 | `AnimationManager` | 动画状态更新与延迟事件 |
| Tween | `TweenSystem`, `ActionManager` | 缓动系统调度 |
| 骨骼(DragonBones) | `ArmatureSystem` | 骨骼动画统一更新 |
| 骨骼(Spine) | `SkeletonSystem` | Spine 动画统一更新 |
| UI 视图 | `View` | 分辨率策略、可视区域适配 |
| 性能监控 | `Profiler` | FPS/DrawCall/FrameTime 等统计 |
| 日志诊断 | `debug.ts` | `log/warn/error/assert/errorID` |
| 本地存储 | `LocalStorage.cpp` | SQLite key-value 持久化 |

---

## 6. 重点分析 Component（满足你要求第 4 点“重点分析 component”）

## 6.1 元数据规则
- 定义位置：`cocos/core/data/decorators/component.ts`
- 关键装饰器：
  - `@requireComponent`：自动补齐依赖组件
  - `@executionOrder`：控制 `onLoad/onEnable/start/update/lateUpdate` 顺序
  - `@disallowMultiple`：同节点禁止重复组件

## 6.2 添加组件时的约束执行
`Node.addComponent()` 中的关键检查：
1. 类型必须继承 `Component`
2. `disallowMultiple` 校验
3. 自动注入 `requireComponent`
4. 组件挂载后若节点激活，立即走 `NodeActivator.activateComp`

## 6.3 生命周期调度机制
- `NodeActivator` 负责：
  - `__preload` -> `onLoad` -> `onEnable` 启动序
  - 递归激活节点树
- `ComponentScheduler` 负责：
  - `startInvoker`（一次）
  - `updateInvoker`（每帧）
  - `lateUpdateInvoker`（每帧）
  - 基于 `_executionOrder` + `_id` 的稳定排序

## 6.4 关键注意事项
- `onDisable/onDestroy` 不受 `executionOrder` 影响。
- 在 `onEnable` 中若导致节点失活，会中断后续 enable 路径。
- 运行时增删组件会影响本帧/下帧调度队列（`_deferredComps`）。

---

## 7. 模块设计结论
- Cocos4 模块边界清晰：启动调度、场景组件、资源序列化、渲染物理、平台绑定分层明确。
- 对外接口本质是“引擎 SDK + Native Bridge”，而非后端 RPC 服务。
- `Component` 是跨模块协作枢纽，任何复杂行为（加载、场景切换、渲染）最终都落到其调度时序与节点激活语义上。
