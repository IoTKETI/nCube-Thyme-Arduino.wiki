# nCube:Thyme for Arduino - Application : nCube-Base2

## 하드웨어
1. [Adafruit Feather M0](https://www.adafruit.com/product/3010)
- Cortex M0 프로세서
- SPI, I2C, UART 통신 지원
- 802.11bgn 을 지원하는 Atmel WINC1500 WiFi 칩
2. [CCS811 대기질 센서](https://www.adafruit.com/product/3566)
- 대기중의 CO2, TVOC(총 유기 휘발성 화합물), 온도 값 측정
- 측정값은 I2C 통신을 이용해 보드로 업로드
3. RGB LED
- 적색, 녹색, 청색 3개의 LED 내장
- R,G,B 핀의 입력에 따라 각 LED 빛을 냄

## 하드웨어의 연결
<img width="666" alt="2017-11-04 11 20 14" src="https://user-images.githubusercontent.com/29790334/32718856-ced02dbc-c8a1-11e7-8b73-051e48a732f4.png">

## 소프트웨어
1. 아두이노 개발 도구 열기
2. [OneM2MClient 라이브러리 다운로드](https://github.com/IoTKETI/nCube-Thyme-Arduino.git)받고, 개발 도구의 라이브러리 폴더로 옮기기
3. OneM2MClient 의 examples 폴더에서 nCube-base2 예제 스케치 열기
4. 다른 기기와의 충돌을 피하기 위해 AE-ID 수정하기

## nCube-base 실행
1. micro USB 케이블로 adafruit feather M0와 PC 연결
2. 스케치 컴파일, 업로드
3. 시리얼 모니터를 실행해 AP 모드의 adafruit feather M0의 SSID를 확인하고, 해당 SSID를 통해 WiFi로 접속하여 adafruit feather M0가 사용할 WiFI 설정

## CO2값 확인과 LED 제어
1. [Mobius Resource Monitoring Tool](http://203.253.128.161:7575/#!/monitor)를 열고, AE-ID 입력
2. Co2 컨테이너 내의 CO2, TVOC, 온도 값 확인
3. led 컨테이너 내에 cin을 생성하여 led 제어
