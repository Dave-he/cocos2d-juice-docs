# Cocos4 业务(引擎)系统架构 (System Architecture)

> **注**: 与处理 HTTP 请求的后端业务系统不同，Cocos4 的核心系统架构是一个典型的实时渲染和模拟引擎。其核心目标是：以极高的帧率（通常 60FPS），将游戏逻辑状态计算出来并渲染到屏幕上。

## 一、 系统架构图与功能作用

引擎的架构自下而上可以分为以下几个核心层级：

```text
+-----------------------------------------------------------------------------------+
|                            Developer Application Layer (游戏逻辑层)                     |
|  [Scripts]  [Custom Components]  [Game Data/State]                                |
+-----------------------------------------------------------------------------------+
|                            Engine Interface & System Layer (引擎子系统层)               |
|  [Scene Graph]  [Event System]  [Asset Manager]  [Physics]  [Animation]  [Tween]  |
+-----------------------------------------------------------------------------------+
|                            Core Render Engine Layer (核心渲染引擎层)                    |
|  [Render Pipeline(Forward/Deferred/Custom)]  [Material System]  [Scene Culling]   |
+-----------------------------------------------------------------------------------+
|                            Graphics Hardware Abstraction Layer (GFX 硬件抽象层)         |
|  [WebGL / WebGL2 / WebGPU (Web环境)]    [Vulkan / Metal / GLES (Native环境)]        |
+-----------------------------------------------------------------------------------+
|                            Platform / OS Layer (平台/操作系统层)                        |
|  [Browser/DOM]  [iOS/Android]  [Windows/Mac/Linux]  [Mini-games(WeChat, etc.)]    |
+-----------------------------------------------------------------------------------+
```

### 功能作用解析：
1.  **Platform Layer**: 屏蔽操作系统和运行环境的差异，统一提供窗口管理、输入事件（触摸/键鼠）和底层文件系统访问。
2.  **GFX Layer**: (`cocos/gfx`) 提供统一的图形编程接口（如 Device, CommandBuffer, Texture），无论底层是 WebGL 还是 Vulkan，引擎上层调用的都是这套抽象接口。
3.  **Core Render Engine Layer**: (`cocos/rendering`) 决定如何将场景中的对象绘制出来。包括剔除（不绘制看不见的东西）、光照计算、阴影生成、后处理（如泛光 Bloom, 景深 DoF）。
4.  **Engine System Layer**: 提供非渲染的具体功能。物理系统计算碰撞和重力；动画系统计算骨骼形变；资源管理器处理网络下载和内存缓存。
5.  **Application Layer**: 开发者编写的业务逻辑。

## 二、 系统核心流程 (Game Loop)

游戏引擎没有传统意义上的 "Request-Response" 流程，它的核心是 **主循环 (Game Main Loop)**。这个循环在 `cocos/game.ts` 和 `cocos/director.ts` 中被驱动。

每一帧（约 16.6 毫秒）的流转步骤：
1.  **输入与事件处理 (Input & Event)**: 获取鼠标、触屏输入，派发到场景图中的 Node。
2.  **系统与脚本更新 (Update)**: 
    *   执行组件引擎系统更新（如 Tween、Animation 推进时间）。
    *   调用所有挂载的 Component 的 `update(dt)` 生命周期函数，执行开发者业务逻辑。
3.  **物理模拟 (Physics Step)**: 物理引擎根据受力情况、速度进行积分，计算碰撞并更新 Node 的 Transform（位置、旋转）。
4.  **后置更新 (LateUpdate)**: 执行依赖于物理或动画结算后的逻辑，比如摄像机跟随。
5.  **渲染 (Render)**:
    *   **收集与剔除**: 遍历 Scene Graph，找出在 Camera 视锥体内的可见渲染组件。
    *   **构建渲染命令 (RenderQueue)**: 根据材质排序，合并可以一起绘制的对象（Batching）。
    *   **提交 GPU**: 将命令发送给 GFX，由 GPU 进行光栅化和片元计算，最终显示到屏幕。

## 三、 数据引擎与事件机制重点分析

### 1. 事件驱动机制 (Event System)
Cocos4 使用观察者模式。位于 `cocos/core/event/` 目录下。
*   **Node Event**: 针对场景图的事件（如 `Node.EventType.TOUCH_START`），支持事件冒泡（Bubble up）。
*   **Global Event**: 引擎级别的事件，通过 `systemEvent`（或新版的 `director.getScene().on(...)`）触发，如全局键盘输入、物理碰撞事件。

### 2. 调度器引擎 (Scheduler)
位于 `cocos/core/scheduler.ts`。如果说渲染是引擎的“眼”，那么 Scheduler 就是引擎的“心脏起搏器”。
*   它不仅负责触发每帧的 `update`，还负责管理 `setTimeout` / `setInterval` 的游戏内等价物 (`scheduleOnce`, `schedule`)。
*   **特点**: 与系统时钟不同，引擎 Scheduler 受到游戏暂停 (`director.pause()`) 和时间缩放 (`timeScale`) 的影响。

## 四、 业务关注指标及系统监控

对于前端游戏引擎来说，业务关注的“指标”主要是性能指标：

1.  **FPS (Frames Per Second)**: 帧率，目标通常是稳定的 60。
2.  **Draw Calls / Draw Batches**: 提交给 GPU 的渲染批次。过高的 Draw Calls 会造成 CPU 瓶颈，是优化的首要目标。
3.  **Frame Time**: 每一帧消耗的毫秒数，拆分为 `Game Logic Time` (逻辑), `Render Time` (渲染准备), `GPU Time` (硬件渲染)。
4.  **Memory / VRAM (显存)**: 资源加载占用。

**系统监控与排错方式**:
*   **Profiler 模块 (`cocos/profiler/`)**: 引擎内置了性能统计面板，可以在屏幕左下角显示上述关键指标。
*   **日志系统 (`cc.log`, `cc.warn`, `cc.error`)**: 包装在 `cocos/core/platform/debug.ts` 中。输出到浏览器控制台或原生平台的日志系统（如 Android Logcat）。
*   **引擎断言 (`asserts.ts`)**: 在开发模式下，对关键条件进行检查，失败则抛出异常，快速定位使用引擎 API 不当的问题。
