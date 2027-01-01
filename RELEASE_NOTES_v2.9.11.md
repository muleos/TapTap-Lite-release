## TapTap Lite v2.9.11

游戏详情页悬浮底栏与动态 / 评价详情评论回复框统一参考 VHome 悬浮栏样式，改为纯 Legacy 磨砂真模糊胶囊。

### 更新内容
- **游戏详情页悬浮底栏**：改为 VHome `dockFrost` 同款配方：浅色 `#66FFFFFF` / 深色 `#661B1E24` 玻璃底 + `BlurStyle.Regular`（scale 0.85）真模糊 + 0.5vp 高光描边 + 轻投影；论坛 / 活动 / 安卓下载收进 56vp 悬浮胶囊，不再依赖详情页嵌套上下文中不生效的 `systemMaterial`。
- **评论回复框**：改为 VHome `CommentComposerBar` 同款悬浮胶囊：浅色透明 / 深色 `#2E1A1A1E` 外壳 + `Regular` 磨砂 + 0.5vp `#22FFFFFF` 玻璃描边 + 轻投影；内部 TextInput 透明磨砂胶囊，右侧圆形纸飞机发送按钮（输入为空禁用、发送中显示进度），内容列表底部留白同步加大。

### 安装说明
- 文件为未签名 unsigned HAP，需自行签名或通过 DevEco 安装。
- 包名：`com.hmos.taptapohos`，版本：`2.9.11`（versionCode `2901100`）。
