# Intro

As a result of user interest in running mwp on Windows 10 / WSL (see [RC Groups](https://www.rcgroups.com/forums/showpost.php?p=41156443&postcount=445) and [Github issue](https://github.com/stronnag/mwptools/issues/52)), here's an experiment to see if it's possible. By a Windows neophyte, so if I can install mwp on WSL, anyone can.

# Environment

A Microsoft time limited "Windows Development Evaluation" virtual machine (in particular WinDev1903Eval) was used for this article. There's no reason why the conclusions presented should not also apply to native Windows 10. As the Eval VM is time limited, and installing it / configuring it is painful beyond belief, it is unlikely that this experiment will be repeated.

# WSL Installation

The VM came with WSL / Ubuntu 18.04-2 already installed. The installation / invocation of WSL in native Windows 10 is well documented, so there's nothing more to add here.

## Windows / WSL Pre-requisites

As mwp requires a X server, it is necessary to install a Windows' X server. [Vcxsvr](https://sourceforge.net/projects/vcxsrv/) is the recommended solution. 

For this experiment:

* Vcxsrv was configured as:
  * disable native OpenGL
  * Multiple Windows
  * Start no client

Allow connections in the Windows firewall for the local network. Do this for any subsequent Windows firewall dialogues as well.

As a result of the decision to disable native OpenGL, the following package was installed in the WSL instance:

```
sudo apt install mesa-utils
```

(note: this may or may not be the best solution)
  
## WSL / Linux pre-requisites

In order to address some issues of WSL v. a native / VM Linux install, the following packages were installed in WSL/Linux:

```
sudo apt install dbus-x11
sudo apt install libxml2-utils
```

# mwp Installation

The Microsoft VM had `git` pre-installed in WSL, if this is not the case, then it will be necessary to install it.

```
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

Then build and install mwp and optionally the blackbox tools (as `mwptools/doc/ubuntu-deps.txt`).

# Running mwp

There are a couple of things that are necessary, either a one-off or on each restart of WSL.

## On each restart of WSL

Set the DISPLAY (you can add this to `.bashrc`).

```
export DISPLAY=:0
```
It appears necessary to manually start the `dbus` service:

```
 sudo service dbus start
```

Note: There are various hacks described on the internet to automate this.

## One off changes

Due to limitations of the Windows window manager running X applications, and in particular font differences, it is necessary to reduce the font scaling in the mwp 'Flight View' docklet.

```
gsettings set org.mwptools.planner font-fv 10
# if you still have resizing problems, try 9 ....
```

Note: Contrary to the reports in [#52](https://github.com/stronnag/mwptools/issues/52), this works (at least if you've started the dbus service).

It is probably also wise to remove the NetworkManager dependency:

```
gsettings  set org.mwptools.planner ignore-nm  true
```

Then you can run mwp. 

```
mwp 
```

The screenshot shows it replaying a blackbox log.

![mwp on WSL](images/mwp-wsl.png)


# Limitations

* Interaction with the UI sucks, in particular resizing dock panels is a bit 'hit and miss'
* Auto-detection of serial devices is unlikely to work.
* If you want audio, please research the well documented Windows's [pulseaudio hacks](https://token2shell.com/howto/x410/enabling-sound-in-wsl-ubuntu-let-it-sing/) --- yes, it works (sort of).

# Summary

* I'm surprised as to how well it works. I don't often say "Well done Microsoft", but it's justified here.
* However, compared to native Linux (or even a Linux guest VM in a Windows host), it's a frustrating experience, largely due to interaction with the window manager (which is not a advertised / vendor supported WSL capability), audio etc. 
* Ultimately, interesting experiment, but not really usable for anything serious.
* [Cygwin](https://github.com/stronnag/mwptools/wiki/mwp-on-cygwin) is a better solution for running mwp in Windows.

