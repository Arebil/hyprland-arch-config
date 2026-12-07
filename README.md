# hypr config for Arch Linux

## Arch Linux
- [Installation Guide](https://wiki.archlinux.org/title/Installation_guide)  
- [Installation of packages](https://wiki.archlinux.org/title/Help:Reading#Installation_of_packages)
- [Other ways to install Zed on Linux](https://zed.dev/docs/linux#other-ways-to-install-zed-on-linux)  
- [How to install Zen Browser on Arch](https://gustawdaniel.com/notes/how-to-install-zen-browser-on-arch/)
- [Rofi Configuration for Linux](https://keepfloyding.github.io/posts/rofi-config-on-linux/)

## HYPR WIKI
- [Start Here](https://wiki.hypr.land/Configuring/Start/)  
- [hyprcursor](https://wiki.hypr.land/Hypr-Ecosystem/hyprcursor/)  
- [Environment Variables](https://wiki.hypr.land/Configuring/Advanced-and-Cool/Environment-variables/)  

# Other links
- [Hatsune Miku Cursors](https://github.com/supermariofps/hatsune-miku-windows-linux-cursors)
- [Wallhaven](https://wallhaven.cc/)

## Useful Commands
### Open .config with Zed
```bash
zeditor .config
```
### Open Firefox
```bash
firefox & disown
```
### Open Zen Browser
```bash
zen-browser & disown
```

### Connect to wifi
```bash
systemctl start iwd.service
iwctl
device list
```
Copy the device name (ex: wlan0)
```bash
station wlan0 scan
station wlan0 get-networks
```
Copy the network name (ex: Vodafone-B111199999)
```bash
station wlan0 connect Vodafone-B111199999
exit
```

### Connect your device via bluetooth
```bash
bluetoothctl
power on
agent on
default-agent
scan on
devices
```
Copy MAC Address of your device (ex: 00:1A:2B:3C:4D:5E)

```bash
pair 00:1A:2B:3C:4D:5E
trust 00:1A:2B:3C:4D:5E
connect 00:1A:2B:3C:4D:5E
exit
```

### Install YAY
```bash
sudo pacman -Syu
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### Bibata Cursor Theme
[Bibata Cursor Github Repository](https://github.com/ful1e5/Bibata_Cursor)
#### Installation
```bash
yay -S bibata-cursor-theme
```

### VSCode
- https://aur.archlinux.org/packages/visual-studio-code-bin
- https://code.visualstudio.com/docs/setup/linux

```bash
git clone https://aur.archlinux.org/visual-studio-code-bin.git

cd visual-studio-code-bin/

makepkg -si
```

## keyboard commands
WIN+Q open terminal  
WIN+2 open 2nd window  
WIN+3 open 3rd window  
WIN+c close terminal  
crtl+q close app  
WIN+shift+3 move window
