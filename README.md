# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.6（versionCode 2800600）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.6-unsigned.hap`（3,052,005 字节）
- SHA-256：`6bd985d7b55bb5f2b790076ae854eb7310a3151011d7c4139ed2701d14cf36e9`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.6）

- 首页顶栏：AI 按钮与搜索框并入 HdsNavigation 标题栏，与左侧「首页」同一行显示；筛选胶囊仍在标题栏下方悬浮并随滚动隐藏。
- AI 对话页适配深浅色：WebView 跟随应用主题启用深色模式并强制适配，页面底色与网页配色同步切换。
- 悬浮底栏图标保持 36vp，利用图标自带透明留白上提文字，缩小 logo 与文案间距。
