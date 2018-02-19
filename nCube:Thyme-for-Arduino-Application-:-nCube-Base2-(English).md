# nCube:Thyme for Arduino - Application : nCube-Base2

## Development Environment Setup
### IDE installation & nCube:Thyme for Arduino Libraries Download
* [nCube:Thyme for Arduino Development Environment Setup (English)](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-(English))
* [nCube:Thyme for Arduino Development Environment Setup (Korean)](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-(Korean))

### Json & MQTT Libraries for Arduino Download
At first, download ArduinoJson and PubSubClient libraries via github page linked below
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) github page
* [PubSubClient](https://github.com/knolleary/pubsubclient) github page

Next, move these libraries to your arduino project libraries directory where is nCube:Thyme for Arduino libraries placed, like picture below. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36365344-7c281254-158c-11e8-8830-9701c6f391ca.png"> </br>


## Hardware
### [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- Support SPI, I2C, UART communications
- Atmel WINC1500 WiFi chip that supports 802.11bgn

### [CCS811 Air Quality Sensor](https://www.adafruit.com/product/3566)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36253418-db7a508c-128a-11e8-95c1-7801239d30a5.png"> </br>
- Measures the Co2, TVOC(TOTAL Volatile Organic Compounds), Temperature values from the air
- Upload values to Arduino using the I2C communication

### RGB LED
<img width="200" src="https://user-images.githubusercontent.com/29790334/36253422-dd95b30c-128a-11e8-9767-a59b59c141ad.png"> </br>
- RGB 3-color LED board operates red, green and blue LEDs
- It's depending on the input of R, G, B pins


## nCube-Base2 Application Development

### Hardware Connection
Adafruit Feather M0 and Sensors wired like picture below. <br/>
<img width="666" src="https://user-images.githubusercontent.com/29790334/32718856-ced02dbc-c8a1-11e7-8b73-051e48a732f4.png">

### nCube-Base2 Arudino sketch
Copy nCube-Base2.ino Arduino sketch example code under lib/oneM2MClient/examples/nCube-Base2 to src directory,  <br/>
like picture below. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36366303-d4bea8e8-1590-11e8-8a1b-345ea0519d88.png">

### nCube-Base2 Arduino sketch upload & execution
<img width="400" src="https://user-images.githubusercontent.com/29790334/36366447-80c10b7c-1591-11e8-9b4e-ba9b35d92b52.png"> <br/>
To compile and upload, click upload button on PlatformIO tool bar. <br/>


<img width="400" src="https://user-images.githubusercontent.com/29790334/36366448-810362a6-1591-11e8-87e9-758df719d3eb.png"> <br/>
To check whether nCube-Base2 application running or not, open serial monitot. <br/>
click serial monitor button on PlatformIO tool bar. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36372675-0ea0cd62-15a9-11e8-8122-96af873058ab.png"> <br/>
Connect to 'wifi101-XXXX' (different name for each Adafruit Feather M0 board) displayed on the serial monitor using the WiFi of smartphone of laptop. <br/>

<img width="300" src="https://user-images.githubusercontent.com/29790334/36372989-181d332a-15aa-11e8-9781-463fc7836cad.png"> <br/>
And then, open web browser to connect 'http://wifi101.local'. <br/>
Enter the SSID of the AP to be connected under the Network Name, the Password corresponding to the AP below the Passphrase, and connect to the WiFi by clicking the Connect button. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36375658-745348e2-15b3-11e8-85ca-66916db7974d.png"> <br/>
Now nCube-Base2 create resources and upload sensing value. These sequences are displayed in serial monitor. <br/>


## nCube-Base2 Sensing Value Query 

1. Connect adafruit feather M0 to PC via micro USB cable
2. Compile and Upload the sketch to board
3. Check the SSID of adafruit Feather M0 of AP mode via serial monitor, connect to the SSID and set up WiFi connection

## nCube-Base2 RGB-LED Control
1. Open [Mobius Resource Monitoring Tool](http://203.253.128.161:7575/#!/monitor) and input your AE-ID
2. You can check the CO2 value on Co2 container
3. You can control the led by creating cin in the led container