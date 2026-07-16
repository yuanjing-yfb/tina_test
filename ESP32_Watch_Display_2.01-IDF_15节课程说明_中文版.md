<div align="center">

# <span style="color:#0B7285;">CrowPanel 2.01 英寸 HMI ESP32 智能手表显示屏</span>

### ESP-IDF 15 节课程指南

**240 × 296 IPS 触摸屏 · ESP32-S3 · ESP-IDF**

</div>

---

> **产品：** CrowPanel 2.01 英寸 HMI ESP32 智能手表显示屏，配备 240 × 296 IPS 触摸屏  
> **课程数量：** 15 节  
> **开发平台：** ESP-IDF v5.5.4 + ESP32-S3  
> **学习路径：** 环境搭建 → 硬件交互 → 无线通信 → 传感器与音频 → 电源管理

## <span style="color:#0B7285;">1. 课程概述</span>

本系列课程面向 **CrowPanel 2.01 英寸 HMI ESP32 智能手表显示屏**，全程使用原生 **ESP-IDF** API。课程从开发环境配置开始，逐步讲解 GPIO 输入、图形与触摸、无线通信、板载传感器、音频功能以及低功耗应用。

第一课用于验证 **ESP-IDF v5.5.4** 工具链和 **ESP32-S3** 存储配置。后续课程将依次介绍 **BOOT 按键**、**GC9309** 显示屏、**AXS5106L** 触摸控制器、**LVGL 9.1**、旋转编码器、**PCF8563 RTC**、Wi-Fi、BLE、**SC7A20HTR** 加速度计、振动马达、电池监测、I2S 扬声器、PDM 麦克风、录音回放和 Light Sleep。

## <span style="color:#0B7285;">2. 开始前的准备</span>

- **硬件：** CrowPanel 2.01 英寸 HMI ESP32 智能手表显示屏
- **USB 数据线：** 必须支持数据传输
- **开发软件：** Visual Studio Code，并安装 **ESP-IDF 扩展**
- **ESP-IDF 版本：** v5.5.4
- **目标芯片：** ESP32-S3
- **Flash：** 16 MB，QIO 模式
- **PSRAM：** Octal 模式 PSRAM
- **测试设备：** 支持 2.4 GHz Wi-Fi 和 BLE 的手机或电脑

## <span style="color:#0B7285;">3. 课程代码</span>

**完整课程源码：** [打开 ESP-IDF 课程代码仓库](https://github.com/Elecrow-RD/CrowPanel_2.01_inch-HMI_ESP32_Watch_Display_240_296/tree/master/example/V1.0/ESP_IDF)

## <span style="color:#0B7285;">4. 课程目录</span>

| 课次 | 课程名称 | 主要内容 |
| --- | --- | --- |
| **01** | **ESP-IDF 环境配置与串口验证** | 配置 ESP-IDF v5.5.4，并验证 ESP32-S3、Flash、PSRAM 和串口监视功能 |
| **02** | **BOOT 按键事件检测** | 检测按下、松开、单击、双击和长按事件 |
| **03** | **显示屏、触摸屏与 LVGL** | 驱动 GC9309 显示屏、AXS5106L 触摸控制器和 LVGL 9.1 界面 |
| **04** | **旋转编码器与按键** | 检测顺时针、逆时针旋转及编码器按键事件 |
| **05** | **PCF8563 RTC 基础** | 通过 I2C 读取日期、时间、星期和低电压标志 |
| **06** | **Wi-Fi 扫描与连接** | 扫描无线网络并以 Station 模式连接路由器 |
| **07** | **Wi-Fi 与 RTC 网络校时** | 获取 NTP 时间并写入 PCF8563 RTC |
| **08** | **BLE 服务与特征值** | 创建支持读取、写入和通知的 BLE 外设 |
| **09** | **加速度计与运动检测** | 读取 SC7A20HTR 三轴数据并检测明显运动 |
| **10** | **振动马达控制** | 使用 GPIO 和非阻塞计时控制振动节奏 |
| **11** | **电池电压与充电状态** | 使用 ADC 测量电池电压并读取充电状态 |
| **12** | **I2S 扬声器播放** | 生成并播放 440 Hz 正弦波测试音 |
| **13** | **PDM 麦克风输入** | 采集音频并计算峰值与 RMS 音量 |
| **14** | **录音与回放** | 录制麦克风音频并通过扬声器播放 |
| **15** | **Light Sleep 与触摸唤醒** | 进入 Light Sleep，并通过触摸中断或安全定时器唤醒 |

## <span style="color:#0B7285;">5. 课程链接</span>

### <span style="color:#1971C2;">第 01 课</span>｜配置 ESP-IDF 并验证串口输出

**课程链接：** [查看第 01 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-01-Environment_Setup.html)

---

### <span style="color:#1971C2;">第 02 课</span>｜读取 BOOT 按键并输出事件

**课程链接：** [查看第 02 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-02-Boot_Button.html)

---

### <span style="color:#1971C2;">第 03 课</span>｜驱动显示屏、触摸屏与 LVGL 界面

**课程链接：** [查看第 03 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-03-Display_Touch_LVGL.html)

---

### <span style="color:#1971C2;">第 04 课</span>｜读取旋转编码器与按键

**课程链接：** [查看第 04 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-04-Rotary_Encoder.html)

---

### <span style="color:#1971C2;">第 05 课</span>｜读取 PCF8563 实时时钟

**课程链接：** [查看第 05 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-05-RTC_Basics.html)

---

### <span style="color:#1971C2;">第 06 课</span>｜扫描 Wi-Fi 并以 Station 模式连接

**课程链接：** [查看第 06 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-06-WiFi_Communication.html)

---

### <span style="color:#1971C2;">第 07 课</span>｜使用 NTP 同步 PCF8563 RTC

**课程链接：** [查看第 07 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-07-WiFi_RTC_Sync.html)

---

### <span style="color:#1971C2;">第 08 课</span>｜创建 BLE 服务与特征值

**课程链接：** [查看第 08 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-08-BLE_Communication.html)

---

### <span style="color:#1971C2;">第 09 课</span>｜读取加速度计并检测运动

**课程链接：** [查看第 09 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-09-Accelerometer_Vibration.html)

---

### <span style="color:#1971C2;">第 10 课</span>｜控制振动马达

**课程链接：** [查看第 10 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-10-Vibration_Motor.html)

---

### <span style="color:#1971C2;">第 11 课</span>｜测量电池电压与充电状态

**课程链接：** [查看第 11 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-11-Battery_Monitor.html)

---

### <span style="color:#1971C2;">第 12 课</span>｜通过 I2S 扬声器播放 440 Hz 测试音

**课程链接：** [查看第 12 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-12-Speaker_Playback.html)

---

### <span style="color:#1971C2;">第 13 课</span>｜采集 PDM 麦克风输入并测量音量

**课程链接：** [查看第 13 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-13-Microphone_Input.html)

---

### <span style="color:#1971C2;">第 14 课</span>｜录制并回放音频

**课程链接：** [查看第 14 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-14-Audio_Loopback.html)

---

### <span style="color:#1971C2;">第 15 课</span>｜进入 Light Sleep 并通过触摸唤醒

**课程链接：** [查看第 15 课](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-15-Power_Sleep.html)

## <span style="color:#0B7285;">6. 建议学习顺序</span>

建议按照 **第 01 课至第 15 课** 的顺序学习：

1. **开发基础：** 第 01 课用于验证 ESP-IDF 工具链和存储配置。
2. **硬件交互：** 第 02–05 课介绍按键、显示、触摸、旋转编码器和 RTC。
3. **无线通信：** 第 06–08 课介绍 Wi-Fi、NTP 网络校时和 BLE。
4. **传感与反馈：** 第 09–11 课介绍运动检测、振动反馈和电池监测。
5. **音频功能：** 第 12–14 课介绍扬声器输出、麦克风输入和录音回放。
6. **低功耗开发：** 第 15 课介绍 Light Sleep 和触摸唤醒。

---
