# nCube:Thyme for Arduino - Application : nCube-Base2

## 개발환경 설정
### 통합 개발환경 설치 & nCube:Thyme for Arduino Libraries 다운로드
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(Korean))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(Korean))<br/>

### Json & MQTT Libraries for Arduino 다운로드
우선 아래 링크 된 github 페이지를 통해 ArduinoJson과 PubSubClient 라이브러리를 다운로드합니다.
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) github page
* [PubSubClient](https://github.com/knolleary/pubsubclient) github page

다음으로 다운로드 받은 라이브러리들을 nCube:Thyme for Arduino Libraries 디렉토리로 복사합니다. nCube:Thyme for Arduino Libraries는 아래 그림과 같이 배치됩니다. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36365344-7c281254-158c-11e8-8830-9701c6f391ca.png"> </br>

pubsubclient/src 디렉토리 아래의 PubSubClient.h 파일을 열고, MQTT_MAX_PACKET_SIZE 변수의 값을 400으로 바꿉니다. <br/>
<img width="250" src="https://user-images.githubusercontent.com/29790334/36524342-026032ee-17e9-11e8-8318-ec491b6e9223.png"> </br>

## 하드웨어
### 재료 목록
* Adafruit Feather M0 WiFi with uFL 1개
* 2.4GH Mini Flexible WiFi Antenna with uFL Connector 1개
* Adafruit CCS811 Air Quality Sensor 1개
* RGB 3Color LED 1개
* Bread Board 1개
* Jumper Cable M/M 한 세트
* USB Type-A to Micro-B Cable 1개
* 5V 2A USB Micro-B Power Adaptor 1개

### [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- SPI, I2C, UART 통신 지원
- 802.11bgn을 지원하는 Atmel WINC1500 WiFi chip

### [CCS811 Air Quality Sensor](https://www.adafruit.com/product/3566)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36253418-db7a508c-128a-11e8-95c1-7801239d30a5.png"> </br>
- 대기중의 Co2, TVOC(TOTAL Volatile Organic Compounds), 온도 값을 측정합니다
- I2C 통신을 통해 Arduino에 센서 값을 업로드합니다.

### RGB LED
<img width="200" src="https://user-images.githubusercontent.com/29790334/36253422-dd95b30c-128a-11e8-9767-a59b59c141ad.png"> </br>
- RGB 3-color LED 보드는 빨간색, 녹색, 파란색깔로 켜집니다.
- RGB 3-color LED 보드는 R, G, B 핀의 입력에 따라 동작됩니다. 


## nCube-Base2 응용 프로그램 개발

### 하드웨어 연결
아래의 그림과 같이 Adafruit Feather M0 보드와 센서를 연결합니다. <br/>
<img width="666" src="https://user-images.githubusercontent.com/29790334/32718856-ced02dbc-c8a1-11e7-8b73-051e48a732f4.png"> <br/>
<img width="666" src="https://user-images.githubusercontent.com/29790334/36410155-adaf6ef0-1652-11e8-919f-82822c34480a.png">

### nCube-Base2 Arudino sketch
아래의 그림과 같이 lib/oneM2MClient/examples/nCube-Base2 디렉토리에 있는 nCube-Base2.ino Arduino sketch 예제 코드를 src 디렉토리에 복사합니다. <br/>
 <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36366303-d4bea8e8-1590-11e8-8a1b-345ea0519d88.png">

### nCube-Base2 Arduino sketch 업로드 & 실행
<img width="400" src="https://user-images.githubusercontent.com/29790334/36412628-5e6d83de-165e-11e8-90b2-d0acbfd1ec4b.jpg"> <br/>
USB 케이블을 사용하여 Adafruit Feather M0 보드와 PC를 연결합니다. <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366447-80c10b7c-1591-11e8-9b4e-ba9b35d92b52.png"> <br/>
nCube-Base2.ino Arduino sketch 예제 코드를 컴파일 및 업로드 하기위해 PlatformIO 툴바에서 Upload 버튼을 클릭합니다. <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366448-810362a6-1591-11e8-87e9-758df719d3eb.png"> <br/>
nCube-Base2 응용 프로그램의 실행 여부를 확인하기 위해 시리얼 모니터를 사용합니다.<br/>
PlatformIO 툴바에서 시리얼 모니터 버튼을 클릭합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36372675-0ea0cd62-15a9-11e8-8122-96af873058ab.png"> <br/>
노트북 또는 스마트폰의 WiFi를 이용하여 시리얼 모니터에 표시된 'wifi101-XXXX' (different name for each Adafruit Feather M0 board)에 연결합니다. <br/>

<img width="300" src="https://user-images.githubusercontent.com/29790334/36372989-181d332a-15aa-11e8-9781-463fc7836cad.png"> <br/>
그리고 웹 브라우저를 열어, URL 주소창에 'http://wifi101.local'를 입력합니다. <br/>
Network Name 아래에는 연결할 AP의 SSID를 입력하고, Pass phrase 아래에는 AP의 패스워드를 입력한 후 connect 버튼을 클릭합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36375658-745348e2-15b3-11e8-85ca-66916db7974d.png"> <br/>
WiFi를 연결하면 nCube-Base2가 리소스를 생성하고 센서의 센싱 값을 업로드합니다. 결과는 시리얼 모니터로 확인할 수 있습니다. <br/>

## nCube-Base2 데이터 조회 & 제어

### nCube-Base2 센서 데이터 조회 
센서의 데이터를 조회하기 위해, [Mobius Resource Monitor](http://203.253.128.161:7575)를 엽니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36409550-805952d4-164f-11e8-985d-20113924f3ac.png"> <br/>
위 그림과 같이 Resource Path에 변수 AE_NAME의 값을 입력하고 Start 버튼을 클릭합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36409708-7314b428-1650-11e8-91d8-eca956a366e0.png"> <br/>
위 그림은 조회된 nCube-Base2 응용 프로그램의 리소스 구조입니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36409910-875f7016-1651-11e8-9a66-646409049dc0.png"> <br/>
각각의 Container(cnt)에 tvoc, temp, co2의 센싱 값이 업로드됩니다.


### nCube-Base2 RGB-LED Control
RGB-LED를 제어하기 위해 led cnt에 Content-Instance(cin)을 생성합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410011-1d0c69a2-1652-11e8-8793-52853c3492ee.png"> <br/>
led cnt 위에 마우스를 올려두고 오르쪽 버튼을 클릭하여 Create를 클릭합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410013-1ebdd90c-1652-11e8-9939-420bf7d506a7.png"> <br/>
Content(con)에 0~7의 숫자를 선택하여 입력하고 Create 버튼을 클릭합니다. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410154-abfce8da-1652-11e8-8168-ebb44bf4aa8a.png"> <br/>
위의 그림과 같이 LED는 con의 값에 따라 빨간색, 녹색, 파란색으로 켜집니다. <br/>