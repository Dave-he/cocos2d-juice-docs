# Cocos4 重点功能流程 (Core Workflows)

> **注**: 在游戏引擎中，最重要的工作流莫过于“资源加载”、“节点与组件生命周期”以及“渲染管线流程”。

## 一、 场景加载与初始化流程 (Scene Loading)

当开发者调用 `director.loadScene("MyScene")` 时，引擎内部触发的核心流程：

### 1. 流程图
```mermaid
graph TD
    A[director.loadScene] --> B[AssetManager 加载 SceneAsset]
    B --> C[反序列化 JSON 生成 Node 树与 Component]
    C --> D[依赖资源预加载 (Textures, Audio...)]
    D --> E[切换当前 Scene]
    E --> F[触发全局场景切换事件]
    F --> G[激活新场景的全部 Node/Component]
```

### 2. 步骤说明与数据流向
1.  **加载请求**: `director.ts` 发起请求给 `asset-manager.ts`。
2.  **资源反序列化**: 根据场景的 UUID，找到对应的 `.scene` 文件（本质是 JSON），利用 `@ccclass` 系统进行反序列化，创建出内存中的 `Node` 树和挂载的 `Component` 实例。
    *   **数据流向**: JSON Text -> JavaScript Objects -> Node/Component Entity。
3.  **依赖加载**: 解析场景和组件中引用的其他资源（如图片），递归调用加载队列。
4.  **运行激活**: `NodeActivator.ts` (`cocos/scene-graph/node-activator.ts`) 会接管新场景的节点，依次调用组件的 `onLoad` 和 `onEnable` 生命周期函数。

## 二、 组件生命周期工作流 (Component Lifecycle)

这是开发者日常接触最多的业务流程，决定了自定义逻辑的执行时机。

### 1. 流程图
```mermaid
graph TD
    A[实例化 Node/Component] --> B(onLoad)
    B --> C(onEnable)
    C --> D(start)
    D --> E{Engine Game Loop 每帧}
    E --> |每帧触发| F(update)
    E --> |所有update完成后| G(lateUpdate)
    H[节点销毁或禁用] --> I(onDisable)
    I --> J(onDestroy)
    J --> K[内存回收/GC]
```

### 2. 详细说明与排错
*   **`onLoad`**: 节点首次被激活时调用一次。此时确保同节点上的所有其他组件都已创建。
    *   **排错**: 如果在此获取其他节点的组件（跨节点获取）可能会由于加载顺序未定而报错为 `undefined`。
*   **`start`**: 仅在首次调用 `update` 之前执行一次。用于需要等待所有节点 `onLoad` 完成后的安全初始化。
*   **`update` / `lateUpdate`**: 每帧执行。
    *   **注意事项**: 绝对不要在 `update` 中放置高开销的同步任务（如大量 I/O、复杂循环），这会导致帧率直接暴跌（掉帧）。

## 三、 渲染管线提交流程 (Rendering Flow)

这是引擎底层的核心，决定了性能上限。

### 1. 流程图
```mermaid
graph TD
    A[Game Loop: Render Phase] --> B[Scene Culling 视锥体剔除]
    B --> C[生成 Render Object 队列]
    C --> D[RenderQueue 根据材质/RenderQueue分组排序]
    D --> E[合并 DrawCall Batching]
    E --> F[构建 GFX Command Buffer]
    F --> G[提交 GFX Device 执行]
    G --> H[GPU 光栅化显示到屏幕]
```

### 2. 数据结构修改与注意事项
*   **裁剪数据 (Culling)**: 遍历场景中的 `RenderableComponent`（如 Sprite, MeshRenderer），检查其 `AABB` 是否与相机的 `Frustum`（视锥体）相交。不相交的直接跳过，修改内部的可见性标识。
*   **RenderQueue**: 是一个数组结构。引擎为了减少 GPU 状态切换的开销，会尽量将相同 `Material` (材质) 的对象排在一起。
*   **定位排查**:
    *   如果画面黑屏，首先检查 Camera 的 `ClearColor` 并且 `Visibility` 掩码是否正确包含了物体的 Layer。
    *   如果是特定的模型报错，可以通过 WebGL 的抓帧工具（如 Spector.js）或者引擎自带的 DebugView 查看 DrawCall 的具体参数（如顶点 Buffer、Shader 传参是否正确）。
