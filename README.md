# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

| 版本 / Version | 安装包 / Installer | 适用情况 / Notes |
| --- | --- | --- |
| **1.6.3 预览版 · Preview** | **[下载 ZIP / Download](https://github.com/pzn9527/q50-dash/releases/download/v1.6.3/Q50_Dash_1.6.3.zip)** | [双温显示与暖机记录 / Temperature display and warm-up history](https://github.com/pzn9527/q50-dash/releases/tag/v1.6.3) |
| 1.5.12 正式版 · Stable | [下载 ZIP / Download](https://github.com/pzn9527/q50-dash/releases/download/v1.5.12/Q50_Dash_1.5.12.zip) | [已在一台 2014 款 2.0t 确认油温显示 / Oil temperature confirmed on a 2014 2.0t](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.12) |

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温表](day.png) | ![夜间双温表](night.png) |

*首页设计沿用 1.5.12。上图为该版模拟器画面，使用模拟数据。Home screen previews from 1.5.12 with simulated readings.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右侧大表看机油温度，左侧看冷却液温度，昼夜配色跟随车机。应用只在前台记录温度。

适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、市场和车机版本，切换标识不会增加信号。3.7 仍待实车反馈。

### 1.6.3 有哪些变化

**这是公开预览版。** 已通过模拟器测试和实车采集数据回放。新版本在原车上的安装、实际显示延迟和自动启动仍待验证。希望继续用已在 2.0t 上确认过油温显示的版本，可以保留 1.5.12。

- **油温和水温**　有些车机在温度回传时反复使用同一个时间戳。符合条件的油温读数最多保留 3.5 秒，期间不会补写曲线。对一种此前无法显示的水温信号，连续确认温度变化后可兼容显示。10 段同车数据回放中，相比 1.6.2，油温断显从 8 次减少到 3 次，剩余 3 次都遇到长时间停报。
- **本次行程**　两路温度各自显示本趟峰值和时间。没有正式峰值时，已确认的兼容峰值会单独标注，下屏接收时间与实际采样时间可能不同。切到后台或断联可能造成统计不完整。
- **温度轨迹**　曲线保留最近 60 分钟。「温变记录」可查看最近 8 次经连续读数确认的快速升降，仅供回顾趋势。
- **暖机记录**　正式暖机和兼容暖机分开保存，各最多保留 30 次。冷车时若起点双温都不超过 50°C，且后续满足确认条件，兼容暖机可从较早观测到的一组稳定读数计时。未确认的区间留空。80°C 仅用于比较暖机用时。

### 安装 1.6.3

1. 下载并解压 `Q50_Dash_1.6.3.zip`。阅读 `上车操作.txt`，将 `Q50V163.epk` 放入 FAT32 U 盘根目录，保留 `Q50USB.TXT`。盘里只留一份 Dash 安装包。无需另装记录器。GitHub 自动生成的 Source code 压缩包只有项目说明和预览图。
2. 停稳后挂 P 挡，拉好驻车制动并保持供电。等车机加载完成，将 U 盘插入 USB 数据口。
3. 下屏进入 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，选择 **Q50 Dash 1.6.3**。已有旧版选「更新」。如提示卸载、清空数据或签名冲突，请取消。安装期间不要拔盘或断电。
4. 打开 **本次行程**，核对左上角的 **1.6.3**。部分车机会保留旧快捷方式名称，以程序内版本为准。

### 信号和启动排查

- **温度一直是横杠**　停车后打开「本次行程 → 运行诊断」，查看两路回传和诊断码。反馈时请提供年款、发动机、市场和车机版本。请勿公开包含个人信息的诊断数据。
- **开机自动启动**　在「本次行程 → 应用设置」里查看开关。收到开机通知约 5 秒后开始检查。屏幕亮起且确认驻车或满足随车启动条件时，程序可尝试打开。休眠唤醒不一定有开机通知。未能自动打开时，停车后手动进入「应用设置 → 启动记录」查看最近三次记录。[旧版设置示意](startup.png)
- **机油压力**　仅在持续收到符合条件且有变化的正值时显示。单位未经确认时标为「原值」。没有读数不能判断油压是否正常。应用不提供低油压报警。

请停车后操作，以原车仪表和警告为准。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 反馈兼容性，照片请遮挡车牌、车架号等个人信息。

## English

The large dial on the right shows engine oil temperature. Coolant temperature is on the left. The display follows the head unit’s day/night mode and records readings while in the foreground.

**1.6.3 is a preview.** Testing covers an emulator and replay of recorded vehicle data. Installation, display latency and automatic startup on the car still need verification. Version 1.5.12 remains available with oil temperature confirmed on a 2014 Q50 2.0t.

- On supported units, oil temperature can remain visible for up to 3.5 seconds during a brief interruption. The app adds no samples during the gap. A previously unsupported coolant timestamp pattern can now be used after repeated changes are confirmed. In replay of ten recordings from one car, oil display interruptions fell from eight on 1.6.2 to three on 1.6.3.
- **本次行程 (Trip)** shows the peak and time for each temperature over the session. When a standard peak is unavailable, a confirmed fallback peak is labeled separately with the head unit's receipt time. Gaps in foreground operation may leave trips incomplete.
- **温度轨迹 (Temperature history)** shows up to 60 minutes of readings and the last eight confirmed rapid changes. Standard and compatibility warm-ups are stored separately, with up to 30 entries each. Once warming is confirmed, timing can start at an earlier observed pair of cold readings. Unconfirmed intervals stay blank. The 80°C mark is for timing comparisons.

### Install 1.6.3

The original dual-screen InTouch unit must support USB app installation. Signals vary by car, market and firmware. Selecting the 2.0t or 3.7 label does not add signals. The 3.7 still needs in-car verification. The app and the guide inside the ZIP are in Chinese.

1. Download **Q50_Dash_1.6.3.zip** from the table above. Extract it and put **Q50V163.epk** in the root of a FAT32 USB drive. Keep **Q50USB.TXT**. Use one Dash installer at a time. No separate recorder is required. The automatic Source code archives contain documentation and previews only.
2. Park, shift to P, apply the parking brake and keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Select **Q50 Dash 1.6.3** and choose **Update** for an existing installation. Cancel if asked to uninstall, erase data or resolve a signature conflict. Keep the drive connected until installation finishes.
4. Open **本次行程 (Trip)** and check for **1.6.3** at the top left. The shortcut may still show an older name.

### Troubleshooting

While parked, open **本次行程 → 运行诊断** for missing readings. For startup, check **本次行程 → 应用设置 → 开机自动启动**. Checks begin about five seconds after a boot notification. With the screen on, the app may request startup when parking is confirmed or when the vehicle meets the automatic departure conditions. Waking from sleep may not send a boot notification. **启动记录** shows recent startup attempts.

Oil pressure is experimental. **原值** means the unit is unconfirmed. A missing reading does not establish pressure status. The app provides no low-pressure alarm. Use the controls only when parked and follow the factory instruments and warnings. Please remove personal details from [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

## SHA-256 · 1.6.3

```text
343d40f36464b6bf16c7185500c1e61019833343ad5334e68e6a6aea7d2095b8  Q50_Dash_1.6.3.zip
021373076ad02e03237b231154429f0fb3b662f7977f97ea6f18ed24cc55b811  Q50V163.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
