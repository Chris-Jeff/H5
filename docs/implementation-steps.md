# 执行步骤

## 阶段一：骨架搭建 ✅

1. 创建 HTML 结构：8个 `<section>` 语义标签，`data-section` 和 `data-year` 属性
2. 配置移动端 viewport meta 标签
3. CSS Reset + 自定义属性（`:root` 变量）
4. ScrollManager：IntersectionObserver + scroll 事件实现章节进度追踪

## 阶段二：核心内容 ✅

5. 各章节中文文案撰写
6. CSS 渐变占位图（在真实素材到位前保证视觉可预览）
7. CRT 电视雪花效果（Section 1）
8. Section 3 垂直时间轴擦洗器 + 树林生长动画
9. Section 5 打字机效果

## 阶段三：数据可视化 ✅

10. CountUp 数字滚动动画（$5,000、50,000+）
11. SVG 环形图（85%治沙率，Section 2）
12. 搜索进度条（26小时，Section 4）
13. 持久化时间轴刻度条（底部固定）

## 阶段四：交互元素 ✅

14. 前后对比滑块（Section 2）
15. 虚拟植树（Section 7，localStorage持久化计数）
16. 分享按钮（Web Share API + 降级方案）
17. 全部滚动触发淡入动画

## 阶段五：打磨上线

18. [ ] 替换所有占位图为真实照片素材
19. [ ] 实现 `<picture>` 渐进式图片加载（WebP + JPEG fallback）
20. [ ] 微信 JS-SDK `wx.config` 签名后端接口对接
21. [ ] 微信安卓 X5 浏览器真机测试
22. [ ] 微信 iOS WKWebView 真机测试
23. [ ] Safari / Chrome 移动端兼容性验证
24. [ ] 性能检查：Chrome DevTools Performance + Lighthouse
25. [ ] 可访问性检查：文字可选中、对比度达标

## 素材替换清单

| 素材 | 规格 | 格式 | 优先级 |
|------|------|------|--------|
| 开屏沙漠背景 | 750×1334 | WebP | P0 |
| 毛乌素沙地2000年照片 | 800×600 | WebP | P0 |
| 毛乌素绿洲2026年照片 | 800×600 | WebP | P0 |
| 赛考斯肖像(2000年) | 400×400 | WebP | P0 |
| 殷玉珍肖像 | 400×400 | WebP | P0 |
| 重逢视频截图 | 800×600 | WebP | P0 |
| 时间轴年份照片×5 | 600×400 | WebP | P1 |
| 媒体报道拼贴 | 按需 | WebP | P1 |
| 微信分享缩略图 | 300×300 | JPEG | P0 |
