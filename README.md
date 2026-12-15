# suckless Setup Guide

Minimal dwm + st + dmenu setup for Void Linux.

## Prerequisites

- Void Linux (base or minimal install)
- `xbps` package manager
- Sudo or root access

## 1. Update system

```bash
sudo xbps-install -Suy
```

## 2. Install dependencies

```bash
sudo xbps-install -y git base-devel libX11-devel libXinerama-devel \
    freetype-devel libXft-devel libXrandr-devel pkg-config \
    xorg-minimal xinit
```

*Note: Void Linux uses `base-devel` meta-package instead of individual `-devel` packages.*

## 3. Configure shell

Add to `~/.bashrc`:

```bash
# Suckless tools
alias dwm='exec dwm'
```

Or set up a login manager (your choice). Actually, better approach: place the
following in `~/.xinitrc`:

```bash
#!/bin/sh

# XRANDR configuration (optional)
xrandr --output <DISPLAY> --primary --mode <MODE> --pos 0x0 --rotate normal &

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
mkdir -p ~/.src/suckless/{dwm,st,dmenu}
cd ~/.src/suckless
```

## 5. Download and extract sources

```bash
cd ~/.src/suckless

for pkg in \
    "dwm https://dl.suckless.org/dwm/dwm-6.4.tar.gz" \
    "st https://dl.suckless.org/st/st-0.9.3.tar.gz" \
    "dmenu https://dl.suckless.org/dmenu/dmenu-5.4.tar.gz"
do
    set -- $pkg
    name="$1"
    url="$2"
    wget "https://dl.suckless.org/${name}/$(basename "$url")"
    tar -xzf "$(basename "$url")"
done
```

Or manually:

```bash
wget https://dl.suckless.org/dwm/dwm-6.4.tar.gz
wget https://dl.suckless.org/st/st-0.9.3.tar.gz
wget https://dl.suckless.org/dmenu/dmenu-5.4.tar.gz

tar -xzf dwm-6.4.tar.gz
tar -xzf st -xzf st-0.9.3.tar.gz
tar -xzf st -xzf st-0.9.3.tar.gz
tar -xzf st -xzf st-0.9.3.tar.gz
```

## 6. Back up pristine sources

```bash
mkdir -p ~/.src/suckless/bak
cp -av ~/.src/suckless/dwm-6.4 ~/.src/suckless/st-0.9.3 \
    ~/.src/suckless/dmenu-5.4 ~/.src/suckless/bak
```

## 7. Build and install

```bash
cd ~/.src/suckless/dwm
make
sudo make clean install

cd ~/.src/suckless/st
make
sudo make clean install

cd ~/.src/suckless/dmenu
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