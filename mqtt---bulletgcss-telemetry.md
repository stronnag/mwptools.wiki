There is now an experimental  `mqtt_telemetry` branch, which works with the web-based Ground Control Station [BulletGCSS](https://bulletgcss.fpvsampa.com/) MQTT protocol, tested with both a `fl2mqtt` simulation and a recorded live session.

The MQTT component is build if `mosquitto` (a MQTT library) is detected.
```
## Debian / Ubuntu ##
sudo apt install libmosquitto-dev

## Arch ##
sudo pacman -S mosquitto
``` 

Then
```
cd mwptools
git pull
git checkout mqtt_telemetry
make 
sudo make install
```

Now you can use an MQTT URL as a device name, for example for the demo that runs every other hour (00:00, 02:00 .. 22:00) UTC on `broker.emqx.io` with topic `org/mwptools/mqtt/otxplayer`, the mqtt URI for mwp would be:
```
mqtt://broker.emqx.io/org/mwptools/mqtt/otxplayer
```
Or in general:
```
mqtt://[user[:pass]@]broker[:port]/topic[?cafile=file]
```
Note:
* port is the mqtt port (typically and by default 1883), not the websocket port.
* if you want to use TLS, then the port will be different, often 8883, and you'll need to provide the broker's CA file. 

MQTT loks like an incredibly elegant solution to long range telemetry.

![Screenshot-20210126180428-1547x909](https://user-images.githubusercontent.com/158229/105900626-37fef400-6014-11eb-9807-116f3198bc6b.png)