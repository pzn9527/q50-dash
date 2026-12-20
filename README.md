# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
A retro-style oil and coolant temperature display for the original Infiniti Q50 dual-screen system.

**[下载 Q50 Dash 1.5.6 · Download ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.6/Q50_Dash_1.5.6.zip)**　·　[版本说明 / Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.6)　·　[English](#english)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温主屏，油压无有效信号时隐藏](day.png) | ![夜间主屏，模拟带单位的油压信号](night.png) |

*图为 1.4.8 的模拟预览，展示昼夜配色。1.5.6 的首页操作见下文。These 1.4.8 previews use simulated signals, including oil pressure. See below for the 1.5.6 controls.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右边的大表看机油温度，左边看水温。昼夜配色跟随车机。应用只在前台采集数据。

### 1.5.6 首页怎么用

停车后，点首页底部的两个文字入口。车身、Q50 字标和温度数字不再响应点击。

- **左下「本次行程」**可查看里程、行驶和静止时长，以及油温和水温的峰值与出现时间。这里也能查看上次行程和应用设置。
- **右下「温度轨迹」**可查看最近一小时的双温曲线。「历次暖机」保留最近 12 次冷车记录。「暖机对比」可选取初始油温和水温分别相差不超过 5°C 的历史记录，比较两种温度首次达到 80°C 的用时。80°C 仅用来比较升温时间。

**先看车机。** 适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、地区和车机版本，选择发动机不会增加信号。3.7 的适配仍待实车反馈。

### 怎么装

1. 下载上面的 `Q50_Dash_1.5.6.zip` 并解压。先读 `上车操作.txt`，只把 `Q50V156.epk` 复制到 FAT32 U 盘根目录，安全弹出。GitHub 的 `Source code` 压缩包只有说明和预览图。
2. 车辆停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，再接入 USB 数据口。
3. 下屏 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，选择 **Q50 Dash 1.5.6**。已有旧版请选择「更新」，保留原有数据。如遇签名冲突或提示必须卸载，请先取消。安装期间请勿拔盘或断电。
4. 停车时打开应用，点 **本次行程 → 应用设置**，在左上角核对 **1.5.6 / PZN**。找不到 USB 安装入口时请先确认车机版本。

1.5.6 已在 Android 2.3.3 模拟器中验证从 1.5.5 覆盖升级。实车安装、信号回传、休眠唤醒和长时间运行仍待验证。

### 机油压力显示

车机持续回传有效且有变化的正值时，水温下方才会出现油压。没有明确单位的信号标为「原值」。未显示油压无法判断油压是否正常。此功能仍在验证中，不提供低油压报警。

请在停车后操作，原车仪表与警告优先。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 留下年款、发动机、地区、车机版本和显示情况。照片请先遮挡车牌、车架号等个人信息。

## English

Q50 Dash puts engine oil temperature in the large dial on the right and coolant temperature on the left. It follows the head unit’s day/night mode. The app records readings only in the foreground. While parked, use the two text controls at the bottom of the home screen.

- **本次行程 (Trip)** shows distance, moving and stationary time, and peak oil and coolant temperatures with timestamps. It also opens the previous trip and settings.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings and the last 12 cold starts. Compare warm-ups when both starting temperatures are within 5°C of their respective reference values. The 80°C marker is for timing comparisons only.

Designed around a 2014 Q50 2.0t with the original dual-screen InTouch system. The head unit must support USB app installation. You can select the 2.0t (M274) or 3.7 (VQ37VHR) label manually. Available signals vary by vehicle, market and firmware. The 3.7 still needs in-car verification. The app interface is in Chinese.

1. Download and extract **Q50_Dash_1.5.6.zip**. Copy only **Q50V156.epk** to the root of a FAT32 USB drive and eject it safely. The automatic “Source code” archives contain documentation and previews only.
2. Park, shift to P and apply the parking brake. Keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Labels may vary. Select **Q50 Dash 1.5.6**. Choose **Update** to keep existing records. Cancel if asked to uninstall or if the signature does not match. Keep the drive connected and power on until installation finishes.
4. While parked, tap **本次行程 → 应用设置** (Trip → Settings) and check for **1.5.6 / PZN** at the top left. Please include the model year, engine, market and head unit version in [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

The upgrade from 1.5.5 was tested in an Android 2.3.3 emulator. In-car installation, live readings, wake from sleep and extended operation still need verification for 1.5.6.

**Oil pressure is experimental.** The readout appears only with a sustained, varying positive signal. A value marked **原值** has no confirmed unit. A missing readout tells you nothing about actual pressure. The app provides no low-pressure alarm. Always follow factory warnings and use the controls only when parked.

## SHA-256

```text
da072e879c84f772cd3ceacc0858a768a29840bbdfc2589aee847c1d8ba2e138  Q50_Dash_1.5.6.zip
bc621fa3a833074d3c63ff811d6c4769069ac0858f5d0d8455c218e9affb9f13  Q50V156.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
