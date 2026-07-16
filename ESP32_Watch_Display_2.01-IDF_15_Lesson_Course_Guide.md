<div align="center">

# <span style="color:#0B7285;">CrowPanel 2.01-inch HMI ESP32 Watch Display</span>

### 15-Lesson ESP-IDF Course Guide

**240 × 296 IPS Touchscreen · ESP32-S3 · ESP-IDF**

</div>

---

> **Product:** CrowPanel 2.01-inch HMI ESP32 Watch Display with a 240 × 296 IPS touchscreen  
> **Lessons:** 15  
> **Development Platform:** ESP-IDF v5.5.4 + ESP32-S3  
> **Learning Path:** Environment Setup → Hardware Interaction → Wireless Communication → Sensors and Audio → Power Management

## <span style="color:#0B7285;">1. Course Overview</span>

This course is designed for the **CrowPanel 2.01-inch HMI ESP32 Watch Display** and uses native **ESP-IDF** APIs throughout. The lessons progress from development-environment setup to GPIO input, graphics and touch, wireless communication, onboard sensors, audio, and low-power operation.

The course begins by validating the **ESP-IDF v5.5.4** toolchain and **ESP32-S3** memory configuration. Later lessons cover the **BOOT button**, **GC9309** display, **AXS5106L** touch controller, **LVGL 9.1**, rotary encoder, **PCF8563 RTC**, Wi-Fi, BLE, **SC7A20HTR** accelerometer, vibration motor, battery monitoring, I2S speaker, PDM microphone, audio recording, and Light Sleep.

## <span style="color:#0B7285;">2. Before You Begin</span>

- **Hardware:** CrowPanel 2.01-inch HMI ESP32 Watch Display
- **USB Cable:** A USB cable that supports data transfer
- **Development Software:** Visual Studio Code with the **ESP-IDF extension**
- **ESP-IDF Version:** v5.5.4
- **Target:** ESP32-S3
- **Flash:** 16 MB, QIO mode
- **PSRAM:** Octal-mode PSRAM
- **Test Device:** A phone or computer with 2.4 GHz Wi-Fi and BLE support

## <span style="color:#0B7285;">3. Course Code</span>

**Complete Course Source:** [Open the ESP-IDF course repository](https://github.com/Elecrow-RD/CrowPanel_2.01_inch-HMI_ESP32_Watch_Display_240_296/tree/master/example/V1.0/ESP_IDF)

## <span style="color:#0B7285;">4. Course Catalog</span>

| Lesson | Title | Main Topic |
| --- | --- | --- |
| **01** | **ESP-IDF Setup and Serial Verification** | Configure ESP-IDF v5.5.4 and verify the ESP32-S3, flash, PSRAM, and serial console |
| **02** | **BOOT Button Event Detection** | Detect press, release, click, double-click, and long-press events |
| **03** | **Display, Touchscreen, and LVGL** | Drive the GC9309 display, AXS5106L touch controller, and LVGL 9.1 UI |
| **04** | **Rotary Encoder and Push Button** | Detect clockwise and counterclockwise rotation and button events |
| **05** | **PCF8563 RTC Basics** | Read the date, time, weekday, and low-voltage flag over I2C |
| **06** | **Wi-Fi Scanning and Connection** | Scan wireless networks and connect in Station mode |
| **07** | **Wi-Fi and RTC Time Synchronization** | Retrieve NTP time and write it to the PCF8563 RTC |
| **08** | **BLE Service and Characteristic** | Create a BLE peripheral with read, write, and notification support |
| **09** | **Accelerometer and Motion Detection** | Read SC7A20HTR three-axis data and detect significant movement |
| **10** | **Vibration Motor Control** | Control vibration patterns with GPIO and non-blocking timing |
| **11** | **Battery Voltage and Charging Status** | Measure battery voltage with the ADC and read charging status |
| **12** | **I2S Speaker Playback** | Generate and play a 440 Hz sine-wave test tone |
| **13** | **PDM Microphone Input** | Capture audio and calculate peak and RMS levels |
| **14** | **Audio Recording and Playback** | Record microphone audio and play it through the speaker |
| **15** | **Light Sleep and Touch Wake-Up** | Enter Light Sleep and wake through the touch interrupt or safety timer |

## <span style="color:#0B7285;">5. Lesson Links</span>

### <span style="color:#1971C2;">Lesson 01</span>｜Set Up ESP-IDF and Verify the Serial Console

**Lesson Link:** [View Lesson 01](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-01-Environment_Setup.html)

---

### <span style="color:#1971C2;">Lesson 02</span>｜Read the BOOT Button and Report Events

**Lesson Link:** [View Lesson 02](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-02-Boot_Button.html)

---

### <span style="color:#1971C2;">Lesson 03</span>｜Drive the Display, Touchscreen, and LVGL UI

**Lesson Link:** [View Lesson 03](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-03-Display_Touch_LVGL.html)

---

### <span style="color:#1971C2;">Lesson 04</span>｜Read the Rotary Encoder and Push Button

**Lesson Link:** [View Lesson 04](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-04-Rotary_Encoder.html)

---

### <span style="color:#1971C2;">Lesson 05</span>｜Read the PCF8563 Real-Time Clock

**Lesson Link:** [View Lesson 05](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-05-RTC_Basics.html)

---

### <span style="color:#1971C2;">Lesson 06</span>｜Scan for Wi-Fi and Connect in Station Mode

**Lesson Link:** [View Lesson 06](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-06-WiFi_Communication.html)

---

### <span style="color:#1971C2;">Lesson 07</span>｜Synchronize the PCF8563 RTC with NTP

**Lesson Link:** [View Lesson 07](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-07-WiFi_RTC_Sync.html)

---

### <span style="color:#1971C2;">Lesson 08</span>｜Build a BLE Service and Characteristic

**Lesson Link:** [View Lesson 08](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-08-BLE_Communication.html)

---

### <span style="color:#1971C2;">Lesson 09</span>｜Read the Accelerometer and Detect Motion

**Lesson Link:** [View Lesson 09](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-09-Accelerometer_Vibration.html)

---

### <span style="color:#1971C2;">Lesson 10</span>｜Control the Vibration Motor

**Lesson Link:** [View Lesson 10](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-10-Vibration_Motor.html)

---

### <span style="color:#1971C2;">Lesson 11</span>｜Measure Battery Voltage and Charging Status

**Lesson Link:** [View Lesson 11](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-11-Battery_Monitor.html)

---

### <span style="color:#1971C2;">Lesson 12</span>｜Play a 440 Hz Tone through the I2S Speaker

**Lesson Link:** [View Lesson 12](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-12-Speaker_Playback.html)

---

### <span style="color:#1971C2;">Lesson 13</span>｜Capture PDM Microphone Input and Measure Volume

**Lesson Link:** [View Lesson 13](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-13-Microphone_Input.html)

---

### <span style="color:#1971C2;">Lesson 14</span>｜Record Audio and Play It Back

**Lesson Link:** [View Lesson 14](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-14-Audio_Loopback.html)

---

### <span style="color:#1971C2;">Lesson 15</span>｜Enter Light Sleep and Wake on Touch

**Lesson Link:** [View Lesson 15](http://www.elecrow.com/wiki/ESP32_Watch_Display_2.01-IDF-15-Power_Sleep.html)

## <span style="color:#0B7285;">6. Recommended Learning Order</span>

Follow **Lessons 01 through 15** in sequence:

1. **Development Foundation:** Lesson 01 validates the ESP-IDF toolchain and memory configuration.
2. **Hardware Interaction:** Lessons 02–05 cover buttons, display, touch, rotary input, and the RTC.
3. **Wireless Communication:** Lessons 06–08 cover Wi-Fi, NTP synchronization, and BLE.
4. **Sensing and Feedback:** Lessons 09–11 cover motion detection, vibration feedback, and battery monitoring.
5. **Audio Features:** Lessons 12–14 cover speaker output, microphone input, and audio recording.
6. **Low-Power Development:** Lesson 15 introduces Light Sleep and touch-based wake-up.

---
