# Cocos4 重点功能流程

> 本文按“流程图 + 步骤说明 + 数据结构与流向 + 每步数据修改 + 排错”展开。

## 1. 引擎初始化流程（`game.init`）

## 1.1 流程图
```mermaid
sequenceDiagram
  participant U as User/App
  participant G as Game
  participant S as sys/settings
  participant I as Infrastructure
  participant D as Director
  participant P as ProjectData

  U->>G: game.init(config)
  G->>S: Base init
  G->>I: device/assetManager/screen/layers init
  G->>D: director.init + root.initialize
  G->>P: load bundles/scripts/preload assets
  G-->>U: GAME_INITED
```

## 1.2 关键注意事项
- `overrideSettings` 会在启动早期覆盖默认配置。
- `customPipeline` 开启时依赖 `cclegacy.rendering` 可用。
- `preloadBundles/preloadAssets` 异常会中断初始化 Promise。

## 1.3 详细步骤（含数据修改）
| 步骤 | 关键调用 | 输入/输出 | 主要数据结构 | 具体修改的数据内容 |
|---|---|---|---|---|
| 1 | `game.init(config)` | 输入配置，输出 Promise | `IGameConfig` | `config` 兼容字段被映射到 `overrideSettings` |
| 2 | `sys.init` + `settings.init` | 读取 settings | `Settings._settings/_override` | 配置对象加载进内存，覆盖项写入 `_override` |
| 3 | `deviceManager.init` | 画布/绑定信息 | `gfxDevice/swapchain` | 创建设备、交换链、渲染上下文 |
| 4 | `assetManager.init` | assets 配置 | `assets/files/parsed/bundles` cache | 清空缓存，设置 `server/bundleVers/projectBundles/assetsOverrideMap` |
| 5 | `director.init` | 无 | `Director._systems/_root` | 注册 `Scheduler`，创建 `Root`，发 `DirectorEvent.INIT` |
| 6 | 子系统注册 | `DirectorEvent.INIT` 事件 | `AnimationManager/TweenSystem/Physics...` | 调用 `director.registerSystem`，系统进入每帧更新集合 |
| 7 | `_loadProjectBundles` | preloadBundles | `AssetManager.bundles` | 加载并缓存 bundle 实例 |
| 8 | `_loadPreloadAssets` | preloadAssets uuid 列表 | `AssetManager.assets` | 预载资源进入资产缓存与依赖图 |
| 9 | 完成 | 触发 `GAME_INITED` | `Game._inited=true` | 启动标志置位，可进入 `run()` |

## 1.4 出错定位
- 初始化阶段失败：直接捕获 `game.init(...).catch`。
- 渲染阶段问题：检查 `SettingsCategory.RENDERING` 与设备初始化。
- 资源预载失败：检查 bundle/version/url 与网络可达性。

---

## 2. 场景加载与切换流程（`director.loadScene`）

## 2.1 流程图
```mermaid
sequenceDiagram
  participant A as App
  participant D as Director
  participant B as Bundle
  participant R as ReleaseManager
  participant N as NodeActivator

  A->>D: loadScene(sceneName)
  D->>B: bundle.loadScene(sceneName)
  B-->>D: SceneAsset/Scene
  D->>D: runSceneImmediate
  D->>R: _autoRelease(oldScene,newScene,persist)
  D->>N: scene._activate()
  D-->>A: AFTER_SCENE_LAUNCH
```

## 2.2 关键注意事项
- 同时只能有一个正在加载场景（`_loadingScene` 防重入）。
- 常驻节点会在切场景时迁移，不会销毁。
- `autoReleaseAssets` 与引用计数影响资源释放行为。

## 2.3 详细步骤（含数据修改）
| 步骤 | 关键调用 | 输入/输出 | 主要数据结构 | 具体修改的数据内容 |
|---|---|---|---|---|
| 1 | `loadScene(sceneName)` | 场景名 -> bool | `Director._loadingScene` | 置为当前 sceneName，避免并发加载 |
| 2 | `bundle.loadScene` | 场景名 -> `Scene` | `AssetManager.bundles` | 从 bundle 读取 scene 资源 |
| 3 | `runSceneImmediate` | `Scene` | `Scene`, `Node` | `scene._load()` 展开 prefab、更新节点 scene 归属 |
| 4 | 迁移常驻节点 | persist list | `Director._persistRootNodes` | 节点重挂到新场景，处理同 uuid 节点替换 |
| 5 | 销毁旧场景 | oldScene | `CCObject defer queue` | oldScene destroy，`CCObject._deferredDestroy()` 执行销毁 |
| 6 | 自动释放 | `_autoRelease` | `assets`, `dependUtil` | 旧场景依赖 `decRef`；常驻依赖转移到新场景 `persistDeps` |
| 7 | 激活新场景 | `scene._activate()` | `Node.activeInHierarchy` | 递归激活节点与组件，触发生命周期 |
| 8 | 收尾 | 发事件回调 | `Director._scene` | `_scene` 指向新场景，`_loadingScene` 清空 |

## 2.4 出错定位
- `warnID(1208)`：有场景正在加载。
- `errorID(1209)`：场景不在构建配置或 bundle 未包含。
- 激活异常：检查组件 `onEnable` 中是否触发失活/销毁。

---

## 3. 资源加载主流程（`assetManager.loadAny`）

## 3.1 流程图
```mermaid
flowchart TD
  A[loadAny(requests,opts)] --> B[Task.create]
  B --> C[preprocess]
  C --> D[transformPipeline: parse/replace/combine]
  D --> E[load pipe]
  E --> F[packManager.load]
  F --> G[parser.parse]
  G --> H[deserializeAsset]
  H --> I[dependMap/nativeDependMap]
  I --> J[cache + callbacks]
```

## 3.2 关键注意事项
- 保留关键字不能放入自定义 options（`uuid/url/path/scene/ext...`）。
- `loadRemote` URL 无后缀必须显式传 `ext`。
- `force` 模式下可忽略部分错误继续流转，但会增加排障难度。

## 3.3 详细步骤（含数据修改）
| 步骤 | 关键调用 | 输入/输出 | 主要数据结构 | 具体修改的数据内容 |
|---|---|---|---|---|
| 1 | `loadAny` | requests/options -> Task | `Task` | `opts.preset` 默认 `default`，创建 Task |
| 2 | `preprocess` | Task.input -> source/output | `Task.options` | 拆分 subOptions/leftOptions；设置 `task.source` |
| 3 | `url-transformer.parse` | IRequest -> RequestItem[] | `RequestItem` | 填充 `uuid/url/ext/config/info/isNative/options` |
| 4 | `replaceOverrideAsset` | RequestItem[] | `assetsOverrideMap` | 若有替换映射，改写 `overrideUuid/config/info/ext` |
| 5 | `combine` | RequestItem[] -> URL | `item.url` | 依据 `base + uuid + ver + ext` 生成最终 URL |
| 6 | `packManager.load` | RequestItem -> file | `files` cache | 下载/读取文件，写 `item.file` |
| 7 | `parser.parse` | file/ext -> asset/content | `parsed` cache | 解析为 Asset 或原生资源对象 |
| 8 | `loadDepends` | asset -> depends | `__exclude__`, `progress.total` | 依赖去重、扩展总任务数，递归子任务 |
| 9 | `deserializeAsset` | json -> Asset | `dependMap/nativeDependMap` | 写依赖关系、设置 `_uuid` |
|10 | 缓存与回调 | asset -> output | `assets` cache | `cache(uuid, asset)`，触发 progress/complete |

## 3.4 出错定位
- URL 组装错：看 `RequestItem.ext/config.base/info.ver`。
- 解析失败：定位 `parser.register` 对应扩展处理器。
- 依赖环：检查 `checkCircleReference` 与 `__exclude__`。
- 资源替换错：检查 `assetsOverrideMap` 的 uuid 映射。

---

## 4. Component 激活与生命周期流程（重点）

## 4.1 流程图
```mermaid
sequenceDiagram
  participant N as Node.active=true
  participant A as NodeActivator
  participant C as ComponentScheduler
  participant X as Component

  N->>A: activateNode(node,true)
  A->>X: __preload
  A->>X: onLoad
  A->>C: enableComp
  C->>X: onEnable
  C->>X: start(once)
  C->>X: update(per frame)
  C->>X: lateUpdate(per frame)
```

## 4.2 关键注意事项
- `executionOrder` 只影响 `onLoad/onEnable/start/update/lateUpdate`。
- `onDisable/onDestroy` 不受该顺序影响。
- 运行中新增组件进入 `_deferredComps`，可能下一阶段才开始 `start`。

## 4.3 详细步骤（含数据修改）
| 步骤 | 关键调用 | 输入/输出 | 主要数据结构 | 具体修改的数据内容 |
|---|---|---|---|---|
| 1 | `node.active = true` | 节点状态切换 | `Node._active` | 激活标志置 true，触发 NodeActivator |
| 2 | `activateNode` | node -> 递归任务 | `ActivateTask` | 创建 preload/onLoad/onEnable invoker |
| 3 | `activateComp` | component | `CCObjectFlags` | 设置 `IsPreloadStarted/IsOnLoadStarted/IsOnLoadCalled` |
| 4 | `enableComp` | component | `IsOnEnableCalled` | 调用 `onEnable`，恢复 scheduler target |
| 5 | `_scheduleImmediate` | component | invokers | 依据是否实现 `start/update/lateUpdate` 加入队列 |
| 6 | `startPhase` | 每帧 | `IsStartCalled` | 首次调用 `start` 后打标记 |
| 7 | `updatePhase/lateUpdatePhase` | 每帧 dt | invoker arrays | 依执行顺序稳定调用 update/lateUpdate |
| 8 | `disableComp` | 停用路径 | invokers + flags | 调用 `onDisable`，移除调度并清 `IsOnEnableCalled` |
| 9 | `destroyComp` | 销毁路径 | component refs | 保证 `onDisable` 后执行 `onDestroy` |

## 4.4 出错定位
- 生命周期未触发：先看 `node.activeInHierarchy` 和 `component.enabled`。
- 顺序异常：检查 `@executionOrder` 与同节点组件添加时机。
- 重复组件问题：检查 `@disallowMultiple`。
- 依赖组件缺失：检查 `@requireComponent` 与 `Node.addComponent` 分支。

---

## 5. 本地存储流程（补充）

## 5.1 读写流程图
```mermaid
flowchart LR
  A[localStorageSetItem] --> B[REPLACE INTO data]
  C[localStorageGetItem] --> D[SELECT value WHERE key=?]
  E[localStorageRemoveItem] --> F[DELETE WHERE key=?]
  G[localStorageClear] --> H[DELETE FROM data]
```

## 5.2 出错定位
- 初始化失败：检查 sqlite open 路径与权限。
- key 遍历慢：`localStorageGetKey(index)` 当前为线性迭代。

---

## 6. 总结
- 最关键四条链路：`init`、`loadScene`、`loadAny`、`component lifecycle`。
- 排障优先级建议：
  1. 看事件点（Game/Director）
  2. 看数据结构是否按步骤写入
  3. 看资源依赖图与引用计数
  4. 最后看平台后端/绑定层
