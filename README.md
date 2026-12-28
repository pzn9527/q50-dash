# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏的机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original dual-screen Infiniti InTouch system. [English guide](#english)

**[下载 1.7.0 正式版 ZIP · Download 1.7.0](https://github.com/pzn9527/q50-dash/releases/download/v1.7.0/Q50_Dash_1.7.0.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v1.7.0)　[历史版本 · All releases](https://github.com/pzn9527/q50-dash/releases)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温表](day.png) | ![夜间双温表](night.png) |

*1.7.0 模拟器画面，使用模拟读数。Screenshots from 1.7.0 with simulated readings.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大表显示油温，左侧显示水温，配色跟随车机。下方只有两个入口。

- **本次行程**　查看两路温度的峰值和时间，进入运行诊断或应用设置。
- **温度轨迹**　回看最近 60 分钟的变化，比较相近起温下的暖机曲线。正式暖机与兼容暖机分开，各保留最近 30 次。80℃ 只用来比较暖机用时。

应用在前台记录。温度回传方式取决于车辆和车机，有些车机会重复使用相同时间戳。没有有效读数时显示 `--`，中断或切到后台可能使曲线留空。

### 1.7.0 的温度提醒

停车后选一次发动机。已保存的选择会沿用，切换机型只改变提醒，不会改变采集方式或增加信号。

| 发动机 | 机油偏高 / 过高 | 冷却液偏高 / 过高 |
| --- | --- | --- |
| 2.0t · M274 | 111 / 125 ℃ | 110 / 115 ℃ |
| 3.7L · VQ37VHR | 120 / 125 ℃ | 105 / 110 ℃ |
| 未选择或恢复默认 | 120 / 125 ℃ | 110 / 115 ℃ |

琥珀色表示偏高，红色表示过高。降温时，读数回落到对应门槛以下 2℃ 才解除该级提醒。红色警示时数字保持常亮，警示条和标记明暗交替。**这些数值是应用设定的提醒值，不能用来判断原厂报警、限扭或发动机损伤。请以原车仪表、警告和车辆手册为准。**

| 选择发动机 · Engine | 双温过高示例 · Red advisories |
| :---: | :---: |
| ![机型与两档温度提醒](engine.png) | ![双温红色警示示例](alerts.png) |

### 安装与首次使用

1. 适用于支持 USB 安装应用的原厂双屏 InTouch。下载上面的 **Q50_Dash_1.7.0.zip**，解压后将 `Q50V170.epk` 和 `Q50USB.TXT` 放进 FAT32 U 盘根目录，盘上只留一份 Dash 安装包。无需安装 RC132。GitHub 自动生成的 Source code 压缩包仅含说明和预览图。
2. 停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 1.7.0**。同签名旧版选更新。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
3. 手动打开一次，在「本次行程」核对 v1.7.0。旧快捷方式名称可能被车机缓存。停车信号确认后，首次进入 **本次行程 → 设置 · 选机型 → 选择发动机**。已选过的车进入 **本次行程 → 应用设置 → 发动机型号** 复核。
4. 设置页右上角时间和手机一致时可跳过校准。若有偏差，进「时间校准」输入手机下一分钟的四位时间，核对日期，到整分钟点「确认对时」。以后应用自动沿用偏差，原车时钟保持原样。断电后如时间异常请复核。版本下的日期是构建时间。

### 使用范围与反馈

**验证范围**　1.7.0 经过电脑测试、Android API 10 模拟器覆盖升级及 10 段既有 2.0t 实车数据回放。本版尚未装车验证。3.7L 的信号兼容性和提醒体验待车友反馈。早期 [1.5.12](https://github.com/pzn9527/q50-dash/releases/tag/v1.5.12) 曾在一台 2014 款 2.0t 上确认油温显示。

- 随车启动取决于车机开机通知和启动条件。休眠唤醒可能不会触发。停车后可在「本次行程 → 应用设置 → 启动记录」排查。
- 若一直没有读数，停车后进入「本次行程 → 运行诊断」。机油压力需满足独立信号条件，单位未确认时标为「原值」。应用不提供低油压报警。
- 请只在停车时操作。欢迎通过 [Issues](https://github.com/pzn9527/q50-dash/issues) 反馈年款、机型、地区和车机版本。请勿公开含个人信息的诊断记录。

## English

**[Download the 1.7.0 installer](https://github.com/pzn9527/q50-dash/releases/download/v1.7.0/Q50_Dash_1.7.0.zip)** for original dual-screen InTouch units that support USB app installation. The interface is in Simplified Chinese. The right dial shows oil temperature and the left readout shows coolant. Trip peaks, a 60-minute trace and warm-up comparisons are available. Logging requires the app to be in the foreground.

1. Extract the ZIP. Copy `Q50V170.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep only one Dash installer. No recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen, choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if available. Cancel if asked to uninstall or erase data, or if the signatures conflict. Keep the USB drive connected until installation finishes.
3. Open **本次行程 (Trip)** and verify v1.7.0. While parked, use **设置 · 选机型 → 选择发动机** to choose your engine or **应用设置 → 发动机型号** to check a saved choice. Clock calibration is optional and only affects the app. See the bilingual guide in the ZIP.
4. The table above lists amber and red triggers in °C, oil first and coolant second. Each level clears 2°C below its trigger. These are app advisories. Follow the factory instruments, warnings and owner's manual. Use the controls only when parked.

Tested on the desktop, on an Android API 10 emulator and with ten previously recorded 2.0t sessions. In-car testing of 1.7.0 and 3.7L compatibility are pending. Boot notifications and available readings vary by vehicle and head unit. Missing readings show `--`. Please remove personal details from [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

## SHA-256 · 1.7.0

```text
d481ff07b5056f1b0ffe9b6b00ffd8b982f5208c3ea552c397ac4b620551bde8  Q50_Dash_1.7.0.zip
acb6caf231f3f643add1dc67435a39b1cff590db7d5bf87842913c57cbf166df  Q50V170.epk
```

独立车友项目 · 仅发布安装包、说明和预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
