# Q50 Dash

英菲尼迪 Q50（V37）原厂 InTouch 下屏油温水温表 · **PZN**  
A retro-style oil and coolant temperature display for the original Infiniti Q50 dual-screen system.

**[下载 Q50 Dash 1.4.8 · Download ZIP](https://github.com/pzn9527/q50-dash/releases/download/v1.4.8/Q50_Dash_1.4.8.zip)**　·　[版本说明 / Release notes](https://github.com/pzn9527/q50-dash/releases/tag/v1.4.8)　·　[English](#english)

| 日间 · Day | 夜间 · Night |
| :---: | :---: |
| ![日间双温主屏，油压无有效信号时隐藏](day.png) | ![夜间主屏，模拟带单位的油压信号](night.png) |

*两张图均使用模拟信号。夜间图中的油压仅演示布局。Both previews use simulated data, including the oil pressure shown at night.*

## 给 Q50 车友

水温上来以后，机油还要多久才热？这块表最初是为我的 2014 款进口 Q50 2.0t 做的。右边的大表看机油温度，左边看水温。停车后点「温度轨迹」，就能对照最近 60 分钟的两条曲线。应用只在前台记录，昼夜配色跟随车机。

**先看车机。** 适用于支持 USB 安装应用的原厂双屏 InTouch。可手动选择 2.0t（M274）或 3.7（VQ37VHR）标识。可用信号取决于车辆、地区和车机版本，选择发动机不会增加信号。3.7 的适配仍待实车反馈。

### 怎么装

1. 下载上面的 `Q50_Dash_1.4.8.zip` 并解压。只把 `Q50V148.epk` 复制到 U 盘根目录，安全弹出。GitHub 的 `Source code` 压缩包只有说明和预览图。
2. 车辆停稳挂 P 挡，拉好驻车制动，保持供电稳定。等车机加载完成，再接入 USB 数据口。
3. 下屏 **MENU → 应用程序库 → 应用程序库设置 → 通过 USB 安装应用程序**，选择 **Q50 Dash 1.4.8**。已有 1.4.7 可直接更新。安装期间请勿拔盘或断电。
4. 停车时打开应用，点车身或左上角 **Q50** 进入「车况」，核对版本号。找不到 USB 安装入口时请先确认车机版本。

### 1.4.8 新增机油压力显示

车机持续回传有效且有变化的正值时，水温下方才会出现油压。没有明确单位的信号标为「原值」。未显示油压无法判断油压是否正常。此功能仍在验证中，不提供低油压报警。

请在停车后操作，原车仪表与警告优先。欢迎在 [Issues](https://github.com/pzn9527/q50-dash/issues) 留下年款、发动机、地区、车机版本和显示情况。照片请先遮挡车牌、车架号等个人信息。

## English

Q50 Dash puts engine oil temperature in the large dial on the right and coolant temperature on the left. It follows the head unit’s day/night mode. When parked, tap **温度轨迹** to compare up to 60 minutes of readings collected while the app was in the foreground.

Designed around a 2014 Q50 2.0t with the original dual-screen InTouch system. The head unit must support USB app installation. You can select the 2.0t (M274) or 3.7 (VQ37VHR) label manually. Available signals vary by vehicle, market and firmware. The 3.7 still needs in-car verification. The app interface is in Chinese.

1. Download and extract **Q50_Dash_1.4.8.zip**. Copy only **Q50V148.epk** to the root of a USB drive and eject it safely. The automatic “Source code” archives contain documentation and previews only.
2. Park, shift to P and apply the parking brake. Keep power stable. Once InTouch finishes loading, connect the drive to a USB data port.
3. On the lower screen, open **MENU → App Garage → App Garage Settings → Install Apps via USB**. Labels may vary. Select **Q50 Dash 1.4.8**. You can update directly from 1.4.7. Keep the drive connected and power on until installation finishes.
4. While parked, tap the car or **Q50** to check the version. Please include the model year, engine, market and head unit version in [compatibility reports](https://github.com/pzn9527/q50-dash/issues).

**Oil pressure is experimental.** The readout appears only with a sustained, varying positive signal. A value marked **原值** has no confirmed unit. A missing readout tells you nothing about actual pressure. The app provides no low-pressure alarm. Always follow factory warnings and use the controls only when parked.

## SHA-256

```text
af8e67a22ecc431807aeb0e499147b90d8ad359fb10eec1f70870a0c5464d2f4  Q50_Dash_1.4.8.zip
510eff41b4b1fe87a50965960def6d1196f8f403c8dd0a8355415d39635c78de  Q50V148.epk
```

独立车友项目 · 仅发布安装包、说明与预览图 · 源码暂未公开  
Independent owner project by **PZN**. Binary distribution only. Application source is private.
