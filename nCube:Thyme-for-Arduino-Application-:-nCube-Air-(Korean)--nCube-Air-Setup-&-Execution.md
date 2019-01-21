# nCube-Air Setup & Execution
## 1. nCube-Air Source Code Setup
<img width="350" src="https://user-images.githubusercontent.com/29790334/51324185-65237e00-1aad-11e9-92fd-a42a94bf16d8.png"> <br>
lib/OneM2MClient/examples/nCube-Air 디렉토리에 있는 nCube-Air.ino 소스 코드를 src 디렉토리에 복사하고, <br> 
기존 src 디렉토리에 main.cpp 파일을 삭제한다. <br><br>

<img width="600" src="https://user-images.githubusercontent.com/29790334/51325487-5ee2d100-1ab0-11e9-809c-6e6bfacdb905.png"><br>
nCube-Air.ino 소스 코드의 120~127 라인 중 122 라인은 AE의 이름을 설정하는 라인이다. <br>

```c++ class:"lineNo"
// Information of CSE as Mobius with MQTT
const String FIRMWARE_VERSION = "1.0.0.0";
String AE_NAME = "air1-keti";
String AE_ID = "S" + AE_NAME;
const String CSE_ID = "/Mobius2";
const String CB_NAME = "Mobius";
const char* MOBIUS_MQTT_BROKER_IP = "203.253.128.161";
const uint16_t MOBIUS_MQTT_BROKER_PORT = 1883;
```
위의 예제 처럼 `air1`에서 자신만의 AE 이름으로 바꾸어준다.<br>


## 2. nCube-Air Source Code Upload
<img width="400" src="https://user-images.githubusercontent.com/29790334/36412628-5e6d83de-165e-11e8-90b2-d0acbfd1ec4b.jpg"> <br/>
USB 케이블을 사용하여 Adafruit Feather M0 보드와 PC를 연결한다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51325586-9baec800-1ab0-11e9-9eb2-3522a51e0912.png"> <br/>
nCube-Air 소스 코드를 컴파일하고 Adafruit Feather M0 보드로 업로드 하기위해 VS Code의 왼쪽 사이드바에서 <br> 
PlatformIO IDE 버튼을 누르고, PROJECT TASKS탭의 Upload 버튼을 클릭한다. <br/>
업로드가 모두 완료되고 난 뒤에 SUCCESS 메시지가 나타난다. <br><br>


## 3. nCube-Air Execution
<img width="800" src="https://user-images.githubusercontent.com/29790334/51326304-2e9c3200-1ab2-11e9-8535-c3d7f7350ba7.png"> <br/>
nCube-Air 응용 프로그램의 실행 상태와 WiFi 연결에 필요한 정보를 얻기 위해 시리얼 모니터를 사용한다.<br/>
VS Code의 왼쪽 사이드바에서 PlatformIO IDE 버튼을 누르고, PROJECT TASKS탭의 Monitor 버튼을 클릭한다.<br><br>

<img width="600" src="https://user-images.githubusercontent.com/29790334/51454138-8ecaf680-1d86-11e9-8c26-63147ab5755e.png"> <br/>
Adafruit Feather M0 보드의 WiFi 모듈 위에 붙어있는 스티커의 정보중에 MAC 주소의 마지막 네 자리의 문자를 기억하고, <br><br>

<img width="350" src="https://user-images.githubusercontent.com/29790334/51327226-3230b880-1ab4-11e9-9b4e-f640ef93f7c3.png"> <br/>
랩탑 또는 스마트폰의 WiFi를 이용하여 `wifi101-[MAC 주소 마지막 네 자리]`로 검색되는 WiFi AP에 연결한다. <br><br>

<img width="300" src="https://user-images.githubusercontent.com/29790334/36372989-181d332a-15aa-11e8-9781-463fc7836cad.png"> <br>
WiFi AP와 연결된 뒤에 웹 브라우저를 열어 `http://wifi101.local` URL로 접속하여 아두이노의 WiFi 설정 페이지를 연다. <br>
Network Name에는 nCube-Air가 이용할 WiFi AP의 SSID를 입력하고, Pass phrase에는 AP의 패스워드를 입력한 후 connect 버튼을 클릭한다. <br><br>

<img width="600" src="https://user-images.githubusercontent.com/29790334/51327883-9738de00-1ab5-11e9-8ccd-d0583d7a30ec.png"> <br/>
입력한 WiFi AP에 nCube-Air가 연결되고 난 이후에, <br> 
nCube-Air는 Mobius에 리소스를 생성하고 센서의 데이터를 업로드한다. <br><br>


## Contents
1. [Indroduction](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki)
2. [Development Environment Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-VS-Code-(PlatformIO-IDE)-(Korean))
3. [nCube-Air Board & Sensors Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Board-&-Sensors-Setup)
4. ***[nCube-Air Setup & Execution](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Setup-&-Execution)***
5. [nCube-Air Data Retrieve & LED Control](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-&-LED-Control)