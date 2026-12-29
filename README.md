# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），v2.8.4 起主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.4（versionCode 2800400）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.4-unsigned.hap`（2,749,859 字节）
- SHA-256：`07e20df834164808a4152bce4b1b3594707233972ad285561307eb28515c845c`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.4）

- 首页搜索框与 AI 按钮移到右上角，AI 在搜索框左侧；点击分别进入搜索页与 TapAi 对话页。
- 底栏图标放大到 36vp。
- 排行榜 Android / iOS 切换改为网页同款官方 logo 分段开关（88×34，图标 14vp）。
- 修复评论内容解析为空的问题。
