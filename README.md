# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），v2.8.2 起主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.2（versionCode 2800200）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.2-unsigned.hap`（2,733,111 字节）
- SHA-256：`a2df42dbec6fc2a422e0f08e30ba8f560587e989ca0e3b7f2f1b4c6b1cf883ad`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.2）

- 底栏图标对齐官方界面：首页、今日游戏、排行榜、动态使用官方 Lottie 定稿帧重绘的双态图标，我的使用同风格头像占位；底栏保持 HdsTabs 悬浮岛沉浸光感。
- 顶栏搜索框、AI 入口与各页胶囊按钮改为沉浸光感悬浮显示，信息流从控件下方穿透。
- 上下滑动时搜索框、胶囊按钮与页面小标题自动隐藏/恢复。
- 保留 v2.8.1 的官方沉浸顶栏/底栏与全部已有功能。
