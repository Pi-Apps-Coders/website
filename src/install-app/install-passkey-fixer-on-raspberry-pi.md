---
title: Install Passkey Fixer on Raspberry Pi | Pi-Apps
description: Install Passkey Fixer on Raspberry Pi using Pi-Apps
---
<div class="simple-install-content content">

# Install <img src="/img/app-icons/Passkey Fixer/icon-64.png" height=24> Passkey Fixer on <img src=/img/other-icons/raspberrypi-icon.svg height=24> Raspberry Pi

## <img src="/img/app-icons/Passkey Fixer/icon-64.png"> Passkey Fixer
> Use passkeys in Chromium and Firefox without a phone or a hardware security key
> This installs passless, a software FIDO2 authenticator that your browser sees as a USB security key. (like Yubikey) No browser extension is needed, and this should work on all browsers and other apps.
> 
> How to use it: there is nothing to launch. passless runs in the background after you log in. When a website offers to create a passkey or sign in with one, choose the "security key" option in the browser's dialog, then click Accept on the notification that appears.
> 
> Your passkeys are stored encrypted in ~/.password-store/fido2, compatible with the pass password manager. The encryption key's passphrase is kept in your login keyring, the same way Chromium protects its saved passwords, so you never have to type it.
> 
> If no notification server is installed (Raspberry Pi OS has none), xfce4-notifyd is added so approvals show Accept/Deny buttons.
> 
> Notes:
> - If Chromium asks you to turn on Bluetooth, just choose Cancel and it should work. On my device I can just ignore chromium's bluetooth question and just click Accept on the notification.
> - A software authenticator is less secure than a hardware security key: anyone who gets full access to your user account can copy the passkeys.
> - To check on the service from a terminal: systemctl --user status passless

Fortunately, Passkey Fixer is very easy to install on your Raspberry Pi in just two steps.
1. Install Pi-Apps - the best app installer for Raspberry Pi.
2. Use Pi-Apps to install Passkey Fixer.
</div>
<div class="simple-install-content content">

## Compatibility
For the best chance of this working, we recommend using the latest 64-bit version of [Raspberry Pi OS](https://www.raspberrypi.com/software/), which is currently version **Trixie**.
Raspberry Pi OS has 32-bit and 64-bit variants, both of which will run on most Raspberry Pi computers, including the Pi 3, Pi 4, and Pi5.
**Passkey Fixer will only run on PiOS 64-bit.** Pi-Apps will not let you install Passkey Fixer on PiOS 32-bit.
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

## Install Passkey Fixer

Now that you have Pi-Apps installed, it is time to install Passkey Fixer.
First launch Pi-Apps from your start menu:
<img src="/img/start-menu.png">
Then click on the <b>Tools</b> category.
<img src="/img/category-selections/Tools.png">
Now scroll down to find <b>Passkey Fixer</b> in the list.
<img src="/img/app-icons/Passkey Fixer/app-selection.png">
Just click Install and Pi-Apps will install Passkey Fixer for you!
</div>
<div class="simple-install-content content">

Pi-Apps is a free and open source tool made by [Botspot, theofficialgman, and other contributors](/about/#contributors). Find out more at https://pi-apps.io
</div>
