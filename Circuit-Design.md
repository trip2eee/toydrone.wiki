# Circuit Design

## 1. Controller
The controller to be used is [Arduino NONO 33 BLE](https://store.arduino.cc/usa/nano-33-ble). The board has the following on-board features of my interest.

* ARM Cortex-M4F (64MHz, FPU) [Datasheet](https://content.arduino.cc/assets/Nano_BLE_MCU-nRF52840_PS_v1.1.pdf)
* Bluetooth 5 transceiver
* 9 axis inertial measurement unit(IMU) LSM9DS1 - accelerometer, gyroscope, and magnetometer. [Datasheet](https://www.st.com/resource/en/datasheet/lsm9ds1.pdf) [Arduino Lib](https://www.arduino.cc/en/Reference/ArduinoLSM9DS1)
* Operating voltage of 3.3V
* Small form factor: 45x18mm

I'm not considering software optimization using fixed point arithmetic. Therefore Arudino 33 IoT which hosts ARM Cortex-M0 (without FPU) is not selected for this project.

## 2. Power

## 3. Motor Drive

## 4. Sensors
As mentioned the target controller board has on-board IMU sensor ([Datasheet](https://www.st.com/resource/en/datasheet/lsm9ds1.pdf) [Arduino Lib](https://www.arduino.cc/en/Reference/ArduinoLSM9DS1))


