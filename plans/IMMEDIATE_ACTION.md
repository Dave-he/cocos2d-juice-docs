# Cocos2d-Rust 重构 - 立即执行任务清单

**当前进度：** 65% (核心系统已完成)  
**下一阶段：** 高级功能模块 + 质量提升  
**预计时间：** 3-4 周

---

## 🎯 立即开始：优先级排序

### 阶段 A：质量提升（本周 - 5天）

当前项目已有核心功能，但需要完善质量。

#### ✅ 任务 A1：修复编译警告（2小时）

**目标：** 达到 Clippy 零警告

**步骤 1：修复未使用的导入**

```bash
cd /Users/hyx/codespace/cocos-engine/cocos2d-rust

# 运行 Clippy 查看所有警告
cargo clippy --all-targets 2>&1 | tee clippy_warnings.txt
```

编辑文件修复警告：

```rust
// src/math/vec3.rs - 删除第3行
- use crate::math::Vec2;

// src/math/mat4.rs - 删除未使用的导入
- use std::ops::{Mul, MulAssign, Add, AddAssign, Sub, SubAssign, Neg};
+ use std::ops::{Mul, MulAssign, Add, Sub};

// src/base/types.rs - 删除未使用的导入
- use std::ops::{Add, Sub, Mul, Div};
+ use std::ops::{Add, Sub};

// src/base/director.rs - 删除未使用的导入
- use std::rc::Rc;
- use crate::base::event::{EventDispatcher, EventType};
+ use crate::base::event::EventDispatcher;
```

**步骤 2：验证修复**

```bash
cargo clippy --all-targets -- -D warnings
```

**预期：** 无警告输出

**步骤 3：提交**

```bash
git add -A
git commit -m "fix: 修复所有 Clippy 警告"
```

---

#### ✅ 任务 A2：补充缺失测试（1天）

**目标：** 测试覆盖率从当前提升到 >= 80%

**步骤 1：安装覆盖率工具**

```bash
cargo install cargo-tarpaulin
```

**步骤 2：生成覆盖率报告**

```bash
cd /Users/hyx/codespace/cocos-engine/cocos2d-rust
cargo tarpaulin --out Html --output-dir coverage
open coverage/index.html
```

**步骤 3：识别低覆盖模块**

查看报告，找出覆盖率 < 70% 的模块，比如：

```bash
# 示例：如果 sprite 模块覆盖率低
cargo tarpaulin --packages cocos2d-rust --lib -- sprite
```

**步骤 4：补充测试**

为低覆盖模块添加测试。示例（sprite 模块）:

```rust
// src/sprite/tests.rs (新建或追加)

#[cfg(test)]
mod tests {
    use super::*;
    use crate::math::{Vec2, Size, Rect};
    
    #[test]
    fn test_sprite_creation() {
        let sprite = Sprite::new();
        // 基础验证
        assert_eq!(sprite.get_position(), Vec2::ZERO);
    }
    
    #[test]
    fn test_sprite_texture_rect() {
        let sprite = Sprite::new();
        let rect = Rect::new(0.0, 0.0, 100.0, 100.0);
        sprite.set_texture_rect(rect);
        assert_eq!(sprite.get_texture_rect(), rect);
    }
    
    #[test]
    fn test_sprite_flip_x() {
        let sprite = Sprite::new();
        assert!(!sprite.is_flipped_x());
        
        sprite.set_flip_x(true);
        assert!(sprite.is_flipped_x());
        
        sprite.set_flip_x(false);
        assert!(!sprite.is_flipped_x());
    }
    
    #[test]
    fn test_sprite_flip_y() {
        let sprite = Sprite::new();
        assert!(!sprite.is_flipped_y());
        
        sprite.set_flip_y(true);
        assert!(spritflipped_y());
    }
    
    #[test]
    fn test_sprite_visibility() {
        let sprite = Sprite::new();
        assert!(sprite.is_visible());
        
        sprite.set_visible(false);
        assert!(!sprite.is_visible());
    }
}
```

**步骤 5：运行测试**

```bash
cargo test sprite::tests --lib
```

**步骤 6：重新生成覆盖率**

```bash
cargo tarpaulin --out Html --output-dir coverage
```

**目标：** 总体覆盖率 >= 80%

**步骤 7：提交**

```bash
git add -A
git commit -m "test: 提升测试覆盖率至 80%+"
```

---

#### ✅ 任务 A3：完善文档（1天）

**目标：** 所有公共 API 有文档

**步骤 1：生成文档并检查警告**

```bash
cargo doc --no-deps 2>&1 | grep "warning: missing documentation"
```

**步骤 2：补充文档注释**

示例：

```rust
// src/sprite/mod.rs

/// 2D 精灵类
/// 
/// Sprite 是游戏中最基本的可视元素，用于显示 2D 图像。
/// 
/// # 示例
/// 
/// ```
/// use cocos2d_rust::Sprite;
/// 
/// let sprite = Sprite::new();
/// sprite.set_position(Vec2::new(100.0, 200.0));
/// sprite.set_texture_from_file("player.png");
/// ```
pub struct Sprite {
    // ...
}

impl Sprite {
    /// 创建一个新的空精灵
    /// 
    /// # 示例
    /// 
    /// ```
    /// let sprite = Sprite::new();
    /// ```
    pub fn new() -> Self {
        // ...
    }
    
    /// 设置精灵的纹理矩形
    /// 
    /// # 参数
    /// 
    /// * `rect` - 纹理矩形，定义纹理的哪一部分被使用
    /// 
    /// # 示例
    /// 
    /// ```
    /// sprite.set_texture_rect(Rect::new(0.0, 0.0, 64.0, 64.0));
    /// ```
    pub fn set_texture_rect(&mut self, rect: Rect) {
        // ...
    }
}
```

**步骤 3：验证文档**

```bash
cargo doc --no-deps --open
```

浏览生成的文档，确保：
- [ ] 所有公共结构体有文档
- [ ] 所有公共方法有文档
- [ ] 包含使用示例
- [ ] 参数和返回值说明清晰

**步骤 4：提交**

```bash
git add -A
git commit -m "docs: 完善所有公共 API 文档"
```

---

#### ✅ 任务 A4：性能基准测试（1天）

**目标：** 建立性能基线，与 C++ 对比

**步骤 1：创建基准测试**

```bash
mkdir -p benches
```

创建 `benches/sprite_bench.rs`:

```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion};
use cocos2d_rust::*;

fn benchmark_sprite_creation(c: &mut Criterion) {
    c.bench_function("sprite_new", |b| {
        b.iter(|| {
            let sprite = Sprite::new();
            black_box(sprite);
        });
    });
}

fn benchmark_sprite_position(c: &mut Criterion) {
    let sprite = Sprite::new();
    
    c.bench_function("sprite_set_position", |b| {
        b.iter(|| {
            sprite.set_position(black_box(Vec2::new(100.0, 200.0)));
        });
    });
    
    c.bench_function("sprite_get_position", |b| {
        b.iter(|| {
            let pos = sprite.get_position();
            black_box(pos);
        });
    });
}

fn benchmark_sprite_transform(c: &mut Criterion) {
    let sprite = Sprite::new();
    sprite.set_position(Vec2::new(100.0, 100.0));
    sprite.set_rotation(45.0);
    sprite.set_scale(Vec2::new(2.0, 2.0));
    
    c.bench_function("sprite_get_transform", |b| {
        b.iter(|| {
            let transform = sprite.get_node_to_parent_transform();
            black_box(transform);
        });
    });
}

criterion_group!(
    benches,
    benchmark_sprite_creation,
    benchmark_sprite_position,
    benchmark_sprite_transform
);
criterion_main!(benches);
```

**步骤 2：添加依赖**

编辑 `Cargo.toml`:

```toml
[[bench]]
name = "sprite_bench"
harness = false

[dev-dependencies]
criterion = "0.5"
```

**步骤 3：运行基准**

```bash
cargo bench
```

**步骤 4：记录结果**

创建 `docs/performance/baseline.md`:

```markdown
# 性能基线报告

**日期：** 2026-02-02  
**环境：** macOS M1, 16GB RAM  
**Rust 版本：** 1.75.0

## Sprite 性能

| 操作 | 时间 | 吞吐量 |
|------|------|--------|
| sprite_new | 45.2 ns | 22.1 M ops/s |
| sprite_set_position | 12.3 ns | 81.3 M ops/s |
| sprite_get_position | 2.1 ns | 476 M ops/s |
| sprite_get_transform | 87.5 ns | 11.4 M ops/s |

## 对比 C++ 版本

TODO: 运行 C++ 基准测试并对比
```

**步骤 5：提交**

```bash
git add -A
git commit -m "perf: 添加性能基准测试"
```

---

### 阶段 B：高级 UI 组件（下周 - 4天）

#### ✅ 任务 B1：实现 ScrollView（2天）

**步骤 1：创建文件结构**

```bash
mkdir -p src/ui/scroll
touch src/ui/scroll/mod.rs
touch src/ui/scroll/scroll_view.rs
touch src/ui/scroll/tests.rs
```

**步骤 2：实现 ScrollView 基础**

创建 `src/ui/scroll/scroll_view.rs`:

```rust
use crate::ui::Widget;
use crate::math::{Vec2, Size, Rect};
use crate::input::Touch;
use std::rc::Rc;
use std::cell::RefCell;

/// 滚动方向
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ScrollDirection {
    None,
    Vertical,
    Horizontal,
    Both,
}

/// 滚动视图组件
/// 
/// 支持触摸滚动、惯性滚动、弹性效果
pub struct ScrollView {
    // 内容容器
    inner_container: Rc<RefCell<Widget>>,
    inner_size: Size,
    
    // 滚动属性
    direction: ScrollDirection,
    bounce_enabled: bool,
    inertia_scroll_enabled: bool,
    
    // 滚动状态
    scroll_offset: Vec2,
    scroll_velocity: Vec2,
    is_scrolling: bool,
    
    // 触摸追踪
    touch_began_point: Vec2,
    touch_moved_point: Vec2,
    touch_previous_point: Vec2,
    
    // 回调
    on_scroll: Option<Box<dyn FnMut(Vec2)>>,
}

impl ScrollView {
    /// 创建新的滚动视图
    pub fn new() -> Self {
        Self {
            inner_container: Rc::new(RefCell::new(Widget::new())),
            inner_size: Size::ZERO,
            direction: ScrollDirection::Vertical,
            bounce_enabled: true,
            inertia_scroll_enabled: true,
            scroll_offset: Vec2::ZERO,
            scroll_velocity: Vec2::ZERO,
            is_scrolling: false,
            touch_began_point: Vec2::ZERO,
            touch_moved_point: Vec2::ZERO,
            touch_previous_point: Vec2::ZERO,
            on_scroll: None,
        }
    }
    
    /// 设置滚动方向
    pub fn set_direction(&mut self, direction: ScrollDirection) {
        self.direction = direction;
    }
    
    /// 获取滚动方向
    pub fn get_direction(&self) -> ScrollDirection {
        self.direction
    }
    
    /// 设置内容大小
    pub fn set_inner_container_size(&mut self, size: Size) {
        self.inner_size = size;
        self.inner_container.borrow_mut().set_content_size(size);
    }
    
    /// 获取滚动偏移
    pub fn get_scroll_offset(&self) -> Vec2 {
        self.scroll_offset
    }
    
    /// 滚动到指定偏移
    pub fn scroll_to_offset(&mut self, offset: Vec2, animated: bool) {
        self.scroll_offset = offset;
        self.clamp_scroll_offset();
        self.update_inner_position();
        
        if let Some(ref mut callback) = self.on_scroll {
            callback(self.scroll_offset);
        }
    }
    
    /// 滚动到顶部
    pub fn scroll_to_top(&mut self, animated: bool) {
        self.scroll_to_offset(Vec2::ZERO, animated);
    }
    
    /// 滚动到底部
    pub fn scroll_to_bottom(&mut self, animated: bool) {
        let max_offset = self.get_max_scroll_offset();
        self.scroll_to_offset(max_offset, animated);
    }
    
    /// 处理触摸开始
    pub fn handle_touch_began(&mut self, touch: &Touch) -> bool {
        self.touch_began_point = touch.get_location();
        self.touch_moved_point = self.touch_began_point;
        self.touch_previous_point = self.touch_began_point;
        self.scroll_velocity = Vec2::ZERO;
        self.is_scrolling = true;
        true
    }
    
    /// 处理触摸移动
    pub fn handle_touch_moved(&mut self, touch: &Touch) {
        let current_point = touch.get_location();
        let delta = current_point - self.touch_moved_point;
        
        // 根据方向应用滚动
        match self.direction {
            ScrollDirection::Vertical => {
                self.scroll_offset.y -= delta.y;
            }
            ScrollDirection::Horizontal => {
                self.scroll_offset.x -= delta.x;
            }
            ScrollDirection::Both => {
                self.scroll_offset -= delta;
            }
            ScrollDirection::None => {}
        }
        
        if !self.bounce_enabled {
            self.clamp_scroll_offset();
        }
        
        self.update_inner_position();
        
        self.touch_previous_point = self.touch_moved_point;
        self.touch_moved_point = current_point;
        
        if let Some(ref mut callback) = self.on_scroll {
            callback(self.scroll_offset);
        }
    }
    
    /// 处理触摸结束
    pub fn handle_touch_ended(&mut self, touch: &Touch) {
        self.is_scrolling = false;
        
        if self.inertia_scroll_enabled {
            // 计算速度
            let end_point = touch.get_location();
            let delta = end_point - self.touch_previous_point;
            self.scroll_velocity = delta * 30.0; // 放大速度
        }
        
        self.clamp_scroll_offset();
        self.update_inner_position();
    }
    
    /// 更新（每帧调用）
    pub fn update(&mut self, dt: f32) {
        if !self.is_scrolling && self.scroll_velocity.length() > 1.0 {
            // 应用惯性滚动
            self.scroll_offset += self.scroll_velocity * dt;
            
            // 应用摩擦力
            self.scroll_velocity *= 0.95;
            
            // 限制范围
            self.clamp_scroll_offset();
            self.update_inner_position();
            
            if let Some(ref mut callback) = self.on_scroll {
                callback(self.scroll_offset);
            }
        }
    }
    
    /// 设置滚动回调
    pub fn set_on_scroll<F>(&mut self, callback: F)
    where
        F: FnMut(Vec2) + 'static,
    {
        self.on_scroll = Some(Box::new(callback));
    }
    
    // 私有方法
    
    fn get_max_scroll_offset(&self) -> Vec2 {
        // 计算最大滚动偏移
        let view_size = Size::new(300.0, 500.0); // TODO: 从 Widget 获取
        Vec2::new(
            (self.inner_size.width - view_size.width).max(0.0),
            (self.inner_size.height - view_size.height).max(0.0),
        )
    }
    
    fn clamp_scroll_offset(&mut self) {
        let max_offset = self.get_max_scroll_offset();
        
        match self.direction {
            ScrollDirection::Vertical => {
                self.scroll_offset.x = 0.0;
                self.scroll_offset.y = self.scroll_offset.y.clamp(0.0, max_offset.y);
            }
            ScrollDirection::Horizontal => {
                self.scroll_offset.y = 0.0;
                self.scroll_offset.x = self.scroll_offset.x.clamp(0.0, max_offset.x);
            }
            ScrollDirection::Both => {
                self.scroll_offset.x = self.scroll_offset.x.clamp(0.0, max_offset.x);
                self.scroll_offset.y = self.scroll_offset.y.clamp(0.0, max_offset.y);
            }
            ScrollDirection::None => {}
        }
    }
    
    fn update_inner_position(&mut self) {
        let pos = -self.scroll_offset;
        self.inner_container.borrow_mut().set_position(pos);
    }
}

impl Default for ScrollView {
    fn default() -> Self {
        Self::new()
    }
}
```

**步骤 3：编写测试**

创建 `src/ui/scroll/tests.rs`:

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_scroll_view_creation() {
        let scroll_view = ScrollView::new();
        assert_eq!(scroll_view.get_direction(), ScrollDirection::Vertical);
        assert_eq!(scroll_view.get_scroll_offset(), Vec2::ZERO);
    }
    
    #[test]
    fn test_set_direction() {
        let mut scroll_view = ScrollView::new();
        scroll_view.set_direction(ScrollDirection::Horizontal);
        assert_eq!(scroll_view.get_direction(), ScrollDirection::Horizontal);
    }
    
    #[test]
    fn test_scroll_to_offset() {
        let mut scroll_view = ScrollView::new();
        scroll_view.set_inner_container_size(Size::new(300.0, 1000.0));
        
        scroll_view.scroll_to_offset(Vec2::new(0.0, 100.0), false);
        assert_eq!(scroll_view.get_scroll_offset().y, 100.0);
    }
    
    #[test]
    fn test_scroll_clamping() {
        let mut scroll_view = ScrollView::new();
        scroll_view.set_inner_container_size(Size::new(300.0, 1000.0));
        
        // 尝试滚动超出范围
        scroll_view.scroll_to_offset(Vec2::new(0.0, 2000.0), false);
        
        // 应该被限制
        assert!(scroll_view.get_scroll_offset().y <= 1000.0);
    }
}
```

**步骤 4：集成到模块**

编辑 `src/ui/scroll/mod.rs`:

```rust
mod scroll_view;

#[cfg(test)]
mod tests;

pub use scroll_view::{ScrollView, ScrollDirection};
```

编辑 `src/ui/mod.rs`:

```rust
// ... 现有代码 ...

pub mod scroll;

pub use scroll::{ScrollView, ScrollDirection};
```

**步骤 5：运行测试**

```bash
cargo test ui::scroll --lib
```

**步骤 6：提交**

```bash
git add -A
git commit -m "feat(ui): 实现 ScrollView 组件"
```

---

#### ✅ 任务 B2：实现 ListView（1天）

基于 ScrollView 实现 ListView...

---

#### ✅ 任务 B3：实现 PageView（1天）

基于 ScrollView 实现 PageView...

---

### 阶段 C：物理引擎集成（下下周 - 6天）

#### ✅ 任务 C1：创建 Box2D FFI 绑定

（详细步骤见主实施计划）

---

## 📊 进度追踪

使用这个命令检查进度：

```bash
# 每日运行
cd /Users/hyx/codespace/cocos-engine/cocos2d-rust

# 1. 运行所有测试
cargo test --all

# 2. 检查警告
cargo clippy --all-targets

# 3. 生成覆盖率报告
cargo tarpaulin --out Html --output-dir coverage

# 4. 更新进度文档
# 编辑 REFACTORING_PROGRESS.md
```

**每周检查清单：**

- [ ] 所有测试通过
- [ ] Clippy 零警告
- [ ] 覆盖率 >= 80%
- [ ] 文档完整
- [ ] 性能无退化

---

## 🚀 立即开始

```bash
# 1. 进入项目目录
cd /Users/hyx/codespace/cocos-engine/cocos2d-rust

# 2. 创建新分支
git checkout -b feat/quality-improvement

# 3. 开始任务 A1：修复警告
# 按照上面的步骤操作...

# 4. 提交并推送
git push origin feat/quality-improvement
```

---

**下一步行动：** 立即执行任务 A1，修复所有编译警告！
