## Overview

The **mwptools** suite is built using the [meson](https://mesonbuild.com/SimpleStart.html) and [ninja](https://ninja-build.org/) toolchain. For most users these will be automatically provided by a `build-essentials` type of package transparently to the user.

Prior to late May 2021, the build system used a convoluted `Makefile`.

## Rationale

In it's early days, `make` was a suitable build tool. As **mwptools** has gained in features and functionality, this has become un-maintainable.
The migration to `meson` and `ninja` solves this problem and allows the project structure to be rationalised.

## Usage

### Migration

Please ensure your extant mwptools instance does not have untracked files:

```
git clean -fd -fx
git pull
```

### First time

Set up the `meson` build system from the top level:

```
meson build --buildtype=release --strip [--prefix /usr]
```
* For most Linux users, set `--prefix /usr`
* For FreeBSD (*BSD), don't set `--prefix` as the default (`/usr/local`) is needed
* For a user / non-system install, set `--prefix $HOME/.local`
  - This will install the binaries in `$HOME/.local/bin`, which should be added to `$PATH` as required. 

### Build and update

```
cd build
ninja && ninja install
``` 
### Legacy

For now, the legacy `Makefiles` remain, and can be used similar to before, e.g. :

```
cd mwptools/src
make && sudo make install
```
At some stage, at least the top level Makefile will be removed.

