# Suckless Dynamic Window Manager Setup Guide

Minimal dwm + st + dmenu setup for Void Linux in VMWare.

## Prerequisites

- Void Linux (base or minimal install)
- `xbps` package manager
- sudo or root access

## 1. Update system

```bash
sudo xbps-install -Suy
```

## 2. Install dependencies

```bash
sudo xbps-install -y wget git make gcc libX11-devel libXinerama-devel \
    freetype-devel libXft-devel libXrandr-devel pkg-config \
    xorg-minimal xinit
```

*Note: Void packages use `-devel` suffixed names for development headers [1].*

## 3. Configure X session

Place the following in `~/.xinitrc` (amend/add where desired):

```bash
#!/bin/sh

# XRandR configuration (adjust output and mode to your display)
xrandr --output Virtual-1 --mode 1366x768 &

# Load X resources
[ -f "$HOME/.Xresources" ] && xrdb -merge "$HOME/.Xresources"

# Start dwm
exec dwm
```

Make it executable:

```bash
chmod +x ~/.xinitrc
```

## 4. Prepare source directory

```bash
mkdir -p ~/.src/suckless
cd ~/.src/suckless
```

## 5. Download and extract sources

```bash
wget https://dl.suckless.org/dwm/dwm-6.8.tar.gz
wget https://dl.suckless.org/st/st-0.9.3.tar.gz
wget https://dl.suckless.org/tools/dmenu-5.4.tar.gz

tar -xzf dwm-6.8.tar.gz
tar -xzf st-0.9.3.tar.gz
tar -xzf dmenu-5.4.tar.gz
```

*Note: Check [dl.suckless.org](https://dl.suckless.org/) for current versions.*

## 6. Back up pristine sources

```bash
mkdir -p ~/.src/suckless/bak
cp -av ~/.src/suckless/dwm-6.8 ~/.src/suckless/st-0.9.3 \
    ~/.src/suckless/dmenu-5.4 ~/.src/suckless/bak
```

## 7. Build and install

### dwm

```bash
cd ~/.src/suckless/dwm-6.8
make
sudo make clean install
```

### st

```bash
cd ~/.src/suckless/st-0.9.3
make
sudo make clean install
```

### dmenu

```bash
cd ~/.src/suckless/dmenu-5.4
make
sudo make clean install
```

## 8. Verify installation

```bash
which dwm dmenu st
```

Expected output:

```text
/usr/local/bin/dwm
/usr/local/bin/dmenu
/usr/local/bin/st
```

## 9. Launch dwm

```bash
startx
```

Then press `Mod1 + p` to launch dmenu, `Mod1 + Shift + Enter` to launch st.

*Note: `Mod1` maps to the Alt key by default. To use the Windows key instead, change `Mod1` to `Mod4` in `config.h` before building (see Step 7).*

## Troubleshooting

**`make` fails with "Xlib needed"**

Install the missing X11 development libraries:

```bash
sudo xbps-install -y libX11-devel libXinerama-devel libXft-devel libXrandr-devel
```

**dwm doesn't start from `startx`**

Check that `~/.xinitrc` is executable and contains `exec dwm` as the last line:

```bash
chmod +x ~/.xinitrc
ls -l ~/.xinitrc
```

**st doesn't render fonts correctly**

Create `~/.Xresources` and set your font:

```text
st.font: JetBrainsMonoNLNerdFont-12
st.boldfont: true
```

Then reload:

```bash
xrdb -merge ~/.Xresources
```

**dmenu doesn't appear**

Make sure `dmenu` is installed and on your PATH:

```bash
which dmenu
```

If it's not found, re-run the dmenu build step above.
