# Intro

As a result of user interest in running mwp on Windows 11 / WSL-G, here's an experiment to see if it's possible. By a Windows neophyte, so if I can install mwp on WSL, anyone can.

# Environment

Windows 11 VM hosted on Arch Linux.

# WSL Installation

* Installed default Ubuntu
* Note that serial ports **still** don't appear to work in WSL (workaround described below)

## Windows / WSL Pre-requisites

None other than the serial port issue, Wayland (GUI) and sound just work.
The serial port problem can be mitigated by a "serial to IP" solution; mwptools provides `ser2udp` for this purpose.

# mwp Installation

If `git` is not pre-installed in WSL, then it will be necessary to install it.

```
sudo apt update && sudo apt upgrade
sudo apt install git
```

Note: `/etc/sudoers` (via `visudo`) was edited to allows the WSL user to run commands as root without asking for a password.

Then it was just a case of cloning the mwp repository and following mwp's instructions (`mwptools/doc/ubuntu-deps.txt`), to install the dependencies, thusly:

```
cp mwptools/doc/ubuntu-deps.txt /tmp/u.sh
chmod +x /tmp/u.sh
# edit /tmp/u.sh for any optional items ...
sudo /tmp/u.sh Y # 'Y' bypasses interactive query / responses
```

Then build and install mwp and optionally the blackbox tools (as `mwptools/doc/ubuntu-deps.txt`). [Build documentation](https://github.com/stronnag/mwptools/wiki/Building-with-meson-and-ninja).

For the optimal blackbox replay, install the [flightlog2x](https://github.com/stronnag/bbl2kml) tools, either from the Github release or build from source in Linux/WSL.

# Running mwp

There is no longer any need to mess around the `DISPLAY` or `udev` settings. No 3rd party X-server, Windows handles all the GUI.

## One off changes

* If you wish to replay blackbox logs, it is necessary to have an IPv6 definition of `localhost`; WSL's `/etc/hosts` does not provide this:

  ```
  # updated in /etc/hosts for ipv6
  ::1   localhost ip6-localhost ip6-loopback
  ```

* Due font differences, it is may be necessary to reduce the font scaling in the mwp 'Flight View' docklet.

  ```
  gsettings set org.mwptools.planner font-fv 10
  # if you still have resizing problems, try 9 ....
  ```

Then you are ready to run mwp.

```
mwp
```

# Serial devices

In order to use a serial device, it is necessary to run a "serial to IP" bridge on the Windows side. This application will need to be white-listed in the Windows firewall.

There are a number of existing solutions that may work; **mwp** provides a `ser2udp` tool that works well.

## Building mwp's `ser2udp`

On the **Linux/WSL side**:

* `cd mwptools/src/samples/s2n`
* `make ser2udp.exe`
* copy `ser2udp.exe` to the ~dark~ Windows side

On the Windows side:

* Use the Windows firewall settings to allow `ser2udp.exe` to accept UDP traffic.
* Run `ser2udp.exe` ; it will autodetect your serial port. By default this listens on UDP port 17071, you can change this by supplying a second parameter, e.g., to use port 34567. In this case, either define the serial port or use `auto` (auto-detect).
  ```
  > ser2udp.exe auto :34567
  ## or just let ser2udp autodetect
  > ser2udp.exe
  External address: fe80::1439:d6de:efcb:97e1%7
  External address: 172.29.32.1
  ```
  The colon is required.
* `ser2udp` will survive removal of USB devices and attempt to re-connect (e.g. if the FC is rebooted).
* You need to kill (^C) `ser2udp` when you're done with it

## Using `ser2udp` in mwp

* You need to know the IP address (or have a hostname for) the Windows WSL endpoint. For my VM, in Windows, `ipconfig` shows:

  ```
  Windows IP Configuration

  Ethernet adapter Ethernet Instance 0:

   Connection-specific DNS Suffix  . : daria.co.uk
   Link-local IPv6 Address . . . . . : fe80::9c90:ac85:9a24:4d7%7
   IPv4 Address. . . . . . . . . . . : 172.31.0.211
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 172.31.0.252

  Ethernet adapter vEthernet (WSL):

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::408b:8018:7a91:d096%17
   IPv4 Address. . . . . . . . . . . : 172.23.128.1
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
  ```

So the address needed on the Linux side is `172.23.128.1`.

`ser2udp` will tell you this, so you don't need to mess around with `ipconfig`. It is probably necessary to have started the WSLg Linux layer before you run `ser2udp`.

Finally, in mwp, set the serial device to `udp://a.b.c.d:17071` (where a.b.c.d is the WSL vEthernet address and 17071 is the port used by `ser2udp.exe`). Now mwp should communicate with the FC via the Windows COM port.

### Example

```
PS C:\Users\win11> .\ser2udp.exe -verbose 1
External address: fe80::68:186f:f6a4:af3c
External address: 172.24.128.1
2021/10/10 20:39:54 Listening on :17071
2021/10/10 20:39:54 Opened COM4
2021/10/10 20:41:33 Closed serial
2021/10/10 20:42:01 Opened COM3
```

* `-verbose 1` causes the serial detection be shown
* First FC device uses 'COM4'
* FC disconnection is detected
* A different FC is detected on `COM3`
* The FC serial (USB) device may be accessed in WSLg/Linux using `udp://172.24.128.1:17071` (IPv4) or `udp://[fe80::68:186f:f6a4:af3c]:17071` (IPv6).

## Automating it

Seems we don't need all that nonsense. We can run `ser2udp.exe` on the Windows side without having started WSL, and when we do, we can determine the WSL address automatically as it's the Linux default gateway. So create a little Linux script like:

```
#!/bin/bash

# The WSL IP is also the default gateway
# Assumes you're running `ser2udp` on the Windows side.
WSLIP=$(ip route show 0.0.0.0/0  | cut -d\  -f3)
exec mwp -d udp://${WSLIP}:17071 $@
```

save it as `~/run-mwp-wsl.sh`, make it executable `chmod +x /run-mwp-wsl.sh`. Then you can run mwp with:
```
~/run-mwp-wsl.sh
```
And if `ser2udp.exe` is running on the Windows side, you'll have access to any plugged in FC.

# Summary

* Better than the prior WSL instances, pity about the lack of support for serial ports (still).

### Connection via `ser2udp` bridge

![Connected](images/win11-a.png)
Note: Older version of `ser2udp` that defaulted to port 7071.

### Terrain / elevation analysis

![Terrain](images/win11-b.png)

### Blackbox replay

![BBL](images/win11-c.png)
Note: The user's compass seems good enough for navigation functions (top right widget comparing GPS CoG v. compass heading).