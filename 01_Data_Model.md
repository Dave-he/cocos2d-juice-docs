# Cocos4 项目数据关系模型 (Data Model)

> **注**: Cocos4 作为一个基于 TypeScript 的跨平台 2D/3D 游戏引擎，其核心数据关系并非传统业务后台系统的关系型数据库（RDBMS）表结构模型。其“数据模型”主要体现在场景图（Scene Graph）、组件（Component）架构以及资源（Asset）管理上。本篇文档将按照游戏引擎的架构特征，详细解析其核心数据结构和流转模型。

## 一、 核心实体与概念映射

Cocos4 采用典型的 ECS (Entity-Component-System) 变体架构。在这个体系中：

*   **节点 (Node)**: 相当于传统概念中的“表 (Table)”，是构成游戏世界的基础单元。
*   **组件 (Component)**: 相当于“表字段/扩展字段 (Columns/Ext Fields)”，赋予节点具体的功能和数据。
*   **资源 (Asset)**: 独立于节点之外的共享数据源，如纹理、音频、模型等。

### 1. 核心实体模型及作用

#### 1.1 节点模型 (`Node` / `Scene`)
*   **对应文件**: `cocos4/cocos/scene-graph/node.ts`, `scene.ts`
*   **核心字段/属性 (DTO & 数据库概念映射)**:
    *   `_id` / `uuid`: 唯一标识符，类似于数据库主键 (Primary Key)。
    *   `_name`: 节点名称，用于编辑器显示和索引查询。
    *   `_parent`: 指向父节点的引用，构建了树状的层级结构（类似“邻接表”模型，通过 `parent_id` 维护层级树）。
    *   `_children`: 子节点数组。
    *   `_components`: 挂载在当前节点上的组件数组，通过类型索引（一对多关系）。
    *   `_position`, `_rotation`, `_scale`: 基础的空间变换数据。
*   **数据索引/查询 (Find)**:
    *   层级遍历查询（类似于递归 SQL）：引擎提供 `find(path, referenceNode)` (`cocos4/cocos/scene-graph/find.ts`) 基于路径进行查询。
    *   UUID 字典索引：引擎底层通常维护一个全局 UUID 的 Map 表（哈希表），可以实现 O(1) 的对象查找。

#### 1.2 组件模型 (`Component`)
*   **对应文件**: `cocos4/cocos/scene-graph/component.ts`
*   **核心功能与关系**:
    *   组件依附于节点（属于“组合/聚合”关系，强生命周期绑定）。
    *   定义了标准的生命周期回调：`onLoad`, `onEnable`, `start`, `update`, `lateUpdate`, `onDisable`, `onDestroy`。
    *   **Ext 字段映射**: 如果在业务系统中，组件的各种可序列化属性 (`@property`) 就相当于实体的 Ext 动态扩展字段，根据业务逻辑挂载和解析。

#### 1.3 资源模型 (`Asset`)
*   **对应文件**: `cocos4/cocos/asset/assets/asset.ts` 及其派生类 (如 `image-asset.ts`, `material.ts`)
*   **核心功能**:
    *   继承自 `CCObject`，拥有 UUID 标识。
    *   具备引用计数 (`refCount`) 和垃圾回收 (`destroy`) 机制。
    *   **关系**: 被多个组件共享引用（多对多关系）。例如，多个 `Sprite` 组件可以引用同一个 `Texture2D` 资源。

## 二、 DTO 之间的关系与序列化 (Ext 模型)

在游戏引擎中，数据持久化的过程不是写入关系型数据库，而是序列化为 JSON 或二进制格式（如预制体 `.prefab`、场景 `.scene`、动画剪辑 `.anim` 等）。

*   **序列化机制 (`@serializable`, `@property`)**:
    在 `cocos4/cocos/core/data/decorators` 目录下，提供了大量的装饰器（Decorators）。这定义了运行时对象（Entity）如何转化为静态的持久化数据结构（DTO）。
*   **预制体 (`Prefab`) 关联**:
    `cocos4/cocos/scene-graph/prefab/prefab.ts` 定义了模板实例关系。在场景中实例化一个 Prefab 会记录对原始 Asset 的引用，这类似于数据库中的“外键”关联模板表。

## 三、 数据字典对应的值及适用位置

在 `cocos4/cocos/core/value-types/enum.ts` 和各个模块下的 `*-enum.ts` 定义了引擎内部的“数据字典”。例如：

1.  **节点层级 (Layer) 数据字典**:
    *   位于 `cocos4/cocos/scene-graph/layers.ts`，定义了默认层、UI 层、Gizmo 层等位掩码枚举，用于渲染管线的可见性剔除（Culling）和射线检测过滤。
2.  **事件枚举**:
    *   位于 `cocos4/cocos/scene-graph/node-enum.ts` (如 `Node.EventType`)，规范了底层事件派发字典类型（如 `TOUCH_START`, `POSITION_CHANGED`）。

## 四、 索引与“分表”规则的特殊体现

作为渲染和计算引擎，其“索引”和“分表查询”对应的是内存中的空间划分和对象池化技术：

1.  **空间索引 (Spatial Indexing)**:
    在渲染或物理模块（如 `cocos4/cocos/geometry/` 下的 AABB、BVH、Octree 等），为了加快物体查询、碰撞检测速度，采用空间树结构进行数据划分，这就是图形学意义上的“索引”。
2.  **对象池 (Object Pool) 机制**:
    位于 `cocos4/cocos/core/memop/pool.ts`。对于频繁创建销毁的数据对象（例如子弹、粒子等），引擎提供内存池进行复用，类似于数据库中的连接池策略，避免了系统级别的“行记录”反复分配开销。

## 五、 小结

如果我们将 Cocos4 视为一个后台数据引擎：
*   **数据库** = `AssetManager`（资源管理，处理加载、依赖、缓存）
*   **表及表记录** = `Scene` 与 `Node` 的层级结构
*   **ORM 框架** = `@ccclass`, `@property` 等序列化装饰器模块
*   **触发器/存储过程** = 生命周期回调 (`update`, `onEnable`) 与 事件处理器 (`node-event-processor.ts`)
