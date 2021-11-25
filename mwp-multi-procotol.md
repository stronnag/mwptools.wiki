# Multi Protocol selection

## Overview

From 4.317.587 (2021-11-21), mwp does away with some of the weirdness around serial protocols (e.g. having to separately specify `--smartport` in order to use S-Port telemetry).

Instead, there is now a protocol drop-down that allows the user to select the in-use serial protocol.
![dropdown0](images/proto_dropdown-1.png)

Offering:
![dropdown1](images/proto_dropdown-0.png)

## Usage

| Item | Usage |
| ---- | ----- |
| Auto | Auto-detects the protocol from the items that follow. Note that MPM cannot (yet) be auto-detected reliably, and must be explicitly selected).|
| INAV | INAV protocols, MSP, LTM and MAVLink. Legacy behaviours |
| S-Port | Smartport telemetry, previously required `--smartport` options. Expects a non-inverted stream |
| CRSF | Crossfire Telemetry. |
| MPM | Multi-Protocol-Module telemetry. The output from an EdgeTX / OpenTX radio with a multi-protocol module, FrSky Smartport or Flysky 'AA' via the EdgeTX / OpenTX "Telem Mirror" function. Is not auto-detected, must be explicitly selected. |

### Notes

* For radar functions (inav-radar, ADSB), it is necessary to set the `--radar-device=`. Leave the protocol selector at 'Auto'.
* For telemetry forwarding, it is necessary to set the `--forward-to=`. Leave the protocol selector at 'Auto'.
* For FlySky MPM telemetry, the inav CLI setting `set ibus_telemetry_type = 0` is required; any other `ibus_telemetry_type` value will not work.

### Auto-detection

* INAV (MSP, LTM, MAVLink) auto-detection should be reliable (legacy function).
* S-Port and CRSF may be less reliably detected.
* MPM is not auto-detected. This may change if EdgeTX merges an [extant PR](https://github.com/EdgeTX/edgetx/pull/1115)
* It is recommended that for S-Port, CRSF and MPM, the desired protocol is set explicitly (not left at "Auto").
