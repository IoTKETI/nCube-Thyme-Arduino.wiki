# nCube:Thyme for Arduino Development Environment Setup with VS Code (PlatformIO IDE)
The development environment available for the Arduino board is typically using the Arduino IDE or installing the PlatformIO IDE in the VS Code (Visual Studio Code).<br/>
platformIO IDE has more advantages ad flow : 
- The board manger supports more than 400 boards. 
- libraries management, intelligence code completion, and smart code linter.

That's why this page provide how to configure the development environment using VS Code and PlatformIO IDE.


## VS Code and PlatformIO IDE installation

### VS Code installation
VS Code is developed by Microsoft and provided for free. Any functions can be added by installing more packages. <br/>
<img width="900" src="https://user-images.githubusercontent.com/29790334/49563150-ee4d7e00-f961-11e8-872e-e19275550ccd.png"> <br/>
In this [VS Code official web site](https://code.visualstudio.com), you can download the installer according to your OS.<br/><br/>
<img width="900" src="https://user-images.githubusercontent.com/29790334/49563555-bba48500-f963-11e8-9ce4-0d16da5b3c47.png"> <br/>
Starts The VS Code after installation is finished.

### PlatformIO IDE installation
<img width="900" src="https://user-images.githubusercontent.com/29790334/49563769-83517680-f964-11e8-8f89-30e15cd740f8.png"> <br/>
Click the extensions menu button, 5th button of left side bar. <br/>
Search PlatformIO and click PlatformIO IDE extension and install it. <br/>
After install finished, Reload VS Code and PlatformIO IDE will install more packages for itself. <br>
<img width="900" src="https://user-images.githubusercontent.com/29790334/49564075-ac263b80-f965-11e8-8348-d9b394a71ee1.png"> <br>
PlatformIO IDE installed finished successfully and pop up message will appear to reload VS Code. <br>
<img width="900" src="https://user-images.githubusercontent.com/29790334/49564923-b72e9b00-f968-11e8-9af8-116f40a9971e.png"> <br>
After reload VS Code, PlatformIO IDE button would be added on left side bar and PlatformIO IDE Home page would be shown. <br>


## nCube:Thyme for Arduino application development environment setup
### nCube:Thyme for Arduino libraries downloading
<img width="900" src="https://user-images.githubusercontent.com/29790334/36254551-dd4c67ca-128e-11e8-81b0-553706595699.png"> <br/>
From https://github.com/IoTKETI/nCube-Thyme-Arduino, download nCbue:Thyme for Arduino libraries, and unzip it. <br/>

### New nCube:Thyme for Arduino Project Creation
<img width="900" src="https://user-images.githubusercontent.com/29790334/49565179-a7638680-f969-11e8-9f0a-3ccb3ff421e0.png"> <br>
Click New Project button. And type in your project name and select board with Adafruit Feather M0. To create the new project, click finish button. <br>
<img width="900" src="https://user-images.githubusercontent.com/29790334/49565662-43da5880-f96b-11e8-997d-9c0e63355502.png"><br/>
After project creation finished, click open project button on PlatformIO IDE Home, and select the project to open it. <br/><br/>

### nCube:Thyme for Arduino libraries importing
<img width="350" src="https://user-images.githubusercontent.com/29790334/49565826-e72b6d80-f96b-11e8-9a23-babfe2eccefa.png"> <br/>
Move the nCube:Thyme for Arduino that you downloaded and unzip to the lib directory under lib directory of project root directory.