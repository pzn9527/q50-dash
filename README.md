# Q50 Dash 2.0.23 · 英菲尼迪 Q50 双温仪表

英菲尼迪 Q50（V37）原厂 InTouch 下屏机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

**[下载正式版 ZIP · Download Q50_Dash_2.0.23.zip](https://github.com/pzn9527/q50-dash/releases/download/v2.0.23/Q50_Dash_2.0.23.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v2.0.23)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![东海道快线日间双温表](day.png) | ![发射前夜夜间双温表](night.png) |

*配图来自 2.0.23 模拟器，温度和赛道进度均为模拟数据。Screenshots show simulated readings in version 2.0.23.*

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大数字看油温，左侧看水温。首页的标轴 Q50 用七十年代双色网点版画表现，昼夜配色跟随车机。

## 2.0.23 更新

- 修复部分车机长时间开机后油温可能消失的问题，避免把短时间内的重复读数误判为高温确认。
- 唤醒后清除过期读数，修正暖机峰值和计时遗漏，以及校时后可能重复启动的问题。
- 改进运行摘要写入失败后的重试和恢复，修复首页外观选择页的提醒遮挡。六组日夜版画和提醒阈值保持不变。

## 双温仪表与外观

- **一眼看双温**　左侧荧光窗把冷却液温度、单位和刻度放在一起，右侧圆表保留大号机油温度。两表刻度均为 20–140°C。读数超出刻度时，指示停在端点，数字继续显示有效值。
- **昼夜自动切换**　点右下齿轮 → 首页外观。六张卡片左侧是日景，右侧是夜景。点任一侧即可固定整组，点「温度表」返回。
- **十二幅版画**　「东海道快线」补上高架桥，「发射前夜」的探照灯从车尾上方照亮夜空，「东京夜讯」让东京塔落在表盘右侧。经典绿与车身扫描合并为「经典光幕」。机械透视只作视觉示意，双温有效且没有温度提醒时才播放。
- **温度提醒**　偏高时显示常亮提示条，过高时红色标题明暗交替，数字保持常亮。水温进入提醒状态后，荧光窗切换为大号读数。

| 首页外观 · Theme pairs | 东京夜讯 · Tokyo at night |
| :---: | :---: |
| ![日夜组合选择](appearance.png) | ![东京塔与城市灯火](night-themes.png) |
| **经典光幕 · Scan** | **水温提醒 · Coolant warning** |
| ![车身扫描示意](scan20.png) | ![模拟冷却液温度过高](alerts.png) |

选「自动轮换」后，日间六幅、夜间六幅各自随机抽取，抽完一轮再开始下一轮。同一趟进出地库会回到本趟已选画面。左上角八条赛道独立轮换，标记随可用行程里程变化。

**验证范围**　在 Android 2.3.3 模拟器中从 2.0.22 覆盖升级至 2.0.23，完成六组外观、昼夜切换和温度提醒测试。2.0.23 尚待实车验证，3.7L 双温信号与其他车机的兼容性待确认。

## 安装与更新

1. 先确认原厂下屏有「通过 USB 安装应用程序」。下载上面的 **Q50_Dash_2.0.23.zip** 并解压。将 `Q50V2023.epk` 和 `Q50USB.TXT` 放到 FAT32 U 盘根目录，只留一份 Dash 安装包。无需另装采集程序。GitHub 自动生成的 Source code 压缩包只含说明和预览图。
2. 停稳挂 P 挡，启用驻车制动并保持供电稳定。车机加载完成后插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 2.0.23**。
3. 同签名旧版请选择「更新」。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
4. 手动打开一次，点右下角齿轮进入 **仪表设置**，核对 **2.0.23 / PZN**、发动机型号和「开机补启动」。车机可能缓存旧图标名称。若应用时间与手机不同，可在「时间校准」对时，原车时钟保持原样。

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

**运行摘要**　车机日期正常时按最近 30 天管理，摘要归档最多 600 份、48 MiB。旧版明细文件保留，新版不再读写。突然断电可能丢失上次保存后的摘要。

持续缺少读数时，停车后点 **右下角齿轮 → 运行状态** 查看摘要或拍摄二维码。可在 [Issues](https://github.com/pzn9527/q50-dash/issues) 写明年款、发动机、地区、车机版本和现象。请勿公开含个人信息的诊断记录。

## English

**[Download the 2.0.23 installer](https://github.com/pzn9527/q50-dash/releases/download/v2.0.23/Q50_Dash_2.0.23.zip)** for factory dual-screen InTouch units that support USB app installation. The app interface is in Simplified Chinese. The ZIP includes a bilingual guide.

Version 2.0.23 fixes missing oil readings after extended uptime and false alerts from rapid duplicate samples. It improves wake recovery, warm-up history and log recovery, and keeps warnings clear of the theme controls.

1. Extract the ZIP. Copy `Q50V2023.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep one Dash installer. No separate recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if offered. Cancel on a signature conflict or a request to uninstall or erase data. Leave the drive connected until installation finishes.
3. Open the bottom-right gear and check **2.0.23 / PZN** and the engine type. Choose M274 for the 2.0t or VQ37 for the 3.7L. Clock correction is optional and affects the app only.

**Using the gauges**　The large round dial shows oil temperature. The compact green display on the left shows coolant temperature and its scale. Both scales span 20–140°C. Valid readings outside that range still appear as digits. The table above lists the app's temperature thresholds in °C. Always follow the factory instruments, warnings and owner's manual. Use the controls only while parked.

**History**　Tap 温度轨迹 in the lower left for up to two hours of live history. Gaps indicate missing samples. Dashed segments use reception time. Live history is held in memory and clears when the process exits. Open 暖机记录 for saved first-hour warm-up curves and comparisons. The 80°C mark is a timing reference.

**Appearance**　Open the gear → 首页外观. Tap either side of a card to fix one of six day and night pairs. Tap 自动轮换 to shuffle six daytime and six night prints independently. The app follows the head unit’s day and night mode. Eight circuits rotate separately. The night scan is an illustration.

**Startup**　Check the 开机补启动 switch in Settings. The app now checks that the window actually received focus. Closing the app cancels the pending launch for that boot. The system may not send a boot notification after sleep. While parked, open 运行状态 → 高级工具 → 启动记录 to review the last three boot notifications. Three consecutive unconfirmed attempts can disable the fallback.

**Diagnostics**　Scheduled detailed recording has been removed. The app saves local session summaries on entry, once per minute in the foreground and again on pause. Open 运行状态 → 摘要二维码 to share a summary. Temperature sampling, chart and warm-up recording rates are unchanged. A sudden loss of power may discard the last unsaved interval.

**Testing**　An in-place upgrade from 2.0.22 to 2.0.23 passed on an Android 2.3.3 emulator. In-car verification of 2.0.23 and compatibility with the 3.7L remain pending.

## 文件校验 · SHA-256

```text
b0907113fe194e314382735854e26c5d50e117fa13fae54497243076010e580d  Q50_Dash_2.0.23.zip
ff41e1f1ee369ad89fb266f6f71d62dee18a2be4ca08342e5eafb83332aeba73  Q50V2023.epk
```
