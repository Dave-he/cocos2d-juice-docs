# Cocos4 深度分析总览

## 1. 分析范围与边界
- 代码范围：`/Users/hyx/codespace/cocos-engine/cocos4`
- 目标：按“数据关系模型 / 功能模块划分 / 业务系统架构 / 重点功能流程”输出可落地技术文档。
- 关键边界：`cocos4` 是实时引擎，不是典型后端业务系统。
  - 存在的持久化 SQL 模型：原生本地存储 SQLite（`native/cocos/storage/local-storage/LocalStorage.cpp`）。
  - 主体“数据关系”是运行时对象图与资源管线 DTO，而非业务数据库多表模型。

## 2. 文档清单
- 概要技术文档：`/Users/hyx/codespace/cocos-engine/docs/cocos4_技术概要.md`
- 数据关系模型：`/Users/hyx/codespace/cocos-engine/docs/cocos4_数据关系模型.md`
- 功能模块划分：`/Users/hyx/codespace/cocos-engine/docs/cocos4_功能模块划分.md`
- 业务系统架构：`/Users/hyx/codespace/cocos-engine/docs/cocos4_业务系统架构.md`
- 重点功能流程：`/Users/hyx/codespace/cocos-engine/docs/cocos4_重点功能流程.md`

## 3. 快速结论
- 引擎主链路：`game.init -> director.init -> root.frameMove -> director.tick`。
- 资源主链路：`assetManager.loadAny -> preprocess -> url transform -> fetch/load -> parser/deserialize -> dependUtil/releaseManager`。
- 场景主链路：`director.loadScene -> bundle.loadScene -> runSceneImmediate -> Scene._load/_activate -> NodeActivator + ComponentScheduler`。
- 核心可观测点：`Profiler`（FPS/DrawCall/FrameTime/Logic/Physics/Render/Present/GFX内存）、`debug.ts`（`log/warn/error/errorID`）、`EngineErrorMap.md`（错误码定位）。

## 4. 使用与测试入口
### 4.1 使用（开发）
- 安装依赖：
  - 在 `cocos4` 目录：`npm install`
- 构建：
  - `npm run build`
- 常见脚本：
  - `npm run build:dev`
  - `npm run build:min`

### 4.2 测试
- TS 测试：
  - `npm test`（等价 `tsc --noEmit && jest`）
  - 测试目录：`cocos4/tests/*`
- Native 单测：
  - 目录：`cocos4/native/tests/unit-test`
  - 典型执行：
    - `mkdir build && cd build && cmake .. && make && ./src/CocosTest`
- Native 模块测试脚本：
  - mac/iOS：`cocos4/native/tests/module-tests/run-test-mac.sh`
  - Windows/Android/OHOS：`cocos4/native/tests/module-tests/run-test-windows.sh`

## 5. 证据索引（核心源码）
- 启动与主循环：
  - `cocos/game/game.ts`
  - `cocos/game/director.ts`
  - `cocos/root.ts`
- 组件系统：
  - `cocos/scene-graph/component.ts`
  - `cocos/scene-graph/component-scheduler.ts`
  - `cocos/scene-graph/node-activator.ts`
  - `cocos/core/data/decorators/component.ts`
- 资源系统：
  - `cocos/asset/asset-manager/*.ts`
- 序列化与依赖：
  - `cocos/serialization/deserialize.ts`
  - `cocos/serialization/ccon.ts`
  - `cocos/asset/asset-manager/deserialize.ts`
  - `cocos/asset/asset-manager/depend-util.ts`
- SQL 本地存储：
  - `native/cocos/storage/local-storage/LocalStorage.cpp`
