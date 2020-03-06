In order to connect remote controllers to OpenLedRace you need an EnigmaIOT gateway acting as a receiver. It simulates wired controllers using ESP32/ESP8266 general purpose I/O pins. Current OpenLedRace implementation allows up to 4 controllers to be connected. EnigmaIOT can cope with a number of nodes much more higher than this number, so it will not be a limitation.

EnigmaIOT is designed as an Arduino library so you will need to do build this within this framework.

### Building

The easiest way to build this firmware is using Arduino IDE.

Open `EnigmaIOT-OLR_GW.ino` in the IDE. You need to have all these libraries installed on your Arduino IDE instance.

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



![image-20200306133031067](Arduino configuration esp8266.png)