# Circuit Design

## 1. Controller
The controller to be used is [Arduino NANO 33 BLE](https://store.arduino.cc/usa/nano-33-ble). The board has the following on-board features of my interest.

* ARM Cortex-M4F (64MHz, FPU) [Datasheet](https://content.arduino.cc/assets/Nano_BLE_MCU-nRF52840_PS_v1.1.pdf)
* Bluetooth 5 transceiver
* 9 axis inertial measurement unit(IMU) LSM9DS1 - accelerometer, gyroscope, and magnetometer. [Datasheet](https://www.st.com/resource/en/datasheet/lsm9ds1.pdf) [Arduino Lib](https://www.arduino.cc/en/Reference/ArduinoLSM9DS1)
* Operating voltage of 3.3V
* Small form factor: 45x18mm

Absolute pitch and roll angle can be obtained from accelerometer. We can also read absolute yaw angle from magnetometer. Gyroscope yields pitch, yaw and roll rates.

## 2. Altitude Sensor
Absolute altitude cannot be measured by sensors included in Arduino NANO 33 BLE. Other options to measure absolute altitude is to use barometer or ultrasonic sensor. I decided to use ultrasonic sensor for the following reasons.

1. Arduino NANO 33 BLE Sense has on-board barometer. However its price is far more expensive because the board has more sensors that are not necessary for me.
2. There is no barometer product of which the operating voltage is 3.3V with low price.
3. The accuracy of barometer is not sufficient and it can also be affected by various factors including wind from propeller and pressure change caused by opening and closing door.

Therefore, I decided to use the following ultrasonic sensor.
* Operating voltage: 3~5V
* Range: 2cm~40cm at 3.3V.
* Accuracy: 1cm (not confirmed).
* SZH-USBC-004: https://www.devicemart.co.kr/goods/view?no=1323062

## 3. Motor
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

## 4. Power
Lithium Polymer(LiPo) battery will be used. 
* Battery: TW102050 (https://www.devicemart.co.kr/goods/view?no=1376863)
* Charging module: SZH-EK027 (https://www.devicemart.co.kr/goods/view?no=1278837)

The output voltage is 3.7V. However the output is about 4.2V when it's fully charged and this output exceeds the tolerance of Arduino NANO 33 (max supply voltage: 3.9V).
The internal switching regulator has drop out voltage of about 1V (not confirmed). Therefore, 4.3V or higher voltage has to be supplied to the regulator to generate 3.3V output.

To convert 3.7V into 3.3V, An additional regulator with very low dropout voltage (TLV70033DDCT [Datasheet](https://www.ti.com/lit/ds/slvsa00e/slvsa00e.pdf)).
* TLV70033DDCT: https://www.devicemart.co.kr/goods/view?no=6907953
* Input: Vin >= Vout + 0.3V ~ 5.5V (max, recommended)
* Voltage dropout: 0.25V @ 200mA
* Output: 3.3V (fixed)

## 5. Circuit Design Tool
Cadence OrCAD Capture CIS Lite 17.2-2016

