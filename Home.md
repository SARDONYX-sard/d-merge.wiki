# GNU/Linux
<img width="1452" height="932" alt="d_merge_wsl" src="https://github.com/user-attachments/assets/53bf1ecb-8990-4aca-a12e-45943018c21b" />

The author does not use GNU/Linux as their primary environment, but the application has been tested on Kali Linux under WSL.

It should work on GNU/Linux systems, but please pay attention to the installed dependency packages and the glibc version. Compatibility may vary depending on the distribution and system libraries.

Install the required dependencies:

```shell
sudo apt update

sudo apt install -y \
  libfontconfig1 \ # font rendering (system fallback fonts)
  libwayland-client0 libwayland-cursor0 libwayland-egl1 \ # Wayland EGL window backend
  libxkbcommon0 libxkbcommon-x11-0 \ # keyboard/input handling (winit dependency)
  libegl1 libgl1 libgles2 libglx-mesa0 mesa-utils \ # OpenGL / EGL graphics stack
  xclip xsel \ # clipboard integration (X11 fallback)
  zenity # file dialog fallback (rfd backend)
```

Example test environment:

```shell
$cat /etc/os-release

PRETTY_NAME="Kali GNU/Linux Rolling"
NAME="Kali GNU/Linux"
VERSION_ID="2026.3"
VERSION="2026.3"
VERSION_CODENAME=kali-rolling
ID=kali
ID_LIKE=debian
HOME_URL="https://www.kali.org/"
SUPPORT_URL="https://forums.kali.org/"
BUG_REPORT_URL="https://bugs.kali.org/"
ANSI_COLOR="1;31"
```

glibc version:

```shell
$ldd --version

ldd (Debian GLIBC 2.42-16) 2.42
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
Written by Roland McGrath and Ulrich Drepper.
```
