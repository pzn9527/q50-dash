# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
A retro-style oil and coolant temperature display for the original Infiniti Q50 dual-screen system.

[English](#english) · [所有版本 / Releases](https://github.com/pzn9527/q50-dash/releases)

| 版本 / Version | 下载 / Download | 适合谁 / When to choose it |
| --- | --- | --- |
| **[1.5.21 最新版 / Latest](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.21)** | **[下载 1.5.21 ZIP / Download](https://github.com/pzn9527/q50-dash/releases/download/v1.5.21/Q50_Dash_1.5.21.zip)** | 精简首页，改进双温显示、断联恢复与暖机记录。<br>Clean gauges, independent retries and expanded warm-up history. |
| [1.5.14 历史测试版 / Pre-release](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.14) | **[1.5.14 ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.14/Q50_Dash_1.5.14.zip)** | 排查温度显示慢或中断。已通过离线测试，尚待实车验证。<br>Diagnostics for delayed or missing readings. Offline checks passed. In-car testing is pending. |
| [1.5.12 旧版 / Previous](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.12) | **[1.5.12 ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.12/Q50_Dash_1.5.12.zip)** | 日常查看油温和水温。2014 款 Q50 2.0t 已确认油温可显示。<br>Oil temperature display confirmed on a 2014 Q50 2.0t. |

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温主屏，机油 81°C、冷却液 90°C](day.png) | ![夜间双温主屏，机油 81°C、冷却液 90°C](night.png) |

*1.5.21 模拟器截图，温度为模拟数据。Screenshots from 1.5.21 with simulated readings.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右边的大表看机油温度，左边看水温。昼夜配色跟随车机。应用只在前台采集数据。

### 1.5.21 更新内容

我在 2014 款 Q50 2.0t 上使用 1.5.20 时，油温和水温都已正常显示。1.5.21 保留相同的信号采集和重连逻辑，调整了首页文字与警示。新版已通过模拟器测试，仍待实车验证。

- **首页** 保留温度、表名和高温警示，隐藏「待核」「兼容」等技术提示。没有可用读数时显示 `--`。想知道数据来源，停车后进入 **本次行程 → 运行诊断**。
- **温度轨迹** 待核读数只显示在仪表上。满足条件的兼容读数用虚线绘制，正式记录和兼容记录分开保存。
- **断联恢复** 机油温度和冷却液温度分别重试。应用在前台时，持续缺失的通道依次等待 15、30、60 秒，之后每隔 90 秒再试。读数出现时间仍取决于车机回传。

### 如何看高温提示

从正常温度上升时，机油温度达到 **120°C** 显示琥珀色「机油温度偏高」，达到 **125°C** 显示红色「机油温度过高」。降温至 123°C 时回到琥珀色，降至 118°C 时恢复正常配色。这些是应用提醒值，车辆状态请以原车仪表与警告为准。

[查看 130°C 警示预览 / Preview the 130°C alert](oil-130.png) · 模拟数据 / Simulated readings

### 首页怎么用

停车后，点首页底部的两个文字入口。

- **左下「本次行程」** 可查看里程、行驶和静止时长，以及油温和水温的峰值与出现时间。这里也能查看上次行程和应用设置。
- **右下「温度轨迹」** 可查看最近一小时的双温曲线。初始油温和水温均不高于 50°C 且读数稳定时可开始暖机记录。正式暖机与兼容暖机各保留最近 30 条。「暖机对比」可选取初始油温和水温分别相差不超过 5°C 的历史记录，比较两种温度首次达到 80°C 的用时。80°C 仅用来比较升温时间。

**兼容性** 适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、地区和车机版本，选择发动机不会增加信号。3.7 的适配仍待实车反馈。

### 怎么装

1. 从上表选一个 ZIP 并解压，先读 `上车操作.txt`。将所选版本的文件复制到 FAT32 U 盘根目录，再安全弹出。**1.5.21 复制 `Q50V1521.epk` 和 `Q50USB.TXT`**。已有同名标记文件可保留。旧版本请参照各自的包内说明。GitHub 自动生成的 `Source code` 压缩包只有说明和预览图。
2. 车辆停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，再接入 USB 数据口。
3. 下屏 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，确认 **Q50 Dash** 和所选版本号。已有旧版请选择「更新」，保留原有数据。如遇签名冲突或提示必须卸载，请先取消。安装期间请勿拔盘或断电。
4. 更新后手动打开应用，停车时点 **本次行程 → 运行诊断**，以本次采集版本 **1.5.21** 为准。无需另装检测程序。

### 排查缺温与导出记录

- **诊断码** 每次进入前台都会新建记录。「运行诊断」区分原始值、处理结果、显示值与首次显示时间。若只出现只读页面，可拍下当次诊断页和完整的「诊断码」。
- **导出明细** 车机确认停车后，可点「预约下次明细」。下次进入前台时开始采样，最多一小时或 3 MiB。保留 U 盘根目录的 `Q50USB.TXT`。停车后点「结束明细」（如正在记录），再点「导出 U 盘」。看到「已校验」后取回 `Q50LOG` 里的 ZIP。日志在本机按近 30 天管理，受存储、条数和日期影响。分享前请检查时间和车辆读数。

### 开机自动启动

1. 停稳后点 **本次行程 → 应用设置**。如出现「停车确认」，请等车速为零和 P 挡的有效信号同时持续至少两秒。
2. 点 **开机自动启动** 右侧的开关，看到绿色「已开启」即可。车友版全新安装默认关闭，覆盖升级保留已有开关。原车自启动列表里没有 Q50 Dash 也可以在这里设置。
3. 下次完整开机时，程序在收到系统开机通知约 30 秒后开始检查。信号晚到会分段重试，最迟到收到通知后的第 330 秒。只有亮屏并确认停车时才会请求打开。手动打开、离开停车状态或检测到明显休眠都会结束本轮尝试。
4. 如果没有自动打开，停车后手动进入 **应用设置 → 启动记录**，查看最近三次开机通知和各步骤耗时。车机从休眠中唤醒时可能不会发送开机通知。连续三次启动未确认，开关可能自动关闭。自动启动依赖车机支持，建议手动打开。

![1.5.12 应用设置，开机自动启动已手动开启。Automatic startup enabled manually in the simulator.](startup.png)

### 昼夜联动和信号排查

- **配色** 优先跟随车机的昼夜状态，系统状态不明确时才使用已标定且有效的灯光信号。
- **油温缺失** 停车后打开「应用设置 → 信号明细」第一页，查看第 14、15 路及下方的计数、时标和增量。「信号异常」可查看中断记录。横杠表示暂无有效读数。

### 机油压力显示

此项仍在验证中。仅在车机持续回传有效且有变化的正值、应用能识别单位时，首页才显示机油压力。未显示油压无法判断油压是否正常。应用不提供低油压报警。

请在停车后操作，原车仪表与警告优先。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 留下年款、发动机、地区、车机版本和显示情况。照片请先遮挡车牌、车架号等个人信息。

## English

Q50 Dash puts engine oil temperature in the large dial on the right and coolant temperature on the left. It follows the head unit’s day/night mode. The app records readings only in the foreground. While parked, use the two text controls at the bottom of the home screen.

- **本次行程 (Trip)** shows distance, moving and stationary time, and peak oil and coolant temperatures with timestamps. It also opens the previous trip and settings.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings and up to 30 warm-up sessions each for normal and compatibility data. Compare warm-ups when both starting temperatures are within 5°C of their respective reference values. The 80°C marker is for timing comparisons only.

Designed around a 2014 Q50 2.0t with the original dual-screen InTouch system. The head unit must support USB app installation. You can select the 2.0t (M274) or 3.7 (VQ37VHR) label manually. Available signals vary by vehicle, market and firmware. The 3.7 still needs in-car verification. The app interface is in Chinese.

1. Extract one ZIP from the table above. For 1.5.21, copy **Q50V1521.epk** and **Q50USB.TXT** to the root of a FAT32 USB drive. You can keep an existing marker file. Eject the drive safely. The automatic “Source code” archives contain documentation and previews only.
2. Park, shift to P and apply the parking brake. Keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Labels may vary. Select **Q50 Dash** and check the version. Choose **Update** to keep existing records. Cancel if asked to uninstall or if the signature does not match. Keep the drive connected and power on until installation finishes.
4. While parked, open **本次行程 → 运行诊断** (Trip → Diagnostics) and verify that the current session shows **1.5.21**. Please include the model year, engine, market and head unit version in [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

### What changed in 1.5.21

Oil and coolant temperatures displayed on a 2014 Q50 2.0t with 1.5.20. This update keeps the same signal handling and refines the home screen. It has passed simulator checks. In-car validation of 1.5.21 is pending.

- **Home screen** shows readings and alerts. Dashes mean there is no usable reading. Pending readings stay off the chart. Dashed lines indicate compatibility samples.
- **Oil temperature alerts** turn amber at 120°C and red at 125°C as the temperature rises. As it falls, they return to amber at 123°C and normal at 118°C. These are app thresholds. Follow the vehicle’s own warnings.
- **Signal recovery** runs separately for oil and coolant in the foreground. Retry intervals are 15, 30 and 60 seconds, then 90 seconds for persistent interruptions.

### Diagnostics and local logs

While parked, open **本次行程 → 运行诊断** (Trip → Diagnostics) to compare the raw value with the displayed value and check when the reading first appeared. Tap **诊断码** for the session QR summary. This also works in read-only mode.

When the head unit confirms parking, tap **预约下次明细** to log the next foreground session for up to one hour or 3 MiB. Keep **Q50USB.TXT** in the drive root. While parked, tap **结束明细** if recording, then **导出 U 盘**. Wait for **已校验** and find the ZIP in **Q50LOG**. Local retention targets 30 days, subject to storage, record limits and the head unit clock. Review timestamps and readings before sharing. Nothing uploads automatically.

### Automatic startup

1. While parked, open **本次行程 → 应用设置** (Trip → Settings). The unit must report zero speed and P together for at least two seconds.
2. Turn on **开机自动启动** until **已开启** appears in green, as shown [in the settings preview](startup.png). The switch is off on fresh installs. Updates retain your preference. This setting is available even if the factory startup list omits Q50 Dash.
3. Checks begin about 30 seconds after a system boot notification. If signals arrive late, the app retries for up to five more minutes. It requests launch only with the screen on and parking confirmed. A manual launch, leaving Park or a detected sleep interval ends the attempt.
4. If the app does not start, open **启动记录** (Startup log) in Settings while parked. It shows the last three boot notifications and the timing of each step. Waking from sleep may not trigger a notification. Three unconfirmed attempts can disable the switch. Startup behavior varies by head unit.

### Display and signal checks

- The display follows the head unit’s day/night mode. A calibrated light signal can take over when the system mode is unknown.
- Dashes mean the reading is unavailable. Check **信号明细** (Signal details), rows 14 and 15 and the counters below. **信号异常** (Signal interruptions) shows past interruptions.

**Oil pressure is experimental.** The home screen requires a sustained, varying positive signal with a recognized unit. A missing readout tells you nothing about actual pressure. The app provides no low-pressure alarm. Always follow factory warnings and use the controls only when parked.

## SHA-256

```text
0746676ec2993df896939564d79114bba7885192e676d3c71596188b5d6cc87a  Q50_Dash_1.5.21.zip
728349612a758cfed44b52ebf045bf22d86f8d254b095d952ef6eafb0a55ab8d  Q50V1521.epk
dadfb4f52543a159a2443702da0e3f6b04b0a66c56497f59cc18143fb629a6b1  Q50_Dash_1.5.14.zip
c7101037ec7ae6a78d4ceff2f04e259d6d95aade52fce4a267a462b374678ef0  Q50V1514.epk
9890c42db29e89c4609fc4e93745ce07441b036c03bd9be4c243a7a2ef0d8326  Q50_Dash_1.5.12.zip
418fd17b4fb1bd01df4f23ccfb576b4d4492e63f7159d38606a1186ab4972ad5  Q50V1512.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
