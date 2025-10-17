# 🎨 Swing Diary 高保真设计规范

> **设计师角色定位**：资深 iOS 产品设计师 + 高保真 UI 原型专家  
> **设计目标**：接近视觉稿级别的移动端页面原型，而非线框图（wireframe）

---

## 📐 设计目标

### 核心原则

1. **高保真呈现**
   - 具备真实的配色、字体、阴影、分层、圆角、间距等视觉表现
   - 尽量接近可直接开发的效果
   - 呈现真实应用的界面观感、层级、排版与色彩

2. **功能完整性**
   - 保留所有交互模块
   - 减少视觉复杂度
   - 保持清晰的信息架构

3. **视觉参考**
   - 小红书发布器：简洁的内容编辑器
   - Keep 运动记录：运动数据可视化
   - Instagram 发布器：沉浸式内容创作
   - iOS 备忘录：大输入区域 + 底部工具栏

4. **设计语言**
   - 遵循 iOS 17 设计规范
   - SF Pro 字体系统
   - 16px 统一圆角
   - 柔和阴影与玻璃感卡片
   - 暗色主题为主，绿色/橙色点缀
   - 轻盈排版、呼吸感强、层次清晰

---

## 🎨 视觉细节规范

### 颜色系统（Color System）

#### 深色主题（Primary Dark Theme）

| 用途 | 颜色值 | Tailwind | 说明 |
|------|--------|----------|------|
| 背景色 | `#1C1C1E` | `bg-[#1C1C1E]` | 主背景 |
| 卡片背景 | `#2C2C2E` | `bg-[#2C2C2E]` | 浅灰卡片 |
| 输入框背景 | `#3A3A3C` | `bg-[#3A3A3C]` | 输入区域 |
| 分割线 | `#48484A` | `border-[#48484A]` | 边框/分割 |

#### 强调色（Accent Colors）

| 用途 | 颜色值 | Tailwind | 说明 |
|------|--------|----------|------|
| 主色 | `#007AFF` | `bg-primary` / `text-primary` | iOS 蓝色 |
| 网球绿 | `#39B54A` | `bg-tennis-green` | 成功/网球 |
| 橙色 | `#FF6B35` | `bg-tennis-orange` | 警告/强调 |

#### 文字颜色（Text Colors）

| 用途 | 颜色值 | Tailwind | 对比度 |
|------|--------|----------|--------|
| 主文字 | `#FFFFFF` | `text-white` | 100% |
| 次级文字 | `#8E8E93` | `text-textSecondary` | 70% |
| 占位符 | `#636366` | `text-gray-500` | 50% |

---

### 字体系统（Typography）

#### 字体族（Font Family）
```css
font-family: 'SF Pro Display', 'SF Pro Text', -apple-system, BlinkMacSystemFont, sans-serif;
```

#### 字号与字重（Size & Weight）

| 层级 | 字号 | 字重 | Tailwind | 用途 |
|------|------|------|----------|------|
| Display | 28px | Bold (700) | `text-[28px] font-bold` | 大标题 |
| Title 1 | 20px | Bold (700) | `text-xl font-bold` | 页面标题 |
| Title 2 | 18px | Semibold (600) | `text-lg font-semibold` | 区块标题 |
| Body | 16px | Regular (400) | `text-base` | 正文 |
| Callout | 14px | Regular (400) | `text-sm` | 辅助文字 |
| Caption | 12px | Regular (400) | `text-xs` | 说明文字 |

#### 行高（Line Height）
- 标题：1.2
- 正文：1.5
- 多行输入：1.6

---

### 圆角系统（Border Radius）

| 元素 | 圆角值 | Tailwind | 说明 |
|------|--------|----------|------|
| 按钮 | 8px | `rounded-md` | 中等圆角 |
| 卡片 | 16px | `rounded-2xl` | 大圆角 |
| 输入框 | 12px | `rounded-xl` | 标准圆角 |
| 弹出面板 | 24px | `rounded-3xl` | 超大圆角（顶部） |
| 圆形元素 | 全圆 | `rounded-full` | 头像/图标 |

**统一规范：默认使用 16px 圆角**

---

### 阴影系统（Shadow System）

#### 标准阴影配置
```css
/* 卡片阴影 */
box-shadow: 0 4px 16px rgba(0, 0, 0, 0.25);

/* 按钮阴影 */
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);

/* 浮动元素 */
box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
```

#### Tailwind 映射

| 层级 | Tailwind Class | 用途 |
|------|----------------|------|
| 轻度 | `shadow-sm` | 次要卡片 |
| 标准 | `shadow-md` | 按钮 |
| 加强 | `shadow-xl` | 主卡片 |
| 悬浮 | `shadow-2xl` | 弹窗/面板 |

---

### 间距系统（Spacing）

基于 **4px 网格系统**

#### 内边距（Padding）

| 用途 | 值 | Tailwind | 说明 |
|------|-----|----------|------|
| 页面边距 | 24px | `px-6` | 左右内边距 |
| 卡片内边距 | 16px | `p-4` | 标准卡片 |
| 紧凑卡片 | 12px | `p-3` | 小卡片 |
| 按钮内边距 | 12px 24px | `px-6 py-3` | 标准按钮 |

#### 外边距（Margin）

| 用途 | 值 | Tailwind | 说明 |
|------|-----|----------|------|
| 模块间距 | 16px | `mb-4` / `space-y-4` | 标准间距 |
| 紧凑间距 | 12px | `mb-3` / `space-y-3` | 紧凑布局 |
| 区块间距 | 24px | `mb-6` / `space-y-6` | 大区块 |
| 元素内间距 | 8px | `mb-2` / `space-y-2` | 小元素 |

**核心规范：模块间距 16px，元素内间距 8~12px**

---

### 图标系统（Icon System）

#### 图标库
- **优先使用**：SF Symbols 线性图标风格
- **备选**：Font Awesome 6（线性 `far` 样式）

#### 图标尺寸

| 场景 | 尺寸 | Tailwind | 说明 |
|------|------|----------|------|
| 小图标 | 16px | `text-base` | 内联图标 |
| 标准图标 | 20px | `text-xl` | 功能按钮 |
| 大图标 | 24px | `text-2xl` | 主要功能 |
| 特大图标 | 48px | `text-5xl` | 空状态 |

#### 图标颜色
- 主功能：白色 `text-white`
- 次要功能：灰色 `text-textSecondary`
- 强调功能：主色 `text-primary` / `text-tennis-green`

---

### 按钮系统（Button System）

#### 主按钮（Primary Button）
```html
<button class="px-6 py-3 rounded-md bg-primary text-white 
               font-medium text-base shadow-md 
               hover:shadow-lg active:scale-95 
               transition-all">
    确认
</button>
```

#### 次级按钮（Secondary Button）
```html
<button class="px-6 py-3 rounded-md bg-[#3A3A3C] text-white 
               font-medium text-base shadow-sm 
               hover:bg-[#48484A] active:scale-95 
               transition-all">
    取消
</button>
```

#### 功能图标按钮（Icon Button）
```html
<button class="w-14 h-14 rounded-md bg-[#3A3A3C] 
               flex items-center justify-center 
               shadow-md hover:scale-105 active:scale-95 
               transition-all">
    <i class="fas fa-image text-xl text-white"></i>
</button>
```

**尺寸规范：56px (14) 方形功能按钮**

---

### 卡片系统（Card System）

#### 标准卡片
```html
<div class="bg-[#2C2C2E] rounded-2xl p-4 
            shadow-[0_4px_16px_rgba(0,0,0,0.25)]">
    <!-- 内容 -->
</div>
```

#### 玻璃感卡片（Glassmorphism）
```html
<div class="bg-[#2C2C2E]/80 backdrop-blur-xl rounded-2xl p-4 
            border border-[#48484A]/30 
            shadow-[0_4px_16px_rgba(0,0,0,0.25)]">
    <!-- 内容 -->
</div>
```

#### 渐变卡片
```html
<div class="bg-gradient-to-br from-[#3A3A3C] to-[#2C2C2E] 
            rounded-2xl p-4 border border-[#48484A]
            shadow-[0_4px_16px_rgba(0,0,0,0.25)]">
    <!-- 内容 -->
</div>
```

---

### 交互动画（Animation）

#### 标准过渡
```css
transition: all 0.2s ease-in-out;
```

#### 按钮点击
```css
active:scale-95
transition-all
```

#### 卡片悬停
```css
hover:shadow-2xl
transition-shadow duration-300
```

#### 面板弹出（Bottom Sheet）
```css
/* 进入 */
bottom: 0;
transition: bottom 0.3s ease;

/* 退出 */
bottom: -100%;
```

#### 渐入动画
```css
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}
```

---

## 📱 组件规范

### 底部面板（Bottom Sheet）

#### 结构
```html
<div class="fixed bottom-0 left-0 right-0 
            bg-[#2C2C2E] rounded-t-3xl 
            shadow-[0_-8px_32px_rgba(0,0,0,0.5)]
            p-6 pb-8">
    <!-- 顶部标题栏 -->
    <div class="flex items-center justify-between mb-6">
        <h3 class="text-xl font-bold text-white">标题</h3>
        <button class="text-textSecondary">
            <i class="fas fa-times text-xl"></i>
        </button>
    </div>
    
    <!-- 内容区 -->
    <div class="mb-6">
        <!-- 内容 -->
    </div>
    
    <!-- 确认按钮 -->
    <button class="w-full py-4 rounded-md bg-primary text-white 
                   font-medium shadow-md">
        完成
    </button>
</div>
```

#### 遮罩层
```html
<div class="fixed inset-0 bg-black/60 backdrop-blur-sm"></div>
```

---

### 输入框（Input）

#### 深色主题输入
```html
<input type="text" 
       placeholder="请输入"
       class="w-full bg-transparent border-none text-white 
              placeholder:text-textSecondary
              focus:outline-none text-base">
```

#### 多行文本
```html
<textarea placeholder="写点什么..."
          class="w-full bg-transparent border-none text-white
                 placeholder:text-textSecondary
                 focus:outline-none text-base leading-relaxed
                 resize-none"
          rows="10"></textarea>
```

---

### 功能按钮组（Function Bar）

```html
<div class="fixed bottom-0 left-0 right-0 
            bg-[#1C1C1E] border-t border-[#48484A]
            px-6 py-4 pb-8">
    <div class="flex items-center justify-start gap-4">
        <button class="w-14 h-14 rounded-md bg-[#3A3A3C] 
                       flex items-center justify-center 
                       shadow-md">
            <i class="fas fa-image text-xl text-white"></i>
        </button>
        <!-- 更多按钮 -->
    </div>
</div>
```

---

## ✅ 设计检查清单

开发前必须确认：

- [ ] 使用深色背景 `#1C1C1E` 和卡片 `#2C2C2E`
- [ ] 统一使用 16px 圆角
- [ ] 应用标准阴影 `0 4px 16px rgba(0,0,0,0.25)`
- [ ] 模块间距 16px，元素内间距 8~12px
- [ ] 字体使用 SF Pro Display/Text
- [ ] 图标使用 SF Symbols 风格
- [ ] 主色使用 `#007AFF`，绿色点缀 `#39B54A`
- [ ] 按钮添加过渡动画 `transition-all`
- [ ] 交互状态：hover、active、focus
- [ ] 移动端适配：触摸友好的按钮尺寸（最小 44x44pt）

---

## 🎯 状态管理

### 加载状态（Loading）
- 骨架屏优于 Spinner
- 渐进式加载内容
- 保持布局稳定

### 空状态（Empty State）
```html
<div class="text-center py-12">
    <i class="fas fa-icon text-6xl text-gray-600 mb-4"></i>
    <p class="text-white text-lg mb-2">标题</p>
    <p class="text-textSecondary text-sm">描述文字</p>
</div>
```

### 错误提示（Toast）
```html
<div class="fixed top-20 left-1/2 -translate-x-1/2
            bg-[#2C2C2E] text-white px-6 py-3 rounded-xl
            shadow-2xl border border-[#48484A]">
    提示信息
</div>
```

---

## 📐 布局原则

### 呼吸感布局
1. **留白充足**：卡片之间保持 16px 间距
2. **层次清晰**：用阴影和深度区分层级
3. **对齐统一**：所有元素对齐网格

### 响应式设计
- 最小宽度：320px
- 最大宽度：414px (iPhone Pro Max)
- 安全区域：考虑刘海屏和底部手势条

---

## 🔄 迭代优化方向

1. **视觉优化**
   - 增强玻璃感质感
   - 优化阴影层次
   - 调整色彩对比度

2. **交互优化**
   - 更流畅的动画
   - 更直观的反馈
   - 更易用的手势

3. **性能优化**
   - 减少重绘
   - 优化动画性能
   - 懒加载图片

---

**最后更新**: 2025年10月15日  
**版本**: v2.0  
**设计师**: AI 设计助手

---

> 💡 **提示**：本规范是动态文档，会根据实际开发和用户反馈持续迭代。所有设计决策应以提升用户体验为最终目标。

