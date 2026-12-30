# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.9.8（versionCode 2900800）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.9.8-unsigned.hap`（4,944,257 字节）
- SHA-256：`BFF20A4F719748C230C964A86BA47D4E64555AD246CEF5E27A47DFA10E143C83`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.9.8）

- 游戏详情页评价 / 评论内容 UI 对齐 TapTap 网页端：青色星级与游玩时长、7 行折叠展开、日期与设备来源、首条评论引用预览、回应胶囊及点赞 / 点踩 / 评论操作栏。
- 评价列表默认综合排序（`sort=hot`），修复正文换行标签原样显示；评价标题改为「评价 N 条 ›」。
- 一并包含 v2.8.8 ~ v2.9.7 的官方底栏 Lottie 动画、游戏详情页重构、首页分类与「TapTap独家」下拉、评价详情修复等改动。
