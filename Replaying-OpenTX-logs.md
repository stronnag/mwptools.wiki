OpenTX enables the storage of telemetry logs on a transmitter's SDcard. These logs contain all the (Frsky) telemetry information transmitted from the flight controller.

mwp can replay these logs, in a similar manner to the replay of Blackbox or mwp logs, albeit with less detail and typically at lower data rates.

* Enable Frsky telemetry on the FC
* Enable telemetry logging on the TX

* Post flight, transfer the log from the LOGS directory of the SD card to your computer
* Replay the log using the Replay OTX Log (or Load OTX Log for a "fast-forward" rendering).

Note that the application that parses the OpenTX logs (`otxlog`) is not built / installed by default. In order to use this function:

* Install the `Go` language, e.g. for Debian / Ubuntu:
```
apt install golang-go
```
* Navigate to the `mwptools/otxlog` directory, and build / install
```
cd mwptools/otxlog
make && sudo make install
```
In addition to replaying OpenTX logs into mwp (via LTM), `otxlog` may be used standalone to convert OpenTX logs into GPX (e.g. for visualisation in Google Earth). 

```
# generate GPX file "my-flight.gpx" from OpenTX log  "MrFloaty-2020-07-05.csv"
otxlog --gpx my-flight.gpx MrFloaty-2020-07-05.csv
```

There is no reason why this cannot be made to work for other RX type (e.g. Flysky, Crossfire); if you'd like to see this, please provide an OpenTX log file of reasonable duration and featuring as many flight modes as possible (PH, RTH, WP, Acro etc.), preferably via the github issue [#76](https://github.com/stronnag/mwptools/issues/76)

And, as oxtlog is a golang application, it's easily built for other OS (MacOS, FreeBSD, Windows) if you want an easy way to convert OpenTX logs into GPX.
