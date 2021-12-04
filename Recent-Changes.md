# "Rolling" release note

As mwptools does not really make releases (though there is a somewhat current `.deb` file), this page provides notice of significant changes.
If you want to see the gory details, Github provides a [formatted commit log](https://github.com/stronnag/mwptools/commits/master).

## 2021-12-04 (development branch)

* Supports [CRSF (Crossfire)](mwp-multi-procotol) telemetry
* Supports [MPM (Multi-Protocol-Module)](mwp-multi-procotol) telemetry (EdgeTX, OpenTX)
* Improved protocol detection (see [wiki article](mwp-multi-procotol))
* Improved Terrain Analyse mission generation (particularly for RTH).
* Allow multiple [radar](mwp-Radar-View) devices (e.g. inav-radar and ADS-B device).
* Provides radar (ADS-B) [proximity alerts](mwp-Radar-View)
* Provides `mwp-log-replay` (for logs captured by `mwp-serial-cap` or `mwp` raw logs).
* Supports streaming (FPV) or file / web (DVR) [video replay](mwp_video_player) in GCS and BBL replay modes.
* The old ruby `replay_bbox_ltm.rb` script is no longer supported; blackbox replay requires the [fl2ltm](https://github.com/stronnag/bbl2kml) tool.

Please see the [video replay](mwp_video_player) article, as it decribes a couple of new dependencies.

#### New dependency

The video replay capability requires a new dependency

* Arch Linux `sudo pacman -S gst-plugins-base-libs`
* Debian / Ubuntu `sudo apt install libgstreamer-plugins-base1.0-dev`
* Other distro -- consult the package manager

## 2021-11-08

* Supports inav 4.0 [multi-mission](inav-4.0-multi-mission)

## 2021-10-31

* "Favourite" places editor : The places file is a delimited (CSV) file that defines a list of "shortcut" home locations used by the "View / Centre on Position ..." menu item. It consists of a Name, Latitude, Longitude and optionally zoom level, separated by a TAB,|,: or ;. Note that positions may be localised the file and must NOT use . as a field separator.
  There is now a graphical editor (via the  "View / Centre on Position ..." menu item); in addition, to properly support localisation `,` is no longer recognised as a field separator, so extant files will need updating (this is automated).
* Bash completion files are correctly installed for local installs.

## 2021-10-20

* Removal / replacement of obsolete tools (otxlog et al).

`otxlog` has morphed into one of the [flightlog2x](https://github.com/stronnag/bbl2kml) tools (this projects provides binary releases). As the command line options are different, the older stuff which was not maintained is removed.
This now means there is a single, consistent maintained toolset that replays Blackbox, OpenTX, BulletGCSS and Ardupilot `.bin` logs in a coherent manner  (as well as doing other things like generating beautiful KMLs from logs, log2mission etc.).

The replay menu option is enabled by having  [fl2ltm](https://github.com/stronnag/bbl2kml) somewhere on `$PATH`; `fl2ltm` will enable BBL, OTX, Bullet and Ardupilot logs . The older BBL script remains for now, but is not maintained and will be removed at some stage.
BBL also requires [`blackbox_decode`](https://github.com/iNavFlight/blackbox-tools) to be available; Ardupilot requires their [`mavlogdump.py` script](Replaying-Ardupilot-logs). If these additional tools are missing, their menu options will be disabled.

* `otxlog` is replaced by `fl2ltm`
* `bbsummary` is replaced by `flightlog2kml -summary`

![image](https://user-images.githubusercontent.com/158229/139197440-b7e2810f-fccd-4fac-ad61-0c0b92c2ac49.png)
