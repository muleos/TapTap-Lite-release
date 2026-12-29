# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），v2.8.3 起主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.3（versionCode 2800300）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.3-unsigned.hap`（2,733,166 字节）
- SHA-256：`aa2412468f4a406dfbf2a8b8c5e4e5cb69536de63f17f15c2aa5194c1d6eaf4b`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.3）

- 底栏图标由 26vp 放大到 31vp。
- 悬浮搜索框与胶囊按钮在内容滑动到控件下方后再继续上滑才隐藏，下滑恢复。
- 全局顶栏只显示主标题，不显示副标题。
- 保留 v2.8.2 的官方底栏图标与沉浸光感悬浮控件。
