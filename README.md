# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
A retro-style oil and coolant temperature display for the original Infiniti Q50 dual-screen system.

**[下载 Q50 Dash 1.5.10 · Download ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.10/Q50_Dash_1.5.10.zip)**　·　[版本说明 / Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.10)　·　[English](#english)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温主屏，油压无有效信号时隐藏](day.png) | ![夜间主屏，模拟带单位的油压信号](night.png) |

*图为 1.4.8 的模拟预览，展示昼夜配色。1.5.10 的首页操作见下文。These 1.4.8 previews use simulated signals, including oil pressure. See below for the 1.5.10 controls.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右边的大表看机油温度，左边看水温。昼夜配色跟随车机。应用只在前台采集数据。

### 1.5.10 首页怎么用

停车后，点首页底部的两个文字入口。车身、Q50 字标和温度数字不再响应点击。

- **左下「本次行程」** 可查看里程、行驶和静止时长，以及油温和水温的峰值与出现时间。这里也能查看上次行程和应用设置。
- **右下「温度轨迹」** 可查看最近一小时的双温曲线。「历次暖机」保留最近 12 次冷车记录。「暖机对比」可选取初始油温和水温分别相差不超过 5°C 的历史记录，比较两种温度首次达到 80°C 的用时。80°C 仅用来比较升温时间。

**兼容性** 适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、地区和车机版本，选择发动机不会增加信号。3.7 的适配仍待实车反馈。

### 怎么装

1. 下载上面的 `Q50_Dash_1.5.10.zip` 并解压。先读 `上车操作.txt`，只把 `Q50V1510.epk` 复制到 FAT32 U 盘根目录，安全弹出。GitHub 的 `Source code` 压缩包只有说明和预览图。
2. 车辆停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，再接入 USB 数据口。
3. 下屏 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，选择 **Q50 Dash 1.5.10**。已有旧版请选择「更新」，保留原有数据。如遇签名冲突或提示必须卸载，请先取消。安装期间请勿拔盘或断电。
4. 停车时打开应用，点 **本次行程 → 应用设置**，在左上角核对 **1.5.10 / PZN**。找不到 USB 安装入口时请先确认车机版本。

### 昼夜联动、停车确认和延迟启动

- **配色** 优先跟随车机的昼夜状态，取消固定时间切换。只有在系统状态不明确时，才使用已标定且有效的灯光信号。
- **停车确认** 如果点「应用设置」后看到车速和挡位提示，请保持停车。车速为零和 P 挡的有效信号需同时持续至少两秒，之后才能修改设置。
- **延迟启动** 车友版新装默认关闭，覆盖升级保留已保存的开关。若原车自启动列表里没有 Q50 Dash，可在「本次行程 → 应用设置」中开启。系统发出完整开机通知约 30 秒后，程序开始检查屏幕和停车状态。休眠唤醒可能不会触发。
- **断联恢复** 重连时给温度信号留出响应时间，重复的旧时间戳不会让读数一直留在屏幕上。停车后可在「应用设置 → 信号异常」查看记录。

本版通过桌面回归和加速模拟。不同车机的信号、开机通知和长期运行效果仍需实车验证。

### 机油压力显示

车机持续回传有效且有变化的正值时，水温下方才会出现油压。没有明确单位的信号标为「原值」。未显示油压无法判断油压是否正常。此功能仍在验证中，不提供低油压报警。

请在停车后操作，原车仪表与警告优先。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 留下年款、发动机、地区、车机版本和显示情况。照片请先遮挡车牌、车架号等个人信息。

## English

Q50 Dash puts engine oil temperature in the large dial on the right and coolant temperature on the left. It follows the head unit’s day/night mode. The app records readings only in the foreground. While parked, use the two text controls at the bottom of the home screen.

- **本次行程 (Trip)** shows distance, moving and stationary time, and peak oil and coolant temperatures with timestamps. It also opens the previous trip and settings.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings and the last 12 cold starts. Compare warm-ups when both starting temperatures are within 5°C of their respective reference values. The 80°C marker is for timing comparisons only.

Designed around a 2014 Q50 2.0t with the original dual-screen InTouch system. The head unit must support USB app installation. You can select the 2.0t (M274) or 3.7 (VQ37VHR) label manually. Available signals vary by vehicle, market and firmware. The 3.7 still needs in-car verification. The app interface is in Chinese.

1. Download and extract **Q50_Dash_1.5.10.zip**. Copy only **Q50V1510.epk** to the root of a FAT32 USB drive and eject it safely. The automatic “Source code” archives contain documentation and previews only.
2. Park, shift to P and apply the parking brake. Keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Labels may vary. Select **Q50 Dash 1.5.10**. Choose **Update** to keep existing records. Cancel if asked to uninstall or if the signature does not match. Keep the drive connected and power on until installation finishes.
4. While parked, tap **本次行程 → 应用设置** (Trip → Settings) and check for **1.5.10 / PZN** at the top left. Please include the model year, engine, market and head unit version in [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

### Day/night mode, settings and startup

- The display follows the head unit's day/night mode. Only a calibrated, valid light signal can take over when the system mode is unknown. There is no fixed time schedule.
- Settings show parking status until the unit reports both zero speed and P for at least two seconds.
- Delayed startup is off on a fresh install. Updates keep saved preferences. If the factory startup list omits Q50 Dash, enable **延迟启动** in **本次行程 → 应用设置**. The app begins checking the screen and parking status about 30 seconds after a full boot notification. Waking from sleep may not trigger it.
- After a signal drop, the app gives reconnected sensors time to respond. Repeated stale timestamps no longer keep old readings on screen. Check **信号异常** in Settings while parked.

Desktop regression checks and accelerated simulations passed. Signal availability, startup and long-term behavior still need in-car verification.

**Oil pressure is experimental.** The readout appears only with a sustained, varying positive signal. A value marked **原值** has no confirmed unit. A missing readout tells you nothing about actual pressure. The app provides no low-pressure alarm. Always follow factory warnings and use the controls only when parked.

## SHA-256

```text
e22524c95dd92a168f1b90bec4f83974f7dfce2f7e3244e9543519bae7a625a4  Q50_Dash_1.5.10.zip
5f3e59184a97c2a645bc85a65a26a2d06dc71ff5e9d5b845dc385456f63c284e  Q50V1510.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
