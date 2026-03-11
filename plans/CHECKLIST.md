# Cocos2d-Rust 重构快速检查清单

## 📋 每日开发检查清单

### 开始开发前 (5 分钟)

```bash
# 1. 更新代码
git pull origin main

# 2. 确保依赖最新
cargo update

# 3. 运行快速测试
cargo test --lib --quiet

# 4. 检查 TODO
rg "TODO|FIXME" src/
```

### 完成一个功能后 (10 分钟)

```bash
# 1. 运行相关测试
cargo test <module_name> --lib

# 2. 格式化代码
cargo fmt

# 3. 运行 Clippy
cargo clippy --all-targets -- -D warnings

# 4. 确保文档正确
cargo doc --no-deps --document-private-items

# 5. 提交代码
git add .
git commit -m "feat(module): description"
```

### 每周质量检查 (30 分钟)

```bash
# 1. 运行完整测试套件
cargo test --all --release

# 2. 运行基准测试
cargo bench

# 3. 检查代码覆盖率
cargo tarpaulin --out Html

# 4. 检查依赖更新
cargo outdated

# 5. 运行内存检查（Linux）
valgrind --leak-check=full cargo test
```

---

## 🎯 模块完成检查清单

### Node 系统 ✅

- [ ] 基础功能
  - [ ] 创建和销毁节点
  - [ ] 位置、旋转、缩放属性
  - [ ] 父子层次结构
  - [ ] 变换矩阵计算
  - [ ] Z-order 排序

- [ ] 测试
  - [ ] 单元测试覆盖率 >= 85%
  - [ ] 变换计算精度测试
  - [ ] 树遍历性能测试

- [ ] 文档
  - [ ] API 文档完整
  - [ ] 示例代码
  - [ ] 常见用法说明

### Sprite 系统 ✅

- [ ] 基础功能
  - [ ] 从文件创建精灵
  - [ ] 设置纹理矩形
  - [ ] 翻转（水平/垂直）
  - [ ] 批量渲染支持
  - [ ] 精灵帧动画

- [ ] 测试
  - [ ] 渲染输出验证
  - [ ] 批量渲染性能测试
  - [ ] 内存使用测试

- [ ] 优化
  - [ ] 顶点数据缓存
  - [ ] 纹理图集支持
  - [ ] 批量绘制调用

### 物理引擎 ✅

- [ ] 基础功能
  - [ ] Box2D FFI 绑定
  - [ ] 刚体创建和管理
  - [ ] 形状（圆形、矩形、多边形）
  - [ ] 碰撞检测
  - [ ] 关节和约束

- [ ] 测试
  - [ ] 重力模拟验证
  - [ ] 碰撞精度测试
  - [ ] 性能基准测试

- [ ] 安全性
  - [ ] 无内存泄漏
  - [ ] 线程安全（如需要）
  - [ ] 错误处理完整

### UI 系统 ✅

- [ ] 组件
  - [ ] Widget 基类
  - [ ] Button
  - [ ] TextField
  - [ ] Slider
  - [ ] ScrollView
  - [ ] ListView
  - [ ] PageView

- [ ] 布局
  - [ ] 线性布局
  - [ ] 相对布局
  - [ ] 网格布局

- [ ] 事件
  - [ ] 触摸事件
  - [ ] 点击回调
  - [ ] 焦点管理

---

## 🧪 测试检查清单

### 单元测试

```bash
# 运行所有单元测试
cargo test --lib

# 检查覆盖的测试项：
```

- [ ] **构造函数测试**
  - [ ] 默认值正确
  - [ ] 参数构造正确
  - [ ] Default trait 实现

- [ ] **Getter/Setter 测试**
  - [ ] 所有属性可读写
  - [ ] 边界值处理
  - [ ] 类型转换正确

- [ ] **方法测试**
  - [ ] 核心算法正确
  - [ ] 边界条件处理
  - [ ] 错误情况处理

- [ ] **集成测试**
  - [ ] 模块间交互正确
  - [ ] 数据流正确
  - [ ] 状态一致性

### 性能测试

```bash
# 运行基准测试
cargo bench
```

- [ ] **微基准**
  - [ ] 单个操作 < 100ns
  - [ ] 变换计算 < 1µs
  - [ ] 内存分配最小化

- [ ] **宏基准**
  - [ ] 1000 精灵场景 < 16ms/帧
  - [ ] 复杂 UI 布局 < 2ms
  - [ ] 物理模拟 100 刚体 < 5ms

### 稳定性测试

```bash
# 长时间运行测试
cargo test stress_test --release -- --ignored
```

- [ ] **压力测试**
  - [ ] 24 小时无崩溃
  - [ ] 性能无退化
  - [ ] 内存无泄漏

- [ ] **边界测试**
  - [ ] 极大值处理
  - [ ] NaN/Inf 处理
  - [ ] 空指针处理（Option）

---

## 📊 性能目标检查清单

### Sprite 性能

- [ ] 创建速度 >= C++ 80%
- [ ] 位置设置 >= C++ 90%
- [ ] 变换计算 >= C++ 85%
- [ ] 批量渲染 >= C++ 85%

### 物理性能

- [ ] 刚体创建 >= C++ 80%
- [ ] 碰撞检测 >= C++ 80%
- [ ] 模拟步进 >= C++ 80%

### 内存使用

- [ ] 空场景 <= C++ 120%
- [ ] 1000 精灵 <= C++ 120%
- [ ] 物理模拟 <= C++ 120%
- [ ] 零内存泄漏 ✅ 必须

---

## 🔒 安全检查清单

### 内存安全

```bash
# 运行 Miri（检测 UB）
cargo +nightly miri test

# 运行 Valgrind（检测泄漏）
valgrind --leak-check=full cargo test
```

- [ ] 无 unsafe 代码（或已审计）
- [ ] 无内存泄漏
- [ ] 无 use-after-free
- [ ] 无缓冲区溢出
- [ ] 无空指针解引用

### 线程安全

- [ ] Rc 只在单线程使用
- [ ] Arc 用于跨线程
- [ ] Mutex 正确加锁
- [ ] 无数据竞争
- [ ] 无死锁

### 错误处理

- [ ] 所有 Result 正确处理
- [ ] 无 panic 在库代码中
- [ ] 错误信息清晰
- [ ] 错误类型定义完整

---

## 📝 文档检查清单

### 代码文档

```bash
# 生成文档
cargo doc --no-deps --open

# 检查缺失文档
cargo doc --no-deps 2>&1 | grep "warning"
```

- [ ] **公共 API 文档**
  - [ ] 所有 pub fn 有文档
  - [ ] 所有 pub struct 有文档
  - [ ] 参数说明清晰
  - [ ] 返回值说明清晰
  - [ ] 示例代码完整

- [ ] **模块文档**
  - [ ] mod.rs 有概述
  - [ ] 架构说明
  - [ ] 使用指南
  - [ ] 常见陷阱

### 外部文档

- [ ] README.md 完整
- [ ] 安装说明
- [ ] 快速开始教程
- [ ] API 参考链接
- [ ] 迁移指南
- [ ] 性能报告
- [ ] 贡献指南

---

## 🚀 发布检查清单

### 发布前验证

```bash
# 1. 运行完整测试
cargo test --all --release

# 2. 运行基准测试
cargo bench

# 3. 检查依赖
cargo tree | grep -i "duplicate"

# 4. 构建发布版本
cargo build --release

# 5. 运行示例
cargo run --example complete_game --release
```

- [ ] **功能完整性**
  - [ ] 所有计划功能实现
  - [ ] 所有测试通过
  - [ ] 示例运行正常

- [ ] **性能达标**
  - [ ] 基准测试通过
  - [ ] 内存使用合理
  - [ ] 无性能退化

- [ ] **质量保证**
  - [ ] 代码覆盖率 >= 80%
  - [ ] Clippy 零警告
  - [ ] 文档完整

- [ ] **版本管理**
  - [ ] 版本号正确（语义化版本）
  - [ ] CHANGELOG 更新
  - [ ] Git 标签创建

### 发布步骤

```bash
# 1. 更新版本号
# 编辑 Cargo.toml: version = "0.2.0"

# 2. 更新 CHANGELOG
echo "## [0.2.0] - 2026-02-02" >> CHANGELOG.md

# 3. 提交版本更新
git add Cargo.toml CHANGELOG.md
git commit -m "chore: bump version to 0.2.0"

# 4. 创建标签
git tag -a v0.2.0 -m "Release version 0.2.0"

# 5. 推送
git push origin main --tags

# 6. 发布到 crates.io（可选）
cargo publish
```

---

## 🐛 调试检查清单

### 遇到问题时

```bash
# 1. 重现问题
cargo test <failing_test>

# 2. 启用日志
RUST_LOG=debug cargo test <failing_test> -- --nocapture

# 3. 使用调试器
rust-lldb ./target/debug/deps/<test_binary>

# 4. 检查汇编
cargo asm <module>::<function>
```

- [ ] 最小复现代码
- [ ] 添加日志输出
- [ ] 检查借用关系
- [ ] 检查生命周期
- [ ] 检查类型转换

### 常见问题检查

- [ ] **编译错误**
  - [ ] 借用检查错误 → 调整生命周期
  - [ ] 类型不匹配 → 检查 trait 实现
  - [ ] 缺少 trait → 添加 derive 或实现

- [ ] **运行时错误**
  - [ ] Panic → 检查 unwrap/expect
  - [ ] 性能差 → 运行 profiler
  - [ ] 内存泄漏 → Valgrind 检测

---

## 📈 进度跟踪

### 当前状态（示例）

```
总进度: ████████████░░░░░░░░ 65%

核心系统:   ████████████████████ 100% ✅
UI 系统:    ████████████░░░░░░░░  60% 🔄
物理引擎:   ████████░░░░░░░░░░░░  40% 🔄
音频系统:   ████░░░░░░░░░░░░░░░░  20% 📝
网络系统:   ██░░░░░░░░░░░░░░░░░░  10% 📝
```

### 里程碑

- [x] 阶段一：核心系统完善 (完成)
- [ ] 阶段二：高级功能模块 (进行中)
- [ ] 阶段三：验证和基准测试 (计划中)
- [ ] 阶段四：文档和发布准备 (计划中)

---

## 🎓 学习资源

### Rust 最佳实践

- [ ] [Rust Book](https://doc.rust-lang.org/book/)
- [ ] [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [ ] [Effective Rust](https://www.lurklurk.org/effective-rust/)

### 游戏开发

- [ ] [Game Programming Patterns](http://gameprogrammingpatterns.com/)
- [ ] [Real-Time Rendering](http://www.realtimerendering.com/)

### Cocos2d 文档

- [ ] [Cocos2d-x Documentation](https://docs.cocos2d-x.org/)
- [ ] [Cocos2d-x API Reference](https://docs.cocos2d-x.org/api-ref/)

---

## ✅ 最终验收标准

### 必须全部满足

- [ ] 所有测试通过（100%）
- [ ] 代码覆盖率 >= 80%
- [ ] Clippy 零警告
- [ ] 性能 >= C++ 80%
- [ ] 零内存泄漏
- [ ] 文档完整
- [ ] 示例运行正常
- [ ] 48 小时压力测试通过
- [ ] 跨平台编译成功

### 可选但推荐

- [ ] 性能 >= C++ 100%
- [ ] 代码覆盖率 >= 90%
- [ ] Fuzzing 测试通过
- [ ] 安全审计通过
- [ ] 社区反馈积极

---

**使用方法：**
1. 复制本清单到您的任务管理工具
2. 每完成一项，勾选 ✅
3. 定期回顾进度
4. 根据实际情况调整

**维护者：** Cocos2d-Rust Team  
**最后更新：** 2026-02-02  
**版本：** v1.0
