# nCube:Thyme for Arduino - Application : nCube-Aqua

## 개발환경 설정
### IDE installation & nCube:Thyme for Arduino Libraries Download
* [nCube:Thyme for Arduino Development Environment Setup (English)](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-(English))
* [nCube:Thyme for Arduino Development Environment Setup (Korean)](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-(Korean))

### Json & MQTT & Temperature & Adafruit_NeoPixel Libraries for Arduino 다운로드
아래에 링크된 github 페이지를 통해서 ArduinoJson, PubSubClient, DallasTemperature, Adafruit_NeoPixel 라이브러리를 다운로드 받는다.
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) github page
* [PubSubClient](https://github.com/knolleary/pubsubclient) github page
* [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) github page
* [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) github page

다운로드 받은 라이브러리들을 아래의 그림과 같이 nCube:Thyme for Arduino 프로젝트의 라이브러리 폴더로 복사한다. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36417328-fba6f3d2-166e-11e8-8c17-3e3702711054.png"> </br>

pubsubclient/src 디렉토리 아래의 PubSubClient.h 파일을 열고, MQTT_MAX_PACKET_SIZE 변수의 값을 400으로 바꾸어 준다. <br/>
<img width="250" src="https://user-images.githubusercontent.com/29790334/36524342-026032ee-17e9-11e8-8318-ec491b6e9223.png"> </br>

## 하드웨어
### 재료 목록
* Adafruit Feather M0 WiFi with uFL 1개
* 2.4GH Mini Flexible WiFi Antenna with uFL Connector 1개
* Fish feeder for Open Aquarium 1개
* Adafruit NeoPixel Digital RGBW LED Strip 1개
* Vertical Liquid Level Sensor 1개
* Gravity: Analog pH Sensor / Meter Kit For Arduino 1개
* DS18B20 - Water Temperature Sensor 1개
* Adafruit Power Relay FeatherWing 1 개
* Capacitor 1000uF, 6.3V 1개
* 470Ω, 10kΩ 저항 각각 1개씩
* Bread Board 1개
* Jumper Cable M/M 한 세트
* USB Type-A to Micro-B Cable 1개
* 5V 2A USB Micro-B Power Adaptor 1개
* 아크릴판(LED 부착용) 1개
* 네오디움 자석(LED 부착용 아크릴판 고정용) 4개
* Switch Box 125*125*75mm 1개
* 케이블 그랜드 3개
* 어항 여과기 1개

<img width="500" src="https://user-images.githubusercontent.com/29790334/36419957-c48261e0-1676-11e8-8f01-950865f274b4.png"> </br>

### [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- SPI, I2C, UART 통신 지원
- 802.11bgn을 지원하는 Atmel WINC1500 WiFi chip

### [Fish feeder for Open Aquarium](https://www.cooking-hacks.com/fish-feeder-for-open-aquarium)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36418737-14102f5c-1673-11e8-9e59-8f16279a7618.png"> </br>
- cooking hacks에서 제공하는 Open Aquarium에 패키징 되어있는 품목이다.
- 전원으로 3.3V를 사용하며, 크기는 11*6.5*10.7cm 이다.
- 배출되는 물고기 먹이의 양을 조절할 수 있다.

### [PH Sensor](https://www.dfrobot.com/product-1025.html)
<img width="200" src="https://user-images.githubusercontent.com/29790334/36418976-f997d32c-1673-11e8-98e7-33a063412cf1.png"> </br>
- DFROBOT에서 제공하는 제품으로, ADC(Analog-Digital-Converter)가 내장된 보드가 포함되어있어 아두이노와 함께 사용하기에 편리하다.
- 전원으로 5V를 사용하며, 전원이 인가되었을 때 LED가 점등된다.
- 측정 가능한 PH값의 범위는 1~14 이다. 

### DS18B20 Temperature Sensor
<img width="200" src="https://user-images.githubusercontent.com/29790334/36419381-10dc1fb0-1675-11e8-8e61-db84116adbba.png"> </br>
- 전원으로 3~5.5V를 사용하며, 온도 측정 부위는 물과 직접적으로 접촉해야 하기 때문에 방수기능이 포함되어있다.
- -55\~125℃의 환경에서 -10\~85℃범위의 온도를 측정할 수 있다.

### Vertical Liquid Level Sensor
<img width="200" src="https://user-images.githubusercontent.com/29790334/36525074-ceff1d68-17eb-11e8-8fbc-b745d22a0fdf.png"> </br>
- cooking hacks에서 제공하는 Open Aquarium에 패키징 되어있는 품목이다.
- 수위가 낮아지면 Data 선의 전위가 GND 선의 전위와 일치하게 된다.

### Adafruit NeoPixel Digital RGBW LED Strip
