# Q50 Dash 1.9.8 · 六款主题与双温仪表

英菲尼迪 Q50（V37）原厂 InTouch 下屏机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

**[下载正式版 ZIP · Download Q50_Dash_1.9.8.zip](https://github.com/pzn9527/q50-dash/releases/download/v1.9.8/Q50_Dash_1.9.8.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v1.9.8)　[历史版本 · All releases](https://github.com/pzn9527/q50-dash/releases)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![经典绿日间双温表](day.png) | ![经典绿夜间双温表](night.png) |

*图中为 1.9.8 模拟器画面，读数仅作演示。All screenshots use simulated readings.*

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大数字看油温，左侧看水温。首页的标轴 Q50 用七十年代双色网点版画表现，昼夜配色跟随车机。

**验证范围**　1.9.8 已通过电脑测试、Android 2.3.3 模拟器从 1.9.1 覆盖升级，以及 10 段既有 2.0t 实车记录回放。1.9.8 尚待装车验证。此前的 [1.9.1](https://github.com/pzn9527/q50-dash/releases/tag/v1.9.1) 已在我的 2014 款进口 Q50 2.0t 舒适版（M274）原厂双屏 InTouch 上验证。3.7L 和其他车机的兼容性仍待确认。

## 1.9.8 更新

- **点图固定，或全部轮换**　停车后进入「行程回顾 → 外观」，点选经典绿、石墨山道、富士纸本、朱红方格、耐力夜赛或浅蓝橙弯即可固定。点「全部轮换」则从当前图开始，每六张随机轮换一轮。之前固定的经典绿或石墨会保留。新安装和之前选「昭和赛车」的默认全部轮换。
- **左上角赛道独立轮换**　应用重新启动或识别到新行程时，主题与赛道各自抽取。固定主题后赛道继续轮换。同一趟切换昼夜时保持原图。水温改用较细的数字和分段刻度，与大号油温读数区分。
- **信号恢复与行程记录**　修复快速切回应用后又休眠时可能出现的双温恢复延迟。改进行程与暖机记录的后台保存，补记两次刷新间短暂达到 80°C 的有效读数。总里程仅有起始值后断报时，有连续有效车速才会改用估算。

## 安装与更新

1. 先确认原厂下屏有「通过 USB 安装应用程序」。下载上面的 **Q50_Dash_1.9.8.zip** 并解压。将 `Q50V198.epk` 和 `Q50USB.TXT` 放到 FAT32 U 盘根目录，只留一份 Dash 安装包。无需另装采集程序。GitHub 自动生成的 Source code 压缩包只含说明和预览图。
2. 停稳挂 P 挡，启用驻车制动并保持供电稳定。车机加载完成后插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 1.9.8**。
3. 同签名旧版请选择「更新」。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
4. 手动打开一次，进入 **行程回顾 → 设置** 核对 **1.9.8 / PZN** 和发动机型号。车机可能缓存旧图标名称。若应用时间与手机不同，可在「时间校准」对时，原车时钟保持原样。

## 两个入口

- **行程回顾**　查看本次和上次行程的双温峰值及时间。估算的行程数据只覆盖应用实际收到的有效信号。
- **温度轨迹**　回看最近 60 分钟，按日期翻阅暖机记录，与计时方式相同、起始油温和水温各相差不超过 5°C 的历史样本对比。实线为当前查看的记录，虚线为历史样本。80°C 仅用于统计暖机用时。

油温表采用 200° 圆弧，80°C 在正上方，每小格 2°C。水温条每格 5°C，从左向右点亮。两表刻度为 20–140°C，超出刻度时数字继续显示读数。左上角八条赛道随机轮换，标记按行程里程显示虚拟进度，无需 GPS。

| 首页外观 · Themes | 双温警示示例 · Temperature warnings |
| :---: | :---: |
| ![六张可固定的主题和全部轮换按钮](appearance.png) | ![机油与冷却液过高的模拟画面](alerts.png) |

## 温度提醒

| 发动机 | 机油偏高 / 过高 | 冷却液偏高 / 过高 |
| --- | --- | --- |
| 2.0t · M274 | 111 / 125°C | 110 / 115°C |
| 3.7L · VQ37VHR | 120 / 125°C | 105 / 110°C |
| 未选择或默认 | 120 / 125°C | 110 / 115°C |

选择机型只调整提醒值。琥珀色表示偏高，红色表示过高。**以上为应用设定，不能据此判断车辆的原厂报警条件或发动机损伤。请以原车仪表、警告和随车手册为准，只在停车时操作。**

## 信号与反馈

应用在前台记录。缺少有效值时相应读数显示 `--`，指针消失。切到后台或回传中断可能使曲线留空。「按接收时间」表示使用车机收到读数的时间。自动启动取决于车机开机通知与启动条件。

持续缺少读数时，停车后进入 **行程回顾 → 设置 → 运行状态** 查看摘要或拍摄二维码。本版无需外部存储权限。车机日期跳变后，请先检查原车日期，再进行应用时间校准。需要反馈时可在 [Issues](https://github.com/pzn9527/q50-dash/issues) 写明年款、发动机、地区、车机版本和现象，请勿公开含个人信息的完整诊断记录。

## English

**[Download the 1.9.8 installer](https://github.com/pzn9527/q50-dash/releases/download/v1.9.8/Q50_Dash_1.9.8.zip)** for factory dual-screen InTouch units that support USB app installation. The app interface is in Simplified Chinese. The ZIP includes a bilingual guide.

1. Extract the ZIP. Copy `Q50V198.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep one Dash installer. No separate recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if offered. Cancel on a signature conflict or a request to uninstall or erase data. Leave the drive connected until installation finishes.
3. Open **行程回顾 → 设置** (Trip Review → Settings) to check the version and engine. Clock correction is optional and affects the app only.
4. Trip Review shows current and previous peaks. **温度轨迹** (Temperature History) shows up to an hour of data and compares warm-ups with similar starting temperatures. Logging requires the app to be in the foreground. Missing signals show `--`. The track marker is based on trip distance. The same background and circuit stay in place when day and night modes switch.

The table above lists the app's amber and red thresholds in °C for oil and coolant, respectively. Always follow the factory instruments, warnings and owner's manual. Use the controls only while parked.

**Themes**　While parked, open 行程回顾 → 外观 (Trip Review → Appearance). Tap a preview to keep it or tap 全部轮换 to shuffle all six without repeats. The eight circuits shuffle independently. Fixed Green and Graphite selections carry over. New installations and former Showa rotation users get all six by default.

**Reliability**　This release improves recovery after sleep, warm-up timing and background saves. Use 行程回顾 → 设置 → 运行状态 for the QR summary. The app no longer requests external storage access.

**Testing**　Version 1.9.8 passed an in-place upgrade from 1.9.1 on an Android 2.3.3 emulator and replay of ten recorded 2.0t sessions. In-car testing of 1.9.8 is pending. Version 1.9.1 was verified in one 2014 Infiniti Q50 2.0t (M274) with factory InTouch. Compatibility with the 3.7L model and other head units remains unverified. Please remove personal details from [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

## SHA-256 · 1.9.8

```text
3f1036fcd3038337fb7bdad94472fc17ffa7b087e2d73a02baab842cb26e1363  Q50_Dash_1.9.8.zip
8cef3432fcc17bd274060f17393f86b1cd667eb525038e1453e1690631d9cb1a  Q50V198.epk
```

独立车友项目 · 仅公开安装包、说明和预览图 · 源码暂未公开  
Independent owner project by **PZN**. Application source remains private.
