# 🎨 Swing Diary 设计系统规范

## 设计理念
以接近视觉稿的 fidelity 输出，遵循 Apple 设计规范，使用真实配色与阴影层次，不使用纯灰色 wireframe。

## 技术栈
- **CSS Framework**: Tailwind CSS
- **动画库**: Framer Motion
- **设计风格**: Apple HIG (Human Interface Guidelines)

---

## 🎨 颜色系统

### 主色调
- **主色 (Primary)**: `#007AFF` - iOS 蓝色
- **副色 (Secondary)**: `#F5F5F7` - 浅灰背景

### 文字颜色
- **主文字**: `#1C1C1E` - 深色文字
- **次级文字**: `#8E8E93` - 灰色文字

### 网球主题色
- **网球绿**: `#39B54A`
- **橙色**: `#FF6B35`
- **蓝色**: `#4A90E2`

### Tailwind 配置
```javascript
colors: {
    primary: '#007AFF',
    secondary: '#F5F5F7',
    textPrimary: '#1C1C1E',
    textSecondary: '#8E8E93',
    tennis: {
        green: '#39B54A',
        orange: '#FF6B35',
        blue: '#4A90E2'
    }
}
```

---

## 📝 字体系统

### 字体族
- **首选**: SF Pro Display (Apple 系统字体)
- **备选**: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto

### 字号层级
| 用途 | 字号 | Tailwind Class | 字重 |
|------|------|----------------|------|
| 大标题 | 28px | `text-[28px]` | Bold (700) |
| 标题 | 20px | `text-xl` | Bold (700) |
| 正文 | 16px | `text-base` | Regular (400) |
| 辅助文字 | 14px | `text-sm` | Regular (400) |
| 小字 | 12px | `text-xs` | Regular (400) |

---

## 🔘 圆角系统

| 元素 | 圆角值 | Tailwind Class |
|------|--------|----------------|
| Button | 8px | `rounded-md` |
| Card | 24px | `rounded-2xl` |
| Input | 12px | `rounded-xl` |
| Badge | Full | `rounded-full` |

---

## ✨ 阴影系统

| 元素 | 阴影层级 | Tailwind Class |
|------|----------|----------------|
| Card | Extra Large | `shadow-xl` 或 `drop-shadow-xl` |
| Button | Medium | `shadow-md` |
| Hover Card | 2X Large | `hover:shadow-2xl` |
| Modal | 2X Large | `shadow-2xl` |

---

## 📏 间距系统

使用 4px 基准的间距倍数：

| 倍数 | 像素值 | Tailwind Class |
|------|--------|----------------|
| 1x | 4px | `p-1` / `m-1` |
| 2x | 8px | `p-2` / `m-2` |
| 3x | 12px | `p-3` / `m-3` |
| 4x | 16px | `p-4` / `m-4` |
| 6x | 24px | `p-6` / `m-6` |

---

## 🎭 背景渐变

### 主背景
```css
background: linear-gradient(to bottom right, #3b82f6, #2563eb);
```
Tailwind: `bg-gradient-to-br from-blue-500 to-blue-600`

### 卡片渐变
```css
background: linear-gradient(to right, #F5F5F7, #E5E5EA);
```
Tailwind: `bg-gradient-to-r from-gray-50 to-gray-100`

---

## 🔘 按钮规范

### 主按钮 (Primary)
```html
<button class="bg-primary text-white px-6 py-3 rounded-md shadow-md 
               hover:shadow-lg active:scale-95 transition-all">
    按钮文字
</button>
```

### 次级按钮 (Secondary)
```html
<button class="bg-secondary text-textPrimary px-6 py-3 rounded-md shadow-sm 
               hover:shadow-md active:scale-95 transition-all">
    按钮文字
</button>
```

---

## 🎴 卡片规范

### 标准卡片
```html
<div class="bg-white rounded-2xl shadow-xl p-6 
            hover:shadow-2xl transition-shadow">
    <!-- 内容 -->
</div>
```

### 渐变卡片
```html
<div class="bg-gradient-to-br from-blue-500 to-blue-600 
            rounded-2xl shadow-xl p-6 text-white">
    <!-- 内容 -->
</div>
```

---

## 📱 页面布局规范

### 顶部导航栏
- **高度**: 44px (iOS 标准)
- **背景**: 白色 + 底部边框
- **模糊效果**: `backdrop-blur-xl`
- **阴影**: `shadow-sm`

### 内容区间距
- **顶部间距**: `pt-4` (16px)
- **左右间距**: `px-4` (16px)
- **卡片间距**: `space-y-3` (12px)
- **底部安全区**: `pb-20` (80px)

---

## 🎬 动画规范 (Framer Motion)

### 页面进入动画
```javascript
const pageVariants = {
    initial: { opacity: 0, y: 20 },
    animate: { opacity: 1, y: 0 },
    exit: { opacity: 0, y: -20 }
}
```

### 卡片悬停动画
```javascript
const cardVariants = {
    hover: { scale: 1.02, transition: { duration: 0.2 } },
    tap: { scale: 0.98 }
}
```

### 按钮点击动画
```javascript
const buttonVariants = {
    tap: { scale: 0.95 }
}
```

---

## ✅ 执行检查清单

每次开发前确认：

- [ ] 使用真实配色（不用纯灰色）
- [ ] 应用正确的阴影层级
- [ ] 使用规定的圆角值
- [ ] 遵循字体大小和字重
- [ ] 应用正确的间距倍数
- [ ] 添加过渡动画效果
- [ ] 使用渐变背景
- [ ] 遵循 Apple HIG 设计原则

---

## 📦 Tailwind 配置示例

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#007AFF',
                secondary: '#F5F5F7',
                textPrimary: '#1C1C1E',
                textSecondary: '#8E8E93',
                tennis: {
                    green: '#39B54A',
                    orange: '#FF6B35',
                    blue: '#4A90E2'
                }
            },
            fontFamily: {
                sans: ['SF Pro Display', '-apple-system', 'BlinkMacSystemFont', 'sans-serif']
            },
            fontSize: {
                'display': '28px',
                'title': '20px'
            },
            borderRadius: {
                'button': '8px',
                'card': '24px'
            }
        }
    }
}
```

---

**最后更新**: 2025年10月14日
**版本**: v1.0



