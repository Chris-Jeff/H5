# CLAUDE.md — "寻找赛考斯" H5 项目指引

## 项目概述

这是一个面向微信生态的长滚动单页H5新媒体产品，讲述2026年5月爆火的"寻找赛考斯"新闻故事——中国治沙人殷玉珍跨越27年找到美国资助者赛考斯。

## 工作原则

- 先读取 docs/ 中相关标准文件，再开始编码
- 修改代码前读取 [index.html](index.html) 当前内容
- 每日开发结束后更新 devlog/ 日志
- 保持零依赖：不引入 npm 包、框架或构建工具
- 所有代码内联在 index.html 中（CSS在 `<style>`，JS在 `<script>`）
- JavaScript 使用 ES5 兼容语法（安卓微信 X5 内核可能不支持 ES6+）
- 移动端优先，触摸区域 ≥ 44px
- 动画只用 `transform` 和 `opacity`（GPU 合成，避免重排）

## 文档索引

### 产品与设计
- 📋 [产品需求文档](docs/requirements.md) — 项目目标、目标用户、核心需求
- 🎨 [设计规范](docs/design-standards.md) — 色彩系统、字体、间距、章节配色、动画规范
- 📦 [素材清单](docs/asset-checklist.md) — 图片素材列表、规格、来源建议

### 技术与执行
- ⚙️ [技术规范](docs/technical-specs.md) — 技术栈、浏览器兼容、性能指标、代码规范、文件结构
- 📝 [执行步骤](docs/implementation-steps.md) — 分阶段实施计划、完成状态、素材替换清单

### 开发日志
- 📝 [开发日志目录](devlog/) — 每日开发记录
- 📄 [日志模板](devlog/_template.md) — 新建日志时复制此模板

## 文件结构

```
h5/
  index.html              # 主文件（HTML+CSS+JS 内联，~2053行）
  CLAUDE.md               # 本文件
  assets/
    images/
      timeline/           # 时间轴年份照片
    icons/                # SVG 图标（tree.svg, share.svg）
  docs/                   # 项目标准文档
  devlog/                 # 每日开发日志
```

## 关键模块速查（index.html 内 JS）

| 模块 | 行号区域 | 功能 |
|------|---------|------|
| ScrollManager | ~1100-1170 | IntersectionObserver + scroll 事件，章节进度追踪 |
| CountUp | ~1175-1200 | 数字滚动动画（$5,000 → 50,000+） |
| TickerController | ~1205-1225 | 底部持久化时间轴刻度条 |
| Reveal Animations | ~1230-1245 | 滚动触发淡入上移 |
| CRT Effect | ~1250-1262 | 老电视雪花效果 |
| Before/After Slider | ~1268-1320 | 沙漠/绿洲对比滑块 |
| Ring Chart | ~1325-1360 | SVG 环形图 85% 动画 |
| Timeline Scrubber | ~1365-1420 | Section 3 垂直时间轴+树林生长 |
| Search Section | ~1425-1465 | 消息气泡瀑布+搜索进度条 |
| Typewriter | ~1470-1495 | "你是我的哥哥！"打字机效果 |
| Tree Planting | ~1500-1525 | 虚拟植树 localStorage 持久化 |
| Share Button | ~1530-1555 | 分享按钮 Web Share API 降级 |
| Image Loader | ~1560-1575 | IntersectionObserver 懒加载 |

## 当前状态

- ✅ 全部 8 个章节 HTML/CSS/JS 已完成
- ✅ 所有交互功能已实现（对比滑块、时间轴、打字机、植树等）
- ⏳ 素材：使用 CSS 渐变和 emoji 占位，待替换真实照片
- ⏳ 微信 JS-SDK：SDK 异步加载已就绪，待配置后端签名接口
- ⏳ 真机测试：待微信 iOS/Android 实测
