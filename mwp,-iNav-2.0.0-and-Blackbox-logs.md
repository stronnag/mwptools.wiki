On 2018-07-08, unfortunately during the public RC cycle, iNav changed (for the better) the way that Voltage (vBat) and Current (amperage) are recorded in blackbox logs. This means that if you use `blackbox_decode` on an iNav generated blackbox log where the firmware version is recorded as "2.0.0" (this includes any development build since 1.9.1 was released as well as the 2.0.0 RC series), then voltage and current may be displayed incorrectly.

At some stage there will be an official iNav Blackbox tool set; in addition to voltage there are other anomalies; in the meanwhile you can address some of these issues by:

* Building your own blackbox-tools having applied the patch set from [mwptools/samples/consolidated-blackbox-inav.dif](https://github.com/stronnag/mwptools/blob/master/samples/consolidated-blackbox-inav.dif)

* For 64bit Linux, 32bit Linux and 64bit FreeBSD, there are a set of binaries with this patch set included. [Binary archive download](data/inav2-mwp_blackbox_decode.tar.xz)

If you wish to rename the patched excutable file to something other than `blackbox_decode` (for example `inav_blackbox_decode`), then you can inform the mwp replay function with a gsetting:
```
gsettings set  org.mwptools.planner blackbox-decode inav_blackbox_decode
```
The above patchset (and binary archive) patch the following:
* iNav 2.0.0 voltage and current representation
* displays full set of iNav failsafe states
* increase the number of logs parsed per file from 31 to 128. 

Once there is an official [Inav blackbox-tools](https://github.com/iNavFlight/blackbox-tools) release, these workarounds (patchset, prebuilt images) will be removed and the advice  in this article amended to use the official tool.