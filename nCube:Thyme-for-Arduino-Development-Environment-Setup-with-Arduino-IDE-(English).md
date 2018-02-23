# nCube:Thyme for Arduino Development Environment Setup with Arduino IDE

The Arduino IDE is the easiest and most common development environment for development using the Arduino board. <br/>

## Arduino IDE & Adafruit Board Manager installation 

### Arduino IDE installation

Go to [Arduino homepage Software tab](https://www.arduino.cc/en/Main/Software) through the link above. <br/>
Either login or sign up is not necessary. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547854-267d3b6a-1832-11e8-9f32-5f8585e9ce5c.png"> <br/>

Select compatible OS on the right side of ‘Download the Arduino IDE’ tab and download Arduino IDE. We recommend to download Arduino IDE v1.6.4. or the later releases.<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547857-27c4ce2a-1832-11e8-92e0-dbcf412fd3a8.png"> <br/>


### Adafruit Board Manager installation

The environment setting for Arduino IDE to compile nCube-Mint Sketch and to upload Adafruit Feather M0 is explained as follows.<br/>
Run Arduino IDE and go to Preferences from the Arduino tab. <br/>
<img width="300" src="https://user-images.githubusercontent.com/29790334/36547861-29a14d2c-1832-11e8-80e4-77e9fc235f57.png"> <br/>

Add `https://adafruit.github.io/arduino-board-index/package_adafruit_index.json` <br/>
in Additional Boards Manager URLs then save and quit. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547859-28cf9318-1832-11e8-9149-65066b7ad43c.png"> <br/>

Execute Boards Manager in Tools>Board>BoardsManager… <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547863-2aabec90-1832-11e8-9888-11dd549328d1.png"> <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547865-2bfc493c-1832-11e8-981d-0d4db5de9cb0.png"> <br/>

Search Arduino SAMD Boards and install the package. The version mush be 1.6.2 or the later releases.<br/>
Restart Arduino IDE and execute Board Manager. Search Adafrut SAMD Boards and install the package. <br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/36547869-2dd45d94-1832-11e8-8ae9-6398d67b5142.png"> <br/>

If Adafruit Feather M0 appears in the Tool tab, Arduino IDE Setup is successfully compeleted. <br/>
<img width="500" src="https://user-images.githubusercontent.com/29790334/36547868-2d9329be-1832-11e8-8fcc-4c838ff19fc6.png"> <br/>

### Adafruit Windows Driver Installation

In Windows OS environment, Adafruit WindowsDriver should be additionally installed. <br/>
http://adafru.it/mai <br/>
From the URL above, download adafruit_driver.exe file and execute. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547872-2e821cea-1832-11e8-9500-e628a3553e51.png"> <br/>

Execute installer and click agree. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547874-2f541240-1832-11e8-9435-52cc71d87423.png"> <br/>

From the figure above, select preferable board types. In this document select Feather M0 and click install.<br/> 
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547877-304a9638-1832-11e8-8254-58de987fb297.png"> <br/>

Adafruit Drivers installation is successfully completed. <br/>
<img width="430" src="https://user-images.githubusercontent.com/29790334/36547878-31138ea8-1832-11e8-9def-d3dcc24b9982.png"> <br/>


## nCube:Thyme for Arduino application development environment setup

### nCube:Thyme for Arduino libraries downloading

`https://github.com/IoTKETI/nCube-Thyme-Arduino` <br/>

Download the libraries from the nCube: Thyme for Arduino github page above, and unzip them. <br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/36254551-dd4c67ca-128e-11e8-81b0-553706595699.png"> <br/>


### nCube:Thyme for Arduino libraries importing
<img width="600" src="https://user-images.githubusercontent.com/29790334/36547880-31f21d1c-1832-11e8-8bbb-c8d24207dedf.png"> <br/>
From the figure above, download nCube-Mint and unzip. Locate library directories in Libraries>nCube>Mint under Arduino>Preferences>Sketchbook>Libraries directory.<br/>
Libraries under Libraries>nCube>Mint are shown as the figure above. After locating the libraries, restart Arduino IDE. <br/>
