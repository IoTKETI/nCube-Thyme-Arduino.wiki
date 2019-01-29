# nCube-Air Data Retrieve & LED Control

## 1. oneM2M Resource Monitor for Mobius
<img width="800" src="https://user-images.githubusercontent.com/29790334/51329388-bd13b200-1ab8-11e9-8faa-25650d925975.png"> <br>
<img width="800" src="https://user-images.githubusercontent.com/29790334/51329517-049a3e00-1ab9-11e9-99a4-75e2581b5793.png"> <br>
[oneM2M Resource Monitor for Mobius](http://203.253.128.161:7575)는 Mobius에 생성되는 리소스를 실시간으로 보여주고, <br>
리소스의 생성과 삭제 기능을 지원한다. <br>
본 문서에서는 oneM2M Resource Monitor for Mobius를 이용하여 nCube-Air의 데이터를 조회하고 LED를 제어한다. <br><br>

## 2. nCube-Air Data Retrieve
<img width="800" src="https://user-images.githubusercontent.com/29790334/51330206-6313ec00-1aba-11e9-907b-bbce03438f30.png"> <br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/51325487-5ee2d100-1ab0-11e9-809c-6e6bfacdb905.png"><br>
oneM2M Resource Monitor for Mobius의 Target Resource에 nCube-Air 소스 코드에서 설정한 AE_NAME의 값을 입력하고 <br> 
Start 버튼을 클릭한다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51330421-d3227200-1aba-11e9-8169-cf390e5a38b0.png"> <br/>
위의 그림과 같이 nCube-Air가 Mobius에 생성한 리소스 구조를 볼 수 있다. <br/><br>

<img width="600" src="https://user-images.githubusercontent.com/29790334/51330852-b9355f00-1abb-11e9-818c-8d26f063d130.png"> <br/>
노란색으로 표시된 container(cnt) 리소스 아이콘 오른쪽의 + 버튼을 클릭하면 cnt 리소스 하위의 cin 리소스 데이터를 볼 수 있다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51331112-4d072b00-1abc-11e9-9941-8ccfba49e7bb.png"> <br/>
tvoc, co2, temp cnt 리소스에 생성된 데이터와 실시간으로 생성되는 데이터를 확인할 수 있다.<br><br>

## 3. nCube-Air LED Control
nCube-Air의 RGB-LED를 제어하기 위해서 led cnt 리소스 아래에 contentInstance(cin)리소스를 생성한다. <br><br>

<img width="350" src="https://user-images.githubusercontent.com/29790334/51331194-88095e80-1abc-11e9-9439-1ff08c2f719b.png"> <br/>
led cnt 리소스 위에 마우스를 위치시키고, 우클릭 하여 드롭다운 메뉴를 띄운 뒤에 Create 버튼을 클릭한다. <br><br>

<img width="700" src="https://user-images.githubusercontent.com/29790334/51331587-6b215b00-1abd-11e9-8346-26757eca8d5c.png"> <br/>
Create a child resource 창에서 'Content Instance' 리소스를 선택하고, <br>
Content(con)의 값에 0~7 사이의 값을 입력하여 Create 버튼을 클릭한다. <br><br>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410154-abfce8da-1652-11e8-8168-ebb44bf4aa8a.png"> <br/>
nCube-Air의 RGB-LED가 con의 값에 따라서 점멸한다. <br><br>

이로서 nCube-Air가 측정하여 Mobius에 업로드한 공기 질 데이터를 조회하고, nCube-Air의 RGB-LED를 제어를 완료하였다. <br><br>

## Contents
1. [Indroduction](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki)
2. [Development Environment Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-VS-Code-(PlatformIO-IDE)-(Korean))
3. [nCube-Air Board & Sensors Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Board-&-Sensors-Setup)
4. [nCube-Air Setup & Execution](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Setup-&-Execution)
5. ***[nCube-Air Data Retrieve & LED Control](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-&-LED-Control)***
6. [nCube-Air Date Retrieve with oneM2M API](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-with-oneM2M-API)