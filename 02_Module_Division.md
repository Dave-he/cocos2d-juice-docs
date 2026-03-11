# Cocos4 项目功能模块划分 (Module Division)

> **注**: Cocos4 作为一个基于 TypeScript (和部分 C++ 绑定) 的全栈游戏引擎，它的“模块划分”更多地体现在功能系统和渲染管线上，而不是传统的后端业务模块。以下将结合其实际代码结构，阐述引擎的功能架构。

## 一、 项目外部依赖

根据 `package.json` 的配置，Cocos4 的核心依赖如下：

### 1. 核心外部库 (Dependencies)
*   **物理引擎**: `@cocos/box2d` (用于 2D 物理), `@cocos/cannon` (用于 3D 物理)。
*   **动画支持**: `@cocos/dragonbones-js` (龙骨动画支持)。
*   **构建与工具**: `@cocos/ccbuild` (构建流程工具), `@babel/plugin-proposal-class-properties` (语法支持)。

### 2. 开发与构建环境 (DevDependencies)
*   **构建/打包**: `gulp`, `babelify`, `browserify`, `typescript`, `@babel/core`。
*   **测试框架**: `jest`, `ts-jest`。
*   **代码规范**: `eslint`, `@typescript-eslint/*`。
*   **其他辅助**: `axios`, `fs-extra`, `chalk` 等 Node.js 环境下的常规开发工具。

## 二、 核心功能模块划分 (cocos4/cocos 目录)

引擎内部按照功能被精细地划分为多个子系统，这些子系统协同工作，驱动整个引擎的运转。

### 1. 核心层 (Core) - `cocos4/cocos/core`
这是引擎的最底层，提供了运行时的基础设施：
*   **数学库 (`math/`)**: 提供 `Vec2`, `Vec3`, `Mat4`, `Quat` (四元数) 等基础数学运算。
*   **几何库 (`geometry/`)**: 提供 `AABB` (轴对齐包围盒), `Ray` (射线), `Frustum` (视锥体), 以及相交检测 (`intersect.ts`)，用于物理碰撞预判和渲染剔除。
*   **数据结构与内存管理 (`data/`, `memop/`)**: 提供类系统 (`class.ts`)、装饰器 (`decorators/`) 和对象池 (`pool.ts`)，控制对象的创建和回收。
*   **事件系统 (`event/`)**: 基于观察者模式的事件派发机制 (`event-target.ts`)。
*   **调度器 (`scheduler.ts`)**: 控制游戏的全局定时任务和更新循环 (Game Loop)。

### 2. 场景图与实体组件系统 (Scene Graph) - `cocos4/cocos/scene-graph`
负责管理游戏世界的组织结构：
*   **核心类**: `node.ts` (节点), `component.ts` (组件), `scene.ts` (场景)。
*   **预制体 (`prefab/`)**: 负责将节点树序列化为可复用的模板对象。

### 3. 资源管理系统 (Asset Manager) - `cocos4/cocos/asset`
负责游戏资源的生命周期管理：
*   **加载与缓存 (`asset-manager/`)**: 包含 `downloader.ts` (网络下载), `parser.ts` (格式解析), `cache.ts` (内存缓存)。处理资源的异步加载和依赖解析。
*   **资源类型 (`assets/`)**: 定义了 `Texture2D`, `Material`, `ImageAsset`, `SceneAsset` 等资源模型。

### 4. 渲染管线 (Rendering) - `cocos4/cocos/rendering` & `gfx/`
负责将场景数据转化为屏幕上的像素：
*   **GFX (`gfx/`)**: Graphics API Abstraction (图形 API 抽象层)，屏蔽了底层 WebGL/WebGPU/GLES 的差异，提供统一的渲染接口。
*   **Render Scene (`render-scene/`)**: 连接场景图和渲染管线，收集需要渲染的对象。
*   **渲染模块 (`rendering/`)**: 包含前向渲染、延迟渲染管线的具体实现，以及材质和光照模型的处理。

### 5. 其他重要子系统
*   **物理系统 (`physics/`, `physics-2d/`)**: 封装底层的 Box2D/Cannon，提供引擎层的碰撞体 (`Collider`) 和刚体 (`RigidBody`) 组件。
*   **动画与动作 (`animation/`, `tween/`)**: 提供基于关键帧的动画系统和基于补间的缓动系统。
*   **UI 系统 (`ui/`)**: 提供 Canvas, Sprite, Label, Button 等 2D 界面渲染和交互组件。
*   **输入系统 (`input/`)**: 统一处理鼠标、触摸、键盘、手柄等外部输入。

## 三、 API / 接口层抽象

作为一个跨平台引擎，其“对外接口”主要体现为暴露给开发者的 TypeScript API 和跨平台的底层绑定：

1.  **全局命名空间 (`cc` / `import * as cc from 'cc'`)**:
    `cocos4/cocos/root.ts` 等文件将核心模块导出，形成开发者可用的公共 API。
2.  **Native Binding (JSB - JS Bindings)**:
    在代码中可以看到大量 `*.jsb.ts` (如 `node.jsb.ts`) 文件。这些是引擎为了在原生平台 (iOS/Android/Windows 等) 运行时，将 TypeScript 调用通过 V8/SpiderMonkey 引擎绑定到 C++ 底层实现上的桥接层。这也是引擎跨平台高性能的关键。

## 四、 重点 Component 实例分析

在 `cocos/scene-graph/component.ts` 的基础之上，各模块提供了具体的实现类，赋予节点不同的能力：

1.  **渲染类组件**:
    *   `MeshRenderer` (3D 模型渲染)
    *   `Sprite` (2D 图片渲染，通常在 `ui/` 目录下)
    *   `Camera` (相机组件，决定渲染视角和范围)
2.  **物理类组件**:
    *   `RigidBody` (使节点受物理引擎控制，如重力、施加力)
    *   `BoxCollider` / `SphereCollider` (定义节点的碰撞形状)
3.  **控制与逻辑类组件**:
    *   `Animation` (播放挂载在节点上的动画剪辑)
    *   `AudioSource` (控制音频播放)
    *   开发者自定义的 `Script` 也是继承自 `Component`，通过重写生命周期方法注入业务逻辑。
