# Cocos2d-x 数据关系模型文档

> 项目覆盖范围：`cocos2d-x`（C++ v3.6）/ `cocos4`（TypeScript v4.x）/ `cocos2d-rust`（Rust 重写版）  
> 本文聚焦于核心数据实体、字段语义、DTO 关联及数据字典。

---

## 目录

1. [项目概述](#1-项目概述)
2. [核心实体模型](#2-核心实体模型)
   - 2.1 Node（节点）
   - 2.2 Scene（场景）
   - 2.3 Director（导演）
   - 2.4 Renderer（渲染器）
   - 2.5 Action（动作）
   - 2.6 Physics（物理）
   - 2.7 Event/EventDispatcher（事件）
   - 2.8 Sprite（精灵）
   - 2.9 UI 组件体系
   - 2.10 Animation（动画）
   - 2.11 Audio（音频）
   - 2.12 Network（网络）
   - 2.13 Tilemap（瓦片地图）
3. [实体关系图（ER Diagram）](#3-实体关系图)
4. [DTO 结构及字段说明](#4-dto-结构及字段说明)
5. [数据字典](#5-数据字典)
6. [跨版本对比（C++ vs TypeScript vs Rust）](#6-跨版本对比)

---

## 1. 项目概述

本仓库包含三个子项目，共同构成一个完整的 2D/3D 游戏引擎：

| 子项目 | 语言 | 版本 | 说明 |
|---|---|---|---|
| `cocos2d-x` | C++ | v3.6 (0x00030600) | 原始开源引擎，支持 iOS/Android/PC |
| `cocos4` | TypeScript | v4.x | 现代 Web/Native 版本（Cocos Creator 4.x） |
| `cocos2d-rust` | Rust | v0.1.0 | 实验性 Rust 重写，兼容 cocos2d-x API |

---

## 2. 核心实体模型

### 2.1 Node（节点）

节点是引擎中所有可视元素的**基础类**，所有游戏对象都继承自 Node。

#### C++ 版本（CCNode）核心字段

```cpp
class Node : public Ref {
    Vec2          _position;              // 相对于父节点的位置 (x, y)
    float         _positionZ;            // Z 轴位置（用于 3D 排序）
    float         _scaleX, _scaleY;      // X/Y 轴缩放比例（默认 1.0）
    float         _rotationX, _rotationY; // X/Y 轴旋转角度（顺时针，度数）
    float         _skewX, _skewY;        // X/Y 轴斜切角度
    Vec2          _anchorPoint;          // 锚点（0~1，相对于 contentSize）
    Vec2          _anchorPointInPoints;  // 锚点转换为像素坐标
    Size          _contentSize;          // 节点内容尺寸（宽×高）
    bool          _visible;              // 是否可见
    int           _zOrder;              // Z 轴排序值（影响渲染顺序）
    int           _globalZOrder;        // 全局 Z 排序（覆盖层级 Z）
    int           _tag;                 // 节点标识符（可用于查找）
    std::string   _name;                // 节点名称
    bool          _running;             // 是否正在运行（已进入场景）
    bool          _ignoreAnchorPointForPosition; // 是否忽略锚点计算位置
    
    // 父子关系
    Node*          _parent;             // 父节点（弱引用）
    Vector<Node*>  _children;           // 子节点列表（排序后）
    
    // 组件系统
    ComponentContainer* _componentContainer; // 组件容器
    
    // 物理
    PhysicsBody*   _physicsBody;        // 关联的物理刚体（可为空）
    
    // 变换缓存
    Mat4           _transform;          // 本地变换矩阵（4×4）
    Mat4           _inverse;            // 逆变换矩阵
    bool           _transformDirty;     // 变换矩阵是否需要更新
    bool           _inverseDirty;       // 逆变换矩阵是否需要更新
    
    // 调度 & 动作
    Scheduler*     _scheduler;          // 调度器（弱引用）
    ActionManager* _actionManager;      // 动作管理器（弱引用）
    EventDispatcher* _eventDispatcher;  // 事件分发器（弱引用）
    
    // GL
    GLProgram*     _shaderProgram;      // 着色器程序
    int            _orderOfArrival;     // 同 Z-Order 下的到达顺序
    uint8_t        _opacity;            // 透明度（0~255）
    Color3B        _color;              // RGB 颜色
    bool           _cascadeColorEnabled;   // 是否级联颜色到子节点
    bool           _cascadeOpacityEnabled; // 是否级联透明度到子节点
}
```

#### Rust 版本（Node）字段

```rust
pub struct Node {
    // 变换属性
    position: Vec2,           // 位置
    position_z: f32,          // Z 位置
    scale_x: f32,             // X 缩放
    scale_y: f32,             // Y 缩放
    rotation_x: f32,          // X 旋转（度）
    rotation_y: f32,          // Y 旋转（度）
    skew_x: f32,              // X 斜切
    skew_y: f32,              // Y 斜切
    anchor_point: Vec2,       // 锚点（0~1）
    anchor_point_in_points: Vec2, // 锚点像素值
    content_size: Size,       // 内容尺寸
    
    // 显示状态
    visible: bool,            // 可见性
    z_order: i32,             // Z 排序
    global_z_order: f32,      // 全局 Z 排序
    tag: i32,                 // 标签
    name: String,             // 名称
    node_type: NodeType,      // 节点类型枚举
    
    // 层级关系
    parent: Option<Weak<RefCell<Node>>>,  // 父节点（弱引用）
    children: Vec<Rc<RefCell<Node>>>,     // 子节点列表
    
    // 变换缓存
    transform: Mat4,          // 本地变换矩阵
    inverse: Mat4,            // 逆变换矩阵
    transform_flags: TransformFlags, // 变换脏标志
    
    // 颜色&透明度
    color: Color3B,           // RGB 颜色
    opacity: u8,              // 透明度（0~255）
    cascade_color_enabled: bool,   // 级联颜色
    cascade_opacity_enabled: bool, // 级联透明度
    
    // 组件（扩展数据）
    user_data: HashMap<String, String>, // 自定义用户数据
    components: HashMap<String, Box<dyn Component>>, // 组件容器
    running: bool,            // 是否运行中
    order_of_arrival: i32,    // 到达顺序
}
```

#### TypeScript 版本（cocos4/Node）额外字段

```typescript
class Node extends CCObject {
    // 标识
    uuid: string;              // 唯一 UUID
    _prefabInfo: PrefabInfo;   // 预制件信息
    
    // 层级 & 场景
    _layer: number;            // 层掩码（Layers 枚举）
    
    // 3D 变换（cocos4 全面支持 3D）
    position: Vec3;            // 3D 位置
    rotation: Quat;            // 四元数旋转
    scale: Vec3;               // 3D 缩放
    
    // ECS 模式
    _components: Component[];  // 组件数组（ECS 模式）
    
    // 移动性
    mobilityMode: MobilityMode; // STATIC / DYNAMIC / ANIMATED
}
```

#### 字段含义说明

| 字段名 | 类型 | 范围 | 说明 |
|---|---|---|---|
| `position` | Vec2/Vec3 | 任意 | 相对于父节点的局部位置 |
| `anchorPoint` | Vec2 | 0.0~1.0 | 锚点 (0.5,0.5) 为中心 |
| `contentSize` | Size | ≥0 | 节点碰撞/布局大小 |
| `zOrder` | int | 任意 | 同层子节点渲染顺序，越大越靠前 |
| `globalZOrder` | float | 任意 | 全局渲染排序，跨越层级体系 |
| `opacity` | uint8 | 0~255 | 255=完全不透明，0=完全透明 |
| `color` | Color3B | 0~255 each | RGB 颜色 |
| `tag` | int | -1=无效 | 用于 `getChildByTag()` 查找 |
| `visible` | bool | - | false 时节点及子树不渲染 |
| `running` | bool | - | 进入场景后为 true |
| `cascadeColor` | bool | - | 子节点颜色乘以父节点颜色 |

---

### 2.2 Scene（场景）

场景是节点树的顶层容器，每个场景可以包含多个摄像机和物理世界。

```cpp
class Scene : public Node {
    bool            _physicsStartSimulation; // 物理是否已开始模拟
    PhysicsWorld*   _physicsWorld;           // 物理世界（可选，CC_USE_PHYSICS宏控制）
    Camera*         _defaultCamera;          // 默认摄像机
    std::vector<Camera*> _cameras;           // 场景内所有摄像机
    std::vector<BaseLight*> _lights;         // 场景内所有灯光（3D）
    EventListenerCustom* _afterUpdateListener; // afterUpdate 事件监听
    EventListenerCustom* _afterVisitListener;  // afterVisit 事件监听
}
```

**字段说明：**
- `_physicsWorld`：每个场景独立的物理世界，当使用 Chipmunk2D 时存在
- `_cameras`：3D 场景支持多摄像机渲染
- `_lights`：3D 平行光、点光、聚光灯列表

---

### 2.3 Director（导演）

单例，管理整个引擎的生命周期、场景切换、帧循环。

```cpp
class Director : public Ref {
    // 场景管理
    Scene*          _runningScene;       // 当前运行场景
    Scene*          _nextScene;          // 下一帧要切换的场景
    std::stack<Scene*> _scenesStack;     // 场景栈（push/pop 模式）
    
    // 核心子系统
    Scheduler*      _scheduler;          // 调度器（计时/帧更新）
    ActionManager*  _actionManager;      // 动作管理器
    EventDispatcher* _eventDispatcher;   // 事件分发器
    TextureCache*   _textureCache;       // 纹理缓存
    Renderer*       _renderer;           // 渲染器
    Camera*         _notificationNode;   // 特殊通知节点（HUD）
    
    // 时间
    float           _deltaTime;          // 当前帧时间差（秒）
    float           _secondsPerFrame;    // 每帧时间（FPS倒数）
    struct timeval  _lastUpdate;         // 上一帧时间戳
    bool            _nextDeltaTimeZero;  // 是否强制下帧 dt=0
    
    // 显示分辨率
    Size            _winSizeInPixels;    // 窗口物理像素大小
    Size            _visibleSize;        // 可见区域大小（考虑letterbox）
    Vec2            _visibleOrigin;      // 可见区域原点
    float           _scaleX, _scaleY;   // 设计分辨率缩放比
    
    // 帧控制
    double          _animationInterval; // 目标帧间隔（1/FPS）
    unsigned long   _totalFrames;       // 总帧数统计
    bool            _isPaused;          // 是否暂停
    
    // OpenGL
    GLView*         _openGLView;         // OpenGL 视图句柄
    Projection      _projection;         // 投影类型（2D/3D/Custom）
    
    // 调试
    LabelAtlas*     _FPSLabel;           // FPS 标签
    LabelAtlas*     _drawsLabel;         // 绘制次数标签
    Console*        _console;            // 调试控制台
}
```

**关键枚举：**

```cpp
enum class Projection {
    _2D,     // 2D 正交投影（cocos2d-x 默认）
    _3D,     // 3D 透视投影
    CUSTOM   // 自定义投影矩阵
};
```

---

### 2.4 Renderer（渲染器）

管理渲染命令队列，支持批量渲染优化。

```cpp
class Renderer {
    // 命令队列
    std::vector<RenderCommand*> _renderGroups[RENDER_QUEUE_COUNT]; // 渲染组
    std::stack<int>             _commandGroupStack;  // 命令组栈
    
    // 批处理状态
    QuadCommand         _batchQuadCommands[VBO_SIZE]; // 批量 Quad 命令
    int                 _filledVertex;   // 已填充顶点数
    int                 _filledIndex;    // 已填充索引数
    
    // OpenGL 状态
    bool                _isDepthTestEnabled;  // 是否开启深度测试
    bool                _isCullFaceEnabled;   // 是否开启面剔除
    bool                _isAlphaTestEnabled;  // 是否开启 Alpha 测试
    
    // 统计
    unsigned int        _drawnBatches;        // 本帧绘制批次数
    unsigned int        _drawnVertices;       // 本帧绘制顶点数
}
```

**渲染命令类型（RenderCommand 子类）：**

| 类型 | 说明 |
|---|---|
| `QuadCommand` | 矩形精灵渲染（最常用） |
| `TrianglesCommand` | 三角形渲染（不规则形状） |
| `CustomCommand` | 自定义 OpenGL 命令 |
| `GroupCommand` | 命令组（用于排序） |
| `BatchCommand` | 批量渲染命令 |
| `MeshCommand` | 3D 网格渲染命令 |
| `PrimitiveCommand` | 基础图元命令 |

---

### 2.5 Action（动作）

动作系统采用**组合模式**，所有动作继承自 `Action`。

#### 动作继承层次

```
Action（基类）
├── FiniteTimeAction（有时限动作）
│   ├── ActionInstant（瞬时动作）
│   │   ├── CallFunc
│   │   ├── FlipX / FlipY
│   │   ├── Show / Hide
│   │   ├── Place
│   │   └── RemoveSelf
│   └── ActionInterval（间隔动作）
│       ├── MoveTo / MoveBy
│       ├── RotateTo / RotateBy
│       ├── ScaleTo / ScaleBy
│       ├── FadeTo / FadeIn / FadeOut
│       ├── TintTo / TintBy
│       ├── DelayTime
│       ├── Sequence（序列）
│       ├── Spawn（并行）
│       ├── Repeat / RepeatForever
│       ├── ActionEase（缓动动作，包含 30+ 种缓动函数）
│       └── Animate（帧动画）
└── ActionFollow（跟随动作）
```

#### Action 核心字段

```rust
// Rust 版本
pub trait Action {
    fn get_original_target(&self) -> Option<Rc<RefCell<Node>>>;  // 原始目标
    fn get_target(&self) -> Option<Rc<RefCell<Node>>>;           // 当前目标
    fn get_tag(&self) -> i32;    // 动作标识
    fn is_done(&self) -> bool;   // 是否完成
    fn start_with_target(&mut self, target: &Rc<RefCell<Node>>); // 开始
    fn stop(&mut self);          // 停止
    fn update(&mut self, dt: f32); // 每帧更新
    fn step(&mut self, dt: f32);   // 步进（内部计时）
}

pub trait FiniteTimeAction: Action {
    fn get_duration(&self) -> f32;  // 持续时间（秒）
    fn reverse(&self) -> Box<dyn FiniteTimeAction>; // 反转动作
}
```

#### ActionManager 管理结构

```cpp
// C++ 版本
struct HashElement {
    ccArray*    actions;     // 该 target 的动作列表
    Node*       target;      // 目标节点
    int         actionIndex; // 当前执行索引
    Action*     currentAction; // 正在执行的动作
    bool        currentActionSalvaged; // 是否正在清理
    bool        paused;      // 是否暂停
    UT_hash_handle hh;       // hash 表句柄
};
```

---

### 2.6 Physics（物理）

Cocos2d-x 内置 Chipmunk2D 物理引擎，Rust 版实现了独立的 2D 和 3D 物理模块。

#### PhysicsWorld 字段

```cpp
class PhysicsWorld {
    cpSpace*    _cpSpace;        // Chipmunk 物理空间
    Vec2        _gravity;        // 重力向量（默认 0, -98）
    float       _speed;          // 物理模拟速度倍率
    int         _substeps;       // 每帧子步数（提升精度）
    int         _updateRateCount; // 更新频率计数
    int         _updateRate;     // 物理更新频率（与帧率的比率）
    
    std::vector<PhysicsBody*>   _bodies;    // 所有物理刚体
    std::vector<PhysicsJoint*>  _joints;    // 所有物理关节
    std::vector<PhysicsContact*> _contacts; // 当前帧碰撞接触列表
    
    Scene*      _scene;          // 所属场景
    EventDispatcher* _eventDispatcher; // 事件分发器（用于碰撞回调）
}
```

#### PhysicsBody 字段

```rust
// Rust 版本
pub struct PhysicsBody {
    body_type: PhysicsBodyType,  // STATIC/DYNAMIC/KINEMATIC
    mass: f32,                   // 质量（kg）
    moment: f32,                 // 转动惯量
    velocity: Vec2,              // 线速度
    angular_velocity: f32,       // 角速度（弧度/秒）
    position: Vec2,              // 位置
    rotation: f32,               // 旋转（弧度）
    linear_damping: f32,         // 线性阻尼（0~1）
    angular_damping: f32,        // 角阻尼（0~1）
    gravity_enable: bool,        // 是否受重力影响
    is_sleeping: bool,           // 是否休眠
    tag: i32,                    // 标识符
    category_bitmask: u32,       // 碰撞分类位掩码
    collision_bitmask: u32,      // 碰撞对象位掩码
    contact_test_bitmask: u32,   // 接触测试位掩码
    shapes: Vec<PhysicsShape>,   // 附加的形状列表
    joints: Vec<PhysicsJoint>,   // 关联关节列表
}
```

#### PhysicsShape 字段

```rust
pub struct PhysicsShape {
    shape_type: PhysicsShapeType, // CIRCLE/BOX/POLYGON/EDGE_*
    area: f32,                    // 面积（自动计算）
    moment: f32,                  // 形状转动惯量贡献
    tag: i32,                     // 标识符
    material: PhysicsMaterial {
        density: f32,             // 密度（kg/m²）
        restitution: f32,         // 弹性系数（0=完全非弹性，1=完全弹性）
        friction: f32,            // 摩擦系数（0=无摩擦，1=高摩擦）
    },
    sensor: bool,                 // true=传感器（检测但不产生物理响应）
    category_bitmask: u32,        // 分类掩码
    collision_bitmask: u32,       // 碰撞掩码
    contact_test_bitmask: u32,    // 接触测试掩码
}
```

---

### 2.7 Event/EventDispatcher（事件系统）

Cocos2d-x 3.x 引入了新的事件分发机制，基于**观察者模式**，支持优先级排序。

#### EventDispatcher 核心结构

```cpp
class EventDispatcher {
    // 监听器管理
    std::unordered_map<EventListener::ListenerID, EventListenerVector*> _listenerMap;
    // key: 事件类型标识
    // value: 按优先级排序的监听器列表
    
    // 脏节点（需要重建优先级列表）
    std::set<Node*>  _dirtyNodes;
    
    // 分发状态
    int              _inDispatch;   // 嵌套分发计数（>0 表示正在分发）
    bool             _isEnabled;    // 分发器是否启用
    int              _nodePriorityIndex; // 节点优先级计数器
}
```

#### 事件类型枚举

```cpp
// C++ 版本（CCEventType.h）
#define EVENT_COME_TO_FOREGROUND  "come_to_foreground"   // 应用进入前台
#define EVENT_COME_TO_BACKGROUND  "come_to_background"   // 应用进入后台
#define EVENT_RENDERER_RECREATED  "renderer_recreated"    // 渲染器重建
```

#### Rust 版本事件类型

```rust
pub enum EventType {
    Touch,          // 触摸事件
    Keyboard,       // 键盘事件
    Mouse,          // 鼠标事件
    Acceleration,   // 加速度计事件
    Custom,         // 自定义事件
}
```

---

### 2.8 Sprite（精灵）

精灵是最基础的可视节点，继承 Node，关联纹理帧。

```cpp
class Sprite : public Node, public TextureProtocol {
    // 纹理
    Texture2D*    _texture;           // 纹理对象
    SpriteFrame*  _spriteFrame;       // 精灵帧（含纹理坐标）
    Rect          _rect;              // 在纹理图集中的矩形区域
    bool          _rectRotated;       // 纹理坐标是否旋转（图集优化）
    
    // 渲染
    TextureAtlas* _textureAtlas;      // 所属纹理图集（批量渲染用）
    SpriteBatchNode* _batchNode;      // 所属批渲染节点
    
    // 顶点数据
    V3F_C4B_T2F_Quad _quad;          // 4 个顶点的 Quad 数据
    // 每个顶点包含：
    //   Vec3 vertices  – 3D 位置
    //   Color4B colors – RGBA 颜色
    //   Tex2F texCoords – UV 坐标
    
    // 翻转
    bool          _flippedX;          // X 轴翻转
    bool          _flippedY;          // Y 轴翻转
    
    // 多边形优化（PolygonInfo）
    PolygonInfo   _polyInfo;          // 多边形精灵信息（减少透明像素渲染）
    
    // 动画支持
    BlendFunc     _blendFunc;         // 混合函数 {src, dst}
}
```

#### Texture2D 字段

```cpp
class Texture2D : public Ref, public TextureProtocol {
    // 纹理数据
    GLuint        _name;           // OpenGL 纹理 ID
    GLfloat       _maxS, _maxT;   // UV 最大坐标（可能 <1.0 for NPOT）
    
    // 尺寸
    float         _width, _height; // 像素宽高
    Size          _contentSize;    // 逻辑内容尺寸
    
    // 格式
    PixelFormat   _pixelFormat;    // 像素格式（RGBA8888, RGB888, etc.）
    
    // 采样参数
    bool          _hasMipmaps;     // 是否有 mipmap
    TexParams     _texParameters;  // 包装、过滤参数
    
    // 多平台纹理
    bool          _premultipliedAlpha; // 是否预乘 Alpha
}
```

---

### 2.9 UI 组件体系

#### Widget（基础 UI 组件）

Widget 继承自 ProtectedNode，是所有 UI 组件的基类。

```cpp
class Widget : public ProtectedNode, public LayoutParameterProtocol {
    // 基础属性
    bool     _enabled;            // 是否启用
    bool     _bright;             // 是否高亮
    BrightStyle _brightStyle;     // 高亮样式（NORMAL/HIGHLIGHT）
    bool     _touchPassThrough;   // 是否穿透触摸
    Vec2     _touchBeganPosition; // 触摸起始位置
    
    // 布局
    SizeType _sizeType;           // ABSOLUTE / PERCENT
    PositionType _positionType;   // ABSOLUTE / PERCENT
    Vec2     _sizePercent;        // 百分比尺寸
    Vec2     _positionPercent;    // 百分比位置
    bool     _ignoreSize;         // 是否忽略布局尺寸
    
    // 焦点
    bool     _focused;            // 是否获得焦点
    bool     _focusEnabled;       // 是否可以获得焦点
    
    // 触摸事件回调
    ccWidgetTouchCallback _touchEventCallback; // 触摸回调
    ccWidgetClickCallback _clickEventCallback; // 点击回调
    
    // 布局参数
    LayoutParameter* _layoutParameter; // 布局参数（HBox/VBox）
}
```

#### Button 字段

```rust
// Rust 版本
pub struct Button {
    widget: Widget,              // 继承自 Widget
    state: ButtonState,          // Normal/Highlighted/Disabled
    interactable: bool,          // 是否可交互
    touch_enabled: bool,         // 是否开启触摸
    on_click: Option<ButtonCallback>,       // 带参数点击回调
    on_click_simple: Option<Box<dyn FnMut()>>, // 简单点击回调
    is_touching: bool,           // 正在触摸中
    touch_start_pos: Vec2,       // 触摸起始位置
    title: String,               // 按钮标题文本
    normal_color: [f32; 4],      // 正常状态颜色 RGBA
    highlighted_color: [f32; 4], // 高亮状态颜色 RGBA
    disabled_color: [f32; 4],    // 禁用状态颜色 RGBA
}
```

#### Layout 字段

```cpp
class Layout : public Widget {
    Type          _layoutType;   // ABSOLUTE/VERTICAL/HORIZONTAL/RELATIVE
    BackGroundColorType _bgColorType; // NONE/SOLID/GRADIENT
    Color3B       _bgColor;      // 背景颜色
    Color3B       _bgColorOpacity; // 背景透明度色
    Vec2          _colorAngle;   // 渐变角度
    
    bool          _clippingEnabled;  // 是否裁剪子节点
    ClippingType  _clippingType;     // STENCIL/SCISSOR
    
    bool          _loopFocus;         // 是否循环焦点
    bool          _passFocusToChild;  // 是否传递焦点给子节点
    
    // 内边距（用于布局子节点）
    float         _leftPadding, _rightPadding;
    float         _topPadding, _bottomPadding;
    float         _spacingX, _spacingY; // 子节点间距
}
```

#### ScrollView 字段

```cpp
class ScrollView : public Layout {
    Direction     _direction;         // NONE/VERTICAL/HORIZONTAL/BOTH
    float         _scrolledDistX;     // 已滚动 X 距离
    float         _scrolledDistY;     // 已滚动 Y 距离
    bool          _bounceEnabled;     // 是否启用弹跳效果
    bool          _scrollBarEnabled;  // 是否显示滚动条
    float         _scrollBarAutoHideTime; // 滚动条自动隐藏时间
    
    // 惯性滚动
    bool          _inertiaScrollEnabled; // 是否启用惯性滚动
    Vec2          _touchMovePreviousTimestamp; // 前次触摸时间戳
    std::list<std::pair<Vec2, float>> _touchMoveVelocityBuffer; // 速度缓冲
}
```

---

### 2.10 Animation（动画）

#### SpriteFrame 字段

```cpp
class SpriteFrame : public Ref {
    Rect    _rect;          // 在纹理图集中的矩形（像素）
    Rect    _rectInPixels;  // 实际像素矩形（考虑 HD）
    bool    _rotated;       // 是否旋转存储（Atlas 优化）
    Vec2    _offset;        // 偏移量（Trim 后的偏移）
    Vec2    _offsetInPixels; // 像素偏移
    Size    _originalSize;  // 原始图像大小（Trim 前）
    Texture2D* _texture;    // 关联纹理
    std::string _textureFilename; // 纹理文件路径
}
```

#### Animation 字段

```cpp
class Animation : public Ref {
    float                    _delayPerUnit;   // 每帧时间（秒）
    float                    _totalDelayUnits; // 总帧数
    float                    _duration;        // 总时长（秒）
    unsigned int             _loops;           // 循环次数（0=无限）
    bool                     _restoreOriginalFrame; // 结束后恢复初始帧
    Vector<AnimationFrame*>  _frames;          // 帧列表（含 userInfo）
}
```

#### Spine 骨骼动画字段

```rust
// Rust 版本 (animation/spine.rs)
pub struct BoneData {
    pub index: usize,           // 骨骼索引
    pub name: String,           // 骨骼名称
    pub parent: Option<usize>,  // 父骨骼索引（None=根骨骼）
    pub length: f32,            // 骨骼长度
    pub x: f32, pub y: f32,    // 相对父骨骼位置
    pub rotation: f32,          // 初始旋转角
    pub scale_x: f32, pub scale_y: f32, // 初始缩放
    pub shear_x: f32, pub shear_y: f32, // 初始斜切
    pub transform_mode: TransformMode,  // 变换继承模式
}

pub struct SkeletonData {
    pub name: String,
    pub bones: Vec<BoneData>,         // 骨骼数据列表
    pub slots: Vec<SlotData>,         // 插槽数据列表
    pub skins: Vec<SkinData>,         // 皮肤列表
    pub animations: Vec<AnimationData>, // 动画数据列表
    pub events: Vec<EventData>,       // 事件数据列表
    pub ik_constraints: Vec<IkConstraintData>, // IK 约束
    pub transform_constraints: Vec<TransformConstraintData>, // 变换约束
    pub path_constraints: Vec<PathConstraintData>, // 路径约束
    pub width: f32, pub height: f32,  // AABB 尺寸
    pub fps: f32,                     // 帧率
    pub version: String,              // Spine 版本
    pub hash: String,                 // 数据哈希（校验用）
}
```

---

### 2.11 Audio（音频）

```rust
// Rust 版本 (audio/audio_engine.rs)
pub struct AudioEngine {
    stream: rodio::OutputStream,          // 音频输出流
    active_audios: HashMap<i32, AudioEntry>, // 活跃音频 {id -> 条目}
    audio_players: HashMap<i32, Arc<Mutex<AudioPlayer>>>, // 3D 音频播放器
    audio_sources: HashMap<String, Arc<Mutex<AudioSource>>>, // 音频源 {路径->源}
    audio_buffers: HashMap<String, Arc<Mutex<AudioBuffer>>>, // 音频缓冲 {路径->缓冲}
    next_audio_id: i32,      // 下一个可用 audio ID
    current_audio_id: i32,   // 当前背景音乐 ID
    volume: f32,             // 全局音量（0.0~1.0）
    listener: AudioListener, // 3D 音频监听器位置
}

pub struct AudioEntry {
    sink: rodio::Sink,   // rodio 播放句柄
    volume: f32,         // 单个音频音量
    loop_enabled: bool,  // 是否循环
}
```

---

### 2.12 Network（网络）

#### HTTP 客户端

```rust
pub struct HttpClient {
    base_url: String,              // 基础 URL
    timeout: Duration,             // 超时时间
    headers: HashMap<String, String>, // 默认请求头
    pending_requests: Vec<HttpRequest>, // 待发送请求队列
}

pub struct HttpRequest {
    url: String,                    // 请求 URL
    method: HttpMethod,             // GET/POST/PUT/DELETE
    headers: HashMap<String, String>, // 请求头
    body: Option<Vec<u8>>,          // 请求体
    timeout: Option<Duration>,      // 请求超时
    on_response: Option<Box<dyn Fn(HttpResponse)>>, // 响应回调
}

pub struct HttpResponse {
    status_code: u32,               // HTTP 状态码
    headers: HashMap<String, String>, // 响应头
    body: Vec<u8>,                  // 响应体
    error: Option<String>,          // 错误信息
}
```

#### WebSocket

```rust
pub struct WebSocket {
    config: WebSocketConfig {
        url: String,                // WebSocket URL
        protocols: Vec<String>,     // 子协议列表
        connect_timeout: Duration,  // 连接超时
        ping_interval: Option<Duration>, // Ping 间隔
        max_message_size: usize,    // 最大消息尺寸
        max_reconnect_attempts: u32, // 最大重连次数
        reconnect_delay: Duration,  // 重连延迟
        auto_reconnect: bool,       // 是否自动重连
    },
    state: WebSocketState,          // Connecting/Open/Closing/Closed
    stats: WebSocketStats {
        messages_sent: u64,
        messages_received: u64,
        bytes_sent: u64,
        bytes_received: u64,
        connection_count: u32,      // 重连次数
        last_ping_time: Option<Instant>,
        last_pong_time: Option<Instant>,
    },
    pending_messages: VecDeque<WebSocketMessage>, // 待发消息队列
}
```

---

### 2.13 Tilemap（瓦片地图）

```rust
// Rust 版本 (tilemap/tmx_parser.rs)
pub struct TmxMap {
    pub version: String,       // TMX 格式版本
    pub tiled_version: String, // Tiled 工具版本
    pub orientation: Orientation, // ORTHOGONAL/ISOMETRIC/STAGGERED/HEXAGONAL
    pub render_order: RenderOrder, // RIGHT_DOWN/RIGHT_UP/LEFT_DOWN/LEFT_UP
    pub width: u32,            // 地图宽度（瓦片数）
    pub height: u32,           // 地图高度（瓦片数）
    pub tile_width: u32,       // 单瓦片宽度（像素）
    pub tile_height: u32,      // 单瓦片高度（像素）
    pub next_layer_id: u32,    // 下一个可用层 ID
    pub next_object_id: u32,   // 下一个可用对象 ID
    pub infinite: bool,        // 是否无限地图
    pub background_color: Option<Color>, // 背景颜色
    
    pub tilesets: Vec<TmxTileset>,    // 瓦片集列表
    pub layers: Vec<TmxLayerRaw>,     // 层列表（瓦片/对象/图像层）
    pub properties: HashMap<String, TmxValue>, // 自定义属性
}

pub struct TmxTileset {
    pub firstgid: u32,         // 第一个 GID（全局瓦片 ID）
    pub name: String,          // 瓦片集名称
    pub tile_width: u32,       // 瓦片宽度（像素）
    pub tile_height: u32,      // 瓦片高度（像素）
    pub spacing: u32,          // 瓦片间距（像素）
    pub margin: u32,           // 边距（像素）
    pub image_source: String,  // 纹理图片路径
    pub image_width: u32,      // 图片宽度
    pub image_height: u32,     // 图片高度
    pub tile_count: u32,       // 瓦片数量
    pub columns: u32,          // 列数
    pub tiles: HashMap<u32, TmxTileData>, // 瓦片数据（含动画、碰撞）
}
```

---

## 3. 实体关系图（ER Diagram）

```mermaid
graph TD
    Director["Director（单例导演）"] -->|管理| Scene
    Director -->|包含| Scheduler["Scheduler（调度器）"]
    Director -->|包含| EventDispatcher["EventDispatcher（事件分发器）"]
    Director -->|包含| ActionManager["ActionManager（动作管理器）"]
    Director -->|包含| Renderer["Renderer（渲染器）"]
    Director -->|包含| TextureCache["TextureCache（纹理缓存）"]

    Scene["Scene（场景）"] -->|继承| Node
    Scene -->|包含| Camera["Camera（摄像机）"]
    Scene -->|包含（可选）| PhysicsWorld["PhysicsWorld（物理世界）"]
    Scene -->|包含多个| Node["Node（节点）"]

    Node -->|父子关系| Node
    Node -->|挂载| Component["Component（组件）"]
    Node -->|关联（可选）| PhysicsBody["PhysicsBody（物理体）"]
    Node -->|运行| Action["Action（动作）"]

    PhysicsBody -->|含多个| PhysicsShape["PhysicsShape（形状）"]
    PhysicsBody -->|关联| PhysicsJoint["PhysicsJoint（关节）"]
    PhysicsWorld -->|包含| PhysicsBody
    PhysicsWorld -->|产生| PhysicsContact["PhysicsContact（碰撞接触）"]

    Sprite["Sprite（精灵）"] -->|继承| Node
    Sprite -->|关联| Texture2D["Texture2D（纹理）"]
    Sprite -->|引用| SpriteFrame["SpriteFrame（精灵帧）"]
    Texture2D -->|缓存于| TextureCache
    SpriteFrame -->|存储于| SpriteFrameCache["SpriteFrameCache（帧缓存）"]

    Label["Label（标签）"] -->|继承| Node
    Label -->|使用| FontAtlas["FontAtlas（字体图集）"]

    Widget["Widget（UI 基类）"] -->|继承| Node
    Button["Button（按钮）"] -->|继承| Widget
    Layout["Layout（布局）"] -->|继承| Widget
    ScrollView["ScrollView（滚动视图）"] -->|继承| Layout
    ListView["ListView（列表视图）"] -->|继承| ScrollView
    PageView["PageView（页面视图）"] -->|继承| Layout
    Slider["Slider（滑块）"] -->|继承| Widget
    TextField["TextField（文本框）"] -->|继承| Widget
    RichText["RichText（富文本）"] -->|继承| Widget

    Animation["Animation（动画）"] -->|包含多个| SpriteFrame
    AnimationCache["AnimationCache（动画缓存）"] -->|存储| Animation
    Animate["Animate（播放动画动作）"] -->|引用| Animation
    Animate -->|继承| Action

    AudioEngine["AudioEngine（音频引擎）"] -->|管理| AudioEntry["AudioEntry（音频条目）"]
    
    TmxMap["TmxMap（瓦片地图）"] -->|包含| TmxTileset["TmxTileset（瓦片集）"]
    TmxMap -->|包含多个| TmxLayerRaw["TmxLayer（地图层）"]
    TmxMap -->|包含多个| TmxObject["TmxObject（地图对象）"]

    WebSocket["WebSocket（WebSocket 客户端）"] -->|产生| WebSocketEvent["WebSocketEvent（事件）"]
    HttpClient["HttpClient（HTTP 客户端）"] -->|发送| HttpRequest["HttpRequest（请求）"]
    HttpClient -->|接收| HttpResponse["HttpResponse（响应）"]
```

---

## 4. DTO 结构及字段说明

### 4.1 颜色 DTO

```rust
// Rust / C++ 通用
pub struct Color3B { r: u8, g: u8, b: u8 }        // RGB，各 0~255
pub struct Color4B { r: u8, g: u8, b: u8, a: u8 } // RGBA，各 0~255
pub struct Color4F { r: f32, g: f32, b: f32, a: f32 } // RGBA，各 0.0~1.0

// 常量
Color3B::WHITE  = Color3B { 255, 255, 255 }
Color3B::BLACK  = Color3B { 0, 0, 0 }
Color3B::RED    = Color3B { 255, 0, 0 }
Color3B::GREEN  = Color3B { 0, 255, 0 }
Color3B::BLUE   = Color3B { 0, 0, 255 }
Color3B::YELLOW = Color3B { 255, 255, 0 }
Color3B::MAGENTA = Color3B { 255, 0, 255 }
Color3B::CYAN   = Color3B { 0, 255, 255 }
Color3B::ORANGE = Color3B { 255, 127, 0 }
Color3B::GRAY   = Color3B { 166, 166, 166 }
```

### 4.2 几何 DTO

```rust
pub struct Vec2  { x: f32, y: f32 }
pub struct Vec3  { x: f32, y: f32, z: f32 }
pub struct Vec4  { x: f32, y: f32, z: f32, w: f32 }
pub struct Mat4  { m: [[f32; 4]; 4] }   // 列主序 4x4 矩阵
pub struct Quaternion { x: f32, y: f32, z: f32, w: f32 }
pub struct Size  { width: f32, height: f32 }
pub struct Rect  { x: f32, y: f32, width: f32, height: f32 } // origin + size
pub struct AffineTransform { a: f32, b: f32, c: f32, d: f32, tx: f32, ty: f32 }
```

### 4.3 渲染 DTO

```cpp
// 顶点格式（C++）
struct V3F_C4B_T2F {
    Vec3    vertices;  // 位置
    Color4B colors;    // 颜色
    Tex2F   texCoords; // UV 坐标
};

struct BlendFunc {
    GLenum src;  // 源混合因子（如 GL_SRC_ALPHA）
    GLenum dst;  // 目标混合因子（如 GL_ONE_MINUS_SRC_ALPHA）
};
```

### 4.4 触摸 DTO

```rust
pub struct Touch {
    id: i32,          // 触摸 ID（多点触摸区分）
    location: Vec2,   // 屏幕位置（世界坐标）
    prev_location: Vec2, // 上一帧位置
    start_location: Vec2, // 触摸开始位置
    delta: Vec2,      // 位移量（location - prev_location）
}
```

### 4.5 ext 字段对应模型

许多组件使用 `user_data` / `properties` 等扩展字段，其含义如下：

| 组件 | ext 字段 | 含义 |
|---|---|---|
| `Node.user_data` | `HashMap<String, String>` | 游戏逻辑自定义数据（如角色 ID、状态） |
| `TmxObject.properties` | `HashMap<String, TmxValue>` | 地图对象的自定义属性 |
| `AnimationFrame.userInfo` | `ValueMap` | 帧附加用户数据（触发事件用） |
| `LayoutParameter.userObject` | `Ref*` | 布局参数关联的用户对象 |

---

## 5. 数据字典

### 5.1 物理体类型（PhysicsBodyType）

| 值 | 说明 | 适用场景 |
|---|---|---|
| `STATIC` | 静态体，不受力，不移动 | 地面、墙壁等固定障碍 |
| `DYNAMIC` | 动态体，受重力和力，引擎管理位置 | 主角、抛射物 |
| `KINEMATIC` | 运动学体，手动控制位置，不受重力 | 移动平台、电梯 |

### 5.2 形状类型（PhysicsShapeType）

| 值 | 说明 | 精度/性能 |
|---|---|---|
| `CIRCLE` | 圆形 | 最快，最稳定 |
| `BOX` | 矩形（4 边）| 快，适合方块 |
| `POLYGON` | 凸多边形（最多 8 顶点）| 中等 |
| `EDGE_SEGMENT` | 线段边缘 | 用于地形 |
| `EDGE_BOX` | 矩形边缘（4 条线段）| 用于封闭区域边界 |
| `EDGE_POLYGON` | 多边形边缘 | 用于不规则地形 |
| `EDGE_CHAIN` | 链式边缘（开放多边形）| 用于连续地形 |

### 5.3 碰撞掩码（Bitmask）

| 字段 | 默认值 | 说明 |
|---|---|---|
| `categoryBitmask` | `0xFFFFFFFF` | 本体所属类别（我是谁）|
| `collisionBitmask` | `0xFFFFFFFF` | 与谁发生物理碰撞 |
| `contactTestBitmask` | `0x00000000` | 与谁触发碰撞回调（仅通知，不产生力）|

**使用示例：**
```rust
// 子弹（category=2）打敌人（category=4），不与墙（category=1）产生物理响应
bullet.category_bitmask = 0b00000010;   // 类别 = 子弹
bullet.collision_bitmask = 0b00000001;  // 与墙碰撞
bullet.contact_test_bitmask = 0b00000100; // 检测与敌人的接触
```

### 5.4 节点 Z 排序（zOrder）

| 场景 | 建议值 | 说明 |
|---|---|---|
| 背景层 | -100 ~ -10 | 最下层 |
| 游戏对象层 | 0 | 默认层 |
| 特效层 | 10 ~ 50 | 在游戏对象之上 |
| UI 层 | 100 ~ 200 | 最顶层 |
| 调试覆盖层 | 1000 | 总是最上面 |

### 5.5 缩放适配策略（ResolutionPolicy）

| 值 | 说明 | 黑边 | 裁剪 | 变形 |
|---|---|---|---|---|
| `ExactFit` | 拉伸填满屏幕 | 无 | 无 | 可能有 |
| `NoBorder` | 填满，保持比例 | 无 | 可能有 | 无 |
| `ShowAll` | 全部显示，保持比例 | 可能有 | 无 | 无 |
| `FixedHeight` | 高度固定，宽度自适应 | 可能有宽边 | 无 | 无 |
| `FixedWidth` | 宽度固定，高度自适应 | 可能有高边 | 无 | 无 |

### 5.6 动作标签（Tag）

| 值 | 说明 |
|---|---|
| `-1` / `INVALID_TAG` | 无效标签，不可用于查找 |
| `≥0` | 用户自定义标签，可通过 `getActionByTag(tag)` 查找 |

### 5.7 事件监听器优先级

| 优先级值 | 类型 | 说明 |
|---|---|---|
| `INT_MIN` | 场景图优先级 | 按节点 Z 顺序（从前到后）自动排序 |
| `INT_MAX` | 最低优先级 | 最后处理 |
| 用户指定正数 | 固定优先级 | 数值越小，越优先处理 |

### 5.8 按钮状态（ButtonState）

| 值 | 说明 | 适用版本 |
|---|---|---|
| `Normal` | 正常状态 | Rust |
| `Highlighted` | 高亮/按下状态 | Rust |
| `Disabled` | 禁用状态 | Rust |
| `NORMAL` | 正常状态 | cocos4 TypeScript |
| `HOVER` | 鼠标悬停 | cocos4 TypeScript（PC 专用） |
| `PRESSED` | 按下 | cocos4 TypeScript |
| `DISABLED` | 禁用 | cocos4 TypeScript |

### 5.9 过渡类型（Transition - cocos4 Button）

| 值 | 说明 |
|---|---|
| `NONE(0)` | 无过渡效果 |
| `COLOR(1)` | 颜色过渡（按下时变色）|
| `SPRITE(2)` | 精灵过渡（按下时换图）|
| `SCALE(3)` | 缩放过渡（按下时缩放）|

---

## 6. 跨版本对比（C++ vs TypeScript vs Rust）

### 6.1 节点系统对比

| 特性 | cocos2d-x (C++) | cocos4 (TS) | cocos2d-rust |
|---|---|---|---|
| 继承模式 | 单继承 + Mixin | 组件模式（ECS） | trait + struct |
| 内存管理 | 引用计数（Ref） | JS GC + 手动 retain/release | Rust 所有权 |
| 锚点默认 | (0, 0) 左下 | (0.5, 0.5) 中心 | (0.5, 0.5) 中心 |
| 坐标系 | Y 向上 | Y 向下（屏幕坐标） | Y 向上 |
| 3D 支持 | 部分（通过 3d 模块） | 完整（Vec3/Quat） | Vec3 支持 |

### 6.2 组件系统对比

| 特性 | cocos2d-x Component | cocos4 Component |
|---|---|---|
| 挂载方式 | `node->addComponent(comp)` | `node.addComponent(ButtonComp)` |
| 生命周期 | `onEnter/onExit/update` | `onLoad/start/update/onDestroy` |
| 同类限制 | 同名组件唯一 | 无限制（但内置类有限制） |
| 脚本支持 | Lua/JavaScript | TypeScript（一级支持） |

### 6.3 物理系统对比

| 特性 | cocos2d-x | cocos2d-rust |
|---|---|---|
| 引擎 | Chipmunk2D | 自研 2D + 自研 3D |
| 积分方法 | Chipmunk 默认 | Verlet 积分 |
| 关节类型 | Pin/Pivot/Gear/Spring等 | Pin/Slide/Pivot/Spring/Groove/Ratchet/Gear/Motor |
| 碰撞回调 | EventDispatcher | 闭包回调 |

