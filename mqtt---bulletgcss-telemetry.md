mwp works with the web-based Ground Control Station [BulletGCSS](https://bulletgcss.fpvsampa.com/) MQTT protocol, tested with both a `fl2mqtt` simulation and a recorded live session.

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
make && sudo make install
```

Once built with the mosquitto MQTT library, you can use an MQTT URL as a device name, for example for the demo that runs every other hour (00:00, 02:00 .. 22:00) UTC on `broker.emqx.io` with topic `org/mwptools/mqtt/otxplayer`, the mqtt URI for mwp would be:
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
* As mwp uses a pseudo-URL for the broker,topic etc, the topic should comply with rules for a URL rather than the more relaxed MQTT topic specification. This is a feature.

MQTT looks like an incredibly elegant solution to long range telemetry.

More information on the [BulletGCSS website](https://bulletgcss.fpvsampa.com/) and [BulletGCSS wiki](https://github.com/danarrib/BulletGCSS/wiki)


![Screenshot-20210126180428-1547x909](https://user-images.githubusercontent.com/158229/105900626-37fef400-6014-11eb-9807-116f3198bc6b.png)