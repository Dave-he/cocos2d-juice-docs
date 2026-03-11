# Cocos2d-x 重点功能流程文档

> 聚焦六大重点功能：触摸事件处理 / 场景渲染 / 物理碰撞 / 骨骼动画 / UI Button 交互 / 资源加载

---

## 目录

1. [触摸事件处理流程](#1-触摸事件处理流程)
2. [场景渲染流程](#2-场景渲染流程)
3. [物理碰撞检测流程](#3-物理碰撞检测流程)
4. [骨骼动画（Spine）播放流程](#4-骨骼动画spine播放流程)
5. [UI Button 交互流程](#5-ui-button-交互流程)
6. [资源异步加载流程](#6-资源异步加载流程)

---

## 1. 触摸事件处理流程

### 1.1 流程图

```mermaid
sequenceDiagram
    participant OS as "操作系统"
    participant ED as "EventDispatcher"
    participant UI as "UI Widget（最高Z）"
    participant N as "普通 Node"
    participant G as "游戏逻辑"

    OS->>ED: onTouchBegan(touch)
    ED->>ED: 按 Z-Order 排序监听器列表
    
    ED->>UI: onTouchBegan(touch)
    alt 命中并消费
        UI-->>ED: return true（消费事件）
        UI->>UI: 更新状态（Highlighted）
        Note over ED: 事件被消费，停止传播
    else 未命中
        UI-->>ED: return false
        ED->>N: onTouchBegan(touch)
        N-->>ED: 处理或忽略
        N->>G: 游戏逻辑回调
    end
    
    OS->>ED: onTouchMoved(touch)
    ED->>UI: onTouchMoved(touch)
    UI->>UI: 检查是否仍在范围内
    
    OS->>ED: onTouchEnded(touch)
    ED->>UI: onTouchEnded(touch)
    UI->>UI: 恢复 Normal 状态
    UI->>G: 触发 onClick 回调
    G-->>G: 执行游戏逻辑
```

### 1.2 详细步骤说明

#### 步骤 1：OS 层触摸事件捕获

```rust
// Rust 版（platform/application.rs）
// winit EventLoop 接收 OS 事件
event_loop.run(|event, _, control_flow| {
    match event {
        Event::WindowEvent { event: WindowEvent::Touch(touch), .. } => {
            // 转换为引擎 Touch 结构
            let engine_touch = Touch::new(
                touch.id as i32,
                Vec2::new(touch.location.x as f32, touch.location.y as f32)
            );
            match touch.phase {
                TouchPhase::Started  => event_dispatcher.dispatch_touch_began(&[engine_touch]),
                TouchPhase::Moved    => event_dispatcher.dispatch_touch_moved(&[engine_touch]),
                TouchPhase::Ended    => event_dispatcher.dispatch_touch_ended(&[engine_touch]),
                TouchPhase::Cancelled => event_dispatcher.dispatch_touch_cancelled(&[engine_touch]),
            }
        }
        _ => {}
    }
});
```

**数据结构（Touch）：**
```rust
pub struct Touch {
    id: i32,                // 多点触摸 ID（0, 1, 2...）
    location: Vec2,         // 当前位置（世界坐标）
    prev_location: Vec2,    // 上一帧位置
    start_location: Vec2,   // 触摸开始位置
    delta: Vec2,            // 本帧位移量
}
```

#### 步骤 2：EventDispatcher 分发

```rust
// C++ 版（CCEventDispatcher.cpp）
void EventDispatcher::dispatchTouchEvent(EventTouch* event) {
    // 1. 获取活跃监听器（按优先级排序）
    auto touchListeners = getListeners(EventListener::Type::TOUCH_ONE_BY_ONE);
    
    // 2. 重建脏节点优先级
    updateDirtyFlagForSceneGraph();
    
    // 3. 触摸命中测试 + 分发
    for (auto& listenerWrapper : *touchListeners) {
        auto listener = listenerWrapper.listener;
        auto node = listener->getAssociatedNode();
        
        // 检查节点是否可见、是否在触摸范围内
        if (isNodeVisible(node) && isHitByPoint(node, touchPoint)) {
            bool swallowed = listener->onTouchBegan(touch, event);
            if (swallowed) break;  // 事件被消费
        }
    }
}
```

#### 步骤 3：命中测试（Hit Testing）

```rust
// Button::contains_point（核心命中测试）
fn contains_point(&self, point: Vec2) -> bool {
    let pos = self.widget.get_position();
    let size = self.widget.get_size();
    let half_size = size * 0.5;
    
    // AABB 矩形命中测试
    point.x >= pos.x - half_size.x
        && point.x <= pos.x + half_size.x
        && point.y >= pos.y - half_size.y
        && point.y <= pos.y + half_size.y
}
```

**注意事项：**
- 如果节点有旋转/缩放，需要先将触摸坐标转换到节点本地坐标系
- `node.convertToNodeSpace(worldPoint)` 执行逆变换

#### 步骤 4：触摸状态管理

```rust
// Button 触摸状态流转
on_touch_began():
    is_touching = true
    touch_start_pos = touch.location()
    state = ButtonState::Highlighted  ← 变更1

on_touch_moved():
    if contains_point(touch.location()):
        state = ButtonState::Highlighted
    else:
        state = ButtonState::Normal    ← 移出时恢复正常

on_touch_ended():
    is_touching = false
    state = ButtonState::Normal        ← 变更2
    if contains_point(touch.location()):
        trigger_click()                ← 触发点击

on_touch_cancelled():
    is_touching = false
    state = ButtonState::Normal        ← 取消时恢复
```

### 1.3 数据结构与数据流向

```
OS 触摸原始数据
  (int finger_id, float x, float y, TouchPhase)
         ↓
  [坐标转换：屏幕坐标 → 世界坐标]
  x = x / scale_x  // 考虑设计分辨率缩放
  y = (screen_height - y) / scale_y  // Y 轴翻转
         ↓
  Touch { id, location, prev_location, start_location, delta }
         ↓
  EventTouch { touches: Vec<Touch>, event_code: TouchEventCode }
         ↓
  EventDispatcher 按优先级分发到 EventListener
         ↓
  Widget/Button::on_touch_began(&Touch) → bool
         ↓
  state 变更 + 回调触发
```

### 1.4 每一步修改的数据内容

| 步骤 | 修改的数据 | 变化前 | 变化后 |
|---|---|---|---|
| onTouchBegan | `button.is_touching` | false | true |
| onTouchBegan | `button.touch_start_pos` | (0,0) | 触摸位置 |
| onTouchBegan | `button.state` | Normal | Highlighted |
| onTouchMoved（移出） | `button.state` | Highlighted | Normal |
| onTouchMoved（移入） | `button.state` | Normal | Highlighted |
| onTouchEnded | `button.is_touching` | true | false |
| onTouchEnded | `button.state` | Highlighted | Normal |
| onTouchEnded（在内） | 触发 `on_click` 回调 | - | - |

### 1.5 流程出错如何定位排查

```
问题：点击按钮没有反应

排查1：检查 interactable
  → button.is_interactable() == false ?
  → 检查初始化时是否调用了 set_interactable(false)

排查2：检查 contentSize
  → button.get_content_size() == (0, 0) ?
  → 需要调用 button.set_content_size(Size::new(200, 60))

排查3：检查触摸坐标转换
  → 添加日志：
  log::debug!("Touch at: {:?}, Button bounds: {:?}", 
      touch.location(), button.get_position());

排查4：检查 Z-Order 遮挡
  → 是否有更高 Z-Order 的节点消费了触摸？
  → 检查 layout.touch_pass_through 设置

排查5：检查坐标系
  → cocos2d-x Y 轴朝上，确认 y 坐标没有反转问题
  → 屏幕坐标 → 世界坐标：y = screen_height - raw_y
```

---

## 2. 场景渲染流程

### 2.1 流程图

```mermaid
graph TD
    A["Director::drawScene()"] --> B["Renderer::clear(glClear)"]
    B --> C["Scene::render(renderer, eyeTransform)"]
    C --> D["Node::visit(renderer, parentTransform, flags)"]
    
    D --> E{是否可见？}
    E -->|否| Z["跳过"]
    E -->|是| F["计算 worldMatrix = parentMatrix × localMatrix"]
    F --> G["遍历 zOrder < 0 的子节点（递归 visit）"]
    G --> H["this->draw(renderer, worldMatrix, flags)"]
    H --> I["创建 QuadCommand/TrianglesCommand"]
    I --> J["renderer.addCommand(cmd)"]
    J --> K["遍历 zOrder >= 0 的子节点（递归 visit）"]
    K --> L["命令收集完成"]
    
    L --> M["Renderer::render()"]
    M --> N["按 globalZ + localZ + arrival 排序"]
    N --> O["BatchRenderer::flush()"]
    O --> P{相邻命令可合批？}
    P -->|是| Q["追加顶点到当前 Batch"]
    P -->|否| R["提交当前 Batch（glDrawElements）开始新 Batch"]
    R --> Q
    Q --> S["全部提交完毕"]
    S --> T["GLView::swapBuffers()"]
```

### 2.2 详细步骤说明

#### 步骤 1：变换矩阵计算

每个节点的世界矩阵由父节点矩阵和自身局部矩阵相乘得到：

```rust
// 局部矩阵计算（考虑锚点）
fn compute_local_transform(&self) -> Mat4 {
    // 1. 构建各分量矩阵
    let t = Mat4::from_translation(Vec3::new(
        self.position.x + self.anchor_point_in_points.x,  // 位置 + 锚点偏移
        self.position.y + self.anchor_point_in_points.y,
        self.position_z
    ));
    let rx = Mat4::rotate_x(self.rotation_x.to_radians());
    let ry = Mat4::rotate_y(self.rotation_y.to_radians());
    let s = Mat4::from_scale(Vec3::new(self.scale_x, self.scale_y, 1.0));
    let anchor = Mat4::from_translation(Vec3::new(
        -self.anchor_point_in_points.x,
        -self.anchor_point_in_points.y,
        0.0
    ));
    
    // 2. 组合：T × Rx × Ry × S × (-anchor)
    t * rx * ry * s * anchor
}

// 世界矩阵 = 父矩阵 × 局部矩阵
let world_matrix = parent_transform * self.compute_local_transform();
```

**数据修改：**
- `node.transform`：局部变换矩阵（4×4 f32）
- `TransformFlags`：脏标志重置（position=false, rotation=false, scale=false）

#### 步骤 2：渲染命令创建

```rust
// Sprite::draw() 创建 QuadCommand
fn draw(&self, renderer: &mut Renderer, transform: &Mat4) {
    // 将 4 个顶点变换到世界坐标
    let quad = self.transform_quad(transform, &self.original_quad);
    
    // 创建 QuadCommand
    let cmd = QuadCommand {
        texture_id: self.texture.id(),
        blend_func: self.blend_func,
        z_order: self.z_order,
        global_z_order: self.global_z_order,
        order_of_arrival: renderer.next_arrival_order(),
        quads: vec![quad],
        shader: self.shader_program.clone(),
    };
    
    renderer.add_command(Box::new(cmd));
}
```

**顶点数据结构（Quad = 4个顶点）：**
```rust
pub struct V3F_C4B_T2F {
    vertices: Vec3,   // 位置（经世界变换后）
    colors: Color4B,  // RGBA 颜色
    tex_coords: Tex2F, // UV 坐标
}

pub struct Quad {
    tl: V3F_C4B_T2F,  // top-left
    tr: V3F_C4B_T2F,  // top-right
    bl: V3F_C4B_T2F,  // bottom-left
    br: V3F_C4B_T2F,  // bottom-right
}
```

#### 步骤 3：排序策略

```rust
// 排序规则（优先级从高到低）：
// 1. global_z_order（全局Z，可跨越层级）
// 2. local_z_order（局部Z，在父节点内排序）
// 3. order_of_arrival（到达顺序，确定同Z情况下渲染顺序）
commands.sort_by(|a, b| {
    a.global_z_order()
        .partial_cmp(&b.global_z_order()).unwrap()
        .then_with(|| a.z_order().cmp(&b.z_order()))
        .then_with(|| a.order_of_arrival().cmp(&b.order_of_arrival()))
});
```

#### 步骤 4：合批提交

```rust
// BatchRenderer::flush_all()
fn flush_all(&mut self, renderer: &mut Renderer) {
    for batch in &self.batches {
        // 绑定 GL 状态
        renderer.bind_texture(batch.texture_id);
        renderer.set_blend_mode(batch.blend_mode);
        renderer.use_shader(batch.shader);
        
        // 上传顶点数据
        let vertices_bytes = batch.vertices.as_bytes();
        gl.buffer_sub_data(ARRAY_BUFFER, 0, vertices_bytes);
        
        // 上传索引数据
        let indices_bytes = batch.indices.as_bytes();
        gl.buffer_sub_data(ELEMENT_ARRAY_BUFFER, 0, indices_bytes);
        
        // 绘制
        gl.draw_elements(TRIANGLES, batch.indices.len() as i32, UNSIGNED_SHORT, 0);
        
        // 统计
        self.stats.draw_calls += 1;
        self.stats.triangles += batch.indices.len() / 3;
    }
    self.batches.clear();
}
```

### 2.3 每一步修改的数据内容

| 步骤 | 修改的数据 | 内容 |
|---|---|---|
| computeLocalTransform | `Node.transform: Mat4` | 重新计算 4×4 矩阵 |
| computeLocalTransform | `Node.transform_flags` | 所有标志置 false |
| Node::visit | `Renderer.commands: Vec<Box<dyn RenderCommand>>` | 追加新命令 |
| Renderer::sort | 命令顺序重排 | 按 Z-Order 排序 |
| BatchRenderer | `batches: Vec<RenderBatch>` | 合并相邻命令为批次 |
| glBufferSubData | GPU VBO/IBO | 上传顶点/索引到 GPU |
| glDrawElements | 屏幕像素 | GPU 光栅化绘制 |
| swapBuffers | 前/后缓冲区交换 | 显示帧内容 |

### 2.4 流程出错如何定位排查

```
问题：节点不显示

排查1：visible = true
  node.set_visible(true)  // 确认可见性

排查2：position 在屏幕范围内
  let visible_size = director.get_visible_size();
  let pos = node.get_position();
  assert!(pos.x >= 0.0 && pos.x <= visible_size.width);

排查3：纹理是否加载成功
  if let Some(texture) = sprite.get_texture() {
      log::debug!("Texture: {}x{}", texture.width(), texture.height());
  } else {
      log::error!("Sprite has no texture!");
  }

排查4：Z-Order 是否被遮挡
  director.set_display_stats(true);  // 查看 draw_calls 数量
  // 或者修改 global_z_order 确保不被遮挡

排查5：contentSize 是否为 0
  log::debug!("ContentSize: {:?}", node.get_content_size());
  // Size(0,0) 表示节点"存在"但没有渲染区域（如空 Node）
```

---

## 3. 物理碰撞检测流程

### 3.1 流程图

```mermaid
sequenceDiagram
    participant D as "Director（主循环）"
    participant PW as "PhysicsWorld"
    participant B as "PhysicsBody"
    participant S as "PhysicsShape"
    participant CB as "碰撞回调"
    participant N as "Node（同步位置）"

    D->>PW: step(dt)
    
    PW->>PW: 积分（integrate_velocities）
    Note over PW: velocity += gravity * dt<br/>position += velocity * dt
    
    PW->>PW: 宽相碰撞检测（BVH 树 AABB）
    PW->>PW: 更新 AABB 缓存
    PW->>PW: 构建候选碰撞对列表
    
    loop 每个候选碰撞对
        PW->>S: 窄相检测（精确几何）
        S-->>PW: 接触点、法线、深度
        PW->>PW: 创建 PhysicsContact
    end
    
    loop 约束求解迭代（默认10次）
        PW->>B: 计算修正冲量（Impulse）
        B->>B: 更新速度（velocity += impulse / mass）
    end
    
    PW->>CB: 触发碰撞开始回调（onContactBegin）
    CB-->>CB: 游戏逻辑处理（扣血/反弹/触发）
    
    PW->>N: 同步物理位置到 Node
    Note over N: node.set_position(body.position)<br/>node.set_rotation(body.rotation.to_degrees())
```

### 3.2 详细步骤说明

#### 步骤 1：数值积分

```rust
// PhysicsWorld::integrate_velocities（Verlet 积分）
fn integrate_velocities(&mut self, dt: f32) {
    for body in self.bodies.iter_mut() {
        if body.body_type != PhysicsBodyType::DYNAMIC { continue; }
        if body.is_sleeping { continue; }
        
        // 应用重力
        if body.gravity_enable {
            body.velocity += self.gravity * dt;
        }
        
        // 应用线性阻尼
        body.velocity *= (1.0 - body.linear_damping * dt).max(0.0);
        
        // 更新位置
        body.position += body.velocity * dt;
        
        // 更新角速度和旋转
        body.angular_velocity *= (1.0 - body.angular_damping * dt).max(0.0);
        body.rotation += body.angular_velocity * dt;
    }
}
```

**修改数据：**
- `body.velocity: Vec2`：速度向量
- `body.position: Vec2`：位置
- `body.rotation: f32`：旋转角（弧度）

#### 步骤 2：宽相碰撞检测（AABB）

```rust
// AABB（轴对齐包围盒）快速剔除
fn broad_phase_detect(&self) -> Vec<(usize, usize)> {
    let mut candidates = Vec::new();
    
    for i in 0..self.bodies.len() {
        for j in (i+1)..self.bodies.len() {
            let body_a = &self.bodies[i];
            let body_b = &self.bodies[j];
            
            // 碰撞掩码检查（快速剔除）
            if body_a.category_bitmask & body_b.collision_bitmask == 0 { continue; }
            if body_b.category_bitmask & body_a.collision_bitmask == 0 { continue; }
            
            // AABB 相交检查
            let aabb_a = body_a.get_aabb();
            let aabb_b = body_b.get_aabb();
            if aabb_a.intersects(&aabb_b) {
                candidates.push((i, j));
            }
        }
    }
    candidates
}
```

#### 步骤 3：窄相碰撞检测

```rust
// 圆-圆碰撞（最简单情况）
fn circle_circle_contact(c1: &CircleShape, c2: &CircleShape) -> Option<Contact> {
    let delta = c2.center - c1.center;
    let distance = delta.length();
    let radius_sum = c1.radius + c2.radius;
    
    if distance >= radius_sum { return None; }  // 不相交
    
    let normal = if distance > 0.0 { delta / distance } else { Vec2::new(1.0, 0.0) };
    let depth = radius_sum - distance;  // 穿透深度
    let contact_point = c1.center + normal * c1.radius;
    
    Some(Contact {
        normal,          // 碰撞法线（从 A 指向 B）
        depth,           // 穿透深度
        point: contact_point,  // 接触点世界坐标
    })
}
```

**支持的形状组合：**
- 圆 vs 圆：distance check
- 圆 vs 矩形：分离轴（clamp to rect）
- 多边形 vs 多边形：SAT（分离轴定理）
- 边缘 vs 其他：最近点检测

#### 步骤 4：冲量约束求解

```rust
// 碰撞响应（Impulse Method）
fn resolve_contact(contact: &Contact, body_a: &mut PhysicsBody, body_b: &mut PhysicsBody) {
    // 计算相对速度
    let rel_vel = body_b.velocity - body_a.velocity;
    let vel_along_normal = rel_vel.dot(contact.normal);
    
    // 如果分离，不需要处理
    if vel_along_normal > 0.0 { return; }
    
    // 弹性系数（取两者最小值）
    let restitution = body_a.get_restitution().min(body_b.get_restitution());
    
    // 计算冲量大小
    let j = -(1.0 + restitution) * vel_along_normal
            / (1.0 / body_a.mass + 1.0 / body_b.mass);
    
    // 施加冲量
    let impulse = contact.normal * j;
    body_a.velocity -= impulse / body_a.mass;
    body_b.velocity += impulse / body_b.mass;
    
    // 位置修正（防止穿透积累 - Baumgarte稳定化）
    let correction_percent = 0.2;
    let slop = 0.01;  // 允许小穿透
    let correction = contact.normal
        * (contact.depth - slop).max(0.0)
        / (1.0 / body_a.mass + 1.0 / body_b.mass)
        * correction_percent;
    
    if body_a.body_type == PhysicsBodyType::DYNAMIC {
        body_a.position -= correction / body_a.mass;
    }
    if body_b.body_type == PhysicsBodyType::DYNAMIC {
        body_b.position += correction / body_b.mass;
    }
}
```

#### 步骤 5：碰撞回调触发

```rust
// 碰撞回调时机
fn process_contacts(&mut self) {
    for contact in &self.contacts {
        let body_a = &self.bodies[contact.body_a_id];
        let body_b = &self.bodies[contact.body_b_id];
        
        // 检查 contact_test_bitmask（仅通知，不产生物理力）
        let should_test_a = body_a.category_bitmask & body_b.contact_test_bitmask != 0;
        let should_test_b = body_b.category_bitmask & body_a.contact_test_bitmask != 0;
        
        if should_test_a || should_test_b {
            if let Some(callback) = &self.on_contact_begin {
                callback(contact);  // 触发用户回调
            }
        }
    }
}
```

**碰撞回调注意事项：**
1. 回调在物理步进完成后触发（非中途）
2. 回调内不要修改物理体位置（会打乱求解器）
3. 在回调内可以安全地设置 velocity 或 apply force
4. 删除物理体需要延迟到下帧（放入待删列表）

### 3.3 每一步修改的数据内容

| 步骤 | 修改的数据 | 变化 |
|---|---|---|
| 积分 | `body.velocity: Vec2` | += gravity * dt |
| 积分 | `body.position: Vec2` | += velocity * dt |
| 积分 | `body.rotation: f32` | += angular_velocity * dt |
| 约束求解 | `body.velocity: Vec2` | 施加碰撞冲量后修正 |
| 位置修正 | `body.position: Vec2` | Baumgarte 位置修正 |
| 位置同步 | `node.position: Vec2` | 复制 body.position |
| 位置同步 | `node.rotation: f32` | 复制 body.rotation（弧度→度）|

### 3.4 流程出错如何定位排查

```
问题1：对象互相穿透

排查1：检查求解迭代次数
  physics_world.set_solver_iterations(10);  // 增加迭代次数

排查2：检查物理步进 dt 是否过大
  // dt > 1/20 时物理可能不稳定
  let physics_dt = dt.min(1.0 / 60.0);
  physics_world.step(physics_dt);

排查3：开启调试绘制
  physics_world.set_debug_draw_mask(DebugDrawMask::ALL);
  // 红色矩形 = 形状 AABB
  // 绿线 = 碰撞法线

问题2：碰撞回调不触发

排查1：检查 contact_test_bitmask
  // 注意：collision_bitmask 控制物理响应
  // contact_test_bitmask 控制回调通知
  body_a.contact_test_bitmask = body_b.category_bitmask;
  
排查2：检查两个 body 是否都在同一 PhysicsWorld
  // 不同 Scene 的物理体不会碰撞

排查3：检查是否为传感器（sensor）
  // 传感器不产生物理力，但应该触发回调
  shape.sensor = true;
  // 确认 on_contact_begin 已设置
```

---

## 4. 骨骼动画（Spine）播放流程

### 4.1 流程图

```mermaid
graph TD
    A["加载 .skel + .atlas 文件"] --> B["SkeletonData 解析"]
    B --> C["创建 Skeleton 实例"]
    C --> D["创建 AnimationState"]
    D --> E["设置皮肤（可选）：skeleton.set_skin('skin_name')"]
    E --> F["播放动画：state.set_animation(0, 'walk', true)"]
    
    F --> G["每帧更新 state.update(dt)"]
    G --> H["AnimationState::apply(skeleton)"]
    H --> I["更新 Bone 变换（position/rotation/scale）"]
    I --> J["更新 Slot 附件可见性"]
    J --> K["皮肤混合（多皮肤时）"]
    K --> L["绑定姿势应用"]
    L --> M["骨骼世界变换计算"]
    M --> N["网格变形（Mesh attachment）"]
    N --> O["生成渲染顶点"]
    O --> P["提交到 Renderer 渲染"]
```

### 4.2 详细步骤说明

#### 步骤 1：数据加载

```rust
// 加载 Spine 资源
let skeleton_data = SkeletonData::load("hero.skel");
// SkeletonData 包含：
// - bones: Vec<BoneData>      骨骼层次
// - slots: Vec<SlotData>      插槽（渲染顺序）
// - skins: Vec<SkinData>      皮肤（不同外观）
// - animations: Vec<AnimationData>  动画数据
// - events: Vec<EventData>    动画事件标记

// 创建骨骼实例
let mut skeleton = Skeleton::new(skeleton_data.clone());
skeleton.set_to_setup_pose();  // 应用初始姿势（骨骼归位）

// 创建动画状态
let mut anim_state = AnimationState::new(skeleton_data);
```

**BoneData 关键字段：**
```rust
pub struct BoneData {
    pub index: usize,           // 骨骼唯一索引
    pub name: String,           // 骨骼名称（如 "spine", "left_arm"）
    pub parent: Option<usize>,  // 父骨骼索引（None = 根骨骼）
    pub length: f32,            // 骨骼长度（用于编辑器显示）
    pub x: f32, pub y: f32,    // 初始位置（相对父骨骼）
    pub rotation: f32,          // 初始旋转（度）
    pub scale_x: f32, pub scale_y: f32, // 初始缩放
    pub transform_mode: TransformMode,  // 变换继承方式
}
```

#### 步骤 2：动画播放控制

```rust
// 播放动画（track 0）
anim_state.set_animation(
    0,        // track 索引（可多轨混合）
    "walk",   // 动画名称
    true,     // 是否循环
);

// 动画队列
anim_state.add_animation(0, "attack", false, 0.0);  // 接在 walk 后播放

// 动画混合
anim_state.set_animation(0, "run", true);   // track 0：跑步
anim_state.set_animation(1, "wave", false); // track 1：挥手（叠加到 track 0）

// 设置混合时间（平滑过渡）
let mix_duration = 0.3; // 0.3 秒混合
anim_state.set_mix("walk", "run", mix_duration);
```

**TrackEntry 字段：**
```rust
pub struct TrackEntry {
    pub track_index: usize,     // 轨道索引
    pub animation: AnimationData, // 当前动画
    pub loop_count: bool,       // 是否循环
    pub delay: f32,             // 延迟开始时间
    pub time_scale: f32,        // 播放速度（1.0=正常，0.5=慢放）
    pub alpha: f32,             // 混合权重（0.0~1.0）
    pub mix_duration: f32,      // 与上一动画的混合时长
    pub animation_start: f32,   // 当前播放时间
    pub animation_end: f32,     // 动画总时长
}
```

#### 步骤 3：每帧骨骼更新

```rust
// 每帧调用
fn update(&mut self, dt: f32) {
    // 1. 推进动画时间
    self.anim_state.update(dt);
    
    // 2. 将动画应用到骨骼
    self.anim_state.apply(&mut self.skeleton);
    
    // 3. 更新骨骼世界变换
    self.skeleton.update_world_transform();
}

// 骨骼变换计算（从根到叶）
fn update_world_transform(&mut self) {
    for bone in &mut self.bones {
        if let Some(parent_idx) = bone.parent {
            let parent = &self.bones[parent_idx];
            // 世界变换 = 父骨骼世界变换 × 本地变换
            bone.world_x = parent.world_x 
                + bone.x * parent.a + bone.y * parent.b;
            bone.world_y = parent.world_y 
                + bone.x * parent.c + bone.y * parent.d;
            bone.world_rotation = parent.world_rotation + bone.rotation;
            bone.world_scale_x = parent.world_scale_x * bone.scale_x;
            bone.world_scale_y = parent.world_scale_y * bone.scale_y;
        } else {
            // 根骨骼
            bone.world_x = bone.x;
            bone.world_y = bone.y;
            bone.world_rotation = bone.rotation;
            bone.world_scale_x = bone.scale_x;
            bone.world_scale_y = bone.scale_y;
        }
    }
}
```

#### 步骤 4：渲染顶点生成

```rust
// 对每个插槽（Slot）生成渲染顶点
for slot in &self.skeleton.slots {
    if !slot.is_visible() { continue; }
    
    let bone = &self.skeleton.bones[slot.bone_index];
    
    match &slot.attachment {
        // 矩形附件（简单精灵帧）
        Attachment::Region(region) => {
            let quad = region.compute_world_quad(bone);
            // quad 包含 4 个变换后的世界坐标顶点
            // + UV 坐标 + 颜色（slot.color × region.color）
            renderer.add_quad_command(quad, region.texture_id, slot.blend_mode);
        }
        
        // 网格附件（变形动画）
        Attachment::Mesh(mesh) => {
            let vertices = mesh.compute_world_vertices(bone, &self.skeleton.bones);
            // vertices 包含变形后的世界坐标顶点列表
            renderer.add_triangles_command(vertices, mesh.indices, mesh.texture_id);
        }
        _ => {}
    }
}
```

### 4.3 每一步修改的数据内容

| 步骤 | 修改的数据 | 内容 |
|---|---|---|
| anim_state.update(dt) | `TrackEntry.animation_start` | += dt * time_scale |
| anim_state.apply() | `Bone.rotation/position/scale` | 根据关键帧插值更新 |
| update_world_transform | `Bone.world_x/y/rotation/scale` | 递归从父到子计算 |
| 网格变形 | `Mesh.world_vertices: Vec<f32>` | 骨骼权重加权变形顶点 |
| 渲染 | `Renderer.commands` | 追加 TrianglesCommand |

### 4.4 流程出错如何定位排查

```
问题1：动画不播放（骨骼停在 T-pose）

排查1：检查动画名称是否正确
  log::debug!("Animations: {:?}", skeleton_data.animations.iter()
      .map(|a| &a.name).collect::<Vec<_>>());
      
排查2：确认 update() 和 apply() 都被调用
  // 缺少 apply() 会导致骨骼不更新

排查3：检查 track 索引
  // track 0 是主轨道，其他 track 需要有混合权重

问题2：动画跳变（不平滑）

排查1：设置混合时间
  anim_state.set_mix("idle", "walk", 0.2);  // 0.2秒过渡

排查2：检查 dt 值
  // dt 应该是真实帧时间，不要累积多帧

问题3：皮肤切换后显示错误

排查1：切换皮肤后重置插槽附件
  skeleton.set_skin("hero_skin_2");
  skeleton.set_slots_to_setup_pose();  // 重置插槽
  skeleton.set_bones_to_setup_pose();  // 重置骨骼（如果需要）
```

---

## 5. UI Button 交互流程

### 5.1 完整流程图

```mermaid
sequenceDiagram
    participant U as "用户手指"
    participant W as "winit 事件循环"
    participant ED as "EventDispatcher"
    participant BTN as "Button"
    participant CB as "用户回调"

    U->>W: 按下屏幕
    W->>ED: TouchPhase::Started (x, y)
    ED->>ED: 坐标转换（屏幕→世界）
    ED->>ED: 按 Z-Order 从高到低排序监听器
    ED->>BTN: on_touch_began(&touch) → bool
    BTN->>BTN: contains_point(touch.location) → true
    BTN->>BTN: is_touching = true
    BTN->>BTN: state = Highlighted
    BTN-->>ED: return true（消费事件）
    
    Note over BTN: 渲染：显示 highlighted_color
    
    U->>W: 移动手指（在按钮内）
    W->>ED: TouchPhase::Moved
    ED->>BTN: on_touch_moved(&touch)
    BTN->>BTN: contains_point → true → state = Highlighted
    
    U->>W: 抬起手指
    W->>ED: TouchPhase::Ended
    ED->>BTN: on_touch_ended(&touch)
    BTN->>BTN: is_touching = false
    BTN->>BTN: state = Normal
    BTN->>BTN: contains_point → true → trigger_click()
    BTN->>CB: on_click(&button) / on_click_simple()
    CB-->>CB: 执行游戏逻辑
```

### 5.2 cocos4 TypeScript Button 状态机

```typescript
// cocos4/cocos/ui/button.ts
// 状态机：NORMAL → HOVER/PRESSED → NORMAL/DISABLED

// 过渡类型 & 状态更新
private _updateState() {
    const state = this._getState();  // NORMAL/HOVER/PRESSED/DISABLED
    
    switch (this._transition) {
        case Transition.COLOR:
            // 颜色线性插值
            const targetColor = this._getColorForState(state);
            this._applyColorTransition(targetColor);
            break;
            
        case Transition.SPRITE:
            // 切换精灵帧
            const spriteFrame = this._getSpriteFrameForState(state);
            this._sprite.spriteFrame = spriteFrame;
            break;
            
        case Transition.SCALE:
            // 缩放动画
            const targetScale = state === State.PRESSED 
                ? this._zoomScale : 1.0;
            this.node.setScale(targetScale, targetScale, 1);
            break;
    }
}

// 事件派发
private _emitEventToListener(event: EventTouch, eventType: string) {
    if (!this.clickEvents.length) return;
    for (const listener of this.clickEvents) {
        listener.emit([this.node, eventType, event]);  // 通知所有监听器
    }
    this.node.emit(ButtonEventType.CLICK, this);  // Node 事件系统
}
```

### 5.3 颜色过渡数据修改

```typescript
// Button 颜色过渡（COLOR 模式）
// 按下时：颜色 = lerp(normalColor, pressedColor, t) where t: 0→1
// 抬起时：颜色 = lerp(pressedColor, normalColor, t) where t: 0→1

// 修改的数据：
// sprite._color: Color  渲染颜色（通过 UIRenderer）
// node._uiProps.localOpacity: number  透明度

private _applyColorTransition(targetColor: Color) {
    const sprite = this.getComponent(Sprite);
    if (sprite) {
        // 使用 Tween 平滑过渡
        tween(sprite.color)
            .to(this._duration, targetColor, {
                onUpdate: (value: Color) => {
                    sprite.color = value;
                }
            })
            .start();
    }
}
```

### 5.4 注意事项

1. **多点触摸处理：** 同一时间只有第一个触摸点会激活按钮
2. **触摸穿透：** 设置 `widget.touch_pass_through = true` 可让触摸穿透到下层节点
3. **禁用状态：** `button.set_interactable(false)` 后触摸事件直接返回 false
4. **子节点遮挡：** 按钮上的文字/图标子节点也会接收触摸，需要注意 Z-Order

---

## 6. 资源异步加载流程

### 6.1 流程图

```mermaid
sequenceDiagram
    participant GM as "游戏代码"
    participant RM as "ResourceManager"
    participant TC as "TextureCache（缓存）"
    participant AT as "AsyncTask（线程池）"
    participant IO as "文件系统（IO 线程）"
    participant GPU as "GPU 上传（主线程）"

    GM->>RM: load_texture("res/hero.png", callback)
    RM->>TC: get_cached("res/hero.png")
    
    alt 缓存命中
        TC-->>RM: return cached_texture
        RM-->>GM: callback(texture) [同步]
    else 缓存未命中
        RM->>RM: 创建 ResourceMeta（state=Loading）
        RM->>AT: submit_task(LoadTextureTask)
        AT->>IO: 异步执行：FileUtils::read("res/hero.png")
        IO->>IO: 解码图片（image crate）
        IO-->>AT: ImageData { width, height, pixels }
        AT->>GPU: 主线程回调：upload_texture(image_data)
        GPU->>GPU: glGenTextures, glTexImage2D
        GPU->>TC: cache_texture("res/hero.png", texture)
        TC->>RM: 通知加载完成
        RM-->>GM: callback(texture) [异步]
    end
```

### 6.2 详细步骤说明

#### 步骤 1：提交异步任务

```rust
// ResourceManager::load_texture
pub fn load_texture(&mut self, path: &str, on_complete: impl FnOnce(Result<Rc<Texture2D>>)) {
    // 1. 检查缓存
    if let Some(texture) = self.texture_cache.get(path) {
        on_complete(Ok(texture.clone()));
        return;
    }
    
    // 2. 检查是否正在加载（防止重复加载）
    if self.loading_set.contains(path) {
        self.pending_callbacks.entry(path.to_string())
            .or_default()
            .push(Box::new(on_complete));
        return;
    }
    
    // 3. 创建资源元数据
    let meta = ResourceMeta {
        path: path.to_string(),
        resource_type: ResourceType::Texture,
        state: ResourceState::Loading,
        load_time: Instant::now(),
        last_access: Instant::now(),
        ref_count: 0,
    };
    self.metas.insert(path.to_string(), meta);
    self.loading_set.insert(path.to_string());
    
    // 4. 提交到线程池
    let path_owned = path.to_string();
    self.async_manager.submit(async move {
        // IO 线程：读取 + 解码文件
        let data = std::fs::read(&path_owned)?;
        let image = image::load_from_memory(&data)?;
        let rgba = image.to_rgba8();
        Ok(ImageData {
            width: rgba.width(),
            height: rgba.height(),
            pixels: rgba.into_raw(),
        })
    }, move |result| {
        // 主线程回调：上传到 GPU
        match result {
            Ok(image_data) => {
                let texture = upload_to_gpu(image_data);
                texture_cache.insert(path.clone(), texture.clone());
                on_complete(Ok(texture));
            }
            Err(e) => on_complete(Err(e)),
        }
    });
}
```

#### 步骤 2：线程池执行

```rust
// AsyncTaskManager 内部实现
// 使用 std::sync::mpsc 进行线程间通信

impl ThreadPool {
    pub fn submit<F, R>(&self, task: F, callback: impl FnOnce(R) + 'static)
    where F: FnOnce() -> R + Send + 'static, R: Send + 'static
    {
        let (tx, rx) = mpsc::channel();
        self.result_queue.push(rx);  // 将接收端加入主线程轮询队列
        
        self.worker_sender.send(Box::new(move || {
            let result = task();
            let _ = tx.send(result);  // 发送结果到主线程
        })).unwrap();
    }
    
    // 在主线程每帧轮询：检查是否有任务完成
    pub fn poll_completed(&mut self) {
        self.result_queue.retain(|(rx, callback)| {
            if let Ok(result) = rx.try_recv() {
                callback(result);  // 在主线程执行回调（安全操作 GL）
                false  // 从队列移除
            } else {
                true   // 继续等待
            }
        });
    }
}
```

#### 步骤 3：GPU 纹理上传

```rust
// 在主线程执行（确保 OpenGL 上下文安全）
fn upload_texture_to_gpu(image: &ImageData, gl: &glow::Context) -> Texture2D {
    unsafe {
        let texture_id = gl.create_texture().unwrap();
        gl.bind_texture(glow::TEXTURE_2D, Some(texture_id));
        
        // 设置纹理参数
        gl.tex_parameter_i32(glow::TEXTURE_2D, glow::TEXTURE_WRAP_S, glow::CLAMP_TO_EDGE as i32);
        gl.tex_parameter_i32(glow::TEXTURE_2D, glow::TEXTURE_WRAP_T, glow::CLAMP_TO_EDGE as i32);
        gl.tex_parameter_i32(glow::TEXTURE_2D, glow::TEXTURE_MIN_FILTER, glow::LINEAR as i32);
        gl.tex_parameter_i32(glow::TEXTURE_2D, glow::TEXTURE_MAG_FILTER, glow::LINEAR as i32);
        
        // 上传像素数据
        gl.tex_image_2d(
            glow::TEXTURE_2D, 0,
            glow::RGBA as i32,
            image.width as i32,
            image.height as i32,
            0,
            glow::RGBA,
            glow::UNSIGNED_BYTE,
            Some(&image.pixels),
        );
        
        // 生成 Mipmap（可选，提升远距离渲染质量）
        gl.generate_mipmap(glow::TEXTURE_2D);
        
        Texture2D::from_raw(texture_id, image.width, image.height, PixelFormat::RGBA8888)
    }
}
```

### 6.3 资源状态流转

```
ResourceState 状态机：

Unloaded
    ↓ load() 调用
Loading（异步IO中）
    ↓ IO 完成 + GPU 上传
Ready（可使用）
    ↓ ref_count → 0 且超过 TTL
Evicted（从缓存移除）
    ↓ 重新 load()
Unloaded

特殊情况：
- Failed：IO 错误或格式不支持
- Preloading：提前预加载（尚未请求使用）
```

### 6.4 每一步修改的数据内容

| 步骤 | 修改的数据 | 内容 |
|---|---|---|
| load_texture() | `ResourceMeta.state` | Unloaded → Loading |
| load_texture() | `loading_set` | 添加路径 |
| IO 完成 | `ImageData` | 像素数据（CPU 内存）|
| GPU 上传 | `TextureCache[path]` | 插入 Rc<Texture2D> |
| 上传完成 | `ResourceMeta.state` | Loading → Ready |
| 上传完成 | `loading_set` | 移除路径 |
| 使用资源 | `ResourceMeta.ref_count` | +1 |
| 释放资源 | `ResourceMeta.ref_count` | -1，=0 时考虑回收 |
| GPU 释放 | `gl.delete_texture(id)` | 释放 GPU 内存 |

### 6.5 流程出错如何定位排查

```
问题1：纹理加载失败（ResourceError::FileNotFound）

排查1：检查搜索路径
  let paths = file_utils.get_search_paths();
  log::debug!("Search paths: {:?}", paths);
  // 文件应该在其中一个路径下

排查2：检查文件名大小写
  // iOS/Linux 文件系统大小写敏感
  // 确认 "Hero.PNG" != "hero.png"

排查3：检查 ZIP 包
  // 如果使用了 .zip 资源包，确认打包时路径正确

问题2：纹理显示为白色（上传失败）

排查1：检查 OpenGL 上下文
  // GPU 上传必须在主线程执行（拥有 GL 上下文）
  
排查2：检查图片格式
  // 确认 image crate 支持该格式
  log::debug!("Image format: {:?}", image_format);

排查3：检查内存
  if resource_manager.get_stats().texture_memory_mb > 200.0 {
      log::warn!("Texture memory too high! Consider releasing unused textures");
      resource_manager.purge_unused_textures();
  }

问题3：加载过慢（卡顿）

排查1：使用预加载
  // 在场景切换前预加载下一场景所需资源
  resource_manager.preload_group("next_scene_assets", paths, |progress| {
      loading_bar.set_percent(progress.progress * 100.0);
  });

排查2：使用纹理图集（Sprite Atlas）
  // 将多个小图合并为一张大图
  // 减少 IO 次数和纹理切换

排查3：检查纹理大小
  // 超大纹理（>2048x2048）会占用过多内存
  // 建议分割或降低分辨率
```

---

## 附录：关键数据结构速查

### 坐标系统

```
cocos2d-x 坐标系：
- 原点：屏幕左下角
- X 轴：向右为正
- Y 轴：向上为正
- 旋转：顺时针为正（与数学坐标系相反！）

cocos4（TypeScript）坐标系：
- 原点：屏幕中心
- X 轴：向右为正
- Y 轴：向上为正
- 旋转：逆时针为正（标准数学坐标系）

坐标转换（屏幕坐标 → 引擎坐标）：
  engineX = screenX / scaleX
  engineY = (screenHeight - screenY) / scaleY  ← Y 轴翻转
```

### 关键常量

```rust
// TAG
pub const TAG_INVALID: i32 = -1;

// 锚点
Vec2::ANCHOR_BOTTOM_LEFT  = (0.0, 0.0)
Vec2::ANCHOR_TOP_LEFT     = (0.0, 1.0)
Vec2::ANCHOR_BOTTOM_RIGHT = (1.0, 0.0)
Vec2::ANCHOR_TOP_RIGHT    = (1.0, 1.0)
Vec2::ANCHOR_MIDDLE       = (0.5, 0.5)  ← 默认

// 物理默认值
DEFAULT_GRAVITY      = Vec2(0, -980)  // cm/s² (实际单位可配)
DEFAULT_DENSITY      = 0.1
DEFAULT_RESTITUTION  = 0.5  // 弹性系数
DEFAULT_FRICTION     = 0.5  // 摩擦系数

// 渲染
MAX_VERTICES_PER_BATCH = 65536
MAX_INDICES_PER_BATCH  = 196608
TARGET_FPS             = 60
MAX_DELTA_TIME         = 1.0/20.0  // 最大帧时间（防卡顿跳跃）
```

