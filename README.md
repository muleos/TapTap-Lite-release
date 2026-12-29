# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），基于 VHome 风格 UI，提供游戏发现、动态、评价、论坛、排行、搜索、签到与兑换码等功能。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.7.1（versionCode 2700100）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.7.1-unsigned.hap`（2,152,541 字节）
- SHA-256：`9c3c44ddc87e6e5266074e4b208397adab89731373cf8100145aa6693761a994`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.7.1）

- 应用名更改为 **TapTap Lite**。
- 应用图标更换为 TapTap 官方图标。
- 修复内置网页版弹窗「我已安装 直接打开」无法跳转原生页的问题（拦截 `taptap://` 与官方下载页深链）。
- 动态帖子详情排版对齐网页端：长文与图片按原始宽高比独立全宽展示（不再强制方图宫格），支持标题层级、段落间距与空行保留，正文多图可在大图查看器中连续左右滑动。
- 动态图片支持大图查看、双指/双击放大与拖动；视频贴支持在应用内直接播放。
- 首页、发现、排行、论坛、消息、我的等页面 UI 及底部悬浮栏沉浸效果修复。
