# Introduction

mwp provides a Dbus API to permit remote control or monitoring of mwp by third party applications.

Dbus is a common Linux API for inter-process communications, and can be used from most programming langages. `mwptools/samples` provides examples in `python`, `ruby` and `bash`. 

It is intended that that the `ruby` examples cover the majority of the  API and provide canonical examples of usage. 

As this is a developer topic, please raise Github issues if clarification is needed or you have a use case that would benefit from extending the API.

## DBus object and interface

The mwp Dbus API exists on the session bus when mwp is running.

* Object Path: `/org/mwptools/mwp`
* Interface: `"org.mwptools.mwp"`

# Serial Port and Mission management

A set of APIs is provided for remote serial port and mission management.

## Serial Ports

### GetDevices

The `GetDevices` API returns a list of the serial devices known to the mwp instance, as an array of strings.

```
void GetDevices(out string[]device_names) 
```

```
 <method name="GetDevices">
   <arg type="as" name="devices" direction="out"/>
 </method>

```

### ConnectionStatus

The `ConnectionStatus` API returns a boolean status as to whether `mwp` is connected to a serial device, and if connected, the name of the device.

```
bool ConnectionsStatus(out string device_name)
```

```
<method name="ConnectionStatus">
  <arg type="s" name="device" direction="out"/>
  <arg type="b" name="result" direction="out"/>
</method>
```

### ConnectDevice

The `ConnectDevice` API attempts connection to the given device, and returns the status of the operation (`true` => connected).

```
bool ConnectDevice(string device_name)
```

```
<method name="ConnectDevice">
  <arg type="s" name="device" direction="in"/>
  <arg type="b" name="result" direction="out"/>
</method>
```

### ClearMission

### LoadMission

### UploadMission 

### UploadMission

### SetMission


... more details to follow ...

## Flight Status and geo-location information

A set of APIs is providedfor synchronous and asynchronous (signals, event by event) notification of vehicle status and location. A use case might be to drive an antenna tracker.

### GetStateNames

### GetState

### GetHome

## GetLocation

### GetSats

### HomeChanged

### LocationChanged

### StateChanged

### SatsChanged

... details to follow ...

## Application Status

### Quit

The `Quit` signal is issued when mwp exits, allowing a dependent application to close down gracefully or take action to wait for the bus to reappear.

```
Quit()
```

```
<signal name="Quit">
</signal>
```

## Properties

### DbusPosInterval

... details to follow ...

# Examples

* `samples/mwp-dbus-test.sh`
* `samples/mwp-dbus.rb`
* `samples/mwp-dbus.py`
* `samples/mwp-dbus-loc.rb`
* `samples/mwp-dbus-loc.py`
* `samples/mwp-dbus-to-gpx.rb`

# Introspection

Not withstanding the state of the documentation, it is possible introspect the API. Note that mwp must be running for the API to exist.

```
# Note samples/mwp-dbus-loc.rb also provides introspection.
$ samples/mwp-dbus-test.sh introspect

<!DOCTYPE node PUBLIC "-//freedesktop//DTD D-BUS Object Introspection 1.0//EN"
                      "http://www.freedesktop.org/standards/dbus/1.0/introspect.dtd">
<!-- GDBus 2.60.2 -->
<node>
  <interface name="org.freedesktop.DBus.Properties">
    <method name="Get">
      <arg type="s" name="interface_name" direction="in"/>
      <arg type="s" name="property_name" direction="in"/>
      <arg type="v" name="value" direction="out"/>
    </method>
    <method name="GetAll">
      <arg type="s" name="interface_name" direction="in"/>
      <arg type="a{sv}" name="properties" direction="out"/>
    </method>
    <method name="Set">
      <arg type="s" name="interface_name" direction="in"/>
      <arg type="s" name="property_name" direction="in"/>
      <arg type="v" name="value" direction="in"/>
    </method>
    <signal name="PropertiesChanged">
      <arg type="s" name="interface_name"/>
      <arg type="a{sv}" name="changed_properties"/>
      <arg type="as" name="invalidated_properties"/>
    </signal>
  </interface>
  <interface name="org.freedesktop.DBus.Introspectable">
    <method name="Introspect">
      <arg type="s" name="xml_data" direction="out"/>
    </method>
  </interface>
  <interface name="org.freedesktop.DBus.Peer">
    <method name="Ping"/>
    <method name="GetMachineId">
      <arg type="s" name="machine_uuid" direction="out"/>
    </method>
  </interface>
  <interface name="org.mwptools.mwp">
    <method name="GetStateNames">
      <arg type="as" name="names" direction="out"/>
      <arg type="i" name="result" direction="out"/>
    </method>
    <method name="GetHome">
      <arg type="d" name="latitude" direction="out"/>
      <arg type="d" name="longitude" direction="out"/>
      <arg type="d" name="altitude" direction="out"/>
    </method>
    <method name="GetLocation">
      <arg type="d" name="latitude" direction="out"/>
      <arg type="d" name="longitude" direction="out"/>
      <arg type="d" name="altitude" direction="out"/>
    </method>
    <method name="GetState">
      <arg type="i" name="result" direction="out"/>
    </method>
    <method name="GetSats">
      <arg type="y" name="nsats" direction="out"/>
      <arg type="y" name="fix" direction="out"/>
    </method>
    <method name="SetMission">
      <arg type="s" name="mission" direction="in"/>
      <arg type="u" name="result" direction="out"/>
    </method>
    <method name="LoadMission">
      <arg type="s" name="filename" direction="in"/>
      <arg type="u" name="result" direction="out"/>
    </method>
    <method name="ClearMission">
    </method>
    <method name="GetDevices">
      <arg type="as" name="devices" direction="out"/>
    </method>
    <method name="UploadMission">
      <arg type="b" name="to_eeprom" direction="in"/>
      <arg type="i" name="result" direction="out"/>
    </method>
    <method name="ConnectionStatus">
      <arg type="s" name="device" direction="out"/>
      <arg type="b" name="result" direction="out"/>
    </method>
    <method name="ConnectDevice">
      <arg type="s" name="device" direction="in"/>
      <arg type="b" name="result" direction="out"/>
    </method>
    <signal name="HomeChanged">
      <arg type="d" name="latitude"/>
      <arg type="d" name="longitude"/>
      <arg type="d" name="altitude"/>
    </signal>
    <signal name="LocationChanged">
      <arg type="d" name="latitude"/>
      <arg type="d" name="longitude"/>
      <arg type="d" name="altitude"/>
    </signal>
    <signal name="StateChanged">
      <arg type="i" name="state"/>
    </signal>
    <signal name="SatsChanged">
      <arg type="y" name="nsats"/>
      <arg type="y" name="fix"/>
    </signal>
    <signal name="Quit">
    </signal>
    <property type="u" name="DbusPosInterval" access="readwrite"/>
  </interface>
</node>
```
