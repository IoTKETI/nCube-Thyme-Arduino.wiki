# nCube:Thyme for Arduino - Application : nCube-Aqua


## Development Environment Setup
### IDE installation & nCube:Thyme for Arduino Libraries Download
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with Arduino IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-Arduino-IDE-(Korean))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_EN](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(English))<br/>
- [nCube:Thyme for Arduino Development Environment Setup with PlatformIO IDE guide_KR](https://github.com/IoTKETI/nCube-Thyme-Arduino/wiki/nCube:Thyme-for-Arduino-Development-Environment-Setup-with-PlatformIO-IDE-(Korean))<br/>


### Json & MQTT & Temperature & Adafruit_NeoPixel & OneWire Libraries for Arduino Download
At first, download ArduinoJson, PubSubClient, DallasTemperature, Adafruit_NeoPixel, OneWire libraries via github page linked below
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) github page
* [PubSubClient](https://github.com/knolleary/pubsubclient) github page
* [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) github page
* [Adafruit_NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) github page
* [OneWire](https://github.com/PaulStoffregen/OneWire) github page

Next, move these libraries to your arduino project libraries directory where is nCube:Thyme for Arduino libraries placed, like picture below. <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36543875-66ec0be0-1828-11e8-9f8c-fbc63f1ce081.png"> </br>

Open PubSubClient.h under pubsubclient/src, edit MQTT_MAX_PACKET_SIZE variable's value to 400. <br/>
<img width="250" src="https://user-images.githubusercontent.com/29790334/36524342-026032ee-17e9-11e8-8318-ec491b6e9223.png"> </br>


## Hardware
### List of Materials
* One Adafruit Feather M0 WiFi with uFL
* One 2.4GH Mini Flexible WiFi Antenna with uFL Connector
* One Fish feeder for Open Aquarium 
* One Adafruit NeoPixel Digital RGBW LED Strip
* One Vertical Liquid Level Sensor 
* One Gravity: Analog pH Sensor / Meter Kit For Arduino
* One DS18B20 - Water Temperature Sensor
* One Adafruit Power Relay FeatherWing
* One Capacitor 1000uF, 6.3V
* One 470Ω, One 10kΩ 
* One Bread Board
* A set of Jumper Cable M/M
* One USB Type-A to Micro-B Cable
* One 5V 2A USB Micro-B Power Adaptor
* One Acrylic plate(for led)
* Four Neodium magnet(for led)
* One Switch Box 125*125*75mm 
* Three Cable grand
* One External filter

<img width="500" src="https://user-images.githubusercontent.com/29790334/37507799-a837179a-2933-11e8-918a-0bcf8413398e.png"> </br>


### [Adafruit Feather M0](https://www.adafruit.com/product/3010)
<img width="450" src="https://user-images.githubusercontent.com/29790334/36253350-9cca8280-128a-11e8-885c-042dcf538d7b.png"> </br>
- Cortex M0 processor
- Support SPI, I2C, UART communications
- Atmel WINC1500 WiFi chip that supports 802.11bgn

### [Fish feeder for Open Aquarium](https://www.cooking-hacks.com/fish-feeder-for-open-aquarium)
<img width="250" src="https://user-images.githubusercontent.com/29790334/36418737-14102f5c-1673-11e8-9e59-8f16279a7618.png"> </br>
- The feeder is one of the basic package products of Open Aquarium provided by Cooking Hack.
- The size is 11cm in width, 10.7cm in length, and the power supply is 3.3v.
- The feeder has a regulator to manually adjust the amount of food.


### [PH Sensor](https://www.dfrobot.com/product-1025.html)
<img width="200" src="https://user-images.githubusercontent.com/29790334/36418976-f997d32c-1673-11e8-98e7-33a063412cf1.png"> </br>
- The ph sensor is a product offered by DF ROBOT, which makes it easy to connect with Arduino.
- The pH sensor board is a power 5v module. If the power is connected, the LED light is turned on.
- The pH sensor measures the range of PH density from 1 to 14.


### DS18B20 Temperature Sensor
<img width="200" src="https://user-images.githubusercontent.com/29790334/36419381-10dc1fb0-1675-11e8-8e61-db84116adbba.png"> </br>
- The power is 3.0-5.5V and includes a waterproof function because it must be in direct contact with water.
- t use in the range from minus 55 degrees to 125 degrees, and it measure from minus 10 degrees to 85 degrees.


### Vertical Liquid Level Sensor
<img width="130" src="https://user-images.githubusercontent.com/29790334/36525074-ceff1d68-17eb-11e8-8fbc-b745d22a0fdf.png"> </br>
- The water level sensor is a vertical liquid level sensor as a water height sensor provided by cooking hack.
- If the water pressure is high, the circular plastic rises up, 
  which means that the water in the aquarium is enough to have a value of 1.


### Adafruit NeoPixel Digital RGBW LED Strip
<img width="200" src="https://user-images.githubusercontent.com/29790334/36541942-dd1a7b86-1822-11e8-9d66-68b57c057678.jpg"> </br>
- The LED is capable of controlling four colors and light of RGBW(Red, Green, Blue, White).
- he power varies by length as 5V, typically 1 meter must supply 5V/2A power, 4 meters must supply 5V/10A power.
- This sensor can be cut and used according to the desired length in the strip type.

## nCube-Aqua Application Development
### Hardware Connection
Adafruit Feather M0 and Sensors wired like picture below. <br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/37506747-9c524530-292e-11e8-8445-bb0dc547553a.png"> </br>

### Adafruit board Detail Connection
<img width="500" src="https://user-images.githubusercontent.com/29790334/37506783-c5823492-292e-11e8-9cae-f497e3991bf0.png"> </br>

### Aquarium Installation Method
Install the external filter. <br/>
<img width="500" src="https://user-images.githubusercontent.com/29790334/37506658-3ddc0464-292e-11e8-99f1-67351bf54fb6.png"> </br>

Install all the sensors in the aquarium. <br/> 
<img width="500" src="https://user-images.githubusercontent.com/29790334/37506633-256e3bf4-292e-11e8-9e8e-dd305f1b91f8.png"> </br>

After connecting the sensor to the board, put it in the case and connect the power. <br/>
<img width="500" src="https://user-images.githubusercontent.com/29790334/37506611-036b03c0-292e-11e8-8ddb-f55053c244ae.png"> </br>

### Mobius Connection
Overall Structure of Mobius and Aquarium.<br/>
<img width="950" src="https://user-images.githubusercontent.com/29790334/37506559-bd05e918-292d-11e8-88b8-c5b57e8f369b.png">

### nCuba-Aqua Arduino sketch
Copy nCube-Aqua.ino Arduino sketch example code under lib/oneM2MClient/examples/nCube-Aquarium to src directory,<br/>
like picture below. <br/>
 <br/>
<img width="350" src="https://user-images.githubusercontent.com/29790334/36543180-55d94e6e-1826-11e8-82b5-d8e497d90346.png">

Add the TasAquarium.h library and create an Aqua object.<br/>
AE-ID is SAqua5, and AE-NAME is aqua5. (Change by user) <br/>
<br/>
<img width="800" src="https://user-images.githubusercontent.com/29790334/37506956-b0d1be4a-292f-11e8-863f-fcc4fb8fb8e6.png">

Set the data upload period of sensors through sensing_interval value. <br/>
For example, you can see that temp is set to 60 seconds.<br/>
<br/>
<img width="730" src="https://user-images.githubusercontent.com/29790334/37507050-1a13376c-2930-11e8-97e0-732b91bddd54.png">

Since you need five Containers to store each sensor data, change the code of buildResource() function as follows. <br/>
The name of Container was changed to each sensor name (temp, ph, waterlevel, feeder, led).<br/>
<br/>
<img width="600" src="https://user-images.githubusercontent.com/29790334/37507081-4e2ef478-2930-11e8-9423-e87a0861d5ea.png">

In order to control the feeder and led, you have to generate subscription resource to notify the data, respectively. <br/>
In the subscription resource creation section, the feeder should be changed to nCube.resource[5].rn,<br/>
the led to nCube.resource [6] .rn to point to the lower resource of the to value.<br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507247-e423807a-2930-11e8-9e1f-39393e7a0f14.png">

In the noti_callback() function, modify the resource number to nCube.resource [8] and nCube.resource [9] <br/>
according to the modified resource structure and control the feeder and led via control_flag. <br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507349-644dbb94-2931-11e8-9e30-4b66fd6307e2.png">

In the setup() function, we call a function that initializes the LED, Temp, WaterLevel, and Feeder values.<br/>
<br/>
<img width="570" src="https://user-images.githubusercontent.com/29790334/37507410-b32a8d00-2931-11e8-8606-11b15773530f.png">

Call the Aqua.loop() function in the loop() function.<br/>
The Aqua.loop() function continues to check the feeder state(on/off).<br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507445-d9d1982c-2931-11e8-8314-c75c1bcaa529.png">

If temp is create_cin, it reads Temperature value and puts it in con variable and prints it. <br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507499-1e3a9338-2932-11e8-8221-11b9d30b5ae6.png">

If ph is create_cin, it reads PHSensor value and puts it in con variable and prints it. <br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507607-bd1037e2-2932-11e8-95d7-39405fca7dac.png">

If waterlevel is create_cin, when the levelstatus is HIGH(1), it is Full, when it is LOW(0),  <br/>
it is Empty after reading WaterLevel value.<br/>
<br/>
<img width="700" src="https://user-images.githubusercontent.com/29790334/37507632-ea7bf66c-2932-11e8-9653-6f91f0ac3a32.png">

In the loop() function, the feeder and led are operated according to the noti value received from Mobius.<br/>
If(control_flag == 2), feeder is controlled and if noti_con is 1, feedFish (1) is activated.<br/>
If(control_flag == 3), LED is controlled and if noti_con is 1, showLED () is activated. <br/>
If noti_con is not 1, stopLED() is activated and LED turns off.<br/>
<br/>
<img width="760" src="https://user-images.githubusercontent.com/29790334/37507702-4669c22e-2933-11e8-9476-227fed7aaaee.png">

### nCube-Aqua Arduino sketch sketch upload & execution
<img width="400" src="https://user-images.githubusercontent.com/29790334/36412628-5e6d83de-165e-11e8-90b2-d0acbfd1ec4b.jpg"> <br/>
Connect Adafruit Feather M0 to PC using usb cable.  <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366447-80c10b7c-1591-11e8-9b4e-ba9b35d92b52.png"> <br/>
To compile and upload, click upload button on PlatformIO tool bar. <br/>

<img width="400" src="https://user-images.githubusercontent.com/29790334/36366448-810362a6-1591-11e8-87e9-758df719d3eb.png"> <br/>
To check whether nCube-Aqua application running or not, open serial monitor.<br/>
click serial monitor button on PlatformIO tool bar. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36372675-0ea0cd62-15a9-11e8-8122-96af873058ab.png"> <br/>
Connect to 'wifi101-XXXX' (different name for each Adafruit Feather M0 board) displayed on the serial monitor using the WiFi of smartphone of laptop. <br/>

<img width="300" src="https://user-images.githubusercontent.com/29790334/36372989-181d332a-15aa-11e8-9781-463fc7836cad.png"> <br/>
And then, open web browser to connect 'http://wifi101.local'. <br/>
Enter the SSID of the AP to be connected under the Network Name, the Password corresponding to the AP below the Passphrase, and connect to the WiFi by clicking the Connect button. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544359-a5369022-1829-11e8-891d-f79fe89d3d15.png"> <br/>
Now nCube-Base2 create resources and upload sensing value. These sequences are displayed in serial monitor. <br/>


### nCube-Aqua Sensing Values Query
To query sensing values, open [Mobius Resource Monitor](http://203.253.128.161:7575).  <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544822-bc4dc70c-182a-11e8-8532-2b34c2aa5511.png"> <br/>
Type AE_NAME variable's value in Resource Path like picture above. <br/>
And click start button. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544825-beeb45ca-182a-11e8-8d4f-6d3518486616.png"> <br/>
You can check the resource structure of the nCube-Aqua application. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544827-c02abb46-182a-11e8-9b55-5f9dbfd2ad6a.png"> <br/>
In Container(cnt), sensing values uploaded.


### nCube-Aqua Feeder & LED Control
To control Feeder and LED, create Content-Instance(cin) on Feeder and LED cnt <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36544831-c1fa605c-182a-11e8-98e7-2984bd3ea8e2.png"> <br/>
To operate feeder, right click on the mouse pointer on the container and click on the create.  <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410013-1ebdd90c-1652-11e8-9939-420bf7d506a7.png"> <br/>
Input number 1 in Content(con), and click create button. <br/>

<img width="350" src="https://user-images.githubusercontent.com/29790334/36545685-c806e8e2-182c-11e8-8009-e12ca3fa456c.jpg"> <br/>
The feeder will fall down through the rotation of the circle container. <br/>

<img width="250" src="https://user-images.githubusercontent.com/29790334/36545890-4d7bdc76-182d-11e8-9a89-c0a9445ecf2b.png"> <br/>
To operate led, right click on the mouse pointer on the container and click on the create. <br/>

<img width="600" src="https://user-images.githubusercontent.com/29790334/36410013-1ebdd90c-1652-11e8-9939-420bf7d506a7.png"> <br/>
You can turn on the LED by typing 1 to Content (con). If you enter a value other than 1, you can turn it off. <br/>