Arduino Setup for ESP8266 :

*     Install the Arduino IDE 1.6.4 or greater from : https://www.arduino.cc/en/Main/Software
*     To Install the ESP8266 Board Package, go to : File->Preferences from menu.
*     Add http://arduino.esp8266.com/stable/package_esp8266com_index.json to Additional Boards Manager URLs.
*     Go to Boards Manager from Tools->Board->Boards Manager.
*     Search for esp8266 and install.
*     Now you are able to select esp8266 as a board from Tools->Board.
*     Select "Generic ESP8266 Board" as board, 80 MHz as CPU Frequency, 4M (1M SPIFFS) as Flash Size.
*     To be able to write SW on device and get traces, select a proper device path from Port section.
*     For linux users, add your user to the group of dialout to enable serial comm.

Required Arduino Libraries for Actuator:

*     To install arduino libraries use Sketch->Include Libraries->Library Manager or Add .ZIP Library.
*     PubSubClient for MQTT : https://github.com/knolleary/pubsubclient/
*     Optional : ArduinoWebSocket : https://github.com/Links2004/arduinoWebSockets
    

