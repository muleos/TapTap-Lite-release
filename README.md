# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），v2.8.1 起主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.1（versionCode 2800100）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.1-unsigned.hap`（2,570,398 字节）
- SHA-256：`f2a36f11674f663ab24f497c9fbb42efdc918a1ee56f29102573e196c7d94bcd`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.1）

- 首页、今日游戏、排行榜、动态、我的、发现页及所有二级页统一恢复官方沉浸光感顶栏：初始透明、滚动后渐变模糊，列表文字可从顶栏后穿透显示。
- 页面的搜索框、筛选胶囊、页签、日期条、榜单切换等内容与功能保持不变，统一移入滚动列表头部。
- 底栏保持官方 HdsTabs 悬浮岛沉浸光感材质。
- 保留 v2.8.0 的网页版对齐 UI 与全部已有功能。
