Remote controllers use EnigmaIOT protocol to send button push and release state changes. It makes receiver to set its output accordingly with very low latency.

Each controller consist in an ESP8266 board, a button and a 18650 battery shield. You can use Wemos D1 mini due its low price and compactness.

![](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/18650-Battery-Shield.jpg)

There are some 18650 shields that have an ESP8266 built in. I've not used one of them but it would make buildind the hardware extremely easy.

![](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/18650-Battery-Shield-with-esp8266.jpg)

You will need 2 controllers at least, but you can use only one for testing. OpenLedRace allows up to 4 remotes.

### Building

The easiest way to build this firmware is using Arduino IDE.

Open [`EnigmaIOT-OLR_Remote.ino`](https://github.com/gmag11/OpenLedRace-Wireless-Remote/blob/master/EnigmaIOT-OLR_Remote/EnigmaIOT-OLR_Remote.ino) in the IDE. You need to have all these libraries installed on your Arduino IDE instance.

Some can be installed with Library Manager

- [CayenneLPP](https://github.com/ElectronicCats/CayenneLPP) by [@ElectronicCats](https://twitter.com/electronicats)
- [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP) (if you are using ESP8266)
- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
- [ESPAsyncWifiManager](https://github.com/alanswx/ESPAsyncWiFiManager)
- [ArduinoJSON](https://github.com/bblanchon/ArduinoJson) (version > 6.0.0)
- [DebounceEvent](https://github.com/xoseperez/debounceevent) by [@xoseperez](https://twitter.com/xoseperez)

To install these ones you need to download them from my repository 
- [EnigmaIOT](https://github.com/gmag11/EnigmaIOT)
- [CryptoArduino](https://github.com/gmag11/CryptoArduino) (forked from [rweather/arduinolibs](https://github.com/rweather/arduinolibs))

#### Building on ESP8266

Before building you will need to have ESP8266 Arduino core installed. If you need it you can follow instructions on their repository [here](https://github.com/esp8266/Arduino#installing-with-boards-manager).

You need to adjust build settings like attached picture.

![image-20200306133651873](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/Arduino%20configuration%20esp8266%20controller.png)



### Hardware setup

ESP8266 has to be connected to Arduino board as the next drawing shows. I did not find a 18650 battery shield on Fritzing and I use this. **You do need at least a 3.7V 18650 battery to run this controller**.



![](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/Controller_connection.png)

In order to make an usable controller, I've designed an ergonomic case to fit everything inside. Design is open source too. It is included in [this repository](https://github.com/gmag11/OpenLedRace-Wireless-Remote/tree/master/Remote-Case).

![](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/Controller-case-with-cover_2.jpg)



![](https://raw.githubusercontent.com/gmag11/OpenLedRace-Wireless-Remote/master/img/Controller-case-without-cover.jpg)