# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

| 版本 / Version | 安装包 / Installer | 适用情况 / Notes |
| --- | --- | --- |
| **1.6.0 预览版 · Preview** | **[下载 ZIP / Download](https://github.com/pzn9527/q50-dash/releases/download/v1.6.0/Q50_Dash_1.6.0.zip)** | [双温快显与行程记录 / Faster display and trip history](https://github.com/pzn9527/q50-dash/releases/tag/v1.6.0) |
| 1.5.12 正式版 · Stable | [下载 ZIP / Download](https://github.com/pzn9527/q50-dash/releases/download/v1.5.12/Q50_Dash_1.5.12.zip) | [已在一台 2014 款 2.0t 确认油温显示 / Oil temperature confirmed on a 2014 2.0t](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.12) |

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温表](day.png) | ![夜间双温表](night.png) |

*首页设计沿用 1.5.12。上图为该版模拟器画面，使用模拟数据。Home screen previews from 1.5.12 with simulated readings.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右侧大表看机油温度，左侧看冷却液温度，昼夜配色跟随车机。应用只在前台记录温度。

适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、市场和车机版本，切换标识不会增加信号。3.7 仍待实车反馈。

### 1.6.0 有哪些变化

**这是公开预览版。** 已通过模拟器测试和实车采集数据回放。新版本在原车上的安装、实际显示延迟和自动启动仍待验证。希望继续用已在 2.0t 上确认过油温显示的版本，可以保留 1.5.12。

- **油温和水温**　部分车机会反复发送相同的时间戳。符合条件时，程序可以更早显示读数。预显值不写入峰值、温变记录或暖机曲线，所以数字可能比曲线先出现。已确认的兼容信号持续回传时，恒温 90 秒不会单独导致读数消失。
- **本次行程**　原车里程不可用且车速可信时，可以估算里程、均速、行驶和静止时长。统计仅覆盖前台有效信号，切到后台或断联可能少算。上次行程中的「回传」单独汇总已确认的兼容读数。
- **温度轨迹 → 温变记录**　保留最近 8 条经连续读数确认的快速升降。筛选范围为 3 至 30 秒内变化至少 15°C，仅供对照趋势。
- **暖机记录**　正式暖机和兼容暖机分开保存，各最多保留 30 次。两路都已确认、起点均不超过 50°C 等条件满足后才创建记录。热车启动通常不会新增记录。80°C 用于比较暖机用时。

### 安装 1.6.0

1. 下载并解压 `Q50_Dash_1.6.0.zip`。阅读 `上车操作.txt`，将 `Q50V160.epk` 放入 FAT32 U 盘根目录，保留 `Q50USB.TXT`。盘里只留一份 Dash 安装包。无需另装记录器。GitHub 自动生成的 Source code 压缩包只有项目说明和预览图。
2. 停稳后挂 P 挡，拉好驻车制动并保持供电。等车机加载完成，将 U 盘插入 USB 数据口。
3. 下屏进入 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，选择 **Q50 Dash 1.6.0**。已有旧版选「更新」。如提示卸载、清空数据或签名冲突，请取消。安装期间不要拔盘或断电。
4. 打开 **本次行程**，核对左上角的 **1.6.0**。部分车机会保留旧快捷方式名称，以程序内版本为准。

### 信号和启动排查

- **温度一直是横杠**　停车后打开「本次行程 → 运行诊断」，查看两路回传和诊断码。反馈时请提供年款、发动机、市场和车机版本。请勿公开包含个人信息的诊断数据。
- **开机自动启动**　在「本次行程 → 应用设置」里查看开关。收到系统开机通知、亮屏且确认停车等条件满足时，程序才会尝试打开。休眠唤醒不一定有开机通知。未能自动打开时，停车后手动进入「应用设置 → 启动记录」查看最近三次记录。[旧版设置示意](startup.png)
- **机油压力**　仅在持续收到符合条件且有变化的正值时显示。单位未经确认时标为「原值」。没有读数不能判断油压是否正常。应用不提供低油压报警。

请停车后操作，以原车仪表和警告为准。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 反馈兼容性，照片请遮挡车牌、车架号等个人信息。

## English

The large dial on the right shows engine oil temperature. Coolant temperature is on the left. The display follows the head unit’s day/night mode and records readings while in the foreground.

**1.6.0 is a preview.** Testing covers an emulator and replay of recorded vehicle data. Installation, display latency and automatic startup on the car still need verification. Version 1.5.12 remains available with oil temperature confirmed on a 2014 Q50 2.0t.

- On some units, a reading can appear before the app has enough evidence to record it. Early values stay out of peaks, rapid-change events and warm-up curves. A steady temperature alone no longer hides a confirmed feed that continues reporting.
- **本次行程 (Trip)** can estimate distance, average speed, moving time and stationary time from usable foreground speed readings when factory distance is unavailable. Gaps may cause undercounting.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings. **温变记录** lists the last eight confirmed changes of at least 15°C over 3–30 seconds. Standard and compatibility warm-ups are stored separately, with up to 30 entries each. The 80°C marker is for timing comparisons only.

### Install 1.6.0

The original dual-screen InTouch unit must support USB app installation. Signals vary by car, market and firmware. Selecting the 2.0t or 3.7 label does not add signals. The 3.7 still needs in-car verification. The app and the guide inside the ZIP are in Chinese.

1. Download **Q50_Dash_1.6.0.zip** from the table above. Extract it and put **Q50V160.epk** in the root of a FAT32 USB drive. Keep **Q50USB.TXT**. Use one Dash installer at a time. No separate recorder is required. The automatic Source code archives contain documentation and previews only.
2. Park, shift to P, apply the parking brake and keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Select **Q50 Dash 1.6.0** and choose **Update** for an existing installation. Cancel if asked to uninstall, erase data or resolve a signature conflict. Keep the drive connected until installation finishes.
4. Open **本次行程 (Trip)** and check for **1.6.0** at the top left. The shortcut may still show an older name.

### Troubleshooting

While parked, open **本次行程 → 运行诊断** for missing readings. For startup, check **本次行程 → 应用设置 → 开机自动启动**. Startup depends on a system boot notification, an active display and confirmed parking. Waking from sleep may not send a boot notification. **启动记录** shows recent startup attempts.

Oil pressure is experimental. **原值** means the unit is unconfirmed. A missing reading does not establish pressure status. The app provides no low-pressure alarm. Use the controls only when parked and follow the factory instruments and warnings. Please remove personal details from [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

## SHA-256 · 1.6.0

```text
ebea72a8172ab4a0be632bcbbbf99a6f4f3ad346138eeac542dadd8c4b864dbc  Q50_Dash_1.6.0.zip
9ad3c1c9e048c49b677e5b514368f0029e3a0dd1ac8dff44f9f1693700012fd0  Q50V160.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
