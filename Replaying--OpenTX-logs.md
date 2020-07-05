OpenTX enables the storage of telemetry logs on a transmitter's SDcard. These logs contain all the (Frsky) telemetry information transmitted from the flight controller.

mwp can replay these logs, in a similar manner to the replay of Blackbox or mwp logs, albeit with less detail and typically at lower data rates.

* Enable Frsky telemetry on the FC
* Enable telemetry logging on the TX

* Post flight, transfer the log from the `LOGS` directory of the SD card to your computer
* Reply the log using the `Replay OTX Log` (or `Load OTX Log` for a "fast-forward" rendering).

There is no reason why this cannot be made to work for other RX type (e.g. Flysky, Crossfire); if you'd like to see this, please provide a log file of reasonable duration and featuring as many flight modes as possible (PH, RTH, WP, Acro etc.). 