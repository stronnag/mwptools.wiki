# mwp Gtk4 and pointy symbols

One of the most obvious UX regressions from the otherwise excellent [libshumate](https://gitlab.gnome.org/mlundblad/libshumate) was the lack of "alignment" for map symbols, such that one could have a "hot spot" other than at the geometrical centre of the symbol.

There are now two Shumate MR (Merge Requests) to address thiss:
* [#160](https://gitlab.gnome.org/GNOME/libshumate/-/merge_requests/160), quite old, which I expect to be superseded by:
* [#258](https://gitlab.gnome.org/GNOME/libshumate/-/merge_requests/258)

In the meantime, it is possible to use mwp with "pointy symbols", though it requires some effort. In particular, it is necessary to build a custom `libshumate` incorporating one of the above MRs.

## Shumate build dependences

* install `gperf` and `gobject-introspection`

## Create patched `libshumate`

* Clone the [libshumate](https://gitlab.gnome.org/mlundblad/libshumate) repository
* `cd libshumate`
* Download [MR#258 as a patch file](https://gitlab.gnome.org/GNOME/libshumate/-/merge_requests/258.patch). (you can substitute 160 for 258 is you wish).
* Create a new `libshumate` branch to apply the patch
  ```
  git checkout -b hotspot
  patch -p1  < 258.patch
  ```
* Commit the patched files `git commit -a -m 'patch markers'`
* Build and install (to `~/.local/`, this will save having a custom `LD_LIBRARY_PATH` for mwp)
  ```
  meson setup _align --prefix=$HOME/.local --libdir=$HOME/.local/lib -Dgtk_doc=false -Dsysprof=disabled
  ninja -C _align install
  ```

## Enabling mwp to use the patched library

The only thing necessary is that mwp can load the updated `libshumate`.

* If you have a local mwp install and a local libshumate install, no further action is necessary.
* Otherwise, use the `LD_LIBRARY_PATH` environment variable to prioritise the updated `libshumate`.

### Windows Caveats

Windows really doesn't really / easily have an equivalent of `rpath` / `LD_LIBRARY_PATH` / `LD_PRELOAD`, so to avoid having to overwrite the system `libshumate`:

* Run mwp from the build directory, having added the patched library to `PATH`

```
$ PATH=$HOME/.local/lib:$PATH  <path_to_mwptools>/_align/mwp
```
Which can then be saved as an alias:
```
# Use your path, not mine ...
$ alias pointy='PATH=$HOME/.local/lib:$PATH $HOME/Projects/mwptools/_align/mwp'
$ pointy
# Add the alias to ~/.bash_aliases ....
```

## Example

![image](https://github.com/user-attachments/assets/278a7961-21aa-4643-9810-818d95303611)

![image](https://github.com/user-attachments/assets/1ecf4c34-5ee5-4940-8b3d-52ae3744d22b)

### GCS Icon

Where [user defined override icons](https://www.daria.co.uk/mwptools/mwp-Configuration/#settings-precedence-and-user-updates) is used, it is possible to set the location of the "hot spot" in a SVG icon.

Hot spot location uses the GTK `xalign` and `yalign` parameters. There are floating point numbers in the range (0.0 - 1.0) defining a coordinate system where (0,0) is top left and (1,1) is bottom right. These values are set using special tags (`mwp:xalign` and `mwp:yalign`) in the icon's `svg` element:

Given the header:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink"
     xmlns:mwp="http://www.daria.co.uk/namepaces/mwp"
     mwp:yalign="0.83"
     width="48" height="48" viewBox="0 0 48 48">
```

The GCS icon (co-incident with the home icon) has its hot spot at the bottom of the blue shape (same as the pointy bit of the brown home icon).

![image](https://github.com/user-attachments/assets/038c9dbe-e41d-4c73-8a2a-af8a8f94e421)
