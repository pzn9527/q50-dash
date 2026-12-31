# Q50 Dash 2.0.8 · 英菲尼迪 Q50 双温仪表

英菲尼迪 Q50（V37）原厂 InTouch 下屏机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

**[下载正式版 ZIP · Download Q50_Dash_2.0.8.zip](https://github.com/pzn9527/q50-dash/releases/download/v2.0.8/Q50_Dash_2.0.8.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v2.0.8)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![富士纸本日间双温表](day.png) | ![全车光幕夜间双温表](night.png) |

*图中为 2.0.8 模拟器画面，读数仅作演示。All screenshots use simulated readings.*

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大数字看油温，左侧看水温。首页的标轴 Q50 用七十年代双色网点版画表现，昼夜配色跟随车机。

## 2.0.8 有什么变化

- **昼夜分开选图**　右下齿轮 → 首页外观。日间可选富士纸本、朱红方格、浅蓝橙弯和盐海。夜间可选经典绿、石墨山道、耐力夜赛和全车光幕。点图固定，或点下方「日间轮换」「夜间轮换」分别轮换。八条赛道独立轮换，标记随可用行程里程变化。光幕中的机械结构仅作视觉示意。
- **双温读数**　右侧 OIL-TEMP 是机油温度，左侧 W-TEMP 是冷却液温度。正常水温日间深蓝、夜间浅灰绿，图标、数字、实心刻度和光标同色。夜间油温保留琥珀金。温度偏高或过高时优先显示警示。油温表刻度止于 140°C，超出刻度后仍显示通过校验的数字。
- **开机补启动**　兼容另一组车速和挡位时间标记。重试时保留连续回传，短暂失去焦点后可以继续累计有效显示时间。原厂车机自行打开和应用补启动都可能显示仪表。

| 日间外观 · Day themes | 夜间外观 · Night themes |
| :---: | :---: |
| ![四张日间版画](appearance.png) | ![四张夜间版画](night-themes.png) |
| **仪表设置 · Settings** | **水温警示示例 · Coolant warning** |
| ![设置与补启动开关](settings.png) | ![模拟冷却液温度过高](alerts.png) |

**验证范围**　已在 Android 2.3.3 模拟器从 2.0.7 覆盖升级。回放十段 2.0t 车速和挡位记录时，九段发起显示请求，一段只有 1.85 秒，未达到确认条件。回放只能检验程序的判断，无法推算实车启动率。2.0.8 尚待装车验证，3.7L 及其他车机的兼容性待确认。

## 安装与更新

1. 先确认原厂下屏有「通过 USB 安装应用程序」。下载上面的 **Q50_Dash_2.0.8.zip** 并解压。将 `Q50V208.epk` 和 `Q50USB.TXT` 放到 FAT32 U 盘根目录，只留一份 Dash 安装包。无需另装采集程序。GitHub 自动生成的 Source code 压缩包只含说明和预览图。
2. 停稳挂 P 挡，启用驻车制动并保持供电稳定。车机加载完成后插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 2.0.8**。
3. 同签名旧版请选择「更新」。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
4. 手动打开一次，点右下角齿轮进入 **仪表设置**，核对 **2.0.8 / PZN**、发动机型号和「开机补启动」。车机可能缓存旧图标名称。若应用时间与手机不同，可在「时间校准」对时，原车时钟保持原样。

## 温度提醒

| 发动机 | 机油偏高 / 过高 | 冷却液偏高 / 过高 |
| --- | --- | --- |
| 2.0t · M274 | 111 / 125°C | 110 / 115°C |
| 3.7L · VQ37VHR | 120 / 125°C | 105 / 110°C |
| 未选择或默认 | 120 / 125°C | 110 / 115°C |

选择机型只调整提醒值。请结合中文提示判断提醒级别，夜间油温数字在正常范围内也会显示琥珀色。**以上为应用设定，不能据此判断车辆的原厂报警条件或发动机损伤。请以原车仪表、警告和随车手册为准，只在停车时操作。**

## 温度轨迹与暖机

点左下角「温度轨迹」查看曲线。超过一小时后，时间轴依次扩至 75、90、105、120 分钟，再滚动显示最近两小时。两路各自从首次有效采样开始，缺测留空。虚线表示按接收时间记录的片段。「暖机记录」保留冷启动首小时曲线、达到 80°C 的用时、峰值和日期。「历史对比」可以比较起始温度相近的记录。80°C 仅用于计时。

## 信号与反馈

缺少有效值时显示 `--`。实时轨迹保存在内存中，切到后台可能中断记录，进程退出后会清除实时轨迹。两路均无有效样本达 10 分钟后恢复会另起一段。

**偶尔没有自动打开时**，停车后点 **齿轮 → 运行状态 → 高级工具 → 启动记录**。此处按车机系统原时显示最近三次开机通知。收到通知约 5 秒后开始检查，最多观察至通知后 330 秒，条件满足时申请显示一次。休眠唤醒可能没有开机通知。连续三次请求未确认显示会保护性停用，请先检查记录和开关。

持续缺少读数时，停车后点 **右下角齿轮 → 运行状态** 查看摘要或拍摄二维码。可在 [Issues](https://github.com/pzn9527/q50-dash/issues) 写明年款、发动机、地区、车机版本和现象。请勿公开含个人信息的诊断记录。

## English

**[Download the 2.0.8 installer](https://github.com/pzn9527/q50-dash/releases/download/v2.0.8/Q50_Dash_2.0.8.zip)** for factory dual-screen InTouch units that support USB app installation. The app interface is in Simplified Chinese. The ZIP includes a bilingual guide.

1. Extract the ZIP. Copy `Q50V208.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep one Dash installer. No separate recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if offered. Cancel on a signature conflict or a request to uninstall or erase data. Leave the drive connected until installation finishes.
3. Open the bottom-right gear and check **2.0.8 / PZN** and the engine type. Choose M274 for the 2.0t or VQ37 for the 3.7L. Clock correction is optional and affects the app only.

**Using the gauges**　OIL-TEMP shows engine oil temperature. W-TEMP shows coolant temperature. At night, normal oil readings are amber and coolant readings are pale grey-green. Watch for the warning text. The scale ends at 140°C, but valid readings above the scale still appear as digits. The table above lists the app's temperature thresholds in °C. Always follow the factory instruments, warnings and owner's manual. Use the controls only while parked.

**History**　Tap 温度轨迹 in the lower left for up to two hours of live history. Gaps indicate missing samples. Dashed segments use reception time. Live history is held in memory and clears when the process exits. Open 暖机记录 for saved first-hour warm-up curves and comparisons. The 80°C mark is a timing reference.

**Appearance**　Open the gear → 首页外观. Choose one of four daytime designs and one of four night designs, or shuffle each group independently. Eight circuits rotate separately. The night scan illustrates the vehicle's internal layout.

**Startup**　Check the 开机补启动 switch in Settings. The fallback recognizes an additional pair of vehicle timestamps and keeps valid incoming signals across retries. The system may not send a boot notification after sleep. While parked, open 运行状态 → 高级工具 → 启动记录 to review the last three boot notifications. Three consecutive unconfirmed attempts can disable the fallback.

**Testing**　Upgraded from 2.0.7 in an Android 2.3.3 emulator. Nine of ten recorded 2.0t signal sequences triggered a display request. One was too short to confirm. These results do not measure the in-car startup rate. Version 2.0.8 has not yet been tested in a car. Compatibility with the 3.7L and other head units remains unconfirmed.

## 文件校验 · SHA-256

```text
5c2fa1433b72453e254beac0adb8476632f4b54a7e0d3cbf76d3a5d14ff05a59  Q50_Dash_2.0.8.zip
29126e634c4bf59a158063307d4a307b4f6205f504d5ba384fd6455d85cf1ddc  Q50V208.epk
```
