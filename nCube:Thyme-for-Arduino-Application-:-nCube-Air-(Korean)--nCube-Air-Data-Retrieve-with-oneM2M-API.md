# nCube-Air Data Retrieve with oneM2M API

## 1. oneM2M-API-Testing importing to Postman 
[oneM2M API](https://github.com/IoTKETI/oneM2M-API-Testing)를 이용하면, oneM2M Resource Monitor for Mobius를 이용하는 것 보다 더욱 다양한 조건을 이용하여 nCube-Air가 Mobius에 생성한 데이터를 조회하는것이 가능하다. <br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51845426-de975800-235a-11e9-9897-12db88d116f5.png"> <br>
https://github.com/IoTKETI/oneM2M-API-Testing 에 접속하여 API Collections을 다운로드 받고 압축을 해제한다.<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51845652-48affd00-235b-11e9-8420-fed052ff3d7f.png"> <br>
https://www.getpostman.com/downloads/ 에 접속하여 개발환경의 OS에 맞는 Postman installer를 다운로드 받고, 실행시켜 Postman을 설치한다.<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51854303-d4328980-236d-11e9-9430-8288d57701ea.png"> <br>
Postman 설치를 완료한 뒤, Postman을 최초로 실행한 화면이다. <br> 
회원가입을 하거나 Google ID와 연동하여 이용할 수 있으며, 별도의 회원가입을 원치 않을경우, X 버튼을 눌러 회원가입 없이 이용할 수 있다. <br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856059-11007f80-2372-11e9-86f7-e51f00b629d3.png"> <br>
Postman의 메인 화면이 나타나면, Import 버튼을 클릭한다.<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856060-11991600-2372-11e9-89a6-6aeee13f9f0a.png"> <br>
Import 창에서 Choose Files버튼을 클릭하고, 위에서 다운로드 받은 oneM2M-API-Testing 의 `Mobius2 release2 (json)`파일을 선택하고 열기 버튼을 누른다.<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856062-11991600-2372-11e9-94cc-988ae6273a0c.png"> <br>
Postman의 메인 화면 왼쪽은 Collections 탭을 클릭하면 Mobius release2 (json) API들이 성공적으로 추가된것을 확인할 수 있다.<br><br>

## 2. Postman Environment Setup

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856063-11991600-2372-11e9-8b47-a59e14b7b4a9.png"> <br>
Mobius release2 (json) API들을 사용하기 위해서 환경설정의 추가가 필요하다. Postman의 우측 상단에 위치한 톱니바퀴 아이콘을 클릭하고, MANAGE ENVIRONMENTS창의 Add 버튼을 클릭한다. <br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856064-1231ac80-2372-11e9-970b-ec4b0e84e295.png"> <br>
Add Environment 창이 나타나면, Mobius로 이름을 설정하고 다음과 같이 입력한 뒤에 Add 버튼을 클릭한다.<br>
```
  VARIABLE  |   INITIAL VALUE
```
```
   mp_url   |   http://203.253.128.161:7579
----------------------------------------------
    cb      |   Mobius
```
<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856065-1231ac80-2372-11e9-9a9e-84cd8fc6c7ac.png"> <br>
위에서 입력한 Mobius 환경설정이 입력된것을 확인하고, X 버튼을 클릭하여 환경 관리 창을 닫는다.<br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51856066-1231ac80-2372-11e9-94f7-f7c5933b0c6d.png"> <br>
Postman의 메인 화면 우측 위에 `No Environment`의 우측 드롭다운메뉴 버튼을 클릭하고, 위에서 추가한 Mobius 환경을 선택한다. <br><br>

## 3. Latest cin Retrieving

<img width="650" src="https://user-images.githubusercontent.com/29790334/51857429-93d70980-2375-11e9-8f42-c9d407eaa595.png"> <br>
Mobius release2 (json) 콜렉션에서 `cin 조회` 항목을 선택한 뒤에, 조회하고자 하는 cin 리소스의 path를 입력하고 Send 버튼을 클릭한다. <br>
이 예제에서 path의 구성은 다음과 같다. <br>
`{{mp_url}}/{{cb}}/[AE Name]/[container Name]/la` <br>
{{mp_url}}과 {{cb}}는 위에서 설정한 환경의 값에 따라서 다음과 같이 변환되어 Postman이 보내는 API의 목적지가 된다. <br>
`http://203.253.128.161:7579/Mobius/[AE Name]/[container Name]/la` <br>
path의 가장 마지막의 `la`는 `latest`의 oneM2M 표준상 short name이며, 상황에 따라 short name 혹은 full name을 사용할 수 있다.
<br>
API의 목적지 path를 container 하위의 latest로 설정함으로써, Mobius가 container 하위에 있는 가장 최신의 리소스를 반환하도록 하였다. <br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51857434-95a0cd00-2375-11e9-9f4c-a7dbd310f200.png"> <br>
위와같이 nCube-Air가 tvoc container 하위에 생성한 tvoc 값을 포함시킨 cin 리소스를 Mobius로 부터 조회할 수 있다.

## 4. Resource Discovery with Filter conditions


## Contents
1. [Indroduction](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki)
2. [Development Environment Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-VS-Code-(PlatformIO-IDE)-(Korean))
3. [nCube-Air Board & Sensors Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Board-&-Sensors-Setup)
4. [nCube-Air Setup & Execution](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Setup-&-Execution)
5. [nCube-Air Data Retrieve & LED Control](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-&-LED-Control)
6. ***[nCube-Air Date Retrieve with oneM2M API](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-with-oneM2M-API)***