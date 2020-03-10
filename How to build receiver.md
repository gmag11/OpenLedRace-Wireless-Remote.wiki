In order to connect remote controllers to OpenLedRace you need an EnigmaIOT gateway acting as a receiver. It simulates wired controllers using ESP32/ESP8266 general purpose I/O pins. Current OpenLedRace implementation allows up to 4 controllers to be connected. EnigmaIOT can cope with a number of nodes much more higher than this number, so it will not be a limitation.

EnigmaIOT is designed as an Arduino library so you will need to build this within this framework.

### Building

The easiest way to build this firmware is using Arduino IDE.

Open [`EnigmaIOT-OLR_GW.ino`](https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/EnigmaIOT-OLR_GW/EnigmaIOT-OLR_GW.ino) in the IDE. You need to have all these libraries installed on your Arduino IDE instance.

Some can be installed with Library Manager

- [CayenneLPP](https://github.com/ElectronicCats/CayenneLPP)
- [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP) (if you are using ESP8266)
- [AsyncTCP](https://github.com/me-no-dev/AsyncTCP) (if you are using ESP32)
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
- [ESPAsyncWifiManager](https://github.com/alanswx/ESPAsyncWiFiManager)
- [ArduinoJSON](https://github.com/bblanchon/ArduinoJson) (version > 6.0.0)

To install these ones you need to download them from repository 
- [EnigmaIOT](https://github.com/gmag11/EnigmaIOT)
- [CryptoArduino](https://github.com/gmag11/CryptoArduino) (forked from [rweather/arduinolibs](https://github.com/rweather/arduinolibs))

#### Building on ESP8266

Before building you will need to have ESP8266 Arduino core installed. If you need it you can follow instructions on their repository [here](https://github.com/esp8266/Arduino#installing-with-boards-manager).

You need to adjust build settings like attached picture.

![image-20200306133651873](https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/img/Arduino%20configuration%20esp8266%20receiver.png?raw=true)



#### Building on ESP32

Make sure you have ESP32 Arduino core installed. If not follow instructions [here](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md).

Adjust settings according your board. This is the one I used.

![image-20200306135608730](https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/img/Arduino%20configuration%20esp32%20receiver.png?raw=true)

### Hardware setup

OpenLedRace runs on an Arduino board. Several boards are compatible. Go to [OLR web site](https://openledrace.net/) for help on how to connect your OpenLedRace setup. In next examples I use an Arduino UNO board.  Remember to adapt input pins to your needs.

#### ESP8266

ESP8266 has to be connected to Arduino board as the next drawing shows. 

<img src="https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/img/Receiver_connection_esp8266_bb.png?raw=true" style="zoom: 50%;" />

Channel 1 is connected to Arduino pin A0, and channels 2 to 4 to the adjacent pins. If you need to change them you need to adjust OpenLedRace code accordingly.

#### ESP32

Using ESP32 has some advantages. First, it will give you higher responsiveness. It may be unnoticeable though. Future improvements may be implemented on ESP32 boards only because it has higher hardware resources.

Current code has pins 14, 27, 26 and 25 on ESP32 board to connect A0, A1, A2, A3 for channels 1 to 4.

Setup is like this.

<img src="https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/img/Receiver_connection_esp32_bb.png?raw=true" style="zoom:100%;" />