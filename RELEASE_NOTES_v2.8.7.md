## TapTap Lite v2.8.7

### 闪退修复
- 回退 v2.8.6 中 HdsNavigation 标题栏 `stackBuilder` 注入方式，改为标题栏上层独立浮层承载首页 AI 按钮与搜索框，保持与「首页」标题同行显示。
- 底栏文字上提改用 `translate`，避免负 margin 布局。

### 保留功能
- 首页 AI/搜索仍在标题栏右侧同行显示。
- AI 页面继续跟随深浅色模式适配。
- 底栏 logo 与文字间距保持收紧效果。
