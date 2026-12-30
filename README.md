# Q50 Dash 2.0.0 · 英菲尼迪 Q50 双温仪表

英菲尼迪 Q50（V37）原厂 InTouch 下屏机油温度与冷却液温度表 · **PZN**  
Oil and coolant temperatures on the original Infiniti Q50 dual-screen InTouch system. [English guide](#english)

**[下载正式版 ZIP · Download Q50_Dash_2.0.0.zip](https://github.com/pzn9527/q50-dash/releases/download/v2.0.0/Q50_Dash_2.0.0.zip)**　[发布说明 · Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v2.0.0)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![经典绿日间双温表](day.png) | ![经典绿夜间双温表](night.png) |

*图中为 2.0.0 模拟器画面，读数仅作演示。All screenshots use simulated readings.*

水温上来以后，机油还要多久才热？我为自己的 2014 款进口 Q50 2.0t 做了这块表。右侧大数字看油温，左侧看水温。首页的标轴 Q50 用七十年代双色网点版画表现，昼夜配色跟随车机。

**验证范围**　2.0.0 已在 Android 2.3.3 模拟器中从 1.9.8 覆盖升级，完成 27 组测试。回放 10 段 2.0t 实车记录时，48,153 个采样点与 1.9.8 的回放输出一致。2.0.0 尚未实车验证。此前的 1.9.1 在我的 2014 款进口 Q50 2.0t 舒适版（M274）上验证过。3.7L 和其他车机仍需单独验证。

## 2.0.0 更新

- **首页**　去掉测试版的风洞光效，保留标轴 Q50 版画和三色尾影。水温刻度与车头之间留出间隔，车身比例不变。
- **外观**　停车后打开「行程回顾 → 外观」。点一张图固定主题，或选「全部轮换」让六款主题每轮各出现一次。选中后会停留在外观页，点左下角「温度表」返回。左上角赛道独立轮换，同一趟切换昼夜保留当前底图和赛道。
- **操作响应**　缩略图在后台加载。连续选图时只在离开外观页后加载最后选定的完整底图。车机弹窗打断触摸时，松手不会继续执行上一次点击。停车信号短暂丢失时，外观页保持打开。
- **双温与记录**　延续原有温度采集、告警和暖机记录逻辑，无需另装采集程序。

## 安装与更新

1. 先确认原厂下屏有「通过 USB 安装应用程序」。下载上面的 **Q50_Dash_2.0.0.zip** 并解压。将 `Q50V200.epk` 和 `Q50USB.TXT` 放到 FAT32 U 盘根目录，只留一份 Dash 安装包。无需另装采集程序。GitHub 自动生成的 Source code 压缩包只含说明和预览图。
2. 停稳挂 P 挡，启用驻车制动并保持供电稳定。车机加载完成后插入 U 盘，下屏选择 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序 → Q50 Dash 2.0.0**。
3. 同签名旧版请选择「更新」。若提示卸载、清除数据或签名冲突，请取消。安装完成前不要拔盘或断电。
4. 手动打开一次，进入 **行程回顾 → 设置** 核对 **2.0.0 / PZN** 和发动机型号。车机可能缓存旧图标名称。若应用时间与手机不同，可在「时间校准」对时，原车时钟保持原样。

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

**[Download the 2.0.0 installer](https://github.com/pzn9527/q50-dash/releases/download/v2.0.0/Q50_Dash_2.0.0.zip)** for factory dual-screen InTouch units that support USB app installation. The app interface is in Simplified Chinese. The ZIP includes a bilingual guide.

1. Extract the ZIP. Copy `Q50V200.epk` and `Q50USB.TXT` to the root of a FAT32 USB drive. Keep one Dash installer. No separate recorder is required.
2. Park in P, apply the parking brake and maintain stable power. On the lower screen choose **MENU → App Garage → App Garage Settings → Install Apps from USB**. Update in place if offered. Cancel on a signature conflict or a request to uninstall or erase data. Leave the drive connected until installation finishes.
3. Open **行程回顾 → 设置** (Trip Review → Settings) to check the version and engine. Clock correction is optional and affects the app only.
4. Trip Review shows current and previous peaks. **温度轨迹** (Temperature History) shows up to an hour of data and compares warm-ups with similar starting temperatures. Logging requires the app to be in the foreground. Missing signals show `--`. The track marker is based on trip distance. The same background and circuit stay in place when day and night modes switch.

The table above lists the app's amber and red thresholds in °C for oil and coolant, respectively. Always follow the factory instruments, warnings and owner's manual. Use the controls only while parked.

**Themes**　While parked, open 行程回顾 → 外观 (Trip Review → Appearance). Tap a preview to keep it or tap 全部轮换 to shuffle all six without repeats. The eight circuits shuffle independently. Fixed Green and Graphite selections carry over. New installations and former Showa rotation users get all six by default.

**Changes in 2.0.0**　The dashboard retains the three-colour print behind the car and omits the experimental airflow overlay. The theme picker loads thumbnails in the background, defers the full image until you leave, and cancels interrupted touches. Use 行程回顾 → 设置 → 运行状态 for the QR summary.

**Testing**　An in-place upgrade from 1.9.8 and 27 test groups passed in an Android 2.3.3 emulator. Replaying ten 2.0t recordings produced the same output as 1.9.8 across 48,153 samples. Version 2.0.0 is awaiting in-car verification. Version 1.9.1 was tested in one 2014 Q50 2.0t (M274). Compatibility with the 3.7L model and other head units remains unverified. Remove personal details from [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

## SHA-256 · 2.0.0

```text
40e404de7636d9817dc320cc36bf1c9be2ecadcc060fef6cf1f91f17025dc23a  Q50_Dash_2.0.0.zip
a995ab66c744ba30957486a5b0fe70836d2edb959f5b82559a5e287fecf4ba5b  Q50V200.epk
```

独立车友项目 · 仅公开安装包、说明和预览图 · 源码暂未公开  
Independent owner project by **PZN**. Application source remains private.
