---
title: Install WACUP (new WinAmp) on Nvidia Jetson | Pi-Apps
description: Install WACUP (new WinAmp) on Nvidia Jetson using Pi-Apps
---
<div class="simple-install-content content">

# Install <img src="/img/app-icons/WACUP (new WinAmp)/icon-64.png" height=24> WACUP (new WinAmp) on <img src=/img/other-icons/nvidia-icon.svg height=24> Nvidia Jetson

## <img src="/img/app-icons/WACUP (new WinAmp)/icon-64.png"> WACUP (new WinAmp)
> The classic Winamp music player, revived and modernized - runs in Wine
> WACUP (WinAmp Community Update Project) is a continuation of Winamp 5.x led by a former Winamp developer. It keeps the look and feel of the original while fixing bugs and adding features.https://getwacup.com/
> Supports classic and modern Winamp skins, the Milkdrop visualizer, a media library, playlists, internet radio, CD ripping, and most existing Winamp plugins. Plays nearly every audio format, including MP3, FLAC, AAC, OGG, WAV, and module/chiptune files.
> 
> This is a Windows app, so it runs through Wine (installed automatically).
> 
> To run: Menu -> Wine -> Programs -> WACUP -> WACUP
> To run in a terminal: wine "C:\Program Files\WACUP\wacup.exe"

Fortunately, WACUP (new WinAmp) is very easy to install on your Nvidia Jetson in just two steps.
1. Install Pi-Apps - the best app installer for Nvidia Jetson.
2. Use Pi-Apps to install WACUP (new WinAmp).
</div>
<div class="simple-install-content content">

## Compatibility
For the best chance of this working, we recommend using the latest version of [Nvidia Jetpack](https://developer.nvidia.com/embedded/jetpack-archive) for your specific Jetson (Jetson Xavier or Jetson Orin).
WACUP (new WinAmp) will run on L4T Ubuntu ARM64.
</div>
<div class="simple-install-content content">

## Install Pi-Apps

Pi-Apps is a free tool that makes it incredibly easy to install the most useful programs on your Nvidia Jetson with just a few clicks.

Open a terminal and run this command to install Pi-Apps:
```bash
wget -qO- https://raw.githubusercontent.com/Botspot/pi-apps/master/install | bash
```
Feel free to check out the Pi-Apps source code here: https://github.com/Botspot/pi-apps
</div>
<div class="simple-install-content content">

## Install WACUP (new WinAmp)

Now that you have Pi-Apps installed, it is time to install WACUP (new WinAmp).
First launch Pi-Apps from your start menu:
<img src="/img/start-menu.png">
Then click on the <b>Multimedia</b> category.
<img src="/img/category-selections/Multimedia.png">
Now scroll down to find <b>WACUP (new WinAmp)</b> in the list.
<img src="/img/app-icons/WACUP (new WinAmp)/app-selection.png">
Just click Install and Pi-Apps will install WACUP (new WinAmp) for you!
</div>
<div class="simple-install-content content">

Pi-Apps is a free and open source tool made by [Botspot, theofficialgman, and other contributors](/about/#contributors). Find out more at https://pi-apps.io
</div>
