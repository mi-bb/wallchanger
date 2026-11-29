# Wall Changer

[![Release](https://img.shields.io/github/v/release/mi-bb/wallchanger?include_prereleases&style=)](https://github.com/mi-bb/wallchanger/releases/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-orange.svg)](https://www.gnu.org/licenses/gpl-3.0)
![Last Commit](https://img.shields.io/github/last-commit/mi-bb/wallchanger)
[![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](https://www.linux.org)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-AB2B28?logo=freebsd&logoColor=fff)](https://www.freebsd.org)
[![GTK](https://img.shields.io/badge/GTK-73A0D0?logo=GTK&logoColor=fff)](https://www.gtk.org)

## Contents

- [About](#about)
- [Requirements](#requirements)
- [Installation and running](#installation-and-running)
  - [Installing from release packages](#installing-from-release-packages)
  - [Building with CMake](#building-with-cmake)
- [License](#license)

## About

[Wall Changer](https://www.nongnu.org/wallchanger/) is an automatic wallpaper changer. The user can select
images to use as wallpapers, the command used to set the wallpaper, and
the wallpaper change interval.

The program works on GNU/Linux and FreeBSD.

### Supported wallpaper search pages:

 - wallhaven.cc
 - Wikimedia Commons
 - Openverse
 - Art Institute of Chicago
 - The Metropolitan Museum of Art
 - NASA Image and Video Library
 - Smithsonian Open Access

None of them needs an API key. A Wallhaven key is only used for NSFW
results, and Smithsonian searches use a shared demo key with a low request
limit until you set your own free [api.data.gov](https://api.data.gov/signup/)
key in the service settings.

The author, license and source page of every downloaded image are saved in
`~/.cache/wchanger/iinfo/<image file name>.json`.

### Remote live wallpapers

Instead of a list of chosen images, the "Remote live" page lets the daemon
get every wallpaper from online services by itself:

 - Bing image of the day
 - Wikimedia Commons picture of the day
 - Wallhaven random wallpaper, optionally narrowed with keywords

With "Random wallpaper change" every change uses a randomly chosen service,
without it the selected services are used one after another. The image size
is chosen for the screen size, which the configuration window detects and
saves. Downloaded images are kept in `~/.cache/wchanger/wallpapers` (the 100
newest), so an image of the day is downloaded only once. When no service can
be reached the present wallpaper stays and the daemon tries again a minute
later. The page visible when settings are saved is the wallpaper source the
daemon uses.

<img src="other/wallchanger-scr-0.png" alt="Screenshot 1" style="width: 517px;">

<img src="other/wallchanger-scr-1.png" alt="Screenshot 2" style="width: 517px;">

<img src="other/wallchanger-scr-2.jpg" alt="Screenshot 2" style="width: 517px;">

## Requirements

- GNU/Linux, FreeBSD
- A C23-capable compiler: GCC (>= 13) or Clang (>= 16)
- GTK+ 3 (>= 3.22)
- json-c (>= 0.12.1)
- libcurl (>= 7.68.0)

To build the program, CMake (>= 3.22) and [Ninja](https://ninja-build.org/)
are required. The bundled presets use Ninja as the generator; without
presets, any CMake generator works.

## Installation and running

### Installing from release packages

Every [release](https://github.com/mi-bb/wallchanger/releases/) comes with
prebuilt `.deb` and `.rpm` packages for x86-64 and ARM64. Download the one
for your system and architecture from the release's Assets list, then
install it with the system package manager, which also pulls in the
required libraries (GTK+ 3, json-c, libcurl).

Debian and Ubuntu (built on Ubuntu 24.04, for Ubuntu 24.04+ and
Debian 13+):

```
sudo apt install ./wallchanger_1.8.0_amd64.deb      # x86-64
sudo apt install ./wallchanger_1.8.0_arm64.deb      # ARM64
```

Fedora and other RPM-based distributions (built on the current Fedora
release):

```
sudo dnf install ./wallchanger-1.8.0-1.x86_64.rpm    # x86-64
sudo dnf install ./wallchanger-1.8.0-1.aarch64.rpm   # ARM64
```

Replace `1.8.0` with the version you downloaded. The `./` prefix makes
`apt`/`dnf` install the local file rather than look the name up in the
repositories. The packages recommend `feh`, the default wallpaper-set
command; install it too unless your desktop sets the wallpaper another way.

To remove the program:

```
sudo apt remove wallchanger      # Debian/Ubuntu
sudo dnf remove wallchanger      # Fedora
```

The packages install to `/usr`, the same as the `release` preset below.

### Building with CMake

The program is built with CMake (>= 3.22). Builds are always out-of-source
and write nothing into the checkout.

The quickest way is the bundled presets:

```
cmake --preset release
cmake --build --preset release
sudo cmake --install build/release
```

`release` builds optimized with the prefix set to `/usr`, in `build/release`.
It produces portable binaries, so it is also what the release packages are
built with.

Without presets, the equivalent commands are:

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_C_FLAGS="-O2 -pipe"
cmake --build build
sudo cmake --install build
```

For a build that only runs on the local machine, add `-march=native` to
`CMAKE_C_FLAGS`.

- `-march=native` — enables all instruction subsets supported by the local machine
- `-O2` — sets the code optimization to level 2
- `-pipe` — use pipes rather than temporary files for communication between the various stages of compilation
- `-DCMAKE_INSTALL_PREFIX=/usr` — where the app should be installed

To undo an install:

```
sudo cmake --build build --target uninstall
```

If compilation ends without problems, two executable files will be created:

```
wchangerd
wchangercfg
```

`wchangerd` works in the background and changes wallpaper at specified
time intervals.

`wchangercfg` is a configuration window to set the wallpaper change
interval, the list of wallpaper images, the way wallpapers change, etc.

Working with the `wchangerd` daemon:

```
wchangerd --start      Starts the wchangerd daemon
wchangerd --stop       Stops the wchangerd daemon
wchangerd --restart    Restarts the wchangerd daemon

wchangerd --once       Change wallpaper once and exit

wchangerd --config     Loads configuration from a given file
```

The wallpaper change command is selected based on the currently used
window manager. The application has default wallpaper change commands
for several window managers. Default commands can be changed through
`wchangercfg`, using the Select button. It opens a dialog for setting
the wallpaper command, with a list of window managers and commands.
After checking and setting commands, especially for Xfce, which has an
unusual wallpaper-set command, you can use this app with different
window managers without changing settings.

After changing settings using `wchangercfg`, the `wchangerd` daemon will
load them before the next wallpaper change. If you want to load settings
before that time, you need to restart the `wchangerd` daemon using the
`wchangerd --restart` command.

Default places for configuration file (the application will look for it
in order like on the list below):

```
~/.config/wchanger/config.json
~/.config/wchanger.json
~/.config/wchanger/wchanger.json
```

To use other than standard config path, use the `--config` option:

```
wchangerd --config [FILENAME]
wchangercfg --config [FILENAME]
```

## License

Copyright (C) 2019-2026 Michal Babik

This project is licensed under the GPL-3.0 License — see [COPYING](COPYING) for details.
