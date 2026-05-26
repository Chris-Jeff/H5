# 技术规范

## 技术栈

| 层级 | 选型 | 说明 |
|------|------|------|
| 结构 | HTML5 语义标签 | 单文件 index.html |
| 样式 | 原生 CSS3 | CSS Custom Properties + Keyframes + Flexbox/Grid |
| 脚本 | 原生 JavaScript (ES5兼容) | 避免ES6+语法在旧X5内核报错 |
| 图片 | WebP + JPEG fallback | `<picture>` 标签渐进增强 |
| 分享 | 微信 JS-SDK 1.6.0 | 异步加载，失败可降级 |
| 构建 | 无 | 零依赖，直接部署 |

## 浏览器兼容目标

| 环境 | 优先级 | 备注 |
|------|--------|------|
| 微信 iOS (WKWebView) | P0 | 主流iPhone用户 |
| 微信 Android (X5/Blink) | P0 | 主流安卓用户，最严苛环境 |
| Safari iOS 14+ | P1 | 非微信环境 |
| Chrome Android 90+ | P1 | 非微信环境 |
| 微信 iPad | P2 | 次要 |

## 性能指标

| 指标 | 目标值 |
|------|--------|
| HTML/CSS/JS gzip 后大小 | ≤150KB |
| 首屏渲染时间 | ≤2s（4G网络） |
| 滚动帧率 | ≥55fps（中端安卓微信内置浏览器） |
| 最大图片尺寸 | 单张≤200KB WebP |
| 交互响应延迟 | ≤100ms（触摸事件→视觉反馈） |

## 代码规范

### CSS
- 使用 `transform` 和 `opacity` 做动画（GPU合成，避免重排）
- 避免 `position: sticky`（X5内核支持不稳定）
- 使用 `will-change` 和 `contain` 隔离渲染
- 移动端优先，768px和1024px两个断点

### JavaScript
- 使用 `IntersectionObserver` 做滚动检测（不用scroll事件轮询）
- 所有scroll事件使用 `{ passive: true }`（除非需要preventDefault）
- 动画统一走 `requestAnimationFrame`
- 使用IIFE包裹避免全局变量污染
- 触摸事件：滑动交互需要 `{ passive: false }` 在touchstart上

### HTML
- 语义化标签：`<section>` 分章节
- `data-*` 属性驱动JS行为
- `<picture>` + `loading="lazy"` 做图片懒加载
- viewport meta 禁止用户缩放

## 文件结构

```
h5/
  index.html              # 主文件（HTML+CSS+JS内联）
  assets/
    images/
      hero-bg.webp
      desert-2000.webp
      green-2026.webp
      sakolsky-portrait.webp
      yinyuzhen-portrait.webp
      reunion-split.webp
      timeline/           # 时间轴年份照片
      media-mosaic.webp
    icons/
      tree.svg
      share.svg
  docs/                   # 项目文档
  devlog/                 # 开发日志
```

## 微信 JS-SDK 集成要点

1. SDK 通过 `<script async>` 异步加载，不阻塞页面
2. `wx.config` 需要后端签名接口（`appId`、`timestamp`、`nonceStr`、`signature`）
3. 分享接口使用 `wx.updateTimelineShareData`（朋友圈）和 `wx.updateAppMessageShareData`（聊天）
4. 如果 SDK 加载失败或签名失败，页面仍应完整可用
