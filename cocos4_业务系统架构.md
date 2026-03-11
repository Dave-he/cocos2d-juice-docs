# Cocos4 业务系统架构

> 这里的“业务系统”对应引擎 runtime 业务：启动、资源、场景、帧循环、渲染与事件，不是后端 HTTP 服务。

## 1. 架构图与功能作用（满足你要求第 1 点）

```mermaid
flowchart TB
  subgraph APP[应用脚本层]
    A1[Gameplay Scripts]
    A2[Custom Components]
  end

  subgraph ENGINE[引擎核心层]
    B1[Game/Director]
    B2[Scene Graph + Component]
    B3[AssetManager + Serialization]
    B4[Physics + Animation + Tween]
  end

  subgraph RENDER[渲染执行层]
    C1[Root]
    C2[Render Pipeline]
    C3[GFX Device]
  end

  subgraph PLATFORM[平台层]
    D1[PAL: system/screen/input/audio]
    D2[Native Bindings(JSB)]
    D3[OS/Browser]
  end

  APP --> ENGINE
  ENGINE --> RENDER
  RENDER --> PLATFORM
  PLATFORM --> RENDER
```

### 分层功能
- 应用脚本层：业务玩法逻辑、脚本组件。
- 引擎核心层：生命周期、场景组件、资源依赖、系统调度。
- 渲染执行层：相机采集、批处理、渲染管线提交与 present。
- 平台层：输入/屏幕/系统事件、平台桥接、图形 API。

---

## 2. 系统核心流程（满足你要求第 2 点）

## 2.1 启动流程
1. `game.init(config)` 分四阶段：
   - Base：`sys/settings/log`
   - Infrastructure：`device/assetManager/screen/layers`
   - Subsystem：`director/rendering/physics/animation`
   - Project：`bundle/script/preload asset`
2. `Game.EVENT_GAME_INITED` 后进入可运行态。
3. `game.run()` 或 `onStart` 开始主循环。

## 2.2 帧循环流程
1. `game._updateCallback` 计算 dt。
2. `director.tick(dt)`：
   - 组件 start/update/lateUpdate
   - 系统 update/postUpdate
   - `root.frameMove(dt)` 执行渲染
3. 一帧结束发出 `DirectorEvent.END_FRAME`。

## 2.3 场景切换流程
1. `director.loadScene(sceneName)` 查找 bundle。
2. `bundle.loadScene` 异步加载 `SceneAsset`。
3. `runSceneImmediate`：
   - `scene._load()`
   - 常驻节点迁移
   - 旧场景 destroy + auto release
   - `scene._activate()`

---

## 3. 数据引擎 / 计算引擎 / 业务事件（满足你要求第 3 点）

## 3.1 数据引擎（资源与对象）
- 请求模型：`IRequest -> RequestItem -> Task`
- 资源索引：`Config` (`IAssetInfo/ISceneInfo/IAddressableInfo`)
- 反序列化：`deserialize + Details + CCON`
- 依赖图：`dependMap/nativeDependMap`
- 回收：`ReleaseManager`

## 3.2 计算引擎（每帧）
- 组件调度：`ComponentScheduler`
- 节点激活：`NodeActivator`
- 系统更新：`System.update/postUpdate`
- 渲染提交：`Root._frameMoveProcess/_frameMoveEnd`

## 3.3 业务事件引擎
- `Game` 事件：初始化阶段、前后台、暂停恢复、关闭。
- `DirectorEvent`：场景加载、更新、渲染、帧开始结束。
- `NodeEventType`：输入、变换、层级、组件、销毁。
- `PipelineEventType`：渲染帧/相机阶段事件。

---

## 4. 业务关注指标与系统监控（满足你要求第 4 点）

## 4.1 核心指标
`Profiler` 默认可观测：
- `fps`
- `draws`（Draw Call）
- `frame`（Frame time）
- `instances`
- `tricount`
- `logic`（逻辑耗时）
- `physics`
- `render`
- `present`
- `textureMemory`
- `bufferMemory`

## 4.2 监控采集点
- 逻辑与物理耗时：`DirectorEvent.BEFORE/AFTER_UPDATE`, `BEFORE/AFTER_PHYSICS`
- 渲染耗时：`BEFORE_DRAW`, `AFTER_RENDER`, `AFTER_DRAW`
- GPU/渲染统计：`Device.numDrawCalls/numInstances/numTris/memoryStatus`

## 4.3 建议告警阈值（项目级）
- 帧时间 > 16.6ms（60FPS预算）持续 N 秒
- DrawCall 突增（较基线 +30%）
- texture/buffer memory 持续增长且不回落
- 场景切换后资源未回收（引用计数异常）

---

## 5. 日志与排错（满足你要求第 5 点）

## 5.1 日志体系
- 入口：`debug.ts`
- 级别：`DebugMode.NONE/VERBOSE/INFO/WARN/ERROR/...`
- API：`log/warn/error/debug/assert`
- 错误码：`logID/warnID/errorID/assertID`
- 错误映射：`EngineErrorMap.md`

## 5.2 常见排错路径

### 场景加载失败
1. 看 `director.loadScene` 报错（如 `1208/1209`）
2. 确认目标 scene 是否在 bundle 构建配置中
3. 检查 bundle 是否先加载成功

### 资源加载失败
1. 查看 `assetManager.loadAny/loadRemote` 回调 err
2. 检查 `RequestItem.ext` 与资源实际后缀是否一致
3. 检查 redirect bundle 是否已加载
4. 检查 parser/downloader 自定义 handler

### 组件生命周期异常
1. 校验 `@requireComponent` 自动注入是否生效
2. 校验节点 `activeInHierarchy`
3. 校验 `executionOrder` 与 `start/update` 实际顺序
4. 检查 `onEnable` 中是否触发失活/销毁

### 渲染性能异常
1. 打开 `Profiler.showStats()`
2. 观察 `draws/triangles/render/present`
3. 检查 UI 合批、动态图集、材质切换频率
4. 定位场景内高频更新节点与组件

## 5.3 推荐最小排障脚本（团队规范）
- 每个关键流程埋点：`BEFORE_UPDATE`, `AFTER_UPDATE`, `BEFORE_DRAW`, `AFTER_RENDER`
- 错误统一输出 `errorID + 关键上下文（scene/bundle/uuid/ext）`
- 故障复盘模板：触发版本、平台、场景、资源uuid、事件序列、指标截图

---

## 6. 架构结论
- Cocos4 的核心架构是“事件驱动 + 帧循环 + 资源依赖图 + 渲染提交”。
- 任何复杂问题都可归并到四条链路：
  1. 初始化链路
  2. 场景切换链路
  3. 资源加载链路
  4. 组件生命周期链路
- 实战上建议把监控与日志直接挂在 `DirectorEvent`/`AssetManager` 关键点，实现低侵入定位。
