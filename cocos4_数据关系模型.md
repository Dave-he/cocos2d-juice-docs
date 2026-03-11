# Cocos4 数据关系模型

## 0. 说明
你提出的“表、字段、SQL、索引、分表”属于后端数据库建模范畴。对 `cocos4` 源码实查后结论是：
- **真实 SQL 持久化模型仅 1 张表**：`native/cocos/storage/local-storage/LocalStorage.cpp`。
- 引擎主体数据关系是 **运行时对象图 + 资源管线 DTO**。

因此本文件分两层：
1. 持久化 SQL 模型（完整分析）
2. 引擎运行时数据关系（DTO/对象关系/ext 字段/字典）

---

## 1. 持久化 SQL 数据模型（完整）

### 1.1 表清单
仅发现一张业务可用表：

#### 表：`data`
```sql
CREATE TABLE IF NOT EXISTS data(
  key TEXT PRIMARY KEY,
  value TEXT
);
```

### 1.2 字段定义与作用
| 字段 | 类型 | 约束 | 作用 |
|---|---|---|---|
| `key` | `TEXT` | `PRIMARY KEY` | 键名，localStorage 的唯一索引键 |
| `value` | `TEXT` | 无 | 键对应字符串值 |

### 1.3 所有 SQL 语句与调用点
以下语句全部来自 `LocalStorage.cpp` 的预编译语句：

1. 建表
```sql
CREATE TABLE IF NOT EXISTS data(key TEXT PRIMARY KEY,value TEXT);
```
- 作用：初始化数据库结构。

2. 查询单键值
```sql
SELECT value FROM data WHERE key=?;
```
- 对应：`localStorageGetItem(key, outItem)`

3. 插入或更新（幂等覆盖）
```sql
REPLACE INTO data (key, value) VALUES (?,?);
```
- 对应：`localStorageSetItem(key, value)`
- 语义：同 key 存在则替换，不存在则插入。

4. 删除单键
```sql
DELETE FROM data WHERE key=?;
```
- 对应：`localStorageRemoveItem(key)`

5. 清空所有键值
```sql
DELETE FROM data;
```
- 对应：`localStorageClear()`

6. 列举键（按插入顺序近似）
```sql
SELECT key FROM data ORDER BY ROWID ASC;
```
- 对应：`localStorageGetKey(index, outKey)`
- 注意：实现侧会从结果集头部迭代到 `nIndex`，是线性访问。

7. 计数
```sql
SELECT COUNT(*) FROM data;
```
- 对应：`localStorageGetLength(outLength)`

### 1.4 索引分析（你要求第 4 点）
- 显式索引：无手写 `CREATE INDEX`。
- 隐式索引：`PRIMARY KEY(key)` 会创建唯一索引（SQLite 自动索引）。
- 查询影响：
  - `WHERE key=?`：命中主键索引，点查快。
  - `ORDER BY ROWID`：走 ROWID 物理顺序，不依赖 `key` 索引。
  - `COUNT(*)`：对整表计数，数据量大时线性成本更明显。

### 1.5 查询/写入复杂度与瓶颈
- `set/get/remove by key`：典型 O(logN)（B-Tree 主键）。
- `key(index)`：实现为“全量游标 + 计数跳转”，近似 O(N)。
- `clear`：一次性删除，取决于表规模。

### 1.6 分表查询规则（你要求第 5 点）
#### 当前真实规则
- **当前项目无分表**，全部在 `data` 单表。
- 查询路由规则：固定表 `data`。

#### 若后续扩展为分表（建议）
若 localStorage 规模上升，可采用：
- 路由：`bucket = hash(key) % N`
- 物理表：`data_00 ... data_(N-1)`
- 查询规则：
  - 点查/写入：按 key 哈希定位单分表。
  - 全量 key 遍历：并行扫描所有分表，再按 `(bucket,rowid)` 合并。
- 索引：每个分表保留 `PRIMARY KEY(key)`。

---

## 2. 运行时数据关系模型（DTO / 对象关系）

## 2.1 总体关系图
```mermaid
flowchart LR
  A[IRequest] --> B[Task]
  B --> C[preprocess]
  C --> D[url-transformer.parse]
  D --> E[RequestItem]
  E --> F[Config / IAssetInfo / ISceneInfo / IAddressableInfo]
  E --> G[fetch/load pipeline]
  G --> H[parser/deserialize]
  H --> I[Asset/SceneAsset/Prefab]
  I --> J[dependMap / nativeDependMap]
  J --> K[DependUtil]
  K --> L[ReleaseManager]
```

## 2.2 核心 DTO 与字段作用

### A. 请求层
#### `IRequest`（`shared.ts`）
- 字段：`uuid/path/dir/url/scene`（五类请求入口）
- 作用：统一描述 load/preload 的输入。

#### `RequestItem`（`request-item.ts`）
- 核心字段：
  - `uuid/overrideUuid`
  - `url`
  - `ext`（默认 `.json`）
  - `info: IAssetInfo | null`
  - `config: Config | null`
  - `isNative`
  - `options`
- 作用：经过 `transformPipeline` 后形成最终加载单元。

#### `Task`（`task.ts`）
- 核心字段：`input/source/output/options/progress/isFinished`
- 作用：Pipeline 最小执行单元。

### B. 资源配置层
#### `IAssetInfo`（`config.ts`）
- `uuid`
- `packs?: IPackInfo[]`
- `redirect?: string`
- `ver?/nativeVer?`
- `extension?`

#### `IPackInfo`
- `uuid`
- `packedUuids: string[]`
- `ext: string`（包文件后缀，如 `.json`/`.bin`）

#### `IAddressableInfo extends IAssetInfo`
- `path`
- `ctor`（资源类型）

#### `ISceneInfo extends IAssetInfo`
- `url`

### C. 反序列化/依赖层
#### `IDependProp`（`asset-manager/deserialize.ts`）
- `uuid`：依赖资源 id
- `owner`：持有者对象
- `prop`：属性名
- `type?`：目标资源类型

#### 依赖映射结构（`depend-maps.ts`）
- `dependMap: WeakMap<Asset, IDependProp[]>`
- `nativeDependMap: WeakSet<Asset>`
- `onLoadedInvokedMap: WeakSet<Asset>`

### D. 场景对象层
- `SceneAsset.scene -> Scene`
- `Scene -> Node[]`
- `Node -> Component[]`
- `Prefab.data -> Node`
- `Node._prefab -> PrefabInfo`

---

## 3. ext 字段模型与 DTO 关系（你要求第 2 点）

## 3.1 ext 传播链
```mermaid
flowchart TD
  A[IRequest.ext / url后缀] --> B[RequestItem.ext]
  B --> C[url-transformer.combine 生成最终URL]
  C --> D[pack-manager/downloader]
  D --> E[parser.parse(id,file,ext,...)]
  E --> F[factory.create(..., ext, ...)]
```

## 3.2 ext 字段来源与语义
| 位置 | 字段 | 语义 | 示例 |
|---|---|---|---|
| `IRequest` | `ext` | 请求显式指定后缀 | `.png` |
| `RequestItem` | `ext` | 当前请求最终后缀 | `.json` / `.bin` / `.ttf` |
| `IAssetInfo` | `extension` | 资源配置中的特种扩展 | `.cconb` |
| `IPackInfo` | `ext` | 合包文件扩展 | `.json` / `.bin` |
| `Asset._nativeDep` | `ext` | 原生依赖后缀 | 原始资源后缀 |
| `AudioClip._nativeDep` | `ext` | 音频原生后缀 | `.mp3/.ogg` |
| `TTFFont._nativeDep` | `ext` + `__nativeName__` | 字体依赖名与后缀 | `.ttf` |

## 3.3 ext 的关键判定规则
- `url-transformer.parse`：
  - `item.ext || info?.extension || '.json'`
- `loadRemote`：URL 无后缀时必须传 `options.ext`
- `packManager`：根据 `IPackInfo.ext` 决定 `.json` 或 `.bin` 解包路径
- `.ttf` 特殊路径拼接：`combine()` 使用 `__nativeName__`

---

## 4. 数据字典（值与适用位置，满足你要求第 3 点）

## 4.1 RequestType（请求类型）
| 枚举 | 值 | 适用位置 |
|---|---|---|
| `UUID` | `uuid` | `loadAny({uuid})` 资产按 uuid |
| `PATH` | `path` | bundle 内路径定位 |
| `DIR` | `dir` | 目录批量请求 |
| `URL` | `url` | 远程 URL 请求 |
| `SCENE` | `scene` | 场景名请求 |

## 4.2 BuiltinBundleName（内置包）
| 枚举 | 值 | 适用位置 |
|---|---|---|
| `INTERNAL` | `internal` | 内置默认资源 |
| `RESOURCES` | `resources` | `assets/resources` |
| `MAIN` | `main` | 主包 |
| `START_SCENE` | `start-scene` | 启用首场景分包时 |

## 4.3 SettingsCategory（配置分组）
| 枚举 | 值 | 适用位置 |
|---|---|---|
| `PATH` | `path` | 路径配置 |
| `ENGINE` | `engine` | 引擎基础配置 |
| `ASSETS` | `assets` | 资源服务器/包版本/并发 |
| `SCRIPTING` | `scripting` | 脚本包 |
| `PHYSICS` | `physics` | 物理开关/参数 |
| `RENDERING` | `rendering` | 渲染模式/管线 |
| `LAUNCH` | `launch` | 启动场景 |
| `SCREEN` | `screen` | 帧率/分辨率 |
| `SPLASH_SCREEN` | `splashScreen` | 启动画面 |
| `ANIMATION` | `animation` | 动画相关配置 |
| `PROFILING` | `profiling` | FPS 面板 |
| `PLUGINS` | `plugins` | 插件脚本 |
| `XR` | `xr` | XR 配置 |

## 4.4 DirectorEvent（导演事件）
`director_init / director_reset / director_before_scene_loading / director_before_scene_launch / director_after_scene_launch / director_before_update / director_after_update / director_before_draw / director_after_draw / director_before_commit / director_before_render / director_after_render / director_before_physics / director_after_physics / director_begin_frame / director_end_frame`

适用位置：启动、场景切换、每帧更新、渲染管线前后钩子。

## 4.5 PipelineEventType（渲染管线事件）
`render-frame-begin / render-frame-end / render-camera-begin / render-camera-end / attachment-scale-changed`

适用位置：自定义渲染管线观测与扩展。

## 4.6 NodeEventType（节点事件，32 个，完整值）
| 枚举 | 值 | 适用位置 |
|---|---|---|
| `TOUCH_START` | `touch-start` | 节点触摸输入 |
| `TOUCH_MOVE` | `touch-move` | 节点触摸输入 |
| `TOUCH_END` | `touch-end` | 节点触摸输入 |
| `TOUCH_CANCEL` | `touch-cancel` | 节点触摸输入 |
| `MOUSE_DOWN` | `mouse-down` | 节点鼠标输入 |
| `MOUSE_MOVE` | `mouse-move` | 节点鼠标输入 |
| `MOUSE_UP` | `mouse-up` | 节点鼠标输入 |
| `MOUSE_WHEEL` | `mouse-wheel` | 节点鼠标输入 |
| `MOUSE_ENTER` | `mouse-enter` | 节点鼠标输入 |
| `MOUSE_LEAVE` | `mouse-leave` | 节点鼠标输入 |
| `KEY_DOWN` | `keydown` | 键盘输入（已标记旧用法） |
| `KEY_UP` | `keyup` | 键盘输入（已标记旧用法） |
| `DEVICEMOTION` | `devicemotion` | 设备传感输入（已标记旧用法） |
| `TRANSFORM_CHANGED` | `transform-changed` | 位置/旋转/缩放变更 |
| `MOBILITY_CHANGED` | `mobility-changed` | 节点 mobility 变更 |
| `SCENE_CHANGED_FOR_PERSISTS` | `scene-changed-for-persists` | 常驻节点切场景通知 |
| `SIZE_CHANGED` | `size-changed` | UI 尺寸变更 |
| `ANCHOR_CHANGED` | `anchor-changed` | UI 锚点变更 |
| `COLOR_CHANGED` | `color-changed` | 颜色变更 |
| `CHILD_ADDED` | `child-added` | 子节点新增 |
| `CHILD_REMOVED` | `child-removed` | 子节点移除 |
| `PARENT_CHANGED` | `parent-changed` | 父节点变更 |
| `NODE_DESTROYED` | `node-destroyed` | 节点销毁 |
| `LAYER_CHANGED` | `layer-changed` | layer 变更 |
| `SIBLING_ORDER_CHANGED` | `sibling-order-changed` | 子节点排序变更（旧别名） |
| `CHILDREN_ORDER_CHANGED` | `sibling-order-changed` | 子节点排序变更 |
| `ACTIVE_IN_HIERARCHY_CHANGED` | `active-in-hierarchy-changed` | 层级激活态变更 |
| `COMPONENT_ADDED` | `component-added` | 组件挂载 |
| `COMPONENT_REMOVED` | `component-removed` | 组件移除 |
| `LIGHT_PROBE_CHANGED` | `light-probe-changed` | 光照探针变更 |
| `LIGHT_PROBE_BAKING_CHANGED` | `light-probe-baking-changed` | 光照探针烘焙状态变更 |
| `ACTIVE_CHANGED` | `active-changed` | 节点 active 变更 |

适用位置：场景树事件驱动、输入分发、组件管理、编辑器与运行时状态同步。

---

## 5. 表、索引、分表问题的结论（与你需求逐条对齐）

1. 更全面表/字段作用/SQL：
- 已完整覆盖，且确认当前仅 `data` 一张持久化表。

2. DTO 关系与 ext：
- 已给出请求 DTO -> 资源 DTO -> 反序列化 DTO -> 运行时对象关系图与 ext 传播模型。

3. 数据字典值与适用位置：
- 已列出 RequestType / BuiltinBundleName / SettingsCategory / DirectorEvent / PipelineEventType / NodeEventType。

4. 表索引：
- `PRIMARY KEY(key)` 自动唯一索引；无额外二级索引。

5. 分表查询规则：
- 当前无分表（固定单表）；并给出可实施的 hash 分表路由建议。

---

## 6. 风险与建议
- 若把引擎当后端数据库系统来管理，结论会偏离真实架构；应以“资源关系 + 场景对象关系”为主。
- 若确实需要复杂持久化（多表、多索引、分表），建议在业务层另建独立存储模块，不直接耦合引擎内置 localStorage。
