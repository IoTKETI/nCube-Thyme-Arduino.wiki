# nCube:Thyme for Arduino - Application : nCube-Aqua


## 개발환경 설정
### IDE installation & nCube:Thyme for Arduino Libraries Download
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(Korean))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(Korean))<br/>


### Json & MQTT & Temperature & Adafruit_NeoPixel & OneWire Libraries for Arduino 다운로드
아래에 링크된 github 페이지를 통해서 ArduinoJson, PubSubClient, DallasTemperature, Adafruit_NeoPixel, OneWire 라이브러리를 다운로드 받는다.
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) github page
* [PubSubClient](https://github.com/knolleary/pubsubclient) github page
* [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) github page
* [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) github page
* [OneWire](https://github.com/PaulStoffregen/OneWire) github page

다운로드 받은 라이브러리들을 아래의 그림과 같이 nCube:Thyme for Arduino 프로젝트의 라이브러리 폴더로 복사한다. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36543875-66ec0be0-1828-11e8-9f8c-fbc63f1ce081.png"> </br>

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
<img width="130" src="https://user-images.githubusercontent.com/29790334/36525074-ceff1d68-17eb-11e8-8fbc-b745d22a0fdf.png"> </br>
- cooking hacks에서 제공하는 Open Aquarium에 패키징 되어있는 품목이다.
- 수위가 낮아지면 Data 선의 전위가 GND 선의 전위와 일치하게 된다.


### Adafruit NeoPixel Digital RGBW LED Strip
<img width="200" src="https://user-images.githubusercontent.com/29790334/36541942-dd1a7b86-1822-11e8-9d66-68b57c057678.jpg"> </br>
- Red, Green, Blue, White 4가지의 빛을 낼 수 있다.
- 전원으로 5V를 사용하며, LED Strip의 길이에 따라 1m 일 때 2A가, 4m 일 때 4A가 공급되어야 한다.
- 필요에 따라 잘라서 필요한 길이로 만들어 사용할 수 있다.


## nCube-Aqua 응용 프로그램 개발
### 하드웨어 연결
아래의 그림과 같이 Adafruit Feather M0와 센서들을 연결한다. <br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/36542884-773e62fc-1825-11e8-859c-bc9ef14c8728.png"> </br>

### nCube-Aqua를 이용한 수조 꾸미기
아래의 그림과 같이 수조에 온도센서, pH센서, 수위센서, feeder와 LED를 설치하고, <br/> 
Switch Box에 Adafruit Feather M0와 Bread Board를 넣어 정리한다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36546163-080f8236-182e-11e8-8adc-226cd1676e5a.png"> </br>

### nCuba-Aqua Arduino sketch
아래의 그림과 같이 lib/oneM2MClient/examples/nCube-Aquarium 디렉토리에 있는 nCube-Aqua.ino Arduino sketch 예제 코드를 src 디렉토리에 복사합니다. <br/>
 <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36543180-55d94e6e-1826-11e8-82b5-d8e497d90346.png">


### nCube-Aqua Arduino sketch 업로드 & 실행
<img width="400" src="https://user-images.githubusercontent.com/29790334/36412628-5e6d83de-165e-11e8-90b2-d0acbfd1ec4b.jpg"> <br/>
USB 케이블을 사용하여 Adafruit Feather M0 보드와 PC를 연결한다. <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366447-80c10b7c-1591-11e8-9b4e-ba9b35d92b52.png"> <br/>
nCube-Aqua.ino Arduino sketch 예제 코드를 컴파일 및 업로드 하기위해 PlatformIO 툴바에서 Upload 버튼을 클릭한다. <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366448-810362a6-1591-11e8-87e9-758df719d3eb.png"> <br/>
nCube-Aqua 응용 프로그램의 실행 여부를 확인하기 위해 시리얼 모니터를 사용한다.<br/>
PlatformIO 툴바에서 시리얼 모니터 버튼을 클릭한다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36372675-0ea0cd62-15a9-11e8-8122-96af873058ab.png"> <br/>
노트북 또는 스마트폰의 WiFi를 이용하여 시리얼 모니터에 표시된 'wifi101-XXXX' (different name for each Adafruit Feather M0 board)에 연결한다. <br/>

<img width="300" src="https://user-images.githubusercontent.com/29790334/36372989-181d332a-15aa-11e8-9781-463fc7836cad.png"> <br/>
그리고 웹 브라우저를 열어, URL 주소창에 'http://wifi101.local'를 입력한다. <br/>
Network Name 아래에는 연결할 AP의 SSID를 입력하고, Pass phrase 아래에는 AP의 패스워드를 입력한 후 connect 버튼을 클릭한다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544359-a5369022-1829-11e8-891d-f79fe89d3d15.png"> <br/>
WiFi를 연결하면 nCube-Aqua가 리소스를 생성하고 센서의 센싱 값을 업로드한다. 결과는 시리얼 모니터로 확인할 수 있다. <br/>


### nCube-Aqua 센서 데이터 조회 
센서의 데이터를 조회하기 위해, [Mobius Resource Monitor](http://203.253.128.161:7575)를 연다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544822-bc4dc70c-182a-11e8-8532-2b34c2aa5511.png"> <br/>
위 그림과 같이 Resource Path에 변수 AE_NAME의 값을 입력하고 Start 버튼을 클릭한다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544825-beeb45ca-182a-11e8-8d4f-6d3518486616.png"> <br/>
위 그림은 조회된 nCube-Aqua 응용 프로그램의 리소스 구조이다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544827-c02abb46-182a-11e8-9b55-5f9dbfd2ad6a.png"> <br/>
Container(cnt)에 nCube-Aqua가 어항의 센서를 통해 측정한 값이 업로드된다.


### nCube-Aqua Feeder & LED Control
Feeder와 LED를 제어하기 위해 각각 feeder, led cnt에 Content-Instance(cin)을 생성합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544831-c1fa605c-182a-11e8-98e7-2984bd3ea8e2.png"> <br/>
먼저 feeder cnt 위에 마우스를 올려두고 오른쪽 버튼을 클릭하여 Create를 클릭한다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410013-1ebdd90c-1652-11e8-9939-420bf7d506a7.png"> <br/>
Content(con)에 숫자 1을 입력하고 Create 버튼을 클릭한다. <br/>

<img width="350" src="https://user-images.githubusercontent.com/29790334/36545685-c806e8e2-182c-11e8-8009-e12ca3fa456c.jpg"> <br/>
어항에 장착된 Feeder의 먹이통이 1회 회전하며 먹이를 배출한다. <br/>

<img width="250" src="https://user-images.githubusercontent.com/29790334/36545890-4d7bdc76-182d-11e8-9a89-c0a9445ecf2b.png"> <br/>
LED를 켜기 위해 led cnt 위에 마우스를 올려두고 오른쪽 버튼을 클릭하여 Create를 클릭한다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410013-1ebdd90c-1652-11e8-9939-420bf7d506a7.png"> <br/>
Content(con)에 숫자 1을 입력하고 Create 버튼을 클릭하면 LED가 켜지는 것을 확인할 수 있다. <br/>