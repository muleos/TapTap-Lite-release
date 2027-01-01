## TapTap Lite v2.9.10

修复游戏详情页悬浮底栏在部分设备上只有描边、没有模糊背景的问题，使其材质与官方 HdsTabs 悬浮岛一致。

### 更新内容
- **悬浮底栏沉浸光感材质**：API 26+ 且系统支持 `ImmersiveMaterial` 时使用厚磨砂材质（THICK + 系统投影 + 点击形变反馈）；不支持时走半透明磨砂降级（`COMPONENT_THICK` 模糊 + 高光描边 + 轻投影），底栏始终保留可见的模糊玻璃背景。
- **通用玻璃材质判定**：`sharedImmersiveMaterial()` 增加 `isImmersiveMaterialSupported()` 校验，避免不支持沉浸材质的设备误用 `systemMaterial` 导致透明无背景。

### 安装说明
- 文件为未签名 unsigned HAP，需自行签名或通过 DevEco 安装。
- 包名：`com.hmos.taptapohos`，版本：`2.9.10`（versionCode `2901000`）。
