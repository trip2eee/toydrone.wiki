# Circuit Design

## 1. Controller
The controller to be used is [Arduino NANO 33 BLE Sense](https://store.arduino.cc/usa/nano-33-ble-sense). The board has the following on-board features of my interest.

* ARM Cortex-M4F (64MHz, FPU) [Datasheet](https://content.arduino.cc/assets/Nano_BLE_MCU-nRF52840_PS_v1.1.pdf)
* Bluetooth 5 transceiver
* 9 axis inertial measurement unit(IMU) LSM9DS1 - accelerometer, gyroscope, and magnetometer. [Datasheet](https://www.st.com/resource/en/datasheet/lsm9ds1.pdf) [Arduino Lib](https://www.arduino.cc/en/Reference/ArduinoLSM9DS1)
* Barometer: LPS22HB ([Datasheet](https://content.arduino.cc/assets/Nano_BLE_Sense_lps22hb.pdf))
* Operating voltage of 3.3V
* Small form factor: 45x18mm

Absolute pitch and roll angle can be obtained from accelerometer. We can also read absolute yaw angle from magnetometer. Gyroscope yields pitch, yaw and roll rates. Absolute altitude can be computed based on pressure from barometer.


## 2. Motor
Motor & Propeller
* SZH-GNP085: https://www.devicemart.co.kr/goods/view?no=1329591
* Operating voltage: 3.4V
* Rated Current: 800mA
* 34000 RPM
* Propeller length: 75mm

Motor Driver
* SZH-MDBL-010: https://www.devicemart.co.kr/goods/view?no=1327609
* Supply voltage: 2~10V
* Signal input voltage: 1.8~7V
* Dual 1.5A * 2
* Peak current 2.5A
* Size: 24.7 x 21 x 5mm
* Mounting hole diameter: 2mm

## 3. Power
Lithium Polymer(LiPo) battery will be used. 
* Battery: TW102050 (https://www.devicemart.co.kr/goods/view?no=1376863)
* Charging module: SZH-EK027 (https://www.devicemart.co.kr/goods/view?no=1278837)

The output voltage is 3.7V. However the output is about 4.2V when it's fully charged and this output exceeds the tolerance of Arduino NANO 33 (max supply voltage: 3.9V).
To protect the controller board, the voltage has to be dropped up to 3.3V. The internal switching regulator, however, requires about 5V to generate 3.3V output. Therefore, LiPO battery cannot be used directly for the power of the controller board. Remaining option is to use DC-DC step up/step down module.

DFR0568: https://www.devicemart.co.kr/goods/view?no=1386291
* Input voltage: 2.5~15V
* Output voltage: 3.3V
* Maximum output current: 600mA
* Size: 17x13mm


## 4. Circuit Design Tool
Cadence OrCAD Capture CIS Lite 17.2-2016

