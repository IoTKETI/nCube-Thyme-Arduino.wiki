# nCube:Thyme for Arduino Development Environment Setup with Arduino IDE

Arduino IDE는 Arduino 보드를 활용한 개발에 있어서 가장 쉽고 흔하게 접할 수 있는 개발 환경이다. <br/>

## Arduino IDE & Adafruit Board Manager installation 

### Arduino IDE installation

[Arduino 공식 홈페이지의 Software탭](https://www.arduino.cc/en/Main/Software)으로 들어간다. <br/>
별도의 회원가입이나 로그인은 필요로 하지 않는다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547854-267d3b6a-1832-11e8-9f32-5f8585e9ce5c.png"> <br/>

페이지 아랫쪽의 Download the Arduino IDE 아래에서, 사용자의 OS에 맞는 버전의 Arduino IDE를 다운로드 받아 설치한다. <br/>
위에서 소개하는 방법 이외의 경로를 통해 Arduino IDE를 설치해도 무관하다. 단, Arduino IDE 버전은v1.6.4 또는 이후 버전을 권장한다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547857-27c4ce2a-1832-11e8-92e0-dbcf412fd3a8.png"> <br/>


### Adafruit Board Manager installation

Arduino IDE를 실행시킨 후 환경설정에 들어간다. <br/>
<img width="300" src="https://user-images.githubusercontent.com/29790334/36547861-29a14d2c-1832-11e8-80e4-77e9fc235f57.png"> <br/>

Additional Boards Manager URLs 항목에 <br/>
`https://adafruit.github.io/arduino-board-index/package_adafruit_index.json` <br/>
위의 URL을 추가하고, 확인 버튼을 눌러 빠져나온다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547859-28cf9318-1832-11e8-9149-65066b7ad43c.png"> <br/>

Tools 탭을 클릭하고Board 탭의 하위메뉴에서 Boards Manager... 을 클릭하여 보드 매니저를 실행시킨다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547863-2aabec90-1832-11e8-9888-11dd549328d1.png"> <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547865-2bfc493c-1832-11e8-981d-0d4db5de9cb0.png"> <br/>

adafruit samd boards를 검색하여 나오는 두개의 패키지를 모두 설치한다. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547869-2dd45d94-1832-11e8-8ae9-6398d67b5142.png"> <br/>

마지막으로, Tools탭에서 Board항목 아래에 Adafruit Feather M0 항목이 보이고, 선택 가능한 것을 확인함으로써 Arduino IDE Setup을 마친다. <br/>
<img width="500" src="https://user-images.githubusercontent.com/29790334/36547868-2d9329be-1832-11e8-8fcc-4c838ff19fc6.png"> <br/>

### Adafruit Windows Driver 설치

윈도우 운영체제 환경에서는 추가적으로 Adafruit WindowsDriver를 설치해야한다. <br/>
http://adafru.it/mai <br/>
위의 URL을 통해 adafruit_drivers.exe 파일을 다운로드 받고 실행시킨다. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547872-2e821cea-1832-11e8-9500-e628a3553e51.png"> <br/>

installer를 실행시키고, 라이선스 이용 내용을 확인한 뒤에 I Agree 버튼을 눌러 설치를 진행한다. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547874-2f541240-1832-11e8-9435-52cc71d87423.png"> <br/>

위의 화면에서 드라이버의 설치를 원하는 보드의 종류를 체크할 수 있다.<br/> 
nCube:Thyme for Arduino가 타켓으로 하는 Feather M0 항목에 체크한 뒤 Install 버튼을 눌러준다. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547877-304a9638-1832-11e8-8254-58de987fb297.png"> <br/>

윈도우 운영체제를 위한 adafruit drivers 설치가 완료되었다. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547878-31138ea8-1832-11e8-9def-d3dcc24b9982.png"> <br/>


## nCube:Thyme for Arduino application development environment setup

### nCube:Thyme for Arduino libraries downloading
`https://github.com/IoTKETI/nCube-Thyme-Arduino` <br/>
위의 nCube:Thyme for Arduino github 페이지에서 라이브러리들을 다운로드 받고, 압축을 풀어준다. <br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/36254551-dd4c67ca-128e-11e8-81b0-553706595699.png"> <br/>


### nCube:Thyme for Arduino libraries importing
<img width="600" src="https://user-images.githubusercontent.com/29790334/36547880-31f21d1c-1832-11e8-8bbb-c8d24207dedf.png"> <br/>
위에서 다운로드 받고 압축을 풀어두었던 nCube:Thyme for Arduino 라이브러리들을<br/> 
환경설정 내의 스케치북 위치로 표시된 디렉토리 아래의 libraries 디렉토리 아래로 복사한다.

