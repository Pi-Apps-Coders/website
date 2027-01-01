---
title: Install Vdesktop on Raspberry Pi | Pi-Apps
description: Install Vdesktop on Raspberry Pi using Pi-Apps
---
<div class="simple-install-content content">

# Install <img src="/img/app-icons/Vdesktop/icon-64.png" height=24> Vdesktop on <img src=/img/other-icons/raspberrypi-icon.svg height=24> Raspberry Pi

## <img src="/img/app-icons/Vdesktop/icon-64.png"> Vdesktop
> Boot any Linux image in a window, at native speed
> Vdesktop boots a whole operating system from an image file, SD card, USB drive, or web link, and shows its desktop in a window. It is a container and not a virtual machine, so there is nothing to slow it down. Graphics acceleration, sound, internet, and copy and paste all work.
> This is great for trying out another distro, testing a script on a clean install, or looking at an old SD card without having to reboot.
> 
> - More than 30 systems have been tested, including Raspberry Pi OS, Ubuntu, Kali, Manjaro, openSUSE, and Tails.
> - Your image is not modified. All changes are stored separately, so you can go back to the original at any time, or keep several versions of the same system.
> - Installation discs (.iso files) work too, and can install to a virtual drive.
> - Many images on the web can boot without downloading them completely first.
> 
> To run: Menu -> System Tools -> Vdesktop
> To run in a terminal: ~/.local/share/vdesktop/app/vdesktop
> To see all options for the terminal: ~/.local/share/vdesktop/app/vdesktop help
> 
> NOTE: Windows, Android, and other systems that need their own kernel will not work. To run Windows, use the Botspot Virtual Machine app.
> Systems made for Intel/AMD processors can boot, but they are emulated and much slower.

Fortunately, Vdesktop is very easy to install on your Raspberry Pi in just two steps.
1. Install Pi-Apps - the best app installer for Raspberry Pi.
2. Use Pi-Apps to install Vdesktop.
</div>
<div class="simple-install-content content">

## Compatibility
For the best chance of this working, we recommend using the latest 64-bit version of [Raspberry Pi OS](https://www.raspberrypi.com/software/), which is currently version **Trixie**.
Raspberry Pi OS has 32-bit and 64-bit variants, both of which will run on most Raspberry Pi computers, including the Pi 3, Pi 4, and Pi5.
**Vdesktop will only run on PiOS 64-bit.** Pi-Apps will not let you install Vdesktop on PiOS 32-bit.
</div>
<div class="simple-install-content content">

## Install Pi-Apps

Pi-Apps is a free tool that makes it incredibly easy to install the most useful programs on your Raspberry Pi with just a few clicks.

Open a terminal and run this command to install Pi-Apps:
```bash
wget -qO- https://raw.githubusercontent.com/Botspot/pi-apps/master/install | bash
```
Feel free to check out the Pi-Apps source code here: https://github.com/Botspot/pi-apps
</div>
<div class="simple-install-content content">

## Install Vdesktop

Now that you have Pi-Apps installed, it is time to install Vdesktop.
First launch Pi-Apps from your start menu:
<img src="/img/start-menu.png">
Then click on the <b>Tools</b> category, which leads to the <b>Emulation</b> category.
<img src="/img/category-selections/Emulation.png">
Now scroll down to find <b>Vdesktop</b> in the list.
<img src="/img/app-icons/Vdesktop/app-selection.png">
Just click Install and Pi-Apps will install Vdesktop for you!
</div>
<div class="simple-install-content content">

Pi-Apps is a free and open source tool made by [Botspot, theofficialgman, and other contributors](/about/#contributors). Find out more at https://pi-apps.io
</div>
