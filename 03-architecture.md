# Cocos2d-x 业务系统架构文档

> 覆盖三个子项目：`cocos2d-x`（C++）/ `cocos4`（TypeScript）/ `cocos2d-rust`（Rust）  
> 包含系统架构图、核心流程、性能指标和排错方式

---

## 目录

1. [系统整体架构](#1-系统整体架构)
2. [核心子系统架构](#2-核心子系统架构)
   - 2.1 游戏主循环架构
   - 2.2 渲染系统架构
   - 2.3 物理系统架构
   - 2.4 事件系统架构
   - 2.5 资源系统架构
   - 2.6 异步任务系统架构
3. [系统核心流程](#3-系统核心流程)
   - 3.1 引擎启动流程
   - 3.2 每帧主循环流程
   - 3.3 场景切换流程
   - 3.4 渲染流水线流程
4. [数据引擎与计算引擎](#4-数据引擎与计算引擎)
5. [业务事件系统](#5-业务事件系统)
6. [业务关注的指标及系统监控](#6-业务关注的指标及系统监控)
7. [日志系统及排错方式](#7-日志系统及排错方式)

---

## 1. 系统整体架构

### 1.1 三层架构设计

```mermaid
graph TD
    subgraph "应用层 (Game Application)"
        GA["游戏场景/关卡逻辑"]
        GC["游戏组件/AI/物理触发"]
        GU["UI 界面层"]
    end
    
    subgraph "引擎框架层 (Engine Framework)"
        D["Director（主控）"]
        SG["Scene Graph（场景图）"]
        AC["Action System（动作系统）"]
        EV["Event System（事件系统）"]
        SCH["Scheduler（调度器）"]
    end
    
    subgraph "引擎核心层 (Engine Core)"
        RD["Renderer（渲染器）"]
        PH["Physics（物理引擎）"]
        AU["Audio（音频引擎）"]
        NET["Network（网络）"]
        RES["Resource Manager（资源管理）"]
    end
    
    subgraph "平台层 (Platform)"
        GL["OpenGL/Metal/Vulkan"]
        OS_INPUT["OS 输入事件"]
        FS["文件系统"]
        AUDIO_HW["音频硬件（CPAL/OpenAL）"]
    end
    
    GA --> D
    GC --> SG
    GU --> SG
    D --> SG
    D --> SCH
    D --> EV
    D --> RD
    SG --> RD
    SG --> PH
    SG --> EV
    AC --> SG
    SCH --> AC
    RD --> GL
    PH --> GL
    AU --> AUDIO_HW
    NET --> FS
    RES --> FS
    OS_INPUT --> EV
```

### 1.2 cocos2d-x C++ 架构图

```mermaid
graph LR
    subgraph "C++ 引擎核心"
        A1["CCNode.h/cpp（节点基类）"]
        A2["CCDirector.h/cpp（导演单例）"]
        A3["CCScheduler.h/cpp（调度器）"]
        A4["CCEventDispatcher.h/cpp（事件分发）"]
        A5["CCRenderer.h/cpp（渲染器）"]
        A6["CCActionManager.h/cpp（动作管理）"]
        A7["PhysicsWorld.h/cpp（物理世界）"]
        
        A2 --> A3
        A2 --> A4
        A2 --> A5
        A2 --> A6
        A1 --> A3
        A1 --> A4
        A1 --> A6
        A1 --> A7
        A5 --> A1
    end

    subgraph "UI 子系统"
        B1["UIWidget（UI 基类）"]
        B2["UIButton / UISlider / UITextField"]
        B3["UILayout / UIScrollView / UIListView"]
        B1 --> A1
        B2 --> B1
        B3 --> B1
    end

    subgraph "多平台后端"
        C1["iOS: GLViewImpl-ios"]
        C2["Android: GLViewImpl-android"]
        C3["Desktop: GLViewImpl-desktop"]
        C4["OHOS: GLViewImpl-ohos"]
        A5 --> C1
        A5 --> C2
        A5 --> C3
        A5 --> C4
    end
```

### 1.3 cocos2d-rust 架构图

```mermaid
graph TD
    subgraph "Rust 引擎层"
        R1["main.rs/lib.rs（入口）"]
        R2["base/director.rs（导演）"]
        R3["scene/node.rs（节点）"]
        R4["renderer/renderer.rs（渲染器）"]
        R5["base/scheduler.rs（调度器）"]
        R6["base/event.rs（事件）"]
        R7["physics/physics_2d.rs（物理）"]
        R8["audio/audio_engine.rs（音频）"]
        R9["base/async_task.rs（异步任务）"]
        R10["base/resource_manager.rs（资源管理）"]
        
        R1 --> R2
        R2 --> R3
        R2 --> R4
        R2 --> R5
        R2 --> R6
        R3 --> R7
        R3 --> R6
        R4 --> R3
    end
    
    subgraph "Rust 外部依赖"
        E1["winit（窗口 + 事件循环）"]
        E2["glow（OpenGL 绑定）"]
        E3["rodio（音频播放）"]
        E4["image（图片解码）"]
        E5["serde_json（JSON 解析）"]
        E6["std::thread（线程池）"]
        
        R4 --> E2
        R8 --> E3
        R10 --> E4
        R10 --> E5
        R9 --> E6
        R2 --> E1
    end
```

---

## 2. 核心子系统架构

### 2.1 游戏主循环架构

游戏主循环是引擎运行的核心，以固定或可变帧率推进所有子系统。

```
┌─────────────────────────────────────────────────────────┐
│                   游戏主循环（Main Loop）                   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │  1. 计算 deltaTime（当前帧时间差）                    │    │
│  │     dt = now - lastTime                           │    │
│  │     dt = clamp(dt, 0, maxDt)  ← 防止卡顿跳跃      │    │
│  └─────────────────────┬────────────────────────────┘    │
│                         ↓                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  2. Scheduler::update(dt)                         │    │
│  │     - 推进所有定时器                               │    │
│  │     - 触发 scheduleUpdate 回调（update 函数）       │    │
│  │     - 推进 ActionManager（动作更新）               │    │
│  └─────────────────────┬────────────────────────────┘    │
│                         ↓                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  3. 事件派发队列处理                                │    │
│  │     - 处理输入事件（Touch/Keyboard/Mouse）          │    │
│  │     - 处理自定义事件                               │    │
│  └─────────────────────┬────────────────────────────┘    │
│                         ↓                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  4. 物理世界步进                                    │    │
│  │     PhysicsWorld::step(dt)                        │    │
│  │     - 积分（速度/位置更新）                         │    │
│  │     - 碰撞检测（BVH/SAT）                          │    │
│  │     - 约束求解                                     │    │
│  │     - 碰撞回调                                     │    │
│  └─────────────────────┬────────────────────────────┘    │
│                         ↓                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  5. 渲染流程                                       │    │
│  │     Director::drawScene()                         │    │
│  │     ├── glClear()                                 │    │
│  │     ├── Scene::render(renderer, viewMatrix)        │    │
│  │     │    └── Node::visit()（递归遍历，收集命令）    │    │
│  │     ├── Renderer::render()（排序+执行命令）         │    │
│  │     └── GLView::swapBuffers()（呈现到屏幕）         │    │
│  └─────────────────────┬────────────────────────────┘    │
│                         ↓                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  6. 场景切换检查                                   │    │
│  │     - 检查 nextScene，执行切换                     │    │
│  │     - 调用 cleanup/onExit/onEnter 生命周期         │    │
│  └──────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
目标帧率：60 FPS（16.67ms/帧）
```

### 2.2 渲染系统架构

```mermaid
graph TD
    A["Scene::render()"] -->|"递归 visit"| B["Node::visit()"]
    B -->|"调用 draw()"| C["Sprite::draw()"]
    B -->|"调用 draw()"| D["Label::draw()"]
    B -->|"调用 draw()"| E["Widget::draw()"]
    
    C -->|"push QuadCommand"| F["Renderer 命令队列"]
    D -->|"push QuadCommand"| F
    E -->|"push QuadCommand"| F
    
    F -->|"按 Z-Order 排序"| G["排序后命令队列"]
    G -->|"相邻合批检测"| H["BatchRenderer（合批）"]
    
    H -->|"相同纹理/Material → 合并"| I["RenderBatch"]
    H -->|"不同纹理 → 新批次"| I
    
    I -->|"上传 VBO/IBO"| J["OpenGL Backend"]
    J -->|"glDrawElements()"| K["GPU 执行"]
    K -->|"swapBuffers()"| L["屏幕显示"]
    
    subgraph "渲染优化路径"
        M["InstancedRenderer（GPU 实例化）"]
        N["OptimizedBatchRenderer（优化批次）"]
        O["PostProcess（后处理）"]
        K --> O
        H --> M
        H --> N
    end
```

#### 批次渲染（Batching）策略

```
合批条件（Batching Conditions）：
1. 相同纹理 (texture_id 一致)
2. 相同混合模式 (BlendMode 一致)
3. 相同着色器 (Shader Program 一致)
4. 相邻 Z-Order（中间无其他非合批元素）

当这些条件被打断时，开始新批次（flush）：
- 纹理切换：强制 flush → 一次 draw call
- 自定义渲染命令（CustomCommand）：flush 前后的批次
- 3D 对象穿插 2D：flush

目标：尽可能减少 draw call（理想情况下整个场景 1 次 draw call）
```

### 2.3 物理系统架构

```mermaid
graph LR
    subgraph "物理系统（每帧）"
        A["输入速度/力"] --> B["Verlet 积分（位置更新）"]
        B --> C["BVH 树（宽相碰撞检测）"]
        C --> D["SAT 算法（窄相碰撞检测）"]
        D --> E["接触点计算"]
        E --> F["约束求解器（Impulse Method）"]
        F --> G["位置修正（Baumgarte稳定化）"]
        G --> H["碰撞回调触发"]
        H --> I["Node::position 同步"]
    end
    
    subgraph "物理对象"
        PB["PhysicsBody（刚体）"]
        PS["PhysicsShape（形状）"]
        PJ["PhysicsJoint（关节）"]
        PC["PhysicsContact（接触）"]
        
        PB --> PS
        PB --> PJ
        PS --> PC
    end
```

### 2.4 事件系统架构

```mermaid
graph TD
    subgraph "输入层"
        I1["OS 触摸事件"]
        I2["OS 键盘事件"]
        I3["OS 鼠标事件"]
        I4["加速度计"]
        I5["手柄输入（Gamepad）"]
    end
    
    subgraph "事件分发器（EventDispatcher）"
        E["EventDispatcher"]
        L1["TouchListener（优先级队列）"]
        L2["KeyboardListener"]
        L3["MouseListener"]
        L4["CustomListener（自定义事件）"]
        
        E --> L1
        E --> L2
        E --> L3
        E --> L4
    end
    
    subgraph "处理层"
        N1["Node（场景图优先级）"]
        N2["UI Widget（触摸消费）"]
        N3["游戏逻辑脚本"]
    end
    
    I1 --> E
    I2 --> E
    I3 --> E
    I4 --> E
    I5 --> E
    
    L1 --> N2
    L1 --> N1
    L2 --> N3
    L3 --> N1
    L4 --> N3
    
    style E fill:#f9f,stroke:#333
```

**事件传播规则：**
1. 触摸事件按节点 Z 顺序（从前到后）传播
2. 当节点调用 `event.stopPropagation()` 后，后续节点不再收到该事件
3. UI Widget 默认消费触摸，防止穿透到场景节点
4. CustomEvent 广播给所有监听该事件名的 listener

### 2.5 资源系统架构

```mermaid
graph TD
    subgraph "资源管理器（ResourceManager）"
        RM["ResourceManager（主控）"]
        RC["引用计数（RefCount）"]
        POOL["对象池（ObjectPool）"]
        
        RM --> RC
        RM --> POOL
    end
    
    subgraph "缓存层"
        TC["TextureCache（纹理缓存）"]
        SFC["SpriteFrameCache（精灵帧缓存）"]
        AC["AnimationCache（动画缓存）"]
        FC["FontAtlasCache（字体缓存）"]
        SC["ShaderCache（Shader 缓存）"]
    end
    
    subgraph "加载层（异步）"
        AL["AsyncTask 线程池"]
        FL["FileUtils（文件读取）"]
        DEC["图片解码（image crate / libpng）"]
        PARSE["解析器（TMX/plist/JSON）"]
    end
    
    RM --> TC
    RM --> SFC
    RM --> AC
    RM --> FC
    RM --> SC
    
    TC -->|"缓存未命中"| AL
    AL --> FL
    FL --> DEC
    DEC -->|"上传纹理"| TC
    FL --> PARSE
    PARSE --> SFC
    PARSE --> AC
    
    style RM fill:#bbf,stroke:#333
```

**资源生命周期：**
```
1. 请求加载 → 检查缓存（命中 → 直接返回）
2. 缓存未命中 → 提交到异步加载队列
3. 线程池处理：读文件 → 解码 → 上传 GPU（纹理）
4. 加载完成 → 回调主线程 → 放入缓存
5. 使用资源 → 引用计数 +1
6. 释放引用 → 引用计数 -1
7. 引用计数 = 0 → 从缓存移除，释放 GPU 资源
```

### 2.6 异步任务系统架构

```mermaid
graph TD
    subgraph "AsyncTaskManager"
        ATM["AsyncTaskManager（任务管理器）"]
        TG["TaskGroup（任务组）"]
        TP["ThreadPool（线程池）"]
        
        ATM --> TG
        ATM --> TP
    end
    
    subgraph "任务状态机"
        P["Pending（待执行）"]
        R["Running（执行中）"]
        C["Completed（完成）"]
        F["Failed（失败）"]
        CA["Cancelled（取消）"]
        PA["Paused（暂停）"]
        
        P -->|"线程可用"| R
        R --> C
        R --> F
        R -->|"cancel()"| CA
        R -->|"pause()"| PA
        PA -->|"resume()"| R
    end
    
    subgraph "线程池"
        W1["Worker Thread 1"]
        W2["Worker Thread 2"]
        W3["Worker Thread N"]
        Q["任务队列（VecDeque）"]
        
        Q --> W1
        Q --> W2
        Q --> W3
    end
    
    TG --> Q
    TP --> Q
    
    style ATM fill:#ffd,stroke:#333
```

---

## 3. 系统核心流程

### 3.1 引擎启动流程

```
Application::start()
│
├── 1. 创建窗口（winit/GLView）
│    ├── 设置分辨率、标题、全屏状态
│    └── 获取 OpenGL 上下文
│
├── 2. 初始化 Director
│    ├── Director::getInstance() → 创建单例
│    ├── 初始化 Scheduler
│    ├── 初始化 EventDispatcher
│    ├── 初始化 ActionManager
│    └── 初始化 Renderer
│         └── Renderer::init_backend(gl_context)
│              ├── 创建默认 Shader 程序
│              ├── 创建动态 VBO/IBO
│              └── 设置 OpenGL 状态
│
├── 3. 初始化资源系统
│    ├── FileUtils::setSearchPaths(["assets/", "res/"])
│    ├── TextureCache::getInstance()
│    ├── SpriteFrameCache::getInstance()
│    └── AnimationCache::getInstance()
│
├── 4. 应用程序回调
│    └── AppDelegate::applicationDidFinishLaunching()
│         ├── 设置分辨率策略
│         └── Director::runWithScene(FirstScene::create())
│
└── 5. 主循环开始
     └── EventLoop::run() → 进入帧循环
```

### 3.2 每帧主循环流程（详细）

```
Timer::tick() [每帧触发]
│
├── 计算 deltaTime
│    dt = now() - last_tick_time
│    dt = min(dt, MAX_DELTA_TIME)  // 防止单帧时间过长
│    last_tick_time = now()
│
├── Director::mainLoop(dt)
│    │
│    ├── [未暂停] Scheduler::update(dt)
│    │    │
│    │    ├── 更新定时器（interval timers）
│    │    │    对每个 Timer { elapsed += dt; if elapsed >= interval → trigger() }
│    │    │
│    │    ├── 推进 update callbacks（scheduleUpdate）
│    │    │    按 priority 排序，对每个: callback(dt)
│    │    │    → Node::update(dt) / Component::update(dt)
│    │    │
│    │    └── ActionManager::update(dt)
│    │         对每个活跃 Action:
│    │         ├── action.step(dt) → 推进 elapsed
│    │         ├── action.update(normalized_time) → 计算插值
│    │         └── action.isDone() → 移除 + 调用 onComplete
│    │
│    ├── [处理输入事件]
│    │    EventDispatcher::dispatchTouchEventToListeners()
│    │    EventDispatcher::dispatchKeyboardMSG()
│    │
│    ├── [物理步进]
│    │    PhysicsWorld::step(dt)
│    │    → 位置/速度积分
│    │    → 碰撞检测
│    │    → 约束求解
│    │    → 同步 Node 位置
│    │
│    └── Director::drawScene()
│         │
│         ├── Renderer::clear()
│         │
│         ├── Scene::render(renderer, eyeTransform)
│         │    └── Node::visit(renderer, parentTransform, flags)
│         │         ├── 计算 modelMatrix = parentMatrix × localTransform
│         │         ├── 子节点排序（zOrder）
│         │         ├── [遍历 zOrder < 0 的子节点]
│         │         ├── this->draw(renderer, modelMatrix)
│         │         │    → 创建 QuadCommand/TrianglesCommand
│         │         │    → renderer.push_command(cmd)
│         │         └── [遍历 zOrder >= 0 的子节点]
│         │
│         ├── Renderer::render()
│         │    ├── 排序（全局 Z-Order + 到达顺序）
│         │    ├── 合批检测（相同纹理/材质）
│         │    ├── 上传顶点数据（glBufferData/glBufferSubData）
│         │    ├── 批量绘制（glDrawElements）
│         │    └── 重置命令队列
│         │
│         └── GLView::swapBuffers() → 呈现帧
│
└── [场景切换检查]
     if nextScene != null:
         oldScene.onExitTransitionDidStart()
         oldScene.onExit()
         oldScene.cleanup()
         runningScene = nextScene
         runningScene.onEnter()
         runningScene.onEnterTransitionDidFinish()
```

### 3.3 场景切换流程

```
Director::replaceScene(newScene)
│
├── 1. 设置 _nextScene = newScene
│
└── 2. 下一帧 mainLoop 中执行切换：
     │
     ├── oldScene.onExitTransitionDidStart()
     │    └── 通知所有子节点
     │
     ├── oldScene.onExit()
     │    ├── 停止所有 Action
     │    ├── 停止所有 Timer
     │    └── 子节点递归 onExit()
     │
     ├── oldScene.cleanup()
     │    ├── 清理 ActionManager 中该 target 的所有动作
     │    ├── 清理 Scheduler 中的 selector
     │    └── 递归 cleanup 子节点
     │
     ├── [如果是 replaceScene]
     │    oldScene.release() / 引用计数 -1
     │
     ├── runningScene = newScene
     │
     └── newScene.onEnter()
          ├── 初始化子节点
          ├── 注册 EventListener
          ├── 开始 Action
          └── 子节点递归 onEnter()

特殊场景：过渡动画
TransitionFade::create(duration, newScene)
├── 创建 TransitionScene（作为中间场景）
├── 进入：逐帧增大 alpha（淡出当前）
├── 中点：切换到新场景
└── 出口：逐帧减小 alpha（淡入新场景）
```

### 3.4 渲染流水线流程

```
每帧渲染流程（基于 Rust BatchRenderer）：

1. 收集阶段（Scene Graph Traversal）
   Node::visit() 递归遍历
   → 每个可见节点调用 draw()
   → draw() 创建 RenderCommand 并加入 Renderer 队列
   
2. 排序阶段
   commands.sort_by(|a, b| {
       a.global_z_order.cmp(&b.global_z_order)
       .then(a.z_order.cmp(&b.z_order))
       .then(a.order_of_arrival.cmp(&b.order_of_arrival))
   })
   
3. 合批阶段（BatchRenderer）
   current_batch = None
   for cmd in sorted_commands:
       if can_batch(current_batch, cmd):  // 相同纹理+材质+混合模式
           current_batch.append(cmd)
       else:
           flush(current_batch)  // 提交当前批次
           current_batch = new_batch(cmd)
   flush(current_batch)  // 提交最后批次
   
4. GPU 提交阶段
   for batch in batches:
       glBindTexture(batch.texture)
       glUseProgram(batch.shader)
       glBlendFunc(batch.blend_src, batch.blend_dst)
       glBufferSubData(VBO, batch.vertices)
       glBufferSubData(IBO, batch.indices)
       glDrawElements(GL_TRIANGLES, batch.index_count, ...)
   
5. 后处理阶段（可选）
   PostProcess::apply(framebuffer)
   → Bloom：高亮提取 + 高斯模糊 + 叠加
   → DoF：基于深度的模糊
   → ColorGrading：LUT 颜色分级
   
6. 呈现
   glBindFramebuffer(0)  // 绑定默认帧缓冲
   glDrawElements(screen_quad)  // 绘制全屏四边形
   glfwSwapBuffers(window)
```

---

## 4. 数据引擎与计算引擎

### 4.1 变换矩阵计算引擎

变换计算是引擎中最频繁的数学运算，每帧可能计算数百次。

```rust
// Node 变换矩阵计算（Rust）
fn update_transform(&mut self) {
    // 局部变换矩阵 = 平移 × 旋转 × 缩放
    let translation = Mat4::from_translation(self.position);
    let rotation_x = Mat4::rotate_x(self.rotation_x.to_radians());
    let rotation_y = Mat4::rotate_y(self.rotation_y.to_radians());
    let scale = Mat4::from_scale(Vec3::new(self.scale_x, self.scale_y, 1.0));
    
    // 考虑锚点：先移动到锚点，变换后移回
    let anchor_offset = Mat4::from_translation(Vec3::new(
        -self.anchor_point.x * self.content_size.width,
        -self.anchor_point.y * self.content_size.height,
        0.0
    ));
    
    self.transform = translation * rotation_x * rotation_y * scale * anchor_offset;
    self.transform_flags.clean();
}

// 世界坐标 = 父节点世界矩阵 × 本地矩阵
fn get_node_to_world_transform(&self) -> Mat4 {
    let parent_transform = if let Some(parent) = &self.parent {
        parent.borrow().get_node_to_world_transform()
    } else {
        Mat4::IDENTITY
    };
    parent_transform * self.get_local_transform()
}
```

**脏标志优化（Dirty Flag）：**
- 只有当 position/rotation/scale/anchor 发生变化时，才重新计算矩阵
- `TransformFlags` 跟踪哪些变换属性已改变
- 减少不必要的矩阵乘法

### 4.2 物理计算引擎

```
物理模拟步进（Verlet 积分）：

new_velocity = old_velocity + force/mass * dt
new_position = old_position + new_velocity * dt

碰撞检测两阶段：
- 宽相（Broad Phase）：AABB 检测，快速剔除不可能碰撞的对象
  数据结构：BVH（Bounding Volume Hierarchy）树
  复杂度：O(n log n)
  
- 窄相（Narrow Phase）：精确几何计算
  圆-圆：|p1-p2| ≤ r1+r2
  矩形-矩形：SAT（分离轴定理）
  多边形-多边形：SAT
  复杂度：O(接触对数量)

约束求解（Impulse Method）：
for 求解迭代次数（默认 10）:
    for 每个约束（关节/碰撞接触）:
        计算相对速度
        计算修正冲量（impulse）
        施加冲量到两个刚体
```

### 4.3 渲染批次计算引擎

```
合批优化目标：最小化 draw call 数量

合批算法：
1. 对所有 RenderCommand 按 Z-Order 排序
2. 遍历排序后的命令列表
3. 对每条命令，检查是否可以与当前批次合并：
   - can_batch(current, new) =
       current.texture_id == new.texture_id
       && current.blend_mode == new.blend_mode
       && current.shader == new.shader
       && current.vertices.len() + new.vertices.len() <= MAX_BATCH_VERTICES
4. 可以合并：追加顶点和索引到当前批次
5. 不能合并：flush 当前批次，开始新批次

性能指标：
- 合批率 = 1 - (draw_calls / render_commands)
- 理想合批率 > 90%（即 100 个节点只有 10 次 draw call）
```

---

## 5. 业务事件系统

### 5.1 触摸事件传播

```
触摸事件流程（多点触摸）：
OS → EventDispatcher
│
├── onTouchBegan(touches, event)
│    ├── 从最顶层节点开始（Z-Order 最大）
│    ├── 命中测试：node.getBoundingBox().containsPoint(touch)
│    ├── 向下传递（如果父节点没消费）
│    └── 任意节点返回 true → 消费该触摸

├── onTouchMoved(touches, event)
│    ├── 只通知已消费 Began 的节点
│    └── 同一 touch.id 的位置更新

├── onTouchEnded(touches, event)
│    ├── 触发点击判断
│    └── Button 在此触发 onClick

└── onTouchCancelled(touches, event)
     ├── 系统中断（来电等）触发
     └── 重置所有触摸状态
```

### 5.2 游戏业务事件

游戏中常用的自定义事件模式：

```cpp
// 发布游戏事件（C++）
EventCustom* event = new EventCustom("player_dead");
event->setUserData((void*)player);
Director::getInstance()->getEventDispatcher()->dispatchEvent(event);

// 订阅游戏事件（C++）
auto listener = EventListenerCustom::create("player_dead", [](EventCustom* event) {
    auto player = (Player*)event->getUserData();
    // 处理玩家死亡
});
Director::getInstance()->getEventDispatcher()->addEventListenerWithFixedPriority(listener, 1);
```

```rust
// Rust 版本（NotificationCenter）
notification_center.post("PLAYER_DEAD", Some(Box::new(PlayerData { id: 1 })));

notification_center.add_observer("PLAYER_DEAD", |notification| {
    let data = notification.object.as_ref().unwrap();
    // 处理
});
```

---

## 6. 业务关注的指标及系统监控

### 6.1 性能指标（Key Performance Indicators）

| 指标 | 正常范围 | 警告阈值 | 说明 |
|---|---|---|---|
| **帧率 (FPS)** | 60 FPS | < 30 FPS | 关键指标，< 30 会感觉卡顿 |
| **帧时间 (ms)** | 16.7 ms | > 33 ms | = 1000 / FPS |
| **Draw Call 数** | < 100 | > 300 | 越少越好 |
| **顶点数** | < 50K | > 200K | 渲染的总顶点数 |
| **纹理内存 (MB)** | < 50 MB | > 200 MB | GPU 纹理占用 |
| **CPU 使用率** | < 30% | > 80% | 主线程 CPU 占用 |
| **内存 (MB)** | < 100 MB | > 300 MB | 进程总内存 |
| **物理步进时间 (ms)** | < 2 ms | > 8 ms | 物理计算耗时 |
| **脚本时间 (ms)** | < 5 ms | > 15 ms | update() 逻辑耗时 |

### 6.2 调试统计面板（Debug Stats）

Rust 版实现了详细的统计面板：

```rust
// base/debug_stats.rs
pub struct DebugStats {
    // 帧数据
    fps: f32,
    fps_min: f32,
    fps_max: f32,
    frame_time: f32,           // ms
    
    // 渲染数据
    draw_calls: u32,           // 本帧 draw call 数
    vertices: u32,             // 本帧顶点数
    triangles: u32,            // 本帧三角面数
    batches: u32,              // 本帧合批数
    texture_switches: u32,     // 纹理切换次数
    
    // 内存数据
    memory_total_mb: f32,      // 总内存（MB）
    texture_memory_mb: f32,    // 纹理内存（MB）
    
    // 物理数据
    physics_bodies: u32,       // 活跃物理体数量
    physics_contacts: u32,     // 当前碰撞接触数量
    physics_step_time_ms: f32, // 物理步进耗时
    
    // 场景数据
    node_count: u32,           // 场景中总节点数
    active_actions: u32,       // 活跃动作数
    scheduled_tasks: u32,      // 活跃定时器数
}
```

#### 使用统计面板

```rust
// 开启统计面板
let mut stats = DebugStats::new();
stats.set_visible(true);

// 每帧更新
stats.update(dt);
stats.begin_frame();
// ... 渲染 ...
stats.end_frame();
stats.record_draw_call(vertices, triangles);
```

### 6.3 性能分析器（Profiler）

```rust
// 使用 ProfilerScope 分析代码段
{
    let _scope = ProfilerScope::new(&mut profiler, "physics_update", ProfilerCategory::Physics);
    physics_world.step(dt);
}  // 离开作用域自动记录时间

// 查看热点报告
let report = profiler.generate_report();
for entry in report.top_entries(10) {
    println!("{}: avg={:.2}ms calls={}", entry.name, entry.avg_time_ms(), entry.call_count);
}
```

**Profiler 分类：**
- `Update`：游戏逻辑更新
- `Render`：渲染相关
- `Physics`：物理计算
- `Audio`：音频处理
- `Network`：网络 IO
- `Script`：脚本执行
- `Input`：输入处理
- `Other`：其他

---

## 7. 日志系统及排错方式

### 7.1 日志系统架构

```rust
// base/debug_console.rs
pub enum LogLevel {
    Debug,   // [DEBUG] 调试信息（仅 Debug 构建）
    Info,    // [INFO]  一般信息
    Warning, // [WARN]  警告（非致命问题）
    Error,   // [ERROR] 错误（需要关注）
    Critical,// [CRIT]  严重错误（可能导致崩溃）
}

pub struct LogEntry {
    pub level: LogLevel,
    pub message: String,
    pub timestamp: Instant,
    pub tag: Option<String>,  // 可选标签（如 "RENDER", "PHYSICS"）
}

// 日志输出格式：
// {elapsed:.3}s [LEVEL] [TAG] {message}
// 示例：
// 0.016s [INFO] [RENDER] Frame started, dt=16.7ms
// 0.018s [WARN] [PHYSICS] PhysicsBody sleeping after 2.0s
// 0.033s [ERROR] [AUDIO] Failed to load audio file: not_found.mp3
```

### 7.2 C++ 日志方式

```cpp
// cocos2d-x 日志宏
CCLOG("Player position: %f, %f", player->getPositionX(), player->getPositionY());
CCLOGWARN("Memory usage: %d MB", getUsedMemory());
CCLOGERROR("Failed to load texture: %s", filename.c_str());

// 调试断言
CCASSERT(node != nullptr, "Node should not be null");
```

### 7.3 常见问题排错指南

#### 问题 1：帧率低（FPS < 30）

```
排查步骤：
1. 开启 DebugStats，查看 draw_calls 和 vertices
   → draw_calls > 300：需要合批优化
   → vertices > 200K：需要减少多边形
   
2. 开启 Profiler，找到耗时最多的代码段
   → physics > 8ms：减少物理对象或降低求解迭代数
   → update > 15ms：优化游戏逻辑，使用空间分区
   → render > 10ms：检查是否有过多的 glDraw 调用
   
3. 检查是否有内存泄漏
   → TextureCache 是否有未释放的大纹理
   → 是否有循环引用（Rc 循环）
   
日志标志：
  director.setDisplayStats(true);  // 显示 FPS/DC/V 统计
```

#### 问题 2：触摸事件不响应

```
排查步骤：
1. 检查节点是否可见（visible = true）
2. 检查节点的 contentSize 是否设置（0 尺寸无法命中测试）
3. 检查是否有其他节点遮挡（Z-Order 更高的节点消费了触摸）
4. 检查 EventListener 是否正确绑定到 EventDispatcher
5. 检查 Widget::setTouchEnabled(true)

调试命令（控制台）：
  "nodes"  → 列出所有节点及触摸状态
  "events" → 列出所有活跃事件监听器
```

#### 问题 3：物理碰撞不正确

```
排查步骤：
1. 检查碰撞掩码（bitmask）是否正确设置
   category_bitmask & other.collision_bitmask != 0 才会碰撞
   
2. 检查形状是否正确
   使用调试绘制：PhysicsWorld::setDebugDrawMask(DEBUGDRAW_ALL)
   → 绿色：动态体
   → 蓝色：静态体
   → 红色：传感器
   
3. 检查物理体是否休眠
   PhysicsBody::setSleepingEnabled(false)  // 禁用休眠测试
   
4. 检查物理更新频率
   PhysicsWorld::setUpdateRate(1)  // 确保每帧更新

日志：
  CCLOG("Contact: A=%d, B=%d, impulse=%f",
        bodyA->getTag(), bodyB->getTag(), contact->getImpulse());
```

#### 问题 4：动画播放异常

```
排查步骤：
1. 检查 SpriteFrameCache 是否已加载 plist
   SpriteFrameCache::getInstance()->addSpriteFramesWithFile("anim.plist")
   
2. 检查帧名称是否正确
   SpriteFrame* frame = SpriteFrameCache::getInstance()->getSpriteFrameByName("frame_00.png")
   CCASSERT(frame, "Frame not found")
   
3. 检查 Animation 对象是否正确
   CCLOG("Animation frames: %d, delay: %f", 
         animation->getFrames().size(), animation->getDelayPerUnit())
         
4. 检查 Animate Action 是否在运行
   CCLOG("Running actions: %d", sprite->getNumberOfRunningActions())
```

#### 问题 5：音频不播放

```
排查步骤：
1. 检查音频文件路径是否存在
   CCLOG("File exists: %d", FileUtils::getInstance()->isFileExist(audioPath))
   
2. 检查音频格式是否支持（MP3/OGG/WAV）
   → iOS: MP3 推荐
   → Android: OGG 推荐
   → Rust: rodio 支持 WAV/MP3/OGG/FLAC
   
3. 检查音量设置
   CCLOG("Volume: %f", AudioEngine::getMasterVolume())
   CCLOG("Audio ID: %d", audioID)  // -1 = 播放失败
   
4. 检查设备音频权限（移动端）
```

#### 问题 6：资源加载失败

```
排查步骤：
1. 检查资源搜索路径
   auto paths = FileUtils::getInstance()->getSearchPaths();
   for (auto& p : paths) CCLOG("Search: %s", p.c_str());
   
2. 检查文件名大小写（iOS/Android 文件系统区分大小写）
   
3. 检查 ZIP 包加密（如果使用了资源包加密）

Rust 版错误类型检查：
  match resource_manager.load_texture("res/bg.png") {
      Err(ResourceError::FileNotFound { path, .. }) => {
          log::error!("File not found: {}", path.display())
      }
      Err(ResourceError::InvalidFormat { expected, actual, .. }) => {
          log::error!("Invalid format: expected {}, got {}", expected, actual)
      }
      _ => {}
  }
```

### 7.4 调试控制台命令

Rust 版 DebugConsole 支持以下命令：

| 命令 | 说明 |
|---|---|
| `help` | 显示所有可用命令 |
| `stats` | 显示性能统计信息 |
| `profile <name>` | 开始/停止一个性能分析 scope |
| `set <key> <value>` | 设置调试变量 |
| `listvars` | 列出所有调试变量 |
| `clear` | 清除控制台输出 |
| `runscript <code>` | 执行调试脚本 |
| `quit` | 退出游戏 |

C++ 版 Console 在 TCP 端口 5678 监听（telnet 连接）：
```bash
telnet localhost 5678
# 支持命令：
> fps          # 显示 FPS
> node info <tag>  # 节点信息
> texture info # 纹理缓存信息
> exit         # 退出连接
```

### 7.5 崩溃分析流程

```
崩溃发生 → 捕获堆栈（Rust: panic hook / C++: signal handler）
  ↓
保存崩溃日志
  ├── 崩溃时间戳
  ├── 异常类型（SIGSEGV / NullPointer / etc.）
  ├── 堆栈调用链
  ├── 寄存器状态
  └── 最近 100 条日志记录
  ↓
分析崩溃原因
  ├── NULL 指针：Rust 的 Option<T> 替代，检查 .unwrap() 调用
  ├── 内存越界：开启 AddressSanitizer（-fsanitize=address）
  ├── 悬空指针：Rust 借用检查器防止，C++ 使用智能指针
  └── 死锁：Rust 使用 Arc<Mutex<T>>，检查锁获取顺序
```

### 7.6 日志文件位置

| 平台 | 日志路径 |
|---|---|
| iOS | `~/Library/Caches/app-name/cocos2d.log` |
| Android | `/sdcard/Android/data/com.xxx/files/cocos2d.log` |
| Desktop | `./cocos2d.log` |
| Rust Debug | `./cocos2d-rust.log` (env_logger) |

**设置日志级别：**
```bash
# Rust（通过环境变量）
RUST_LOG=debug ./my_game       # 显示所有级别
RUST_LOG=warn ./my_game        # 只显示 warn 及以上
RUST_LOG=cocos2d_rust=trace ./my_game  # 只显示本库的 trace 级别
```

