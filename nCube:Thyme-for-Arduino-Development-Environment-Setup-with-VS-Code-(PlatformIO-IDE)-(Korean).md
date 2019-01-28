# nCube:Thyme for Arduino Development Environment Setup with VS Code (PlatformIO IDE)
아두이노 개발을 위한 개발환경으로는 보통 Arduino IDE와 PlatformIO IDE가 사용된다.<br>
본 문서에서는 PlatformIO IDE를 VC Code (Visual Studio Code)에 설치하여 사용하며, <br>
PlatformIO IDE를 사용함으로써 취할 수 있는 장점들은 다음과 같다. <br>
- 400개 이상의 보드 매니저 제공
- 라이브러리 매니저
- intelligence code completion과 smart code linter

## 1. VS Code and PlatformIO IDE installation

### 1.1. VS Code installation
VS Code는 Microsoft 사에 의해 개발되었으며, 무료로 제공되는 코드 편집기이다. <br>
VS Code 내에서 제공되는 마켓플레이스에서 확장 패키지를 설치함으로써 기능 확장이 가능하다. <br><br>

<img width="900" src="https://user-images.githubusercontent.com/29790334/49563150-ee4d7e00-f961-11e8-872e-e19275550ccd.png"> <br>
[VS Code official web site](https://code.visualstudio.com)에서 OS에 맞는 VS Code를 다운로드 받고 설치할 수 있다. <br><br>

<img width="900" src="https://user-images.githubusercontent.com/29790334/51317516-21277d80-1a9b-11e9-95ec-27124476ce4d.png"> <br>
VS Code installer를 실행시켜 VS Code를 설치한다.

<img width="900" src="https://user-images.githubusercontent.com/29790334/51315165-defb3d80-1a94-11e9-9c36-83f07ac1410f.png"> <br>
설치가 끝난 뒤에 VS Code를 실행한 모습이다.

### 1.2. PlatformIO IDE installation
<img width="900" src="https://user-images.githubusercontent.com/29790334/51315589-d22b1980-1a95-11e9-8da7-1c8909dc65a6.png"> <br>
VS Code의 왼쪽 사이드바의 5번째 버튼을 클릭하여 마켓플레이스를 열고, <br>
'PlatformIO IDE'를 검색하여 PlatformIO IDE 확장기능을 클릭하고, <br>
Install 버튼을 눌러 PlatformIO IDE를 설치한다. <br><br>

<img width="900" src="https://user-images.githubusercontent.com/29790334/51315747-406fdc00-1a96-11e9-8881-571db32614a8.png"> <br>
PlatformIO IDE 확장기능의 설치가 끝난 이후에 Reload 버튼이 보이면 이 버튼을 눌러 VS Code를 재실행 시킨다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51316185-3ac6c600-1a97-11e9-90fc-d81ba54b4a81.png"> <br>
VS Code가 재실행 된 뒤에 PlatformIO IDE가 추가적으로 필요한 패키지를 자동으로 설치하며, <br>
'Please restart VSCode'라는 문구가 나타났을 때 다시 VS Code를 재실행한다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51316431-00a9f400-1a98-11e9-9cb0-7e3acc2b8d79.png"> <br>
VS Code가 재실행 된 이후에 VS Code의 사이드바에 PlatformIO IDE버튼이 추가되며, PlatformIO IDE의 홈 화면이 나타난다. <br><br>


## 2. nCube:Thyme for Arduino application development environment setup

### 2.1. New nCube:Thyme for Arduino Project Creation
<img width="800" src="https://user-images.githubusercontent.com/29790334/51320682-fb52a680-1aa3-11e9-8192-adad3e5128e6.png"> <br> 
PlatformIO IDE의 홈 화면에서 New Project 버튼을 클릭한다. <br><br> 

<img width="500" src="https://user-images.githubusercontent.com/29790334/51453656-077c8380-1d84-11e9-9414-c8bd0cf590a8.png"> <br> 
Name에는 원하는 프로젝트 이름을, Board에는 'Adafruit Feather M0'를, Framework에는 'Arduino'로 설정한다. <br><br>

<img width="500" src="https://user-images.githubusercontent.com/29790334/51453657-077c8380-1d84-11e9-86fe-f7e32ca55cae.png"> <br> 
Location의 Use default location을 해제하고, 원하는 프로젝트 폴더 생성 장소를 선택한 뒤에 Finish버튼을 누른다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51453704-50343c80-1d84-11e9-8d0a-0749cd18071d.png"><br/>
프로젝트 생성이 완료된 이후에, VS Code의 File탭의 Open Folder메뉴를 선택하고 위에서 생성한 프로젝트의 폴더를 선택하여 열어준다. <br><br>

<img width="800" src="https://user-images.githubusercontent.com/29790334/51453750-925d7e00-1d84-11e9-9cac-35e22c2f8b43.png"><br>
위의 그림과 같이 프로젝트 폴더가 열림을 알 수 있으며, 아두이노를 동작시키는 main.cpp 파일이 src 폴더 아래에 있음을 확인할 수 있다. <br><br>

### 2.2. nCube:Thyme for Arduino libraries download and import
<img width="800" src="https://user-images.githubusercontent.com/29790334/36254551-dd4c67ca-128e-11e8-81b0-553706595699.png"> <br/>
https://github.com/IoTKETI/nCube-Thyme-Arduino 링크에서 nCbue:Thyme for Arduino 라이브러리들을 다운로드 받고, <br/>
압축을 풀어준다. <br><br>

<img width="650" src="https://user-images.githubusercontent.com/29790334/51838985-38902180-234b-11e9-8c0b-9dbe08f1ab6e.png"> <br/>
압축을 풀면, nCube-Thyme-Aruino/libraries 폴더 내에 nCube Thyme for Arduino를 <br>
개발하기위해 필요한 라이브러리들이 있는것을 확인할 수 있다.<br><br> 

<img width="650" src="https://user-images.githubusercontent.com/29790334/51838987-3a59e500-234b-11e9-90d3-52e7c2e67845.png"> <br/>
nCube-Thyme-Aruino/libraries 폴더의 라이브러리들을 생성한 프로젝트 폴더의 lib 폴더 내로 복사한다. <br><br>

<img width="350" src="https://user-images.githubusercontent.com/29790334/51838992-3cbc3f00-234b-11e9-81ed-dded1abc32da.png"> <br/>
nCube-Thyme-Arduino의 라이브러리들을 생성한 프로젝트 폴더 내의 lib 폴더로 복사한 모습이다.<br><br> 

이로서 nCube:Thyme for Arduino를 개발하기 위한 개발 환경구성을 완료 하였다. <br><br>


## Contents
1. [Indroduction](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki)
2. ***[Development Environment Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-VS-Code-(PlatformIO-IDE)-(Korean))***
3. [nCube-Air Board & Sensors Setup](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Board-&-Sensors-Setup)
4. [nCube-Air Setup & Execution](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Setup-&-Execution)
5. [nCube-Air Data Retrieve & LED Control](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-&-LED-Control)
6. [nCube-Air Date Retrieve with oneM2M API](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Application-:-nCube-Air-(Korean)--nCube-Air-Data-Retrieve-with-oneM2M-API)