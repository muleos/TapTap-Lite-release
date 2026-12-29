# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.7（versionCode 2800700）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.7-unsigned.hap`（3,053,769 字节）
- SHA-256：`6d00658115a66aec0ef8fb77eb8124f7c779889c776cd3a701e28b7e28181727`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.7）

- 修复 v2.8.6 启动闪退：首页 AI/搜索控件不再通过 HdsNavigation 标题栏内部 `stackBuilder` 注入，改为标题栏上层独立浮层，保持与「首页」标题同行。
- 底栏文字改用 `translate` 上提，移除负 margin，保持缩小 logo 与文案间距的效果。
