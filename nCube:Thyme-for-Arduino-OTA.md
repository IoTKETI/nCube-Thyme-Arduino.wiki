# nCube:Thyme for Arduino OTA Guide

## OTA 환경 설정

Arduino 프로젝트 디렉토리 아래 platformio.ini 파일에서, 아래와 같이 스크립트를 추가한다 <br/>
`extra_scripts = extra_script.py` <br/>

<img width="500" src="https://user-images.githubusercontent.com/29790334/36542173-6cb2d9c8-1823-11e8-9bd4-c358c904726c.png"><br/>

다음 OverTheAir에 있는 extra_script.py 파일을 platformio.ini와 동일한 디렉토리로 복사한다.<br/>

<img width="250" src="https://user-images.githubusercontent.com/29790334/36542179-6e87c8f8-1823-11e8-9908-7e3b629a1232.png"><br/>

## nCube:Thyme for Arduino OTA Web Dashboard 

업데이트 된 펌웨어를 업로드 하기 위해 nCube:Thyme for Arduino OTA Web Dashboard (http://203.253.128.161:8730) 접속한다. <br/> 

<img width="1680" src="https://user-images.githubusercontent.com/29790334/36542184-6fbee03a-1823-11e8-87fd-b949d34f6808.png"><br/>

Current Version의 AE(Mint)에는 업데이트 할 AE의 이름을 쓰고 Get Version 버튼을 클릭한다. <br/>
Software Version에는 현재 펌웨어 버전이 화면에 출력된다. <br/>
그리고 업데이트 할 펌웨어 버전을 입력한다. <br/>

<img width="700" alt="4" src="https://user-images.githubusercontent.com/29790334/36542185-710f45d8-1823-11e8-97e6-cbf6d9aa9e74.png"><br/>

PlatformIO에서 업데이트 할 Arduino 소스 코드를 컴파일 하면 firmware.hex 파일은 .pioenvs / adafruit_feather_m0 디렉토리는 아래와 같이 생성됩니다. <br/>
Load File의 우측에 있는 Open File 버튼을 클릭하여 .pioenvs / adafruit_feather_m0 디렉토리에 있는 firmware.hex를 선택한다.<br/>
  
<img width="700" src="https://user-images.githubusercontent.com/29790334/36542195-761c1448-1823-11e8-8335-349d84a53278.png"><br/>

Pass Code에는 사용자가 원하는 Pass word를 입력하고 Upload 버튼을 클릭한다.<br/>
이 때 사용되는 Pass word는 이후 같은 AE의 OTA를 수행할때 같은 Pass word를 사용해야하기 때문에 기억해야 한다<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36542189-7297d23a-1823-11e8-809b-15104f27cf16.png"><br/>

## nCube:Thyme for Arduino OTA 실행

Upload 완료 후 Upgrade 버튼을 클릭한다. <br/> 

<img width="480" src="https://user-images.githubusercontent.com/29790334/36542192-74718650-1823-11e8-92b7-518d9ac67baa.png"><br/>

아래와 같은 그림으로 펌웨어 업그레이드가 실행된다. <br/>
<img width="480" src="https://user-images.githubusercontent.com/29790334/36542198-77e97874-1823-11e8-9bb2-41b98278e8d7.png">
<img width="480" src="https://user-images.githubusercontent.com/29790334/36542201-7965f83a-1823-11e8-8d0b-da9d6f2824d5.png"><br/>

펌웨어 업그레이드가 완료 되면 시리얼 모니터에 아래와 같이 표시된다.<br/>
이후 Adafruit Feather Mo 보드가 재시작 되어 동작한다.<br/>
<img width="921" src="https://user-images.githubusercontent.com/29790334/36542203-7af92a1e-1823-11e8-9431-4566535896be.png"><br/>

