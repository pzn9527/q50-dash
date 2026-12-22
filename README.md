# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
A retro-style oil and coolant temperature display for the original Infiniti Q50 dual-screen system.

[English](#english) · [所有版本 / Releases](https://github.com/pzn9527/q50-dash/releases)

| 版本 / Version | 下载 / Download | 适合谁 / When to choose it |
| --- | --- | --- |
| [1.5.14 公开测试版 / Pre-release](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.14) | **[1.5.14 ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.14/Q50_Dash_1.5.14.zip)** | 排查温度显示慢或中断。已通过离线测试，尚待实车验证。<br>Diagnostics for delayed or missing readings. Offline checks passed. In-car testing is pending. |
| [1.5.12 正式版 / Stable](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.12) | **[1.5.12 ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.5.12/Q50_Dash_1.5.12.zip)** | 日常查看油温和水温。2014 款 Q50 2.0t 已确认油温可显示。<br>Oil temperature display confirmed on a 2014 Q50 2.0t. |

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温主屏，机油 81°C、冷却液 90°C](day.png) | ![夜间双温主屏，机油 81°C、冷却液 90°C](night.png) |

*1.5.12 模拟器截图，温度为模拟数据。Screenshots from 1.5.12 with simulated readings.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右边的大表看机油温度，左边看水温。昼夜配色跟随车机。应用只在前台采集数据。

### 1.5.14 如何排查油温显示慢

停车后打开 **本次行程 → 应用设置 → 运行诊断**。每次进入前台都会开始一条新记录。诊断码会记录首次收到油温、水温信号的时间，以及读数首次可用的时间，方便区分信号晚到和数据校验等待。

- **查看一次启动**　选中对应记录，点「诊断码」即可拍下摘要。若需查看逐条数据，提前点「预约下次明细」，下一次进入前台后开始记录，最多一小时或 3 MiB。
- **导出到 U 盘**　保留盘根目录的 `Q50USB.TXT`，停车后点「结束明细」（如正在记录），再点「导出 U 盘」。看到「已校验」后取回 `Q50LOG` 里的 ZIP。日志保存在本机，按近 30 天管理，受空间、条数和车机日期影响。分享前请检查时间和车辆读数。
- **信号中断**　油温和水温独立重试，每路中断后最多重试三次。快速切回应用时可能需要等待。首次数值出现的速度仍取决于车机回传和数据校验。

### 1.5.12 油温显示修复

有些车机能正常显示水温，油温却一直是横杠。这次调整了对采样时间的判断，已在我的 2014 款 Q50 2.0t 上确认油温恢复显示。部分车机回传的时间戳不规范，程序会在连续收到符合条件的数据后显示油温。无法确认采样时间的读数不写入曲线和峰值。

这次还延长了开机后等待信号的时间，增加了「启动记录」。具体开启方法见下方。

### 首页怎么用

停车后，点首页底部的两个文字入口。

- **左下「本次行程」** 可查看里程、行驶和静止时长，以及油温和水温的峰值与出现时间。这里也能查看上次行程和应用设置。
- **右下「温度轨迹」** 可查看最近一小时的双温曲线。「历次暖机」保留最近 12 次冷车记录。「暖机对比」可选取初始油温和水温分别相差不超过 5°C 的历史记录，比较两种温度首次达到 80°C 的用时。80°C 仅用来比较升温时间。

**兼容性** 适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、地区和车机版本，选择发动机不会增加信号。3.7 的适配仍待实车反馈。

### 怎么装

1. 从上表选一个 ZIP 并解压，先读 `上车操作.txt`。将所选版本的文件复制到 FAT32 U 盘根目录，再安全弹出。1.5.14 复制 `Q50V1514.epk` 和 `Q50USB.TXT`，1.5.12 只复制 `Q50V1512.epk`。GitHub 自动生成的 `Source code` 压缩包只有说明和预览图。
2. 车辆停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，再接入 USB 数据口。
3. 下屏 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，确认 **Q50 Dash** 和所选版本号。已有旧版请选择「更新」，保留原有数据。如遇签名冲突或提示必须卸载，请先取消。安装期间请勿拔盘或断电。
4. 停车时打开应用，点 **本次行程 → 应用设置**，在左上角核对版本号和 **PZN**。找不到 USB 安装入口时请先确认车机版本。

### 开机自动启动

1. 停稳后点 **本次行程 → 应用设置**。如出现「停车确认」，请等车速为零和 P 挡的有效信号同时持续至少两秒。
2. 点 **开机自动启动** 右侧的开关，看到绿色「已开启」即可。车友版全新安装默认关闭，覆盖升级保留已有开关。原车自启动列表里没有 Q50 Dash 也可以在这里设置。
3. 下次完整开机时，程序在收到系统开机通知约 30 秒后开始检查。信号晚到会分段重试，最迟到收到通知后的第 330 秒。只有亮屏并确认停车时才会请求打开。手动打开、离开停车状态或检测到明显休眠都会结束本轮尝试。
4. 如果没有自动打开，停车后手动进入 **应用设置 → 启动记录**，查看最近三次开机通知和各步骤耗时。车机从休眠中唤醒时可能不会发送开机通知。连续三次启动未确认，开关可能自动关闭。不同车机上的启动效果仍待验证。

![1.5.12 应用设置，开机自动启动已手动开启。Automatic startup enabled manually in the simulator.](startup.png)

### 昼夜联动和信号排查

- **配色** 优先跟随车机的昼夜状态，系统状态不明确时才使用已标定且有效的灯光信号。
- **油温缺失** 停车后打开「应用设置 → 信号明细」第一页，查看第 14、15 路及下方的计数、时标和增量。「信号异常」可查看中断记录。横杠表示暂无有效读数。

### 机油压力显示

车机持续回传有效且有变化的正值时，水温下方才会出现油压。没有明确单位的信号标为「原值」。未显示油压无法判断油压是否正常。此功能仍在验证中，不提供低油压报警。

请在停车后操作，原车仪表与警告优先。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 留下年款、发动机、地区、车机版本和显示情况。照片请先遮挡车牌、车架号等个人信息。

## English

Q50 Dash puts engine oil temperature in the large dial on the right and coolant temperature on the left. It follows the head unit’s day/night mode. The app records readings only in the foreground. While parked, use the two text controls at the bottom of the home screen.

- **本次行程 (Trip)** shows distance, moving and stationary time, and peak oil and coolant temperatures with timestamps. It also opens the previous trip and settings.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings and the last 12 cold starts. Compare warm-ups when both starting temperatures are within 5°C of their respective reference values. The 80°C marker is for timing comparisons only.

Designed around a 2014 Q50 2.0t with the original dual-screen InTouch system. The head unit must support USB app installation. You can select the 2.0t (M274) or 3.7 (VQ37VHR) label manually. Available signals vary by vehicle, market and firmware. The 3.7 still needs in-car verification. The app interface is in Chinese.

1. Extract one ZIP from the table above. For 1.5.14, copy **Q50V1514.epk** and **Q50USB.TXT** to the root of a FAT32 USB drive. For 1.5.12, copy **Q50V1512.epk** alone. Eject the drive safely. The automatic “Source code” archives contain documentation and previews only.
2. Park, shift to P and apply the parking brake. Keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Labels may vary. Select **Q50 Dash** and check the version. Choose **Update** to keep existing records. Cancel if asked to uninstall or if the signature does not match. Keep the drive connected and power on until installation finishes.
4. While parked, tap **本次行程 → 应用设置** (Trip → Settings) and check the version next to **PZN** at the top left. Please include the model year, engine, market and head unit version in [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

### 1.5.14 diagnostics

While parked, open **本次行程 → 应用设置 → 运行诊断** (Trip → Settings → Diagnostics). Each foreground session has its own QR summary. Compare the time of the first incoming signal with the time the reading first became usable. Oil and coolant retry independently, up to three times per interruption. Returning quickly to the app can introduce a wait.

Tap **诊断码** for the selected summary or **预约下次明细** to log samples during the next foreground session, up to one hour or 3 MiB. Keep **Q50USB.TXT** in the drive root for USB export. Once parked, tap **结束明细** if recording, then **导出 U 盘**. Wait for **已校验** and find the ZIP in **Q50LOG**. Local logs target 30 days, subject to storage, record limits and the head unit clock. Review timestamps and readings before sharing. Nothing uploads automatically.

### What changed in 1.5.12

Oil temperature is displaying again on a 2014 Q50 2.0t that previously showed only coolant temperature. The app can now display oil readings with irregular timestamps after repeated checks. Readings with uncertain sample times stay out of charts and peaks.

### Automatic startup

1. While parked, open **本次行程 → 应用设置** (Trip → Settings). The unit must report zero speed and P together for at least two seconds.
2. Turn on **开机自动启动** until **已开启** appears in green, as shown [in the settings preview](startup.png). The switch is off on fresh installs. Updates retain your preference. This setting is available even if the factory startup list omits Q50 Dash.
3. Checks begin about 30 seconds after a system boot notification. If signals arrive late, the app retries for up to five more minutes. It requests launch only with the screen on and parking confirmed. A manual launch, leaving Park or a detected sleep interval ends the attempt.
4. If the app does not start, open **启动记录** (Startup log) in Settings while parked. It shows the last three boot notifications and the timing of each step. Waking from sleep may not trigger a notification. Three unconfirmed attempts can disable the switch. Startup behavior varies by head unit.

### Display and signal checks

- The display follows the head unit’s day/night mode. A calibrated light signal can take over when the system mode is unknown.
- Dashes mean the reading is unavailable. Check **信号明细** (Signal details), rows 14 and 15 and the counters below. **信号异常** (Signal interruptions) shows past interruptions.

**Oil pressure is experimental.** The readout appears only with a sustained, varying positive signal. A value marked **原值** has no confirmed unit. A missing readout tells you nothing about actual pressure. The app provides no low-pressure alarm. Always follow factory warnings and use the controls only when parked.

## SHA-256

```text
dadfb4f52543a159a2443702da0e3f6b04b0a66c56497f59cc18143fb629a6b1  Q50_Dash_1.5.14.zip
c7101037ec7ae6a78d4ceff2f04e259d6d95aade52fce4a267a462b374678ef0  Q50V1514.epk
9890c42db29e89c4609fc4e93745ce07441b036c03bd9be4c243a7a2ef0d8326  Q50_Dash_1.5.12.zip
418fd17b4fb1bd01df4f23ccfb576b4d4492e63f7159d38606a1186ab4972ad5  Q50V1512.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
