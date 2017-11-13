# nCube:Thyme for Arduino Development Environment Setup
아두이노 보드의 개발환경으로서 보통 Arduino IDE 또는, PlatformIO IDE가 사용된다.<br/>
이중, PlatformIO IDE가 가지는 이점은 다음과 같다 : 
- 400개 이상의 임베디드 보드 호환성. 
- 라이브러리 관리, intelligence code completion, and smart code linter.
이러한 이점을 가지는 PlatformIO IDE의 설치에 대한 가이드를 이 페이지에서 제공한다.

## Atom Editor 와 PlatformIO IDE 설치
1. Atom Editor
Atom Editor 는 Github에 의해 개발되었으며, 무료로 배포되고있다. package들을 설치하여 다양한 기능을 추가할 수 있기도 하다.<br/> 
또한, HTML, CSS, JavaScript와 같은 웹 기술로 개발되었기 때문에 UI를 간편하게 편집할 수 있다.<br/>
이 [URL](https://atom.io/)에서, 개발환경의 OS에 맞는 설치파일을 다운로드 받을 수 있다.
Atom Editor는 설치가 끝난뒤 자동으로 실행된다.
2. PlatformIO IDE
Atom Editor의 File 탭, Settings 메뉴로 들어가 install 메뉴 버튼을 클릭한다.
<img width="450" src="https://user-images.githubusercontent.com/29790334/32413148-9eda9c54-c24e-11e7-9aa6-6ce70fa84c2f.png"><br/>
platformio 패키지를 검색하고 설치한다.<br/>
Intelligence Code Completion기능을 위해 Clang이 요구된다.
[LLVM 공식 웹사이트](http://releases.llvm.org/download.html)에서 3.9.1 버전의 LLVM을 다운로드 받고 설치할 수 있다. 

## Arduino Project 생성과 불러오기
1. Atom Editor의 PlatformIO 툴바에 있는 홈 아이콘을 클릭하고, New Project 버튼을 클릭하여 새로운 프로젝트를 생성한다.
<img width="600" src="https://user-images.githubusercontent.com/29790334/32413225-61cd3414-c250-11e7-99d4-7c2323ca6a27.png"><br/>
2. Board와 Framework를 이용자의 환경에 맞춰 선택하고, Finish 버튼을 눌러 새로운 프로젝트 생성을 마무리한다.
<img width="587" src="https://user-images.githubusercontent.com/29790334/32413227-76d0153e-c250-11e7-929b-2809847b432f.png"><br/>
3. C:\Users\[User account]\Documents\PlatformIO\Projects<br/>위의 경로에서 새로 생성한 프로젝트를 찾을 수 있으며, Atom Editor로 프로젝트를 불러오기 위해 File탭의 Add Project Folder 메뉴를 클릭하여 프로젝트를 불러온다.
<img width="600" src="https://user-images.githubusercontent.com/29790334/32413250-16360ab6-c251-11e7-8c1a-0c9ad46a9e3a.png">

## nCube:Thyme for Arduino Examples Application
- [nCube-base](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base-(Korean)) ([ENG 버전](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base-(English))) 
- [nCube-base2](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base2-(Korean))) ([ENG 버전](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base2-(English))