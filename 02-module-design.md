# Cocos2d-x 功能模块划分文档

> 覆盖：`cocos2d-x`（C++）/ `cocos4`（TypeScript）/ `cocos2d-rust`（Rust）三个子项目  
> 重点分析 Component 系统、模块交互关系及对外接口

---

## 目录

1. [外部依赖全扫描](#1-外部依赖全扫描)
2. [模块架构总览](#2-模块架构总览)
3. [核心模块详解](#3-核心模块详解)
   - 3.1 Base 基础模块
   - 3.2 Scene Graph 场景图模块
   - 3.3 Renderer 渲染模块
   - 3.4 Action 动作模块
   - 3.5 Physics 物理模块
   - 3.6 Audio 音频模块
   - 3.7 Network 网络模块
   - 3.8 UI 界面模块
   - 3.9 Animation 动画模块
   - 3.10 Platform 平台模块
   - 3.11 3D 模块
   - 3.12 Tilemap 地图模块
4. [重点分析：Component 系统](#4-重点分析component-系统)
5. [模块交互关系图](#5-模块交互关系图)
6. [API / RPC 对外接口说明](#6-api--rpc-对外接口说明)
7. [每个功能对应的具体实现类](#7-每个功能对应的具体实现类)

---

## 1. 外部依赖全扫描

### 1.1 cocos2d-x（C++）外部依赖

| 依赖库 | 版本 | 用途 | 协议 |
|---|---|---|---|
| **Chipmunk2D** | 7.x | 2D 物理引擎 | MIT |
| **FreeType** | 2.x | 字体渲染（TTF/OTF） | FTL/GPL2 |
| **libpng** | 1.6.x | PNG 图片解码 | libpng License |
| **libjpeg-turbo** | - | JPEG 图片解码 | BSD/LGPL |
| **libwebp** | - | WebP 图片支持 | BSD |
| **zlib** | 1.2.x | 数据压缩（ZIP/GZIP） | zlib License |
| **libcurl** | 7.x | HTTP 网络请求 | MIT-like |
| **OpenSSL** | - | HTTPS/WSS 加密 | Apache/SSLeay |
| **OpenAL-Soft** | - | 3D 音频（iOS 用系统 OpenAL） | LGPL2 |
| **lua** | 5.3 | Lua 脚本绑定 | MIT |
| **Box2D** | 2.3 | 可选 2D 物理（extensions） | zlib |
| **cocos2d-JSBinding** | - | JavaScript 绑定（SpiderMonkey/V8） | MPL/BSD |
| **OpenGL ES** | 2.0/3.0 | 图形渲染 API | 系统级 |
| **tinyxml2** | - | XML 解析（TMX 地图） | zlib |
| **boost** | 可选 | 仅在特定平台 | BSL |
| **sqlite3** | - | 本地存储（UserDefault） | Public Domain |

### 1.2 cocos4（TypeScript）外部依赖

```json
// package.json 依赖
{
  "dependencies": {
    "@types/node": "18+",        // Node.js 类型定义
    "typescript": "5.x",         // TypeScript 编译器
    "babel": "^7.x",             // JS 转译
    "jest": "^29.x",             // 单元测试框架
    "eslint": "^8.x",            // 代码规范检查
    "typedoc": "latest"          // API 文档生成
  }
}
```

| 内置引擎模块 | 功能 |
|---|---|
| `spine-core` | Spine 骨骼动画运行时 |
| `dragonbones` | DragonBones 骨骼动画 |
| `bullet` (Native) | 3D 物理引擎（Bullet Physics） |
| `box2d` | 2D 物理（Wasm 版） |
| `jsb-*` | JavaScript Binding 到 C++ 层 |
| `webgpu` | 实验性 WebGPU 渲染后端 |
| `xr` | XR（VR/AR）支持模块 |

### 1.3 cocos2d-rust 外部依赖（Cargo.toml）

| Crate | 版本 | 用途 |
|---|---|---|
| `winit` | 0.29 | 窗口管理、事件循环 |
| `glow` | 0.13 | OpenGL 封装（跨平台） |
| `glutin` | 0.31 | OpenGL 上下文创建 |
| `glutin-winit` | 0.4 | glutin + winit 集成 |
| `image` | 0.25.9 | 图片加载（PNG/JPEG/WebP 等） |
| `rodio` | 0.21 | 音频播放（基于 CPAL） |
| `serde` | 1.0 | 序列化/反序列化框架 |
| `serde_json` | 1.0 | JSON 解析 |
| `log` | 0.4 | 日志门面 |
| `env_logger` | 0.11 | 日志实现（控制台输出） |
| `rand` | 0.8 | 随机数生成 |
| `regex` | 1.10 | 正则表达式（文本处理） |
| `plist` | 1.7 | plist 文件解析（iOS 资源格式） |
| `url` | 2.5 | URL 解析（网络模块） |
| `raw-window-handle` | 0.5 | 跨平台窗口句柄 |

---

## 2. 模块架构总览

```
cocos2d-x Engine
├── base/           ← 核心基础设施（Director, Scheduler, EventDispatcher, Ref计数）
├── 2d/             ← 2D 渲染节点（Node, Sprite, Label, Layer, Scene, Actions）
├── 3d/             ← 3D 扩展（Mesh, Sprite3D, Terrain, Skybox）
├── renderer/       ← 渲染后端（OpenGL 命令队列, Shader, Texture, Pipeline）
├── physics/        ← 物理引擎（PhysicsWorld, Body, Shape, Joint, Contact）
├── ui/             ← UI 组件库（Widget, Button, Layout, ScrollView 等）
├── audio/          ← 音频系统（AudioEngine, SimpleAudioEngine）
├── network/        ← 网络（HttpClient, WebSocket, SocketIO）
├── animation/      ← 动画（SpriteFrame, Animation, AnimationCache）
├── math/           ← 数学库（Vec2/3/4, Mat4, Quaternion, Rect）
├── platform/       ← 平台抽象（FileUtils, Application, Thread, Device）
├── storage/        ← 持久化（UserDefault, LocalStorage）
├── tilemap/        ← 瓦片地图（TMX, Fast TMX）
├── extensions/     ← 扩展功能（AssetsManager, GUI, Particle3D）
└── scripting/      ← 脚本绑定（Lua, JavaScript V8/SpiderMonkey）
```

---

## 3. 核心模块详解

### 3.1 Base 基础模块

**职责：** 引擎生命周期、内存管理、事件系统、调度系统  
**路径：** `cocos2d-x/cocos/base/` | `cocos2d-rust/src/base/`

#### 核心实现类

| 类名 | 文件 | 作用 |
|---|---|---|
| `Director` | `CCDirector.cpp/h` | 引擎入口单例，管理场景、帧循环、渲染 |
| `Scheduler` | `CCScheduler.cpp/h` | 定时器和每帧更新调度 |
| `ActionManager` | `CCActionManager.cpp/h` | 所有动作的执行和管理 |
| `EventDispatcher` | `CCEventDispatcher.cpp/h` | 事件发布/订阅中心 |
| `AutoreleasePool` | `CCAutoreleasePool.cpp/h` | 自动释放池（类 ObjC ARC） |
| `UserDefault` | `CCUserDefault.cpp/h` | 持久化键值存储 |
| `Console` | `CCConsole.cpp/h` | 调试控制台（TCP 端口 5678） |
| `Profiling` | `CCProfiling.cpp/h` | 性能分析器 |
| `Configuration` | `CCConfiguration.cpp/h` | OpenGL 能力检测配置 |
| `AsyncTaskPool` | `CCAsyncTaskPool.cpp/h` | 异步任务线程池（C++） |

**Rust 版额外实现：**

| 类名 | 文件 | 作用 |
|---|---|---|
| `AsyncTask` | `base/async_task.rs` | 完整的异步任务系统（TaskGroup, ThreadPool） |
| `ResourceManager` | `base/resource_manager.rs` | 资源加载/缓存/释放管理器 |
| `NotificationCenter` | `base/notification_center.rs` | 通知中心（广播消息） |
| `ScriptBinding` | `base/script_binding.rs` | Lua/JS 脚本绑定框架 |
| `DebugConsole` | `base/debug_console.rs` | 增强调试控制台 |
| `DebugProfiler` | `base/debug_profiler.rs` | 详细性能分析器 |

#### Scheduler 调度接口

```rust
// Rust 版 Scheduler 接口
impl Scheduler {
    // 按间隔调度
    fn schedule(&mut self, key: &str, interval: f32, repeat: i32, callback: TimerCallback);
    // 每帧调度（priority 越小越优先）
    fn schedule_update(&mut self, key: &str, priority: i32, callback: Rc<dyn Fn(f32)>);
    // 延迟调度
    fn schedule_once(&mut self, key: &str, delay: f32, callback: TimerCallback);
    // 取消调度
    fn unschedule(&mut self, key: &str);
    fn unschedule_all(&mut self);
    // 暂停/恢复
    fn pause_target(&mut self, key: &str);
    fn resume_target(&mut self, key: &str);
    // 时间缩放（慢动作/快进）
    fn set_time_scale(&mut self, time_scale: f32);
    fn update(&mut self, dt: f32);
}
```

---

### 3.2 Scene Graph 场景图模块

**职责：** 节点树管理、坐标变换、渲染遍历  
**路径：** `cocos2d-x/cocos/2d/CCNode*` | `cocos2d-rust/src/scene/`

#### 节点层次结构

```
Node（基类）
├── Scene（场景，PhysicsWorld 容器）
├── Layer（层，已标记为 deprecated）
│   ├── LayerColor（彩色背景层）
│   └── LayerGradient（渐变背景层）
├── Sprite（精灵）
│   ├── SpriteBatchNode（批量精灵，性能优化）
│   └── SpritePolygon（多边形精灵）
├── Label（文本标签）
│   ├── LabelTTF（TTF 字体标签）
│   ├── LabelAtlas（图集字体标签）
│   └── LabelBMFont（位图字体标签）
├── Menu（菜单节点）
│   └── MenuItem（菜单项）
│       ├── MenuItemImage（图片菜单项）
│       ├── MenuItemLabel（文字菜单项）
│       └── MenuItemToggle（切换菜单项）
├── DrawNode（矢量绘制节点）
├── ClippingNode（剪裁节点，支持 Stencil）
├── ProgressTimer（进度条节点）
├── MotionStreak（运动轨迹节点）
├── RenderTexture（渲染到纹理）
├── ParallaxNode（视差节点）
├── AtlasNode（图集基础节点）
└── ProtectedNode（受保护节点，UI 基类）
    └── Widget（UI 基础组件，见 3.8）
```

#### Node 关键接口

```cpp
// C++ 核心接口（CCNode.h）
class Node {
    // 子节点管理
    virtual void addChild(Node* child);
    virtual void addChild(Node* child, int localZOrder);
    virtual void addChild(Node* child, int localZOrder, int tag);
    virtual void removeChild(Node* child, bool cleanup = true);
    virtual void removeAllChildren();
    virtual Node* getChildByTag(int tag);
    virtual Node* getChildByName(const std::string& name);
    
    // 动作
    virtual Action* runAction(Action* action);
    virtual void stopAction(Action* action);
    virtual void stopActionByTag(int tag);
    virtual void stopAllActions();
    virtual Action* getActionByTag(int tag);
    
    // 调度
    void schedule(SEL_SCHEDULE selector, float interval);
    void scheduleUpdate();
    void unschedule(SEL_SCHEDULE selector);
    void unscheduleAllSelectors();
    
    // 变换
    virtual void setPosition(const Vec2& pos);
    virtual Vec2 getPosition() const;
    virtual void setRotation(float rot);
    virtual void setScale(float scale);
    virtual void setAnchorPoint(const Vec2& anchor);
    
    // 坐标转换
    Vec2 convertToWorldSpace(const Vec2& nodePoint) const;
    Vec2 convertToNodeSpace(const Vec2& worldPoint) const;
    
    // 生命周期
    virtual void onEnter();           // 进入场景时
    virtual void onExit();            // 离开场景时
    virtual void onEnterTransitionDidFinish(); // 过渡完成
    virtual void cleanup();           // 清理资源
    virtual void update(float delta); // 每帧更新（需 scheduleUpdate）
    virtual void draw(Renderer*, const Mat4&, uint32_t); // 绘制
    virtual void visit(Renderer*, const Mat4&, uint32_t); // 遍历子树
}
```

---

### 3.3 Renderer 渲染模块

**职责：** 渲染命令收集、排序、批处理、OpenGL 调用  
**路径：** `cocos2d-x/cocos/renderer/` | `cocos2d-rust/src/renderer/`

#### 渲染流水线

```
Scene::render()
  └── Scene::visit()
        └── Node::visit()（递归）
              └── Node::draw()→ push RenderCommand
                    ↓
              Renderer::render()
                ├── 按 Z-Order 排序
                ├── 批处理合并（QuadCommand → 批次）
                └── OpenGL 调用：
                      ├── glBindTexture()
                      ├── glBindBuffer()
                      ├── glDrawElements()
                      └── glFlush()
```

#### Rust 渲染器实现类

| 文件 | 类 | 作用 |
|---|---|---|
| `renderer/renderer.rs` | `Renderer` | 主渲染器（命令队列 + OpenGL） |
| `renderer/command.rs` | `RenderCommand`, `QuadCommand`, `MeshCommand` | 渲染命令类型 |
| `renderer/command_queue.rs` | `CommandQueue` | 渲染命令排序队列 |
| `renderer/batch_renderer.rs` | `BatchRenderer` | 自动合批渲染器 |
| `renderer/optimized_batch_renderer.rs` | `OptimizedBatchRenderer` | 优化版合批（减少 draw call）|
| `renderer/instanced_renderer.rs` | `InstancedRenderer` | GPU 实例化渲染 |
| `renderer/material.rs` | `Material` | 材质（shader + uniforms）|
| `renderer/pipeline.rs` | `PipelineState` | 渲染管线状态 |
| `renderer/texture.rs` | `Texture2D` | 2D 纹理（像素格式+采样器）|
| `renderer/framebuffer.rs` | `Framebuffer` | 帧缓冲对象（FBO）|
| `renderer/post_process.rs` | `PostProcess` | 后处理效果（Bloom, DoF, etc.）|
| `renderer/shader.rs` | `ShaderProgram` | GLSL Shader 程序 |
| `renderer/blend_mode.rs` | `BlendMode` | 混合模式（Alpha/Additive/Multiply）|
| `backend/opengl.rs` | `OpenGLBackend` | OpenGL 底层封装 |

---

### 3.4 Action 动作模块

**职责：** 提供可组合的时间驱动动画效果  
**路径：** `cocos2d-x/cocos/2d/CCAction*` | `cocos2d-rust/src/action/`

#### Rust 实现类

| 文件 | 主要类/trait | 作用 |
|---|---|---|
| `action/action.rs` | `Action`, `FiniteTimeAction`, `ActionInterval` | 动作 trait 定义 |
| `action/action_interval.rs` | `MoveTo`, `MoveBy`, `RotateTo`, `ScaleTo`, `FadeTo`, `TintTo`, `DelayTime`, `BezierTo` | 间隔动作（持续时间内变化）|
| `action/action_instant.rs` | `CallFunc`, `FlipX`, `Show`, `Hide`, `Place`, `RemoveSelf` | 瞬时动作（立即执行）|
| `action/action_composite.rs` | `Sequence`, `Spawn`, `Repeat`, `RepeatForever`, `ReverseTime` | 组合动作 |
| `action/action_ease.rs` | `EaseIn`, `EaseOut`, `EaseSineIn`, `EaseBounceOut` 等 30+ | 缓动动作 |
| `action/action_repeat.rs` | `Repeat`, `RepeatForever` | 重复动作 |
| `action/easing.rs` | 缓动函数 | 各种时间映射函数 |
| `action/tween_functions.rs` | Tween 函数集合 | 插值计算工具 |
| `action/camera_follow.rs` | `CameraFollow` | 摄像机跟随动作 |

---

### 3.5 Physics 物理模块

**职责：** 刚体动力学、碰撞检测、关节约束  
**路径：** `cocos2d-x/cocos/physics/` | `cocos2d-rust/src/physics/`

#### C++ Chipmunk2D 包装类

| 类 | 文件 | 作用 |
|---|---|---|
| `PhysicsWorld` | `CCPhysicsWorld.cpp/h` | 物理世界，包装 cpSpace |
| `PhysicsBody` | `CCPhysicsBody.cpp/h` | 物理刚体，包装 cpBody |
| `PhysicsShape` | `CCPhysicsShape.cpp/h` | 碰撞形状（Circle/Box/Polygon） |
| `PhysicsJoint` | `CCPhysicsJoint.cpp/h` | 约束关节（Pin/Slide/Motor/Spring 等）|
| `PhysicsContact` | `CCPhysicsContact.cpp/h` | 碰撞接触信息 |
| `PhysicsContactInfo` | 内部 | 包含接触点、法线、冲量 |

#### Rust 物理实现

| 文件 | 主要类 | 作用 |
|---|---|---|
| `physics/physics_2d.rs` | `PhysicsWorld`, `PhysicsBody`, `PhysicsShape`, `PhysicsJoint`, `PhysicsContact` | 完整 2D 物理系统 |
| `physics/physics_3d.rs` | `Physics3DWorld`, `Physics3DBody`, `Physics3DShape`, `Physics3DConstraint` | 3D 物理系统 |

---

### 3.6 Audio 音频模块

**职责：** 背景音乐、音效播放、3D 空间音频  
**路径：** `cocos2d-x/cocos/audio/` | `cocos2d-rust/src/audio/`

#### 实现类

| 类 | 文件 | 作用 |
|---|---|---|
| `AudioEngine` | `audio_engine.rs` | 主音频引擎（rodio 封装）|
| `AudioPlayer` | `audio_player.rs` | 单个音频播放器 |
| `AudioSource` | `audio_player.rs` | 音频数据源（位置、速度等 3D 属性）|
| `AudioBuffer` | `audio_player.rs` | 音频数据缓冲区 |
| `AudioListener` | `audio_player.rs` | 3D 音频监听器（玩家耳朵位置）|
| `Audio3D` | `audio3d.rs` | 3D 空间音频系统 |
| `SoundGenerator` | `sound_generator.rs` | 程序化音效生成（Wave/Sine 等）|

#### AudioEngine 主要接口

```rust
impl AudioEngine {
    // 背景音乐
    fn play_background_music(path: &str, loop: bool) -> i32;
    fn stop_background_music();
    fn pause_background_music();
    fn resume_background_music();
    fn set_background_music_volume(volume: f32); // 0.0~1.0
    
    // 音效
    fn play_effect(path: &str) -> i32;
    fn stop_effect(audio_id: i32);
    fn pause_effect(audio_id: i32);
    fn resume_effect(audio_id: i32);
    fn set_effect_volume(audio_id: i32, volume: f32);
    
    // 全局
    fn set_master_volume(volume: f32);
    fn stop_all();
    fn pause_all();
    fn resume_all();
}
```

---

### 3.7 Network 网络模块

**职责：** HTTP 请求、WebSocket 通信  
**路径：** `cocos2d-x/cocos/network/` | `cocos2d-rust/src/network/`

#### C++ 网络类

| 类 | 文件 | 作用 |
|---|---|---|
| `HttpClient` | `HttpClient.cpp/h` | 异步 HTTP 客户端（libcurl）|
| `HttpRequest` | `HttpRequest.h` | HTTP 请求（GET/POST/PUT/DELETE）|
| `HttpResponse` | `HttpResponse.h` | HTTP 响应 |
| `HttpCookie` | `HttpCookie.cpp/h` | Cookie 管理 |
| `WebSocket` | `WebSocket.cpp/h` | WebSocket 客户端（libwebsockets）|
| `SocketIO` | `SocketIO.cpp/h` | Socket.IO 客户端 |

#### Rust 网络类

| 文件 | 主要类 | 作用 |
|---|---|---|
| `network/http.rs` | `HttpClient`, `HttpRequest`, `HttpResponse` | HTTP 客户端 |
| `network/websocket.rs` | `WebSocket`, `WebSocketConfig`, `WebSocketStats`, `WebSocketManager` | WebSocket 客户端（带重连、心跳）|
| `network/network.rs` | 工具函数 | 网络辅助工具 |

---

### 3.8 UI 界面模块

**职责：** 提供完整的游戏 UI 组件库  
**路径：** `cocos2d-x/cocos/ui/` | `cocos2d-rust/src/ui/`

#### UI 组件类

| 类 | 文件 | 作用 |
|---|---|---|
| `Widget` | `UIWidget.cpp/h` | UI 基类，触摸处理、布局参数 |
| `Button` | `UIButton.cpp/h` | 按钮（支持 Normal/Pressed/Disabled 状态图/颜色）|
| `CheckBox` | `UICheckBox.cpp/h` | 复选框（勾选状态切换）|
| `Slider` | `UISlider.cpp/h` | 滑块（拖动改变值）|
| `TextField` | `UITextField.cpp/h` | 文本输入框（IME 输入法支持）|
| `ImageView` | `UIImageView.cpp/h` | 图片视图 |
| `Text` | `UIText.cpp/h` | 文本标签（支持 TTF/BMFont）|
| `RichText` | `UIRichText.cpp/h` | 富文本（HTML 子集，支持颜色、大小、图片）|
| `LoadingBar` | `UILoadingBar.cpp/h` | 进度条 |
| `Scale9Sprite` | `UIScale9Sprite.cpp/h` | 9 宫格缩放精灵 |
| `Layout` | `UILayout.cpp/h` | 布局容器（Absolute/HBox/VBox/Relative）|
| `ScrollView` | `UIScrollView.cpp/h` | 可滚动视图 |
| `ListView` | `UIListView.cpp/h` | 列表视图（动态加载）|
| `PageView` | `UIPageView.cpp/h` | 翻页视图 |
| `EditBox` | `UIEditBox/UIEditBox.h` | 系统原生编辑框（支持键盘类型）|
| `VideoPlayer` | `UIVideoPlayer.h` | 视频播放器 |
| `WebView` | `UIWebView.h` | 内嵌 WebView |
| `HBox` | `UIHBox.cpp/h` | 水平布局（Layout 快捷方式）|
| `VBox` | `UIVBox.cpp/h` | 垂直布局（Layout 快捷方式）|

---

### 3.9 Animation 动画模块

**职责：** 帧动画、骨骼动画（Spine/DragonBones）  
**路径：** `cocos2d-x/cocos/2d/CCAnimation*` | `cocos2d-rust/src/animation/`

#### Rust 动画实现类

| 文件 | 主要类 | 作用 |
|---|---|---|
| `animation/sprite_frame.rs` | `SpriteFrame` | 单帧精灵数据 |
| `animation/sprite_frame_cache.rs` | `SpriteFrameCache` | 全局帧缓存（.plist 加载）|
| `animation/animation.rs` | `Animation` | 帧动画序列 |
| `animation/animation_cache.rs` | `AnimationCache` | 全局动画缓存 |
| `animation/animate.rs` | `Animate` | 播放帧动画的 Action |
| `animation/spine.rs` | `Skeleton`, `SkeletonData`, `AnimationState`, `Bone`, `Skin`, `Slot`, `SpineEventData` | Spine 骨骼动画完整实现 |
| `animation/dragonbones.rs` | `DragonBonesArmatureData`, `DragonBonesBone`, `DragonBonesAnimation`, `DragonBonesArmature` | DragonBones 骨骼动画 |

---

### 3.10 Platform 平台模块

**职责：** 跨平台文件访问、应用生命周期、图片加载  
**路径：** `cocos2d-x/cocos/platform/` | `cocos2d-rust/src/platform/`

#### 实现类

| 类 | 文件 | 作用 |
|---|---|---|
| `FileUtils` | `CCFileUtils.cpp/h` | 文件系统访问（搜索路径、ZIP 包内资源）|
| `Application` | `CCApplication*.cpp/h` | 应用程序框架（各平台实现）|
| `Device` | `CCDevice.h` | 设备信息（DPI、屏幕尺寸等）|
| `Image` | `CCImage.cpp/h` | 图片加载/解码（PNG/JPG/WebP/TGA 等）|
| `GLView` | `CCGLView*.cpp/h` | OpenGL 视图（各平台实现）|
| `Thread` | `CCThread.h` | 线程工具 |
| `UserDefault` | `CCUserDefault*.cpp/h` | 持久化键值存储（各平台实现）|

---

### 3.11 3D 模块

**职责：** 3D 模型渲染、骨骼蒙皮、地形、天空盒  
**路径：** `cocos2d-x/cocos/3d/` | `cocos2d-rust/src/_3d/`

| C++ 类 | 文件 | 作用 |
|---|---|---|
| `Sprite3D` | `CCSprite3D.cpp/h` | 3D 精灵（.c3b/.obj 模型）|
| `Mesh` | `CCMesh.cpp/h` | 3D 网格数据 |
| `MeshSkin` | `CCMeshSkin.cpp/h` | 蒙皮数据（骨骼权重）|
| `Skeleton3D` | `CCSkeleton3D.cpp/h` | 3D 骨骼 |
| `Animate3D` | `CCAnimate3D.cpp/h` | 3D 动画动作 |
| `Animation3D` | `CCAnimation3D.cpp/h` | 3D 动画数据 |
| `Terrain` | `CCTerrain.cpp/h` | 高度图地形（LOD 优化）|
| `Skybox` | `CCSkybox.cpp/h` | 天空盒（立方体纹理）|
| `BillBoard` | `CCBillBoard.cpp/h` | 公告板（始终朝向摄像机）|
| `Bundle3D` | `CCBundle3D.cpp/h` | .c3b/.c3t 3D 资源包解析 |
| `ObjLoader` | `CCObjLoader.cpp/h` | .obj 格式 3D 模型加载 |

---

### 3.12 Tilemap 地图模块

**职责：** TMX 格式瓦片地图加载和渲染  
**路径：** `cocos2d-x/cocos/2d/CCTMXTiledMap*` | `cocos2d-rust/src/tilemap/`

| Rust 类 | 文件 | 作用 |
|---|---|---|
| `TmxParser` | `tmx_parser.rs` | TMX XML 文件解析器 |
| `TmxMap` | `tmx_parser.rs` | 地图数据（包含层、瓦片集）|
| `TmxTileset` | `tmx_parser.rs` | 瓦片集数据 |
| `TmxLayerRaw` | `tmx_parser.rs` | 地图层（瓦片/对象/图像层）|
| `TmxObject` | `tmx_parser.rs` | 地图对象（矩形/椭圆/多边形）|
| `TileMap` | `tilemap_layer.rs` | 渲染层（含 Fast 渲染优化）|
| `TilemapInfo` | `tilemap_info.rs` | 解析后的地图元信息 |

---

## 4. 重点分析：Component 系统

### 4.1 cocos2d-x C++ Component

#### 核心类结构

```cpp
// CCComponent.h
class Component : public Ref {
    virtual void onEnter();      // 节点进入场景
    virtual void onExit();       // 节点离开场景
    virtual void update(float delta); // 每帧更新
    virtual bool serialize(void* r);  // 序列化（Editor 用）
    virtual bool isEnabled() const;   // 是否启用
    virtual void setEnabled(bool b);  // 设置启用
    
    const std::string& getName() const; // 获取名称
    void setName(const std::string&);   // 设置名称
    void setOwner(Node* owner);         // 设置宿主节点
    Node* getOwner() const;             // 获取宿主节点
    
protected:
    Node*  _owner;    // 宿主节点（弱引用）
    std::string _name; // 组件名称（唯一 key）
    bool _enabled;    // 是否启用
};

// CCComponentContainer.h（节点内部用）
class ComponentContainer {
    bool add(Component* com);
    bool remove(const std::string& name);
    void removeAll();
    Component* get(const std::string& name) const; // 按名称查找
    void visit(float delta); // 遍历更新所有组件
    bool isEmpty() const;
};
```

#### 生命周期

```
Node::addChild()
  └── ComponentContainer::add()
        └── Component::onEnter() ← 进入场景时调用

每帧：Director::mainLoop()
  └── Scheduler::update()
        └── ComponentContainer::visit()
              └── Component::update(dt)

Node::removeFromParent()
  └── Component::onExit()
```

#### 使用示例（C++）

```cpp
class AIComponent : public Component {
    void update(float dt) override {
        // 每帧 AI 逻辑
        auto owner = getOwner();
        owner->setPosition(owner->getPosition() + Vec2(1, 0) * dt);
    }
};

// 使用
auto player = Sprite::create("player.png");
auto ai = AIComponent::create();
ai->setName("AI");
player->addComponent(ai);
```

### 4.2 cocos4 TypeScript Component（ECS 风格）

cocos4 大幅强化了组件系统，类似 Unity 的 MonoBehaviour：

#### 生命周期顺序

```
onLoad()          ← 组件加载（节点激活前）
start()           ← 第一次 update() 前调用（仅一次）
update(dt)        ← 每帧（可能多次/帧）
lateUpdate(dt)    ← 每帧末（所有 update 之后）
onEnable()        ← 组件启用
onDisable()       ← 组件禁用
onDestroy()       ← 组件销毁
onFocusInEditor() ← 编辑器专用
onLostFocusInEditor() ← 编辑器专用
```

#### cocos4 内置 Component 列表

| 组件 | 命名空间 | 说明 |
|---|---|---|
| `Sprite` | 2d | 精灵渲染 |
| `UITransform` | 2d | UI 变换（尺寸、锚点）|
| `UIRenderer` | 2d | UI 渲染器基类 |
| `Graphics` | 2d | 矢量图形绘制 |
| `Label` | 2d | 文字渲染 |
| `RichText` | 2d | 富文本渲染 |
| `Button` | ui | 按钮交互 |
| `Layout` | ui | 自动布局 |
| `ScrollView` | ui | 滚动视图 |
| `Widget` | ui | 对齐适配 |
| `Animation` | animation | 动画控制器 |
| `SkeletalAnimation` | animation | 骨骼动画（Spine/DragonBones）|
| `Camera` | 3d | 摄像机 |
| `DirectionalLight` | 3d | 平行光 |
| `PointLight` | 3d | 点光源 |
| `SpotLight` | 3d | 聚光灯 |
| `RigidBody2D` | physics-2d | 2D 刚体 |
| `Collider2D` | physics-2d | 2D 碰撞器 |
| `RigidBody` | physics | 3D 刚体 |
| `Collider` | physics | 3D 碰撞器 |
| `AudioSource` | audio | 音频源 |
| `VideoPlayer` | ui | 视频播放器 |
| `WebView` | ui | WebView |
| `ParticleSystem2D` | particle-2d | 2D 粒子系统 |
| `ParticleSystem` | particle | 3D 粒子系统 |
| `Terrain` | terrain | 地形 |
| `TiledMap` | tiledmap | 瓦片地图 |
| `SpineSkeletonAnimation` | spine | Spine 动画 |

#### 自定义组件模板（cocos4）

```typescript
@ccclass('MyComponent')
class MyComponent extends Component {
    @serializable
    @editable
    speed: number = 100;
    
    // 仅调用一次
    onLoad() {
        this.node.on(NodeEventType.TOUCH_START, this.onTouch, this);
    }
    
    // 每帧
    update(dt: number) {
        this.node.setPosition(this.node.position.x + this.speed * dt, 0, 0);
    }
    
    onTouch(event: EventTouch) {
        // 处理触摸
    }
    
    onDestroy() {
        this.node.off(NodeEventType.TOUCH_START, this.onTouch, this);
    }
}
```

### 4.3 cocos2d-rust Component trait

```rust
// base/mod.rs
pub trait Component {
    fn get_name(&self) -> &str;
    fn on_enter(&mut self);
    fn on_exit(&mut self);
    fn update(&mut self, delta: f32);
    fn is_enabled(&self) -> bool;
    fn set_enabled(&mut self, enabled: bool);
}

// 使用示例
struct HealthComponent {
    name: String,
    enabled: bool,
    health: f32,
    max_health: f32,
}

impl Component for HealthComponent {
    fn get_name(&self) -> &str { &self.name }
    fn on_enter(&mut self) {}
    fn on_exit(&mut self) {}
    fn update(&mut self, _dt: f32) {
        if self.health <= 0.0 { /* 死亡逻辑 */ }
    }
    fn is_enabled(&self) -> bool { self.enabled }
    fn set_enabled(&mut self, e: bool) { self.enabled = e; }
}
```

---

## 5. 模块交互关系图

```mermaid
graph TD
    A["Director（主循环）"] -->|"mainLoop()"| B["Scheduler（调度）"]
    A -->|"渲染帧"| C["Renderer（渲染）"]
    A -->|"场景切换"| D["Scene（场景）"]
    A -->|"事件分发"| E["EventDispatcher（事件）"]
    A -->|"动作更新"| F["ActionManager（动作）"]
    
    D -->|"visit 递归"| G["Node Tree（节点树）"]
    G -->|"draw 命令"| C
    G -->|"物理绑定"| H["PhysicsWorld（物理）"]
    G -->|"挂载 Component"| I["ComponentContainer（组件容器）"]
    
    C -->|"纹理查找"| J["TextureCache（纹理缓存）"]
    C -->|"Shader 使用"| K["ShaderCache（Shader 缓存）"]
    C -->|"渲染管线"| L["OpenGL Backend（OpenGL）"]
    
    E -->|"触摸/键盘事件"| G
    F -->|"每帧更新"| G
    B -->|"定时回调"| G
    
    M["AudioEngine（音频）"] -->|"独立线程"| N["rodio/OpenAL"]
    O["HttpClient（HTTP）"] -->|"异步线程"| P["libcurl/reqwest"]
    Q["WebSocket（WS）"] -->|"异步线程"| R["libwebsockets/ws"]
    
    S["ResourceManager（资源）"] -->|"加载"| J
    S -->|"加载"| T["AnimationCache（动画缓存）"]
    S -->|"加载"| U["SpriteFrameCache（帧缓存）"]
    
    V["AsyncTask（异步任务）"] -->|"线程池"| W["std::thread / ThreadPool"]
```

---

## 6. API / RPC 对外接口说明

### 6.1 C++ 公共 API

#### Director（核心入口）

```cpp
// 获取单例
Director* Director::getInstance();

// 场景管理
void runWithScene(Scene* scene);         // 启动第一个场景
void replaceScene(Scene* scene);         // 替换当前场景
void pushScene(Scene* scene);            // 压栈（可以 pop 回来）
void popScene();                         // 弹出，回到上一个场景
void popToRootScene();                   // 弹出到根场景

// 时间控制
float getDeltaTime() const;             // 获取帧时间
void pause();                           // 暂停主循环
void resume();                          // 恢复主循环
void setAnimationInterval(double);      // 设置目标帧率（1.0/60.0）

// 分辨率适配
void setDesignResolutionSize(float w, float h, ResolutionPolicy policy);
Size getWinSize() const;
Size getVisibleSize() const;
Vec2 getVisibleOrigin() const;
```

#### EventDispatcher（事件系统）

```cpp
// 添加触摸监听器
void addEventListenerWithSceneGraphPriority(EventListener* listener, Node* node);
void addEventListenerWithFixedPriority(EventListener* listener, int fixedPriority);

// 移除监听器
void removeEventListener(EventListener* listener);
void removeEventListenersForType(EventListener::Type type);
void removeAllEventListeners();

// 分发自定义事件
void dispatchCustomEvent(const std::string& eventName, void* optionalUserData = nullptr);
void dispatchEvent(Event* event);
```

#### HttpClient（HTTP）

```cpp
// 发送异步请求
void HttpClient::getInstance()->send(HttpRequest* request);
void HttpClient::getInstance()->sendImmediate(HttpRequest* request);

// 回调设置
request->setResponseCallback([](HttpClient* client, HttpResponse* response){
    if (response->isSucceed()) {
        std::vector<char>* data = response->getResponseData();
    }
});
```

### 6.2 Rust 公共 API

#### Director

```rust
// 获取单例（线程不安全，单线程使用）
Director::get_instance() -> RefPtr<Director>

// 场景管理
director.run_with_scene(scene: RefPtr<Scene>);
director.replace_scene(scene: RefPtr<Scene>);
director.push_scene(scene: RefPtr<Scene>);
director.pop_scene();

// 渲染
director.set_animation_interval(interval: f64);  // 1.0/60.0
director.main_loop(dt: f32);

// 分辨率
director.set_design_resolution_size(w: f32, h: f32, policy: ResolutionPolicy);
director.get_win_size() -> Size;
director.get_visible_size() -> Size;
```

#### Node API

```rust
node.set_position(pos: Vec2);
node.get_position() -> Vec2;
node.set_scale(s: f32);
node.set_rotation(deg: f32);
node.set_anchor_point(anchor: Vec2);
node.set_content_size(size: Size);
node.set_visible(visible: bool);
node.add_child(child: Rc<RefCell<Node>>);
node.remove_child(child: &Rc<RefCell<Node>>, cleanup: bool);
node.run_action(action: Box<dyn Action>);
node.stop_all_actions();
node.add_component(name: &str, component: Box<dyn Component>);
node.get_component(name: &str) -> Option<&dyn Component>;
```

#### PhysicsWorld API

```rust
world.set_gravity(gravity: Vec2);
world.add_body(body: PhysicsBody) -> usize;  // 返回 body id
world.remove_body(body_id: usize);
world.set_speed(speed: f32);  // 物理模拟速度倍率
world.step(dt: f32);          // 步进物理模拟
world.ray_cast(start: Vec2, end: Vec2) -> Vec<RayCastInfo>;
world.query_point(point: Vec2) -> Vec<QueryInfo>;
world.query_rect(rect: Rect) -> Vec<QueryInfo>;
world.set_on_contact(callback: Box<dyn Fn(&PhysicsContact)>);
```

### 6.3 cocos4 TypeScript 事件 API

```typescript
// 节点事件监听
node.on(NodeEventType.TOUCH_START, handler, target);
node.on(NodeEventType.TOUCH_MOVE, handler, target);
node.on(NodeEventType.TOUCH_END, handler, target);
node.on(NodeEventType.TRANSFORM_CHANGED, handler, target);

// 自定义事件
node.emit('my-event', data);
node.on('my-event', handler);

// 输入系统
import { input, Input } from 'cc';
input.on(Input.EventType.TOUCH_START, handler, target);
input.on(Input.EventType.KEY_DOWN, handler, target);
input.on(Input.EventType.GAMEPAD_INPUT, handler, target);
```

---

## 7. 每个功能对应的具体实现类及作用

### 7.1 场景管理

| 功能 | C++ 类 | Rust 类 | TypeScript 类 |
|---|---|---|---|
| 运行场景 | `Director::runWithScene()` | `Director::run_with_scene()` | `director.runSceneImmediate()` |
| 场景切换 | `Director::replaceScene()` | `Director::replace_scene()` | `director.loadScene()` |
| 场景压栈 | `Director::pushScene()` | `Director::push_scene()` | - |
| 过渡动画 | `TransitionFade/Slide...` | `FadeTransition`, `SlideTransition` | - |

### 7.2 精灵渲染

| 功能 | C++ 类 | Rust 类 |
|---|---|---|
| 创建精灵 | `Sprite::create(file)` | `Sprite::from_file(file)` |
| 精灵帧 | `Sprite::createWithSpriteFrame()` | `Sprite::from_frame()` |
| 图集 | `SpriteBatchNode` | `BatchRenderer` |
| 9宫格 | `Scale9Sprite` | 待实现 |
| 多边形 | `SpritePolygon` | 待实现 |

### 7.3 动作系统

| 功能 | 实现类 |
|---|---|
| 移动 | `MoveTo`, `MoveBy` |
| 旋转 | `RotateTo`, `RotateBy` |
| 缩放 | `ScaleTo`, `ScaleBy` |
| 淡入淡出 | `FadeIn`, `FadeOut`, `FadeTo` |
| 颜色变化 | `TintTo`, `TintBy` |
| 贝塞尔曲线 | `BezierTo`, `BezierBy`, `CatmullRomTo` |
| 序列 | `Sequence::create(action1, action2, ...)` |
| 并行 | `Spawn::create(action1, action2, ...)` |
| 循环 | `RepeatForever::create(action)` |
| 缓动 | `EaseIn/Out/InOut + 30 种函数` |
| 帧动画 | `Animate::create(animation)` |
| 回调 | `CallFunc`, `CallFuncN` |

### 7.4 UI 组件

| 功能 | C++ 类 | Rust 类 | cocos4 类 |
|---|---|---|---|
| 按钮 | `ui::Button` | `Button` | `Button` (component) |
| 滑块 | `ui::Slider` | `Slider` | `Slider` (component) |
| 文本框 | `ui::TextField` | `TextField` | `EditBox` (component) |
| 滚动视图 | `ui::ScrollView` | `ScrollView` | `ScrollView` (component) |
| 列表视图 | `ui::ListView` | `ListView` | `ScrollView + layout` |
| 富文本 | `ui::RichText` | `RichText` | `RichText` (component) |
| 布局 | `ui::Layout` | `Layout` | `Layout` (component) |
| 对齐适配 | `ui::LayoutComponent` | - | `Widget` (component) |

### 7.5 物理交互

| 功能 | C++ 类 | Rust 类 |
|---|---|---|
| 重力场 | `PhysicsWorld::setGravity()` | `PhysicsWorld::set_gravity()` |
| 刚体 | `PhysicsBody::createDynamic()` | `PhysicsBody::new(DYNAMIC)` |
| 圆形碰撞 | `PhysicsShapeCircle` | `PhysicsShape::create_circle()` |
| 矩形碰撞 | `PhysicsShapeBox` | `PhysicsShape::create_box()` |
| 多边形碰撞 | `PhysicsShapePolygon` | `PhysicsShape::create_polygon()` |
| 碰撞检测 | `EventListenerPhysicsContact` | `PhysicsWorld::set_on_contact()` |
| 射线检测 | `PhysicsWorld::rayCast()` | `PhysicsWorld::ray_cast()` |
| 关节约束 | `PhysicsJointPin/Slide/Motor` | `PhysicsJoint::*` |

