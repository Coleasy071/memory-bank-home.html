# 记忆银行 - 设计规范文档 (Design System)

## 1. 设计目标与风格定位

### 核心设计理念
- **以人为本**: 以用户记忆和情感体验为中心
- **科技温暖**: 结合现代科技感与人文关怀
- **简洁优雅**: 减少视觉噪音，突出核心功能
- **情感连接**: 通过视觉设计建立用户与记忆的情感纽带

### 风格关键词
- 现代极简 (Modern Minimalist)
- 科技感 (Tech-inspired)
- 圆角柔化 (Rounded Soft)
- 温暖记忆 (Warm Memory)
- 优雅动效 (Elegant Animation)

### 目标用户
- 主要用户：25-40岁注重生活记录和情感体验的年轻用户
- 次要用户：对AI技术感兴趣，希望数字化管理个人记忆的用户

## 2. 视觉规范

### 2.1 设备适配规范
- **目标设备**: iPhone 14 Pro Max (430px × 932px)
- **安全区域**: 顶部 59px, 底部 34px
- **最大宽度**: 430px (居中显示)
- **视口设置**: `width=device-width, initial-scale=1.0`

### 2.2 间距与栅格系统
基于 8px 基准单位的栅格系统：

```
8px   - 最小间距 (按钮内边距)
16px  - 基础间距 (卡片内边距)
24px  - 页面边距 (左右边距)
32px  - 组件间距 (区块间距)
48px  - 大间距 (页面区块)
64px  - 特大间距 (页面顶部)
```

**具体应用**:
- 页面左右边距: 24px
- 卡片内边距: 16px
- 组件间距: 8px, 16px, 24px
- 功能卡片高度: 140px
- 记忆卡片高度: 180px

### 2.3 颜色体系

#### 主色调
```css
/* 主色 - iOS Blue */
primary: '#007AFF'          /* 主要操作、链接 */
secondary: '#5856D6'        /* 次要功能、强调 */
accent: '#FF9500'           /* 警告、特殊状态 */

/* 功能色 */
success: '#34C759'          /* 成功状态 */
warning: '#FF9500'          /* 警告状态 */
error: '#FF3B30'            /* 错误状态 */
```

#### 中性色系统
```css
/* 背景色 */
background: '#F2F2F7'       /* 页面背景 */
surface: '#FFFFFF'          /* 卡片背景 */
surfaceSecondary: '#F9F9F9' /* 次要背景 */

/* 灰度系统 */
gray-50: '#F2F2F7'         /* 最浅背景 */
gray-100: '#E5E5EA'        /* 分割线 */
gray-200: '#D1D1D6'        /* 禁用状态 */
gray-300: '#C7C7CC'        /* 占位符 */
gray-400: '#8E8E93'        /* 辅助文字 */
gray-500: '#636366'        /* 次要文字 */
gray-600: '#48484A'        /* 主要文字 */
gray-700: '#3A3A3C'        /* 标题文字 */
gray-800: '#2C2C2E'        /* 重要文字 */
gray-900: '#1C1C1E'        /* 最重文字 */
```

### 2.4 字体规范

#### 字体家族
```css
font-family: 'Inter', 'SF Pro Display', 'PingFang SC', 'Helvetica Neue', 'Arial', sans-serif;
```

#### 字体层级表
| 层级 | 字号 | 行高 | 字重 | 颜色 | 用途 |
|------|------|------|------|------|------|
| H1 | 28px | 1.2 | 700 | #1C1C1E | 页面主标题 |
| H2 | 22px | 1.3 | 600 | #1C1C1E | 区块标题 |
| H3 | 20px | 1.3 | 600 | #1C1C1E | 卡片标题 |
| H4 | 17px | 1.4 | 600 | #1C1C1E | 功能标题 |
| Body | 17px | 1.4 | 400 | #48484A | 正文内容 |
| Caption | 15px | 1.4 | 400 | #636366 | 说明文字 |
| Small | 13px | 1.4 | 400 | #8E8E93 | 辅助信息 |
| Button | 17px | 1.4 | 600 | #007AFF | 按钮文字 |

### 2.5 圆角规范
```css
/* 圆角系统 */
border-radius-sm: 4px      /* 小圆角 - 标签 */
border-radius-md: 8px      /* 中圆角 - 按钮、输入框 */
border-radius-lg: 12px     /* 大圆角 - 卡片 */
border-radius-xl: 16px     /* 特大圆角 - 模态框 */
border-radius-full: 50%    /* 全圆角 - 头像、图标 */
```

### 2.6 阴影与特效

#### 阴影层级
```css
/* 卡片阴影 */
shadow-card: '0 2px 8px rgba(0, 0, 0, 0.08)'
shadow-card-hover: '0 4px 16px rgba(0, 0, 0, 0.12)'

/* 浮动阴影 */
shadow-floating: '0 8px 32px rgba(0, 0, 0, 0.12)'

/* 交互阴影 */
shadow-interactive: '0 8px 24px rgba(0, 122, 255, 0.15)'
```

#### 渐变效果
```css
/* 主渐变 */
gradient-primary: linear-gradient(135deg, #007AFF 0%, #5856D6 100%)

/* 强调渐变 */
gradient-accent: linear-gradient(135deg, #FF9500 0%, #FF3B30 100%)

/* 背景渐变 */
gradient-overlay: linear-gradient(to top, rgba(0,0,0,0.2), transparent)
```

## 3. 交互规范

### 3.1 动效参数

#### 基础动画
```css
/* 标准过渡 */
transition-standard: 300ms cubic-bezier(0.4, 0, 0.2, 1)

/* 弹性动画 */
transition-bounce: 400ms cubic-bezier(0.68, -0.55, 0.265, 1.55)

/* 微交互 */
transition-micro: 150ms ease-out
```

#### 动画类型
```css
/* 淡入动画 */
@keyframes fadeIn {
    0% { opacity: 0; }
    100% { opacity: 1; }
}

/* 上滑动画 */
@keyframes slideUp {
    0% { transform: translateY(20px); opacity: 0; }
    100% { transform: translateY(0); opacity: 1; }
}

/* 缩放动画 */
@keyframes scaleIn {
    0% { transform: scale(0.95); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
}

/* 脉冲动画 */
@keyframes pulseGentle {
    0%, 100% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.05); opacity: 0.8; }
}
```

### 3.2 组件状态

#### 按钮状态
```css
/* 默认状态 */
.btn-default {
    background: #007AFF;
    color: white;
    transform: scale(1);
}

/* 悬停状态 */
.btn-hover {
    background: #0056CC;
    transform: scale(1.02);
    box-shadow: 0 4px 16px rgba(0, 122, 255, 0.3);
}

/* 按下状态 */
.btn-active {
    background: #004499;
    transform: scale(0.98);
}

/* 禁用状态 */
.btn-disabled {
    background: #E5E5EA;
    color: #8E8E93;
    pointer-events: none;
}
```

#### 卡片状态
```css
/* 默认状态 */
.card-default {
    background: white;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    transform: translateY(0);
}

/* 悬停状态 */
.card-hover {
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
    transform: translateY(-4px);
}

/* 按下状态 */
.card-active {
    transform: scale(0.98);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}
```

### 3.3 手势交互

#### 长按交互
- **触发时间**: 1000ms
- **视觉反馈**: 缩放效果 (scale-95)
- **触觉反馈**: 建议添加 haptic feedback

#### 滑动交互
- **水平滑动**: 记忆画廊卡片
- **垂直滑动**: 页面内容滚动
- **惯性滚动**: 启用 snap-x 对齐

## 4. 组件规范

### 4.1 功能卡片 (Feature Card)
```css
.feature-card {
    @apply bg-surface rounded-xl shadow-card transition-all duration-300;
    @apply hover:shadow-card-hover hover:-translate-y-1;
    @apply active:scale-95 active:shadow-card;
    
    /* 尺寸规范 */
    height: 140px;
    padding: 16px;
    
    /* 内容布局 */
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
}
```

### 4.2 记忆卡片 (Memory Card)
```css
.memory-card {
    @apply bg-surface rounded-xl shadow-card overflow-hidden;
    @apply transition-all duration-300;
    @apply hover:shadow-card-hover;
    
    /* 尺寸规范 */
    min-width: 240px;
    height: 180px;
    
    /* 图片区域 */
    .image-area {
        height: 128px;
        position: relative;
    }
    
    /* 内容区域 */
    .content-area {
        padding: 16px;
    }
}
```

### 4.3 进度指示器 (Progress Indicator)
```css
.progress-bar {
    @apply bg-gray-200 rounded-full overflow-hidden;
    height: 8px;
}

.progress-fill {
    @apply bg-gradient-to-r from-primary to-secondary h-full rounded-full;
    @apply transition-all duration-500 ease-out;
}

/* 环形进度 */
.progress-ring {
    stroke-dasharray: 226.2;
    stroke-linecap: round;
    animation: progressAnimation 1.5s ease-out;
}
```

### 4.4 浮动按钮 (Floating Action Button)
```css
.fab {
    @apply w-20 h-20 bg-gradient-primary rounded-full;
    @apply flex items-center justify-center text-white;
    @apply shadow-floating ripple relative;
    @apply transition-all duration-300;
    @apply hover:scale-105 active:scale-95;
    
    /* 脉冲效果 */
    .pulse-ring {
        @apply absolute inset-0 border-4 border-white/30 rounded-full;
        @apply animate-pulse-gentle;
    }
}
```

## 5. 响应式设计

### 5.1 断点设置
```css
/* iPhone 14 Pro Max */
@media (max-width: 430px) {
    .container {
        max-width: 430px;
        margin: 0 auto;
    }
}

/* 小屏设备适配 */
@media (max-width: 375px) {
    .container {
        padding: 0 16px;
    }
    
    .feature-card {
        height: 120px;
    }
}
```

### 5.2 安全区域适配
```css
/* 顶部安全区域 */
.safe-top {
    height: env(safe-area-inset-top);
}

/* 底部安全区域 */
.safe-bottom {
    height: env(safe-area-inset-bottom);
}
```

## 6. 可访问性规范

### 6.1 颜色对比度
- **正文文字**: 最小对比度 4.5:1
- **大标题**: 最小对比度 3:1
- **UI元素**: 最小对比度 3:1

### 6.2 触摸目标
- **最小触摸区域**: 44px × 44px
- **按钮间距**: 最小 8px
- **图标尺寸**: 24px × 24px

### 6.3 焦点状态
```css
.focus-visible {
    outline: 2px solid #007AFF;
    outline-offset: 2px;
    border-radius: 8px;
}
```

## 7. 性能优化

### 7.1 动画性能
- 使用 `transform` 和 `opacity` 进行动画
- 避免触发重排和重绘
- 使用 `will-change` 提示浏览器

### 7.2 图片优化
- 使用 WebP 格式
- 实现懒加载
- 提供合适的尺寸

### 7.3 字体优化
```css
/* 字体特性设置 */
font-feature-settings: 'cv02', 'cv03', 'cv04', 'cv11';
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
```

## 8. 设计令牌 (Design Tokens)

### 8.1 颜色令牌
```json
{
  "colors": {
    "primary": {
      "50": "#E3F2FD",
      "100": "#BBDEFB",
      "500": "#007AFF",
      "600": "#0056CC",
      "700": "#004499"
    },
    "gray": {
      "50": "#F2F2F7",
      "100": "#E5E5EA",
      "500": "#636366",
      "900": "#1C1C1E"
    }
  }
}
```

### 8.2 间距令牌
```json
{
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px",
    "2xl": "48px"
  }
}
```

### 8.3 字体令牌
```json
{
  "typography": {
    "h1": {
      "fontSize": "28px",
      "lineHeight": "1.2",
      "fontWeight": "700"
    },
    "body": {
      "fontSize": "17px",
      "lineHeight": "1.4",
      "fontWeight": "400"
    }
  }
}
```

## 9. 设计原则

### 9.1 一致性原则
- 保持视觉元素的一致性
- 统一交互模式
- 标准化组件行为

### 9.2 层次性原则
- 清晰的信息层级
- 合理的视觉权重
- 有效的空间利用

### 9.3 可用性原则
- 直观的操作反馈
- 清晰的状态指示
- 友好的错误处理

### 9.4 美观性原则
- 和谐的视觉比例
- 优雅的动效设计
- 精致的细节处理

---

**文档版本**: v1.0  
**最后更新**: 2024年12月  
**设计工具**: Figma + Tailwind CSS  
**开发框架**: HTML5 + CSS3 + JavaScript 