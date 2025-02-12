# mwp Gtk4 and pointy labels

One of the most obvious UX regressions from the otherwise excellent [libshumate](https://gitlab.gnome.org/mlundblad/libshumate) was the lack of "alignment" for map symbols, such that one could have a "hot spot" other than at the geometrical centre of the symbol.

It now looks as if the [symbol alignment merge request](https://gitlab.gnome.org/GNOME/libshumate/-/merge_requests/160) will be merged; but without significant delay due to the GNOME 48 feature freeze.

In the meantime, it is possible to build mwp with "pointy labels", though it requires some effort.

## Create patched `libshumate`

* Clone the [libshumate](https://gitlab.gnome.org/mlundblad/libshumate) repository
* Download [MR#160 as a patch file][https://gitlab.gnome.org/GNOME/libshumate/-/merge_requests/160.patch).
* Create a new `libshumate` branch to apply the patch
  ```
  patch -p1  < 160.patch
  ```
* Commit the patched files `git commit -a -m 'patch markers'`
* Build and install (by default to `~/.local/`)
  ```
  meson setup _align --prefix=~/.local
  ninja -C _align install
  ```

## Build mwp to use the patched library

In the mwptools source directory:

```
export PKG_CONFIG_PATH=$HOME/.local/lib/pkgconfig:$PKG_CONFIG_PATH
meson setup _align --strip --prefix=~/.local -Dpointy-labels=true -Dextra-vapi-path=$HOME/.local/share/vala/vapi
ninja -C _align install
```

## Example

![image](https://github.com/user-attachments/assets/278a7961-21aa-4643-9810-818d95303611)

![image](https://github.com/user-attachments/assets/1ecf4c34-5ee5-4940-8b3d-52ae3744d22b)


