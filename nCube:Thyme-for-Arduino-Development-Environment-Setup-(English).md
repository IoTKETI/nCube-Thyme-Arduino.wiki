# nCube:Thyme for Arduino Development Environment Setup
The development environment available for the Arduino board is typically using the Arduino IDE  or installing the PlatformIO IDE in the Atom Editor.<br/>
platformIO IDE has more advantages ad flow : 
- The board manger supports more than 400 boards. 
- libraries management, intelligence code completion, and smart code linter.
That's why this page provide how to configure the development environment using Atom editor and PlatformIO IDE.

## Atom Editor and PlatformIO IDE installation
1. Atom Editor
Atom Editor is developed by Github and provided for free. Any function can be added by installing more packages. The UI can be edited easily because the editor is base on web technics like HTML, CSS, JavaScript.<br/>
In this [URL](https://atom.io/), you can download the installer according to your OS.
The Atom Editor starts automatically after installation is finished.
2. PlatformIO IDE
Click the install menu button under Settings menu, File tab of Atom Editor.
<img width="450" src="https://user-images.githubusercontent.com/29790334/32413148-9eda9c54-c24e-11e7-9aa6-6ce70fa84c2f.png"><br/>
Search platformio package and install the platformio-ide package like picture above.<br/>
For Intelligence Code Completion, Clang is needed.
From [LLVM official web site](http://releases.llvm.org/download.html) , download 3.9.1 version LLVM, and install it. 

## New Arduino Project Creation and Loading
1. After clicking the PlatformIO home button top of the toolbar, to create new project click New Project button.
<img width="600" src="https://user-images.githubusercontent.com/29790334/32413225-61cd3414-c250-11e7-99d4-7c2323ca6a27.png"><br/>
2. Select the Board and Framework according to your environment.<br/> After configuration complete, click Finish button to create the new project.
<img width="587" src="https://user-images.githubusercontent.com/29790334/32413227-76d0153e-c250-11e7-929b-2809847b432f.png"><br/>
3. You can find the project in <br/>C:\Users\[User account]\Documents\PlatformIO\Projects<br/> Click ‘Add Project Folder’ menu on File tab of Atom Editor, and choose the project.
<img width="600" src="https://user-images.githubusercontent.com/29790334/32413250-16360ab6-c251-11e7-8c1a-0c9ad46a9e3a.png">

## nCube:Thyme for Arduino Application Development guide as following below
- [nCube-base](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base-(English)) ([KR version](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base-(Korean))) 
- [nCube-base2](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base2-(English)) ([KR version](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino---example-:-nCube-base2-(Korean)))