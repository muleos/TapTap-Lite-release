# TapTap Lite（鸿蒙原生版）

TapTap Lite 是使用 ArkTS 开发的鸿蒙原生 TapTap 只读客户端（包名 `com.hmos.taptapohos`），主界面 UI 与功能按 TapTap 移动网页版一比一移植，并统一使用官方 HdsNavigation / HdsTabs 沉浸光感顶栏与底栏。

本仓库仅公开发布可侧载安装包，源码仓库为私有仓库。

## 最新版本

**v2.8.5（versionCode 2800500）**

- 下载：<https://github.com/muleos/TapTap-Lite-release/releases/latest>
- 安装包：`TapTap-Lite-v2.8.5-unsigned.hap`（3,024,122 字节）
- SHA-256：`5bcd2ce5ae27861ddb71bd982b697e08008deefaaadf807c3db60b7910ac8680`

> 安装包为未签名 HAP，侧载前需使用自己的签名证书签名后通过 `hdc install` 或 DevEco Studio 安装。

## 更新内容（v2.8.5）

- 游戏详情页对齐网页版：全宽头图、评分/徽章/可点标签/厂商入口、热门榜/热度/适用年龄/关注/上线日期信息栏、详情/评价/攻略/论坛页内导航、宣传片全屏播放与截图手势查看、富文本整理的介绍与更新日志。
- 新增原生游戏攻略落地页与攻略合集/分组列表页，支持热门攻略、板块分组、全部合集与分页加载。
- 评价页顶部展示 TapTap 评分与评价总数，并改为 Web 白色/深色页底。
- 深色模式启动适配：新增深色启动窗底色 `#121212`，深色页面底统一 `#121212`，应用内切换主题同步系统应用色调，避免冷启动白闪与底色跳变。
