# Q50 Dash 2.0.5 · 英菲尼迪 Q50 双温仪表

英菲尼迪 Q50（V37）原厂 InTouch 下屏机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

**[下载正式版 ZIP · Download Q50_Dash_2.0.5.zip](https://github.com/pzn9527/q50-dash/releases/download/v2.0.5/Q50_Dash_2.0.5.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v2.0.5)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![经典绿日间双温表](day.png) | ![经典绿夜间双温表](night.png) |

*图中为 2.0.5 模拟器画面，读数仅作演示。All screenshots use simulated readings.*

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大数字看油温，左侧看水温。首页的标轴 Q50 用七十年代双色网点版画表现，昼夜配色跟随车机。

## 从 2.0.0 升级后

- **看双温**　油壶温度计 **OIL-TEMP** 表示机油温度，水波温度计 **W-TEMP** 表示冷却液温度。夜间正常油温用琥珀色，水温用浅蓝色。偏高或过高时会出现中文提示。水温斜条每格 5°C。表盘刻度止于 140°C，超出刻度后仍显示通过校验的数字。
- **左下角 · 温度轨迹**　曲线按观测时长自动缩放，超过一小时后依次扩至 75、90、105、120 分钟，再滚动显示最近两小时。两路各自从首次有效采样开始，缺测留空。虚线表示按接收时间记录的片段。
- **暖机记录**　在「温度轨迹 → 暖机记录」查看冷启动首小时的曲线、达到 80°C 的用时、峰值和日期。「历史对比」可以比较起始温度相近的记录。80°C 仅用于计时。
- **右下角 · 齿轮**　原「行程回顾」已移除。直接点齿轮进入「仪表设置」，可以选择发动机、校准时间、切换外观、查看运行状态。
- **首页外观**　点一张图固定主题，或选「全部轮换」随机切换六款底图。八条赛道独立轮换，标记随可用行程里程变化。2.0.5 恢复了五组双辐轮圈，加厚了胎壁，并调整了轮拱间隙。

| 温度轨迹 · History | 仪表设置 · Settings |
| :---: | :---: |
| ![两路温度轨迹](trend.png) | ![仪表设置与版本](settings.png) |
| **首页外观 · Themes** | **双温警示 · Warnings** |
| ![六款底图](appearance.png) | ![双温过高演示](alerts.png) |

**验证范围**　2.0.5 已在 Android 2.3.3 模拟器中从 2.0.4 覆盖升级。回放 10 段 2.0t 实车记录，48,153 个采样点的输出与 2.0.4 一致。2.0.5 尚未实车验证，3.7L 和其他车机的实际兼容性待确认。

## 安装与更新

1. 先确认原厂下屏有「通过 USB 安装应用程序」。下载上面的 **Q50_Dash_2.0.5.zip** 并解压。将 `Q50V205.epk` 和 `Q50USB.TXT` 放到 FAT32 U 盘根目录，只留一份 Dash 安装包。无需另装采集程序。GitHub 自动生成的 Source code 压缩包只含说明和预览图。
2. 停稳挂 P 挡，启用驻车制动并保持供电稳定。车机加载完成后插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 2.0.5**。
3. 同签名旧版请选择「更新」。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
4. 手动打开一次，点右下角齿轮进入 **仪表设置**， 核对 **2.0.5 / PZN** 和发动机型号。车机可能缓存旧图标名称。若应用时间与手机不同，可在「时间校准」对时，原车时钟保持原样。

## 温度提醒

| 发动机 | 机油偏高 / 过高 | 冷却液偏高 / 过高 |
| --- | --- | --- |
| 2.0t · M274 | 111 / 125°C | 110 / 115°C |
| 3.7L · VQ37VHR | 120 / 125°C | 105 / 110°C |
| 未选择或默认 | 120 / 125°C | 110 / 115°C |

选择机型只调整提醒值。请结合中文提示判断提醒级别，夜间油温数字在正常范围内也会显示琥珀色。**以上为应用设定，不能据此判断车辆的原厂报警条件或发动机损伤。请以原车仪表、警告和随车手册为准，只在停车时操作。**

## 信号与反馈

缺少有效值时显示 `--`。实时轨迹保存在内存中，切到后台可能中断记录，进程退出后会清除实时轨迹。两路均无有效样本达 10 分钟后恢复会另起一段。开机补启动依赖车机的开机通知，不能保证每次唤醒都自动打开。

持续缺少读数时，停车后点 **右下角齿轮 → 运行状态** 查看摘要或拍摄二维码。可在 [Issues](https://github.com/pzn9527/q50-dash/issues) 写明年款、发动机、地区、车机版本和现象。请勿公开含个人信息的诊断记录。

## English

**[Download the 2.0.5 installer](https://github.com/pzn9527/q50-dash/releases/download/v2.0.5/Q50_Dash_2.0.5.zip)** for factory dual-screen InTouch units that support USB app installation. The app interface is in Simplified Chinese. The ZIP includes a bilingual guide.

1. Extract the ZIP. Copy `Q50V205.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep one Dash installer. No separate recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if offered. Cancel on a signature conflict or a request to uninstall or erase data. Leave the drive connected until installation finishes.
3. Open the bottom-right gear and check **2.0.5 / PZN** and the engine type. Choose M274 for the 2.0t or VQ37 for the 3.7L. Clock correction is optional and affects the app only.

**Using the gauges**　OIL-TEMP shows engine oil temperature. W-TEMP shows coolant temperature. At night, normal oil readings are amber and coolant readings are light blue. Watch for the warning text. The scale ends at 140°C, but valid readings above the scale still appear as digits. The table above lists the app's temperature thresholds in °C. Always follow the factory instruments, warnings and owner's manual. Use the controls only while parked.

**History**　Tap 温度轨迹 in the lower left for up to two hours of live history. Gaps indicate missing samples. Dashed segments use reception time. Live history is held in memory and clears when the process exits. Open 暖机记录 for saved first-hour warm-up curves and comparisons. The 80°C mark is a timing reference.

**Settings**　The gear replaces the former Trip Review route. Open 首页外观 to fix one of six themes or shuffle them all. Eight circuits shuffle separately. Open 运行状态 for a diagnostic summary. Automatic launch depends on the head unit's startup notifications.

**Testing**　Upgraded from 2.0.4 in an Android 2.3.3 emulator. Replay output matched 2.0.4 across 48,153 samples from ten 2.0t recordings. Version 2.0.5 has not yet been tested in a car. Compatibility with the 3.7L and other head units remains unconfirmed.

## 文件校验 · SHA-256

```text
ffce913783d3546fc81fdad309a376a427988dd01d411b98693f97a13e09c2a0  Q50_Dash_2.0.5.zip
a7911798889fa1e8e584dd260c973b9591008047dc7017ac6893d6b26902ab64  Q50V205.epk
```
