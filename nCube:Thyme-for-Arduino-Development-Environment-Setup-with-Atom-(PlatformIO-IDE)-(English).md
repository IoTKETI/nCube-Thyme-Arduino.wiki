# nCube:Thyme for Arduino Development Environment Setup with Atom (PlatformIO IDE)
The development environment available for the Arduino board is typically using the Arduino IDE  or installing the PlatformIO IDE in the Atom Editor.<br/>
platformIO IDE has more advantages ad flow : 
- The board manger supports more than 400 boards. 
- libraries management, intelligence code completion, and smart code linter.
That's why this page provide how to configure the development environment using Atom editor and PlatformIO IDE.


## Atom Editor and PlatformIO IDE installation

### Atom Editor installation
Atom Editor is developed by Github and provided for free. Any function can be added by installing more packages. The UI can be edited easily because the editor is base on web technics like HTML, CSS, JavaScript.<br/>
<img width="500" src="https://user-images.githubusercontent.com/29790334/36254117-266f47f8-128d-11e8-9d06-0cd59b58ad64.png"> <br/>
In this [Atom Editor official web site](https://atom.io/), you can download the installer according to your OS.<br/><br/>
<img width="450" src="https://user-images.githubusercontent.com/29790334/36254192-879c90ee-128d-11e8-90c1-0c741bc88879.png"> <br/>
The Atom Editor starts automatically after installation is finished.

### PlatformIO IDE installation
<img width="500" src="https://user-images.githubusercontent.com/29790334/36254299-f90eac1c-128d-11e8-99b9-ed5bd85ba23f.png"> <br/>
Click the install menu button under Settings menu, File tab of Atom Editor. <br/><br/>
<img width="450" src="https://user-images.githubusercontent.com/29790334/32413148-9eda9c54-c24e-11e7-9aa6-6ce70fa84c2f.png"><br/>
Search platformio package and install the platformio-ide package like picture above.<br/>
For Intelligence Code Completion, Clang is needed.
From [LLVM official web site](http://releases.llvm.org/download.html) , download 3.9.1 version LLVM, and install it. For more detail, please reference [PlatformIO installation guide document](http://docs.platformio.org/en/latest/ide/atom.html#intelligent-code-completion).

## nCube:Thyme for Arduino application development environment setup
### nCube:Thyme for Arduino libraries downloading
<img width="600" src="https://user-images.githubusercontent.com/29790334/36254551-dd4c67ca-128e-11e8-81b0-553706595699.png"> <br/>
From https://github.com/IoTKETI/nCube-Thyme-Arduino, download nCbue:Thyme for Arduino libraries, and unzip it. <br/>

### New nCube:Thyme for Arduino Project Creation
<img width="600" src="https://user-images.githubusercontent.com/29790334/32413225-61cd3414-c250-11e7-99d4-7c2323ca6a27.png"> <br/>
After clicking the PlatformIO home button top of the toolbar, to create new project click New Project button. <br/><br/>

<img width="587" src="https://user-images.githubusercontent.com/29790334/32413227-76d0153e-c250-11e7-929b-2809847b432f.png"><br/>
Select the Board and Framework according to your environment.<br/> After configuration complete, click Finish button to create the new project. <br/><br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/32413250-16360ab6-c251-11e7-8c1a-0c9ad46a9e3a.png"><br/>
You can find the project in <br/>C:\Users\\[User account]\Documents\PlatformIO\Projects<br/> Click ‘Add Project Folder’ menu on File tab of Atom Editor, and choose the project.<br/><br/>

### nCube:Thyme for Arduino libraries importing
<img width="600" src="https://user-images.githubusercontent.com/29790334/36257277-8b5484e2-1299-11e8-8ac6-32856d14a212.png"> <br/>
Move the nCube:Thyme for Arduino that you downloaded and unzip to the lib directory under C:\Users\\[User account]\Documents\PlatformIO\Projects\\[Project name created].