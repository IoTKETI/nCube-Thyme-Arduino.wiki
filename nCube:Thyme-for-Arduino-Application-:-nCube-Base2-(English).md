# nCube:Thyme for Arduino - example : nCube-Base2

## 1. Hardware
### 1.1. [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- Support SPI, I2C, UART communications
- Atmel WINC1500 WiFi chip that supports 802.11bgn

### 1.2. [CCS811 Air Quality Sensor](https://www.adafruit.com/product/3566)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36253418-db7a508c-128a-11e8-95c1-7801239d30a5.png"> </br>
- Measures the Co2, TVOC(TOTAL Volatile Organic Compounds), Temperature values from the air
- Upload values to Arduino using the I2C communication

### 1.3. RGB LED
<img width="200" src="https://user-images.githubusercontent.com/29790334/36253422-dd95b30c-128a-11e8-9767-a59b59c141ad.png"> </br>
- RGB 3-color LED board operates red, green and blue LEDs
- It's depending on the input of R, G, B pins

***

## Hardware Connection
<img width="666" alt="2017-11-04 11 20 14" src="https://user-images.githubusercontent.com/29790334/32718856-ced02dbc-c8a1-11e7-8b73-051e48a732f4.png">

***

## 2. nCube:Thyme for Arduino download and project creation
Open the Arduino development tool 
2. [Download OneM2MClient library](https://github.com/IoTKETI/nCube-Thyme-Arduino.git) and move it to development tool's library directory
3. Load the nCube-base2 example sketch from OneM2MClient library's example directory
4. Edit AE-ID to avoid duplication with other devices

## nCube-base Execution
1. Connect adafruit feather M0 to PC via micro USB cable
2. Compile and Upload the sketch to board
3. Check the SSID of adafruit Feather M0 of AP mode via serial monitor, connect to the SSID and set up WiFi connection

## Values measured from air Checking & LED Control
1. Open [Mobius Resource Monitoring Tool](http://203.253.128.161:7575/#!/monitor) and input your AE-ID
2. You can check the CO2 value on Co2 container
3. You can control the led by creating cin in the led container