# nCube-Air Board & Sensors Setup
## 1. Board와 Sensors 및 준비물
<img width="600" src="https://user-images.githubusercontent.com/29790334/51322505-f8a68000-1aa8-11e9-819b-edd72003af24.jpeg"> <br>
* Adafruit Feather M0 WiFi 1개
* Adafruit CCS811 Air Quality Sensor 1개
* RGB 3Color LED 1개
* Bread Board 1개
* Jumper Cable M/M 한 세트
* USB Type-A to Micro-B Cable 1개 <br>

## 2. Board와 Sensors 개요
### [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- SPI, I2C, UART 통신 지원
- 802.11bgn을 지원하는 Atmel WINC1500 WiFi chip

### [CCS811 Air Quality Sensor](https://www.adafruit.com/product/3566)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36253418-db7a508c-128a-11e8-95c1-7801239d30a5.png"> </br>
- 대기중의 Co2, TVOC(TOTAL Volatile Organic Compounds) 측정
- I2C 통신을 이용하여 Arduino에 센서 값을 전송

### RGB LED
<img width="200" src="https://user-images.githubusercontent.com/29790334/36253422-dd95b30c-128a-11e8-9767-a59b59c141ad.png"> </br>
- RGB 3-color LED 보드는 빨간색, 녹색, 파란색 LED를 포함
- RGB 3-color LED의 LED들은 각각의 R, G, B핀의 전원 입력에 따라 점멸


## 3. nCube-Air Board & Sensors Connection
아래의 그림과 같이 Adafruit Feather M0 보드와 CCS811 Air Quality Sensor, RGB-LED를 연결한다. <br/>
<img width="666" src="https://user-images.githubusercontent.com/29790334/50813866-13ffe580-135b-11e9-9857-341dc10bdafc.png"> <br/>
<img width="666" src="https://user-images.githubusercontent.com/29790334/36410155-adaf6ef0-1652-11e8-919f-82822c34480a.png"> <br><br>


## Contents
1. [Indroduction](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki)
2. [Development Environment Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-VS-Code-(PlatformIO-IDE)-(Korean))
3. ***[nCube-Air Board & Sensors Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Board-&-Sensors-Setup)***
4. [nCube-Air Setup & Execution](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Setup-&-Execution)
5. [nCube-Air Data Retrieve & LED Control](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-&-LED-Control)