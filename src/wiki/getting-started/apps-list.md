---
layout: layouts/wiki-toc.njk
eleventyNavigation:
  key: Apps List
  parent: Getting Started
  order: 6
---
## Appearance

### <img src="/img/app-icons/Caskaydia Cove NF/icon-64.png" height=32> ***[Caskaydia Cove NF](https://github.com/Botspot/pi-apps/tree/master/apps/Caskaydia%20Cove%20NF)***
nerdfonts.com - Original Font: Microsoft Corporation (https://github.com/microsoft/cascadia-code)
Patched font: Nerd Fonts (https://nerdfonts.com)
Pi-Apps installer: (https://github.com/libewa)<br />
ARM32/ARM64 - 2,746 Users!
```
A fun, new monospaced font that includes programming ligatures and is designed to enhance the modern look and feel of the Windows Terminal.
This font will be installed in /usr/local/share/fonts and will be available in most programs on next restart.
```

### <img src="/img/app-icons/Colored Man Pages/icon-64.png" height=32> ***[Colored Man Pages](https://github.com/Botspot/pi-apps/tree/master/apps/Colored%20Man%20Pages)***
Botspot<br />
ARM32/ARM64 - 2,631 Users!
```
Add a bit of color coding to the documentation for linux commands.
You may have used the man command before.
man grep
man sudo
man ffmpeg
These are the manuals for all your linux commands, but everything is black and white. This script adds a red color to the program flag options, and gives a green color to any underlined text in the document. Result: more easily readible and digestable manpages.

To customize the colors, go familiarize yourself with the shell color codes here: https://misc.flogisoft.com/bash/tip_colors_and_formatting
Then, as root, go edit this file: /usr/local/bin/man
```

### <img src="/img/app-icons/Color Emoji font/icon-64.png" height=32> ***[Color Emoji font](https://github.com/Botspot/pi-apps/tree/master/apps/Color%20Emoji%20font)***
ARM32/ARM64 - 10,526 Users!!
```
Installs two fonts to display all emojis in color in Unicode 13.0.
This installs Noto Color Emoji font.
To test if it works, go to: https://web.archive.org/web/20240112181458/tmh.conlang.org/emoji-language/all-emoji.html
```

### <img src="/img/app-icons/Command Not Found/icon-64.png" height=32> ***[Command Not Found](https://github.com/Botspot/pi-apps/tree/master/apps/Command%20Not%20Found)***
Botspot<br />
Package app - 17,883 Users!!
```
Suggests which package to install if command not found
This makes the terminal much easier to use. If you try to run a command that does not exist, this will either suggest the right package to install, or try to suggest similar names if no exact matches are found. This tool is so helpful that it comes by default on Ubuntu, but not Pi OS for whatever reason.

It changes this:
    $ filezilla
    bash: filezilla: command not found
To this:
    $ filezilla
    Command 'filezilla' not found, but can be installed with:
    sudo apt install filezilla

IMPORTANT: After installation, if it seems to do nothing, run this command:
sudo update-command-not-found
Then open a new terminal and try running a program that is not installed.
```

### <img src="/img/app-icons/Conky/icon-64.png" height=32> ***[Conky](https://github.com/Botspot/pi-apps/tree/master/apps/Conky)***
https://github.com/Botspot/rpi_conky<br />
ARM32/ARM64 - 37,850 Users!!
```
Monitors CPU, RAM, disk usage, and more.
This sits on your desktop, refreshing once a second, with pretty graphs showing you all you need to know.
To run: it should autostart on boot.
To run in a terminal: conky
```

### <img src="/img/app-icons/Conky Rings/icon-64.png" height=32> ***[Conky Rings](https://github.com/Botspot/pi-apps/tree/master/apps/Conky%20Rings)***
https://github.com/Botspot/rpi_conky/tree/master/conky_rings - phoenixbyrd for the files
ryanfortner for the scripts
Botspot for coloring the theme<br />
ARM32/ARM64 - 9,187 Users!
```
Animated gauges and graphs of your system, on your desktop.
Displays system uptime, core-specific CPU usage, CPU speed, CPU temperature, top 5 processes by CPU usage, storage usage for boot and root partitions, RAM usage, SWAP usage, top 5 processes by RAM usage, and describes the current Linux environment.
```

### <img src="/img/app-icons/Geany Dark Mode/icon-64.png" height=32> ***[Geany Dark Mode](https://github.com/Botspot/pi-apps/tree/master/apps/Geany%20Dark%20Mode)***
https://github.com/codebrainz/geany-themes - Botspot. Oh yeah.<br />
ARM32/ARM64 - 8,606 Users!
```
Proper appearance theme for the Geany text editor.
Geany's default color scheme looks horrible. Fortunately, this app will make it look good.
By default, this will apply the "botspot-dark" theme, but it will also install many other themes to try out as well. To switch themes in Geany: View -> Change Color Scheme.
```

### <img src="/img/app-icons/Lightpad/icon-64.png" height=32> ***[Lightpad](https://github.com/Botspot/pi-apps/tree/master/apps/Lightpad)***
https://lightpad.sourceforge.io/<br />
ARM64 ONLY - 11,994 Users!!
```
LightPad is a lightweight, simple and powerful application launcher.
To run: Menu -> Accessories -> Lightpad
To run in a terminal: io.github.libredeb.lightpad
```

### <img src="/img/app-icons/Oh My Posh/icon-64.png" height=32> ***[Oh My Posh](https://github.com/Botspot/pi-apps/tree/master/apps/Oh%20My%20Posh)***
ohmyposh.dev - OhMyPosh by Jan De Dobbeleer. https://github.com/jandedobbeleer/oh-my-posh
Pi-Apps script by libewa (https://github.com/libewa) and theofficialgman (https://github.com/theofficialgman)<br />
ARM32/ARM64 - 2,392 Users!
```
The snappy and most customisable cross platform/shell prompt renderer.
The installer will automatically install the default profile ("jandedobbeleer") into /etc/bash_completion.d/oh-my-posh. To change this, see https://ohmyposh.dev/docs/installation/customize
You also need a compatible font like Cascaydia Cove.
```

### <img src="/img/app-icons/Oomox Theme Designer/icon-64.png" height=32> ***[Oomox Theme Designer](https://github.com/Botspot/pi-apps/tree/master/apps/Oomox%20Theme%20Designer)***
https://github.com/themix-project/oomox<br />
ARM32/ARM64 - 5,641 Users!
```
A tool to customize icons, xrdb and GTK themes. 

Graphical application for generating different color variations of Oomox (Numix-based) and Materia (ex-Flat-Plat) themes (GTK2, GTK3, Cinnamon, GNOME, Openbox, Xfwm), Archdroid, Gnome-Color, Numix, Papirus and Suru++ icon themes. 

You can apply your themes in lxappearance. 

To run: Menu -> Graphics -> Oomox Theme Designer
To run in a terminal: oomox-gui
```

### <img src="/img/app-icons/Powerline-Shell/icon-64.png" height=32> ***[Powerline-Shell](https://github.com/Botspot/pi-apps/tree/master/apps/Powerline-Shell)***
https://github.com/techcoder20/RPI-PowerlineShell-Installer - Installation Script Created By RPICoder
Added To Pi-Apps By Botspot<br />
ARM32/ARM64 - 6,323 Users!
```
A beautiful and useful prompt generator for Bash, ZSH, Fish, and tcsh:

-Shows some important details about the git/svn/hg/fossil branch
-Changes color if the last command exited with a failure code
-If you're too deep into a directory tree, shortens the displayed path with an ellipsis
-Shows the current Python virtualenv environment
-It's easy to customize and extend.
```

### <img src="/img/app-icons/Ulauncher/icon-64.png" height=32> ***[Ulauncher](https://github.com/Botspot/pi-apps/tree/master/apps/Ulauncher)***
https://ulauncher.io/ - RPiCoder on Discord recommended this.
Botspot made the scripts.<br />
ARM32/ARM64 - 11,980 Users!!
```
All-in-one application launcher, Google search engine, calculator, file manager...
This is the best app launcher I've ever seen, though it can be a bit slow when searching. - Botspot

To run: Menu -> Accessories -> Ulauncher
To run in a terminal: ulauncher
```

### <img src="/img/app-icons/Windows Screensavers/icon-64.png" height=32> ***[Windows Screensavers](https://github.com/Botspot/pi-apps/tree/master/apps/Windows%20Screensavers)***
https://github.com/Botspot/Screensavers - Botspot<br />
ARM32/ARM64 - 7,101 Users!
```
15 Windows screensavers that run well on Raspberry Pi.

Once installed, you can launch Botspot's Screensavers GUI from:
Menu -> Preferences -> Windows Screensavers.
To run in terminal: ~/Screensavers/gui

Preview a screensaver, change its settings, and enable it to run after a specified duration of inactivity. The screensaver will not start while a video is playing (on Wayland), or while audio is playing (on X11).

Note: If you don't have Wine installed, this app will install it for you.

In addition to the Windows Screensavers, Botspot's Screensaver GUI also allows convenient installation of GPU-accelerated Xscreensaver, preset to enable the best ones out of 230 screensavers.
```

### <img src="/img/app-icons/XSnow/icon-64.png" height=32> ***[XSnow](https://github.com/Botspot/pi-apps/tree/master/apps/XSnow)***
https://www.ratrabbit.nl/ratrabbit/xsnow/ - Thanks to Willem Vermin for developing this project.<br />
ARM32/ARM64 - 3,600 Users!
```
This turns your desktop wallpaper into an animated winter wonderland!
Features falling snowflakes, flying birds, scenery like trees and deer, the moon, Santa, flapping birds, and more.
Over time, snow will begin to collect on the top of your windows.

To run: Menu -> Games -> xsnow
To run in terminal: xsnow
```
## Creative Arts

### <img src="/img/app-icons/BlockBench/icon-64.png" height=32> ***[BlockBench](https://github.com/Botspot/pi-apps/tree/master/apps/BlockBench)***
https://www.blockbench.net/ - JannisX11 (GitHub) for creating the program<br />
ARM32/ARM64 - 6,809 Users!
```
Blockbench is a free, modern model editor for low-poly and boxy models with pixel art textures. Models can be exported into standardized formats, to be shared, rendered, 3D-printed, or used in game engines. There are also multiple dedicated formats for Minecraft Java and Bedrock Edition with format-specific features.

To run: Menu -> Programming -> Blockbench
To run in a terminal: blockbench
```

### <img src="/img/app-icons/Boxy SVG/icon-64.png" height=32> ***[Boxy SVG](https://github.com/Botspot/pi-apps/tree/master/apps/Boxy%20SVG)***
https://boxy-svg.com/ - Botspot<br />
ARM32/ARM64 - 6,314 Users!
```
Quick and streamlined vector graphics creator.
Boxy SVG is both simple but powerful, capable of whipping up a quick logo design in minutes or building the most sophisticated digital artwork. Unlike Inkscape or other Linux SVG editors, Boxy SVG uses Chromium's rendering engine for the SVG - the most complete and stable way for making your vector image appear as intended. It is easy to export to PNG, PDF, or numerous other image formats.

All Pi-Apps logos and Botspot branding is made using Boxy SVG, a free tool with an audience of millions.

To run: Menu -> Graphics -> Boxy SVG
To run in a terminal: boxy-svg
```

### <img src="/img/app-icons/Dot Matrix/icon-64.png" height=32> ***[Dot Matrix](https://github.com/Botspot/pi-apps/tree/master/apps/Dot%20Matrix)***
https://github.com/lainsce/dot-matrix - Thanks to:
 - @lainsce (Lains) on GitHub, as well as all the other contributors for creating Dot Matrix!
 - @Crilum on GitHub for creating the scripts and submitting the app to Pi-Apps.<br />
ARM64 ONLY - 1,619 Users!
```
The glyph playground of creativity from simple lines

Run from Menu: Menu -> Graphics -> Dot Matrix
Run from Terminal: flatpak run io.github.lainsce.DotMatrix
```

### <img src="/img/app-icons/Drawing/icon-64.png" height=32> ***[Drawing](https://github.com/Botspot/pi-apps/tree/master/apps/Drawing)***
https://maoschanz.github.io/drawing/ - Botspot<br />
ARM32/ARM64 - 8,182 Users!
```
Simple program used to hand-draw png images.

To run: Menu -> Graphics -> Drawing
To run in terminal: drawing

Note: This serves a different purpose than Microsoft Paint. If you want a Paint-style tool, install Kolourpaint:
sudo apt install kolourpaint
```

### <img src="/img/app-icons/GIMP/icon-64.png" height=32> ***[GIMP](https://github.com/Botspot/pi-apps/tree/master/apps/GIMP)***
https://www.gimp.org/ - Made by The GIMP Team
Added to Pi-Apps by Lightstrike on Discord<br />
Package app - 95,625 Users!!
```
Create images and edit photographs

GIMP stands for "GNU Image Manipulation Program".
Whether you are a graphic designer, photographer, illustrator, or scientist, GIMP provides you with sophisticated tools to get your job done. You can further enhance your productivity with GIMP thanks to many customization options and 3rd party plugins.

To run: Menu -> Graphics -> GNU Image Manipulation Program
To run in terminal: gimp
```

### <img src="/img/app-icons/Inkscape/icon-64.png" height=32> ***[Inkscape](https://github.com/Botspot/pi-apps/tree/master/apps/Inkscape)***
https://inkscape.org - 1Spinne in issue #1262<br />
Package app - 31,838 Users!!
```
Popular free vector graphics editor

Whether you are an illustrator, designer, web designer or just someone who needs to create some vector imagery, Inkscape is for you!

- Flexible drawing tools
- Broad file format compatibility
- Powerful text tool
- Bezier and spiro curves

To run: Menu -> Graphics -> Inkscape
To run in a terminal: inkscape

Note: Also see the Boxy SVG tool.
```

### <img src="/img/app-icons/Kolourpaint/icon-64.png" height=32> ***[Kolourpaint](https://github.com/Botspot/pi-apps/tree/master/apps/Kolourpaint)***
https://apps.kde.org/kolourpaint/ - Botspot<br />
Package app - 12,077 Users!!
```
An easy-to-use paint program.
KolourPaint is a simple painting program to quickly create raster images. It is useful as a touch-up tool and simple image editing tasks.
Features:
- Support for drawing various shapes: lines, rectangles, rounded rectangles, ovals and polygons
- Curves, lines and text
- Colour picker
- Selections
- Rotation, monochrome, redaction and other advanced effects
To run: Menu -> Graphics -> Kolourpaint
To run in terminal: kolourpaint
```

### <img src="/img/app-icons/Krita/icon-64.png" height=32> ***[Krita](https://github.com/Botspot/pi-apps/tree/master/apps/Krita)***
https://krita.org/<br />
ARM64 ONLY - 6,988 Users!
```
Krita is the full-featured digital art studio.

It is perfect for sketching and painting, and presents an end–to–end solution for creating digital painting files from scratch by masters.

Krita is a great choice for creating concept art, comics, textures for rendering and matte paintings. Krita supports many colorspaces like RGB and CMYK at 8 and 16 bits integer channels, as well as 16 and 32 bits floating point channels.

Have fun painting with the advanced brush engines, amazing filters and many handy features that make Krita enormously productive.

To run: Menu -> Games -> Krita
To run in a terminal: krita
```

### <img src="/img/app-icons/Lego Digital Designer/icon-64.png" height=32> ***[Lego Digital Designer](https://github.com/Botspot/pi-apps/tree/master/apps/Lego%20Digital%20Designer)***
https://github.com/Botspot/lego-digital-designer-rpi - Botspot<br />
ARM32/ARM64 - 3,883 Users!
```
Play with virtual Lego blocks and create your own plans!
This is Lego's official (discontinued) brick design program. With it, you can build your own sets within the editor and paint the pieces any color you wish.
Afterwards, you can generate step-by-step building plans and print them out. Or you could place your creation into a desert background and take a picture of it to share with friends.

This program runs extremely well on RPi. If it launches in 'safe mode', go into the app's settings and drag the slider to the left, then restart the app.
```

### <img src="/img/app-icons/Pinta/icon-64.png" height=32> ***[Pinta](https://github.com/Botspot/pi-apps/tree/master/apps/Pinta)***
https://www.pinta-project.com/ - Botspot<br />
Package app - 3,844 Users!
```
A powerful painting program including numberous adjustments, drawing tools, multiple layers, and a flexible interface.

To run: Menu -> Graphics -> Pinta
To run in a terminal: pinta
```

### <img src="/img/app-icons/Pixelorama/icon-64.png" height=32> ***[Pixelorama](https://github.com/Botspot/pi-apps/tree/master/apps/Pixelorama)***
https://orama-interactive.itch.io/pixelorama - Emmanouil Papadeas for writing Pixelorama

theofficialgman for the installation script<br />
ARM32/ARM64 - 7,472 Users!
```
Pixelorama is a free and open source pixel art editor, proudly created with the Godot Engine, by Orama Interactive.
Whether you want to make animated pixel art, game graphics, tiles and any kind of pixel art you want, Pixelorama has you covered with its variety of tools and features. Free to use for everyone, forever!

To run: Menu -> Graphics -> Pixelorama
To run in a terminal: pixelorama
```

### <img src="/img/app-icons/Shotwell/icon-64.png" height=32> ***[Shotwell](https://github.com/Botspot/pi-apps/tree/master/apps/Shotwell)***
https://shotwell-project.org/ - Botspot<br />
Package app - 84,390 Users!!
```
Organize, edit, and publish your photos.
To run: Menu -> Graphics -> Shotwell
To run in a terminal: shotwell
```
## Engineering

### <img src="/img/app-icons/Bambu Studio/icon-64.png" height=32> ***[Bambu Studio](https://github.com/Botspot/pi-apps/tree/master/apps/Bambu%20Studio)***
https://bambulab.com/en/download/studio - Botspot<br />
ARM64 ONLY - 8,024 Users!
```
Optimized 3D slicing software for BambuLab and other printers
This is based on PrusaSlicer, but brings project-based workflows, more features, and better default presets.
This will not render the 3D models as smoothly as Cura will, as it is a flatpak running under xwayland.

To run: Menu -> Graphics -> BambuStudio
To run in a terminal: flatpak run  --command=entrypoint --file-forwarding com.bambulab.BambuStudio
```

### <img src="/img/app-icons/Cura/icon-64.png" height=32> ***[Cura](https://github.com/Botspot/pi-apps/tree/master/apps/Cura)***
https://github.com/smartavionics/Cura<br />
ARM32/ARM64 - 19,359 Users!!
```
Takes a 3D model and slices it for use in a 3D printer.
To run: Menu -> Programming -> Ultimaker Cura
To run in a terminal: ~/Cura.AppImage
```

### <img src="/img/app-icons/Eagle CAD/icon-64.png" height=32> ***[Eagle CAD](https://github.com/Botspot/pi-apps/tree/master/apps/Eagle%20CAD)***
https://www.autodesk.com/products/eagle/overview - Botspot made this app.<br />
ARM32/ARM64 - 3,526 Users!
```
Discontinued utility in 2020 in favor of Autodesk Fusion to design printed circuit boards.

For ARM32:
This is Eagle CAD's last 32-bit Linux release (7.7.0), emulated using Box86. Subsequent Eagle releases dropped 32-bit support.

For ARM64:
This is Eagle CAD's last version (9.6.2), emulated using Box64. Autodesk merged Eagle's features into Autodesk Fusion and discontinued Eagle in 2020.

To run: Menu -> Programming -> Eagle
To run in a terminal: eagle
```

### <img src="/img/app-icons/FreeCAD/icon-64.png" height=32> ***[FreeCAD](https://github.com/Botspot/pi-apps/tree/master/apps/FreeCAD)***
https://www.freecad.org/ - FreeCAD is developed by these people:
https://wiki.freecad.org/Contributors

FreeCAD was put to PiApps by Vlad:
https://github.com/ooovlad<br />
ARM64 ONLY - 5,360 Users!
```
FreeCAD is an open-source parametric 3D CAD modeler designed for general-purpose feature-based design. FreeCAD is available on Windows, macOS, and Linux, and integrates heavily with Python for scripting and automation. It supports various  file formats such as STEP, IGES, OBJ, STL, DWG, DXF, SVG, SHP, DAE, IFC or OFF, NASTRAN, VRML, OpenSCAD CSG and many more, in addition to FreeCAD's native FCStd file format.
FreeCAD is used in fields like mechanical engineering, product design, and architecture, making it suitable for both professional and hobbyist projects.

To run: Menu -> Graphics -> FreeCAD
To run from terminal: `/opt/FreeCAD.AppImage` or `FreeCAD`
```

### <img src="/img/app-icons/Fritzing/icon-64.png" height=32> ***[Fritzing](https://github.com/Botspot/pi-apps/tree/master/apps/Fritzing)***
https://fritzing.org/ - theofficialgman for writing the install script<br />
ARM32/ARM64 - 8,006 Users!
```
The Fritzing application is an Electronic Design Automation software with a low entry barrier, suited for the needs of makers and hobbyists.
It offers a unique real-life "breadboard" view, and a parts library with many commonly used high-level components. Fritzing makes it very easy to communicate about circuits, as well as to turn them into PCB layouts ready for production. 

To run: Menu -> Programming/Development -> Fritzing
To run in a terminal: Fritzing --parts $HOME/.local/share/fritzing/parts
```

### <img src="/img/app-icons/INAV Configurator/icon-64.png" height=32> ***[INAV Configurator](https://github.com/Botspot/pi-apps/tree/master/apps/INAV%20Configurator)***
https://github.com/iNavFlight/inav-configurator - Botspot<br />
ARM64 ONLY - 1,005 Users
```
Configure the brains of any flying craft
INAV is a firmware that can be flashed to many flight controllers used in DIY drones and remote control aircraft. INAV Configurator lets you program and customize the INAV firmware running on these flight controllers.
As opposed to ArduPilot (with the Mission Planner app) which focuses on autonomous navigation for any vehicle, INAV is geared towards flying craft and allows easier configuration for manual flight modes, GPS waypoints, etc. If you are just getting into this, go watch some YouTube tutorials about using it.

Note: this installs INAV Configurator version 8. Make sure your flight controller is running INAV v8, not v7.

To run: Menu -> Accessories -> INAV Configurator
To run in a terminal: inav-configurator
```

### <img src="/img/app-icons/KiCad/icon-64.png" height=32> ***[KiCad](https://github.com/Botspot/pi-apps/tree/master/apps/KiCad)***
https://www.kicad.org/ - Botspot<br />
ARM32/ARM64 - 5,051 Users!
```
Electronics Design Automation Suite - newer than what is available from APT
On PiOS Bookworm, this will install KiCAD 8.0.3, whereas only KiCad 6 is available from apt. KiCad 8 has a number of improvements over KiCad 6:
- Thousands of new footprints
- Easy importing of boards and libraries from other PCB designers
- Custom fonts
- Add graphics to the schematic or board
- Drag and drop
- Command line interface
- Smarter algorothms and crash reporting
- Much more at https://www.kicad.org/blog/2023/02/Version-7.0.0-Released/

To run: Menu -> Other -> KiCad
To run in a terminal: kicad

Note:
- If you are using PiOS Bullseye, only KiCad 5.1.9 is available from APT, but Pi-Apps will install KiCad 6.0.11 using bullseye-backports.
- If you are still on PiOS Buster or Ubuntu, Pi-Apps will install the default version available from the repositories.
```

### <img src="/img/app-icons/LibreCAD/icon-64.png" height=32> ***[LibreCAD](https://github.com/Botspot/pi-apps/tree/master/apps/LibreCAD)***
https://librecad.org/ - @Jai-JAP for adding this app to pi-apps<br />
Package app - 13,193 Users!!
```
Open Source 2D-CAD
LibreCAD is a free Open Source CAD application for Windows, Apple and Linux. Support and documentation are free from our large, dedicated community of users, contributors and developers.

Documentation available at: https://dokuwiki.librecad.org/doku.php

To run: Menu -> Graphics -> LibreCAD
To run in a terminal: librecad
```

### <img src="/img/app-icons/LibrePCB/icon-64.png" height=32> ***[LibrePCB](https://github.com/Botspot/pi-apps/tree/master/apps/LibrePCB)***
https://librepcb.org/<br />
ARM64 ONLY - 8,552 Users!
```
LibrePCB is a free, cross-platform, easy-to-use electronic design automation suite to draw schematics and design printed circuit boards – for makers, students and professionals, from beginners to experts.

This software just lets you develop electronics the right way. No costs. No restrictions. No online account. No unnecessary complexity.
To run: Menu -> Programming -> LibrePCB
To run in a terminal: flatpak run --file-forwarding org.librepcb.LibrePCB
```

### <img src="/img/app-icons/MatterControl/icon-64.png" height=32> ***[MatterControl](https://github.com/Botspot/pi-apps/tree/master/apps/MatterControl)***
https://mattercontrol.com - Botspot and theofficialgman<br />
ARM32/ARM64 - 3,309 Users!
```
MatterControl is an all-in-one program to create, edit, slice, and manage your 3D prints.
While not quite as popular as Cura or PrusaSlicer, this program offers features and supports printers that alternative programs don't.

To run: Menu -> Accessories -> MatterControl
To run in a terminal: mattercontrol
Please note that when the window first opens that it will be black. Resizing or maximizing the window will solve this problem.
```

### <img src="/img/app-icons/Mission Planner/icon-64.png" height=32> ***[Mission Planner](https://github.com/Botspot/pi-apps/tree/master/apps/Mission%20Planner)***
https://ardupilot.org/planner/ - Botspot made this app.<br />
ARM32/ARM64 - 3,873 Users!
```
Software used to control autonomous vehicles.
Mission Planner is a free, open-source ground station for communicating with autonomous aircraft, vehicles, or boats running Ardupilot firmware. It's used to monitor such vehicles, view logs, and create waypoint missions.

To run: Menu -> Programming -> Mission Planner
To run in a terminal: LIBGL_ALWAYS_SOFTWARE=1 mono ~/MissionPlanner-latest/MissionPlanner.exe
```

### <img src="/img/app-icons/OpenSCAD/icon-64.png" height=32> ***[OpenSCAD](https://github.com/Botspot/pi-apps/tree/master/apps/OpenSCAD)***
http://www.openscad.org/
https://github.com/koendv/openscad-raspberrypi<br />
ARM32/ARM64 - 8,293 Users!
```
OpenSCAD is software for creating solid 3D CAD models.

OpenSCAD is not an interactive modeller. Instead OpenSCAD is something like a 3D-compiler that reads in a script file that describes the object and renders the 3D model from this script file. This gives designers full control over the modelling process and enables them to easily change any step in the modelling process or make designs that are defined by configurable parameters.

OpenSCAD is likely most useful when paired with custom object generators downloaded from the Internet. For example, there are various bolt, nut, washer, chain sprocket, and gear generators which can be fully customized to your needs using OpenSCAD. Once you are finished inputting the dimensions for the part you need, simply export the shape to a STL file for 3D printing, or further editing in another program.

To run: Menu -> Graphics -> OpenSCAD
To run in a terminal (on 32-bit OS): OpenSCAD.AppImage
To run in a terminal (on 64-bit OS): openscad-nightly
```

### <img src="/img/app-icons/OrcaSlicer/icon-64.png" height=32> ***[OrcaSlicer](https://github.com/Botspot/pi-apps/tree/master/apps/OrcaSlicer)***
https://orcaslicer.com - This app is created by OrcaSlicer Official.
Added to PiApps by Parker927 on Github.<br />
ARM64 ONLY - 699 Users
```
Get even more perfect 3D prints!
OrcaSlicer is a powerful, free and open-source 3D printer slicer with cutting edge features for FDM printing. It supports a wide range of printers from manufacturers including Bambu Lab, Prusa, Voron, Creality, and many more.

To run: Menu -> Graphics -> OrcaSlicer
To run in a terminal: flatpak run com.orcaslicer.OrcaSlicer
```

### <img src="/img/app-icons/PrusaSlicer/icon-64.png" height=32> ***[PrusaSlicer](https://github.com/Botspot/pi-apps/tree/master/apps/PrusaSlicer)***
https://github.com/davidk/PrusaSlicer-ARM.AppImage<br />
ARM32/ARM64 - 9,758 Users!
```
Takes a 3D model and slices it for use in a 3D printer.
To run: Menu -> Programming -> PrusaSlicer
To run in a terminal: MESA_GL_VERSION_OVERRIDE=3.3 /opt/PrusaSlicer.AppImage
```

### <img src="/img/app-icons/SolveSpace/icon-64.png" height=32> ***[SolveSpace](https://github.com/Botspot/pi-apps/tree/master/apps/SolveSpace)***
https://solvespace.com/ - Botspot<br />
Package app - 936 Users
```
Free (GPLv3) parametric 3d CAD tool.
This is a simpler and more beginner friendly alternative to FreeCAD. It has enough features to do everything most people need, with notable exceptions being chamfers and fillets.
It runs quite well on Raspberry Pi hardware.
Main features:
- modeling 3d parts — draw with extrudes, revolves, helixes and Boolean (union / difference / intersection) operations
- modeling 2d parts — draw the part as a single section, and export DXF, PDF, SVG; use 3d assembly to verify fit
- 3d-printed parts — export the STL or other triangle mesh expected by most 3d printers
- preparing CAM data — export 2d vector art for a waterjet machine or laser cutter; or generate STEP or STL, for import into third-party CAM software for machining
- mechanism design — use the constraint solver to simulate planar or spatial linkages, with pin, ball, or slide joints
- plane and solid geometry — replace hand-solved trigonometry and spreadsheets with a live dimensioned drawing

To run: Menu -> Graphics -> SolveSpace
To run in a terminal: solvespace
```

### <img src="/img/app-icons/VARA FM/icon-64.png" height=32> ***[VARA FM](https://github.com/Botspot/pi-apps/tree/master/apps/VARA%20FM)***
https://downloads.winlink.org/ - Added to pi-apps by Fredrik Lundhag after using VARA HF from Eric Wiessner (KI7POL) as a template.

Special thanks: Sebastien "ptitSeb" Chevalier (box86/box64), Esme "madewokherd" Povirk (wine-mono functions),
MarcoDT (Artemis, early programming encouragement), Botspot / theofficialgman (Pi-Apps Wine installer),
everyone who's helped and inspired Winelink (OH8STN, K0SWE, KD2ROS, PE1RRR, LB4PJ, K7MHI, WH6AZ, KM4ACK, KR0SIV),
Pat team (LA5NTA, K0SWE), proof-of-concept Winlink on Linux guides (K6ETA, DCJ21), ARDOP devs (KN6KB, G8BPQ, KG4JJA),
those who got me interested in ham radio (N7ACW, AD7HE, KK6FVG), and everyone who tries to keep ham radio open source.

"My humanity is bound up in yours, for we can only be human together" - Nelson Mandela<br />
ARM32/ARM64 - 302 Users
```
A shareware FM modem for amateur radio messaging.

VARA modems require a messaging app (such as Pat, Winlink Express, VarAC, or VARAChat), an amateur radio transceiver, and cables to connect audio and PTT control from your Pi to the transceiver.

Run from Menu: Menu -> Accessories -> VARA FM
Run from Terminal: wine "C:\VARAFM\VARAFM.exe"

This app runs with the help of Box86/Box64 and Wine.
```

### <img src="/img/app-icons/VARA HF/icon-64.png" height=32> ***[VARA HF](https://github.com/Botspot/pi-apps/tree/master/apps/VARA%20HF)***
https://rosmodem.wordpress.com/ - Added to pi-apps by Eric Wiessner (KI7POL)

Special thanks: Sebastien "ptitSeb" Chevalier (box86/box64), Esme "madewokherd" Povirk (wine-mono functions), 
MarcoDT (Artemis, early programming encouragement), Botspot / theofficialgman (Pi-Apps Wine installer), 
everyone who's helped and inspired Winelink (OH8STN, K0SWE, KD2ROS, PE1RRR, LB4PJ, K7MHI, WH6AZ, KM4ACK, KR0SIV), 
Pat team (LA5NTA, K0SWE), proof-of-concept Winlink on Linux guides (K6ETA, DCJ21), ARDOP devs (KN6KB, G8BPQ, KG4JJA), 
those who got me interested in ham radio (N7ACW, AD7HE, KK6FVG), and everyone who tries to keep ham radio open source.

"My humanity is bound up in yours, for we can only be human together" - Nelson Mandela<br />
ARM32/ARM64 - 1,862 Users!
```
A shareware HF modem for amateur radio messaging.

VARA modems require a messaging app (such as Pat, Winlink Express, VarAC, or VARAChat), an amateur radio transceiver, and cables to connect audio and PTT control from your Pi to the transceiver.

Run from Menu: Menu -> Accessories -> VARA HF
Run from Terminal: wine "C:\VARA\VARA.exe"

This app runs with the help of Box86/Box64 and Wine.
```

### <img src="/img/app-icons/Winlink Express/icon-64.png" height=32> ***[Winlink Express](https://github.com/Botspot/pi-apps/tree/master/apps/Winlink%20Express)***
https://winlink.org/ - Winlink Express is developed by the Winlink Development Team (Amateur Radio Safety Foundation, Inc.).

Special thanks: Sebastien "ptitSeb" Chevalier (box86/box64), the Pi-Apps Wine installer maintainers (Botspot / theofficialgman), and everyone who helps keep ham radio on Linux working.

See https://winlink.org/ for more information.

Added to pi-apps by Fredrik Lundhag after using VARA HF from Eric Wiessner (KI7POL) as a template.<br />
ARM32/ARM64
```
A ham radio messaging client for the Winlink radio email network.

Winlink Express (formerly RMS Express) is the standard Windows client for sending and receiving email over amateur radio, with or without an internet connection. It works with software modems such as VARA FM, VARA HF, and ARDOP.

Winlink Express requires a software modem (such as VARA FM or VARA HF), an amateur radio transceiver, and cables to connect audio and PTT control from your Pi to the transceiver.

Run from Menu: Menu -> Accessories -> Winlink Express

This app runs with the help of Box86/Box64 and Wine.
```
## Games

### <img src="/img/app-icons/Amiberry/icon-64.png" height=32> ***[Amiberry](https://github.com/Botspot/pi-apps/tree/master/apps/Amiberry)***
https://amiberry.com/ - Program created by Dimitris Panokostas (midwan) on GitHub.
Debian packages created by @ryanfortner (GitHub)
Scripts created by @ryanfortner (GitHub)<br />
ARM32/ARM64 - 9,646 Users!
```
Amiberry is a well-optimized, high-performance emulator for running Amiga games on low-power ARM boards like Raspberry Pi.

To run: Menu -> Games -> Amiberry
To run in a terminal: /opt/amiberry/amiberry
```

### <img src="/img/app-icons/AstroMenace/icon-64.png" height=32> ***[AstroMenace](https://github.com/Botspot/pi-apps/tree/master/apps/AstroMenace)***
https://viewizard.com/ - All contributer in github page
added to pi-apps by Painadath
samuelpainadath@gmail.com<br />
ARM32/ARM64 - 11,879 Users!!
```
Immerse into a decisive battle against tons of cunning foes, face the terrifying bosses and protect your homeland throughout 15 diverse levels of the game. The hardcore gameplay of AstroMenace, packed with pure non-stop action, will become a full scale test for your basic instinct of survival.

To run: Menu -> Games -> AstroMenace
To run in a terminal: ~/astromenace-master/astromenace
```

### <img src="/img/app-icons/Azahar/icon-64.png" height=32> ***[Azahar](https://github.com/Botspot/pi-apps/tree/master/apps/Azahar)***
azahar-emu.org - Azahar team for development (see contributors at https://github.com/azahar-emu/azahar/graphs/contributors)
Crilum for writing scripts<br />
ARM64 ONLY - 565 Users
```
Azahar is an open-source 3DS emulator project based on Citra.

It was created from the merging of PabloMK7's Citra fork and the Lime3DS project, both of which emerged shortly after Citra was taken down.
The goal of this project is to be the de-facto platform for future development.

IMPORTANT: You have to disable hardware shaders for playable performance:
Azahar Menu -> Emulation -> Configure -> Graphics -> Advanced -> Turn OFF `Enable hardware shader`

To run from menu: Games -> Azahar
To run from terminal: flatpak run org.azahar_emu.Azahar
```

### <img src="/img/app-icons/Celeste64/icon-64.png" height=32> ***[Celeste64](https://github.com/Botspot/pi-apps/tree/master/apps/Celeste64)***
https://maddymakesgamesinc.itch.io/celeste64 - Extremely OK Games<br />
ARM32/ARM64 - 7,227 Users!
```
Relive the magic of Celeste Mountain alongside Madeline in this small, heartfelt 3D platformer.
Created in a week(ish) by the Celeste team to celebrate the game’s sixth anniversary!

Controllers are recommended.

To run: Menu -> Games -> Celeste64
To run in a terminal: Celeste64
```

### <img src="/img/app-icons/Celeste Classic/icon-64.png" height=32> ***[Celeste Classic](https://github.com/Botspot/pi-apps/tree/master/apps/Celeste%20Classic)***
lemon32767 for the classic celeste port
theofficialgman for better controller support additions and the pi-apps script
Matt Thorson and Noel Berry for making the original game<br />
ARM32/ARM64 - 9,368 Users!
```
This is a C source port of the original celeste (Celeste classic) for the PICO-8, designed to be portable.

This game can be played with controllers or with keyboard. The general mapping is found here: https://github.com/lemon32767/ccleste#controls

To run: Menu -> Games -> Celeste Classic
To run in a terminal: /usr/local/share/celeste/ccleste
```

### <img src="/img/app-icons/CrazyCattle3D/icon-64.png" height=32> ***[CrazyCattle3D](https://github.com/Botspot/pi-apps/tree/master/apps/CrazyCattle3D)***
https://4nn4t4t.itch.io/crazycattle3d<br />
ARM32/ARM64 - 4,610 Users!
```
A battle royale rage game about sheep; will you have what it takes to survive?

This game uses the Godot game engine, which it's game engine can run on ARM32/ARM64 without any modifications.

To run: Menu -> Games -> CrazyCattle3D
To run in a terminal: crazycattle3d
```

### <img src="/img/app-icons/DDNet/icon-64.png" height=32> ***[DDNet](https://github.com/Botspot/pi-apps/tree/master/apps/DDNet)***
https://ddnet.org/ - Install Script made by Kolpix#1391
Thanks to Crilum on Github for helping<br />
ARM32/ARM64 - 2,704 Users!
```
DDRaceNetwork is a 2D cooperative platformer experience. Work together with up to 64 people and push your way through maps.
You will see the best and worst in your teammates when they save you from certain death or leave you behind in the dust.
We've developed DDNet for over 7 years now and made it greater than ever!
It has been free-to-play and free-to-win since development started and will always stay free.
It's also open source, so everyone is invited to help improve it with great new ideas!

To run: Menu -> Games -> DDnet
To run in a terminal: DDNet

If you want to host an online Server you have to activate Port Forwarding in your Router Settings. 
You have to create a Port Forwarding with the protocol udp and the Port of your Server (standard is 8303) 
```

### <img src="/img/app-icons/Descent 1/icon-64.png" height=32> ***[Descent 1](https://github.com/Botspot/pi-apps/tree/master/apps/Descent%201)***
https://www.dxx-rebirth.com/<br />
ARM32/ARM64 - 3,283 Users!
```
D1X-Rebirth - source port of Descent: First Strike from 1995
This package installs the shareware version, if you own the full game you can copy the game data to /opt/d1x-rebirth directory (replacing existing files).
To run: Menu -> Games -> Descent 1
To run in a terminal: d1x-rebirth
To exit: select "Quit" in the game's main menu.
```

### <img src="/img/app-icons/Descent 2/icon-64.png" height=32> ***[Descent 2](https://github.com/Botspot/pi-apps/tree/master/apps/Descent%202)***
https://www.dxx-rebirth.com/<br />
ARM32/ARM64 - 2,987 Users!
```
D2X-Rebirth - source port of Descent 2: Counterstrike from 1996
This package installs the shareware version, if you own the full game you can copy the game data to ~/.d2x-rebirth directory (replacing existing files).
To run: Menu -> Games -> Descent 2
To run in a terminal: ~/.d1x-rebirth/d1x-rebirth-rpi -hogdir ~/.d1x-rebirth
To exit: select "Quit" in the game's main menu.
```

### <img src="/img/app-icons/Doom 3/icon-64.png" height=32> ***[Doom 3](https://github.com/Botspot/pi-apps/tree/master/apps/Doom%203)***
https://github.com/techcoder20/RPIDoom3Installer.git - Script Created By RPI Coder
Added To Pi-Apps by Botspot

Testers:
Lukefrenner
Botspot
Nikolay Dubnov<br />
ARM32/ARM64 - 36,423 Users!!
```
Doom 3 is a 2004 horror first-person shooter video game developed by id Software and published by Activision.
In this game a massive demonic invasion has overwhelmed the Union Aerospace Corporation's (UAC) Mars Research Facility, leaving only chaos and horror in its wake.
As one of only a few survivors, you must fight your way to hell and back against a horde of evil monsters.

To run: Menu -> Games -> Doom3Demo
To run in a terminal: cd ~/Doom3Demo ; ~/Doom3Demo/dhewm3
```

### <img src="/img/app-icons/En Croissant/icon-64.png" height=32> ***[En Croissant](https://github.com/Botspot/pi-apps/tree/master/apps/En%20Croissant)***
https://encroissant.org/ - Original project:
Francisco B. Salgueiro
https://github.com/franciscoBSalgueiro/en-croissant

Pi-Apps packaging:
Alex Bowles<br />
ARM32/ARM64 - 455 Users
```
The Ultimate Chess Toolkit

En-Croissant is an open-source, cross-platform chess GUI that aims to be powerful, customizable and easy to use.

Features:
• Store and analyze your games from lichess.org and chess.com
• Multi-engine analysis. Supports all UCI engines
• Prepare a repertoire and train it with spaced repetition
• Simple engine and database installation and management
• Absolute or partial position search in the database

To run: Menu -> Games -> En Croissant
To run in a terminal: en-croissant
```

### <img src="/img/app-icons/Friday Night Funkin' Rewritten/icon-64.png" height=32> ***[Friday Night Funkin' Rewritten](https://github.com/Botspot/pi-apps/tree/master/apps/Friday%20Night%20Funkin'%20Rewritten)***
https://github.com/HTV04/funkin-rewritten - HTV04 For this Engine. 
LOVE2D devs
AM7999#8935 For putting this up on Pi-Apps
And ninjamuffin99 for the original Friday Night Funkin' Game<br />
ARM32/ARM64 - 7,592 Users!
```
Friday Night Funkin’ is a musical rhythm game where you compete in freestyle music battles.
The father of your girlfriend is always a pain, because no matter what you do, you may never be good enough for his daughter. In Friday Night Funkin, you are the "Boyfriend", and this cliché comes together in a colorful and musical mash. The fun of Friday and the stress of meeting your significant other's father will make your knees shake and your heart tingle.

This version is entirely re-written in an engine called LOVE2D

PLEASE DO NOTE: SOME TEXTURES MAY DISPLAY INCORRECTLY! THIS IS A KNOWN ISSUE!

To run: Menu -> Games -> Friday Night Funkin' Rewritten
To run in terminal: love $HOME/.love_games/friday_night_funkin_rewritten/funkin-rewritten.love

As this game is still a work in progress, some settings (like setting fullscreen mode) can only be changed via an ini file: ~/.local/share/love/funkin-rewritten/settings.ini
```

### <img src="/img/app-icons/Friday Night Funkin' Shadow Engine/icon-64.png" height=32> ***[Friday Night Funkin' Shadow Engine](https://github.com/Botspot/pi-apps/tree/master/apps/Friday%20Night%20Funkin'%20Shadow%20Engine)***
https://github.com/ShadowEngineTeam/FNF-Shadow-Engine - Shadow Engine Team for creating the Shadow Engine
Shadow Mario for the Psych Engine
ninjamuffin99 for the Friday Night Funkin' Game itself<br />
ARM32/ARM64 - 507 Users
```
Shadow Engine is a highly modified Psych Engine 0.7.3 fork for Friday Night Funkin'. It features advanced modding capabilities, Lua/Luau and Haxe scripting support, improved performance, and additional features over the base Psych Engine.

This engine is ready to be modded and includes features like V-Slice, scripted states, and more.

WARNING: Some songs, states, and stages may use shaders or have too many sprites, which can cause FPS drops on Raspberry Pi. Shaders and Low Quality options can be toggled in the game settings, or just simply make window small :D

To install mods: place the mod folder or unzip the mod into ~/.ShadowEngine/mods/

To run: Menu -> Games -> Friday Night Funkin' Shadow Engine
To run in a terminal: ~/.ShadowEngine/ShadowEngine
```

### <img src="/img/app-icons/GB Studio/icon-64.png" height=32> ***[GB Studio](https://github.com/Botspot/pi-apps/tree/master/apps/GB%20Studio)***
https://www.gbstudio.dev/ - Botspot<br />
ARM64 ONLY - 1,794 Users!
```
GB Studio is a drag and drop game creator for making Game Boy games.

It is designed to be usable by people with little to no previous programming knowledge using simple visual scripting but also provides multiple access points for advanced users to access the game engine's virtual machine (GBVM) and to directly modify game engine's C and SM83 assembly code through plugins.

You can generate ROM files that can be run in an emulator, on a web page or on real Game Boy hardware.

To run: Menu -> Accessories -> GB Studio
To run in a terminal: gb-studio
```

### <img src="/img/app-icons/Godot/icon-64.png" height=32> ***[Godot](https://github.com/Botspot/pi-apps/tree/master/apps/Godot)***
https://godotengine.org/ - Credits to Juan Linietsky and Ariel Manzur for creating Godot Engine.<br />
ARM32/ARM64 - 11,692 Users!!
```
Your free, open‑source game engine.
Develop your 2D & 3D games, cross-platform projects, or even XR ideas!

Godot 4.X requires Vulkan 1.0, OpenGL 3.3, or OpenGLES 3.0 compatible hardware (eg: Pi4 and newer)
To run from GUI: Menu -> Programming -> Godot
To run in a terminal: godot
```

### <img src="/img/app-icons/Heroes 2/icon-64.png" height=32> ***[Heroes 2](https://github.com/Botspot/pi-apps/tree/master/apps/Heroes%202)***
https://ihhub.github.io/fheroes2/<br />
ARM32/ARM64 - 5,017 Users!
```
Free implementation of Heroes of Might and Magic II game engine.
This package installs the shareware version, if you own the full game you can copy the game data to /opt/fheroes2 directory (replacing existing files).
To run: Menu -> Games -> Free Heroes 2
To run in a terminal: fheroes2
```

### <img src="/img/app-icons/LEGO Technic Race/icon-64.png" height=32> ***[LEGO Technic Race](https://github.com/Botspot/pi-apps/tree/master/apps/LEGO%20Technic%20Race)***
https://www.apkmirror.com/apk/lego-system-as/lego-pull-back-racers-2-0/ - The LEGO Group - original game<br />
ARM64 ONLY
```
Classic LEGO Technic Race (Pullback Racer) from 2016, running in Waydroid. A one-time local patch makes the abandoned game start and take mouse input.
Requires Waydroid, which will be installed first if needed.

To run:
Menu -> Waydroid -> Race 2
To run in a terminal: waydroid app launch com.lego.technic.race

HOW IT WORKS: Pi-Apps downloads the original Android APK, checks its SHA-256, patches it on your computer, signs it with a local key, and installs it into Waydroid.
 - The original game hangs on its loading screen because its code cannot parse today's web server headers. The patch changes that one function.
 - The game's native launcher stops responding to the mouse and window titlebar in Waydroid's multi-window mode, so the patch makes the Java launcher the entry point.

NOTE: this adds com.lego.technic.race to Waydroid's persist.waydroid.fake_touch list (mouse is treated as touch for this app only). Other apps are not affected, and uninstalling removes the entry.
 - The game no longer downloads its configuration. It uses the copy bundled in the app, so it does not contact LEGO's servers for that. (Other network code in the game is not blocked.)
 - Three permissions that only produced pop-ups (phone state, storage) are removed.

NOTE: online features such as LEGO ID and leaderboards no longer exist, and the game does not need them.
KNOWN QUIRK: if the Android titlebar covers part of the game, unmaximize and maximize the window once.
```

### <img src="/img/app-icons/LineRider/icon-64.png" height=32> ***[LineRider](https://github.com/Botspot/pi-apps/tree/master/apps/LineRider)***
https://github.com/Sussy-OS/LRA-Community-Edition - Sussy-OS (rb24#0032), Cycool, and theofficialgman for writing the install script Sussy-OS (rb24#0032) for making it work on linux, o7Moon for special features, and Boštjan Čadež for the original https://linerider.com game.<br />
ARM32/ARM64 - 9,852 Users!
```
Draw a track for a sledder to ride on. Make it sync with music and share your work with friends!
This app, LineRider Community Edition, is a C# rewrite of the original flash game.

To run: Menu -> Games -> LineRider
To run in a terminal: linerider

To view other's creations, go to https://reddit.com/r/linerider or https://discord.gg/QWu6R5w
```

### <img src="/img/app-icons/Marathon/icon-64.png" height=32> ***[Marathon](https://github.com/Botspot/pi-apps/tree/master/apps/Marathon)***
https://alephone.lhowon.org - Rak1ta on github for the install scripts
theofficialgman for tweaking them and adding them to pi-apps
The developers at https://github.com/Aleph-One-Marathon<br />
ARM32/ARM64 - 4,125 Users!
```
Marathon, Marathon 2 and Marathon Infinity are single and online multiplayer old school 1st person shooter games.
Aleph One is the open source continuation of Bungie™’s Marathon® 2 game engine and played these games.
Many third party scenarios and net maps are also available. Available for Mac OS X, Windows, and Linux.
This package includes the Marathon trilogy.

To run:
  Menu -> Games -> Marathon, Marathon 2, or Marathon Infinity

To run in a terminal: 
  /usr/local/bin/alephone ~/AlephOneData/Marathon/
  /usr/local/bin/alephone ~/AlephOneData/Marathon_2/
  /usr/local/bin/alephone ~/AlephOneData/Marathon_Infinity/
```

### <img src="/img/app-icons/Minecraft Bedrock/icon-64.png" height=32> ***[Minecraft Bedrock](https://github.com/Botspot/pi-apps/tree/master/apps/Minecraft%20Bedrock)***
https://minecraft-linux.github.io/ - Flatpak made by ChristopherHX on Github
Program made by everyone at [minecraft-linux](https://github.com/minecraft-linux) on Github<br />
ARM64 ONLY - 48,699 Users!!
```
Unofficial launcher for Minecraft Bedrock edition
NOTE: It is worth tinkering with older Bedrock versions like 1.16.40 as they doesn't contain renderdragon or RTX code and may result in a smoother experience or better FPS.

 ∙ Sign in with a Google Play account with Minecraft purchased for Android (if login does not work, close and re-open the application)
 ∙ Active comunity to ask for help
 ∙ FPS Counter mod
 ∙ And much more!

To run: Menu -> Games -> Minecraft Bedrock Launcher
To run in a terminal: flatpak run io.mrarm.mcpelauncher
```

### <img src="/img/app-icons/Minecraft Java GDLauncher/icon-64.png" height=32> ***[Minecraft Java GDLauncher](https://github.com/Botspot/pi-apps/tree/master/apps/Minecraft%20Java%20GDLauncher)***
https://gdevs.io/ - theofficialgman<br />
ARM32/ARM64 - 18,073 Users!!
```
GDLauncher is simple, yet powerful Minecraft launcher with a strong focus on the user experience. This is a CUSTOM BUILD of GDLauncher for ARM32/ARM64 support.

The Open Source version of GDLauncher has been discontinued by upstream GorillaDevs as of January 2023. As such, this launcher will receieve no further updates.

Although GDLauncher is currently functional, all users are encouraged to use Minecraft Java Prism Launcher (https://pi-apps.io/install-app/install-minecraft-java-prism-launcher-on-raspberry-pi/).
GDLauncher is heavy (high RAM and CPU usage) due to being built on the Electron (Chromium) framework.
By comparison, Prism Launmcher is very lightweight and has all the missing features and more from below.

Features of the launcher:
- Microsoft, Mojang, and PC GamePass Account support
- Curseforge and FTB Mod and Modpack browser and updater
- Automatic Java 8/17 installation
- Fabric and Forge mod loading

Features NOT in this launcher (but available in Prism Launcher):
- Modrinth ATLauncher and Technic Mod and Modpack browser and updater
- Quilt mod loading
- Old Snapshots

NOTE: The use of performance enhancing mods is highly encouraged, such as optifine with Optifabric and Fabric/Forge or Sodium/Lithium/Starlight Fabric Mods.

NOTE: Minecraft 1.17+ officially requires a graphics device capable of OpenGL 3.2+. On devices runnning MESA drivers without 3.2+ (eg: all Raspberry Pi models), this install script will OVERRIDE the reported version to 3.3. This currently allows (at the time of writing) up to 1.19.2 (with or without Sodium/Optifine) to function without issue on Raspberry Pi models but may not work across all non-OpenGL 3.2+ hardware and may not work on newer Minecraft and/or Mod versions. You have been warned.

NOTE: Minecraft 24w14a+ (snapshot of 1.20.5) officially requires Java 21 and a 64bit Operating System. Java 21 is not generally available on 32bit Operating Systems so expect to be unable to play 1.20.5+ on 32bit systems.

To run: Menu -> Games -> GDLauncher

theofficialgman's custom meta repo is used for arm32 and arm64 native libraries. (https://github.com/theofficialgman/piston-meta-arm32 https://github.com/theofficialgman/piston-meta-arm64)
This supports all currently released versions of minecraft.

Note: GDLauncher GitHub/Discord does NOT support this CUSTOM BUILD, any issues should be directed to the Pi-Apps Discord or Pi-Apps GitHub issues.
```

### <img src="/img/app-icons/Minecraft Java Prism Launcher/icon-64.png" height=32> ***[Minecraft Java Prism Launcher](https://github.com/Botspot/pi-apps/tree/master/apps/Minecraft%20Java%20Prism%20Launcher)***
https://prismlauncher.org/ - Prism Launcher contributors: https://github.com/PrismLauncher/PrismLauncher/graphs/contributors
theofficialgman for packaging arm32/arm64 debs<br />
ARM32/ARM64 - 38,326 Users!!
```
Prism Launcher is an Open Source Minecraft launcher with the ability to manage multiple instances, accounts and mods. Focused on user freedom and free redistributability.

Features of the launcher:
- Microsoft, Mojang, and PC GamePass Account support
- Curseforge Modrinth FTB ATLauncher and Technic Mod and Modpack browser and updater
- Automatic Java 8/17/21 installation (when available) and selection
- Fabric, Forge, and Quilt mod loading
- Supports minecraft versions from the old beta/alphas and old snapshots all the way up the latest snapshots

Features NOT in this launcher (but available in others):
- NONE

NOTE: The use of performance enhancing mods is highly encouraged, such as optifine with Optifabric and Fabric/Forge or Sodium/Lithium/Starlight Fabric Mods.

NOTE: Minecraft 1.17+ officially requires a graphics device capable of OpenGL 3.2+. On devices runnning MESA drivers without 3.2+ (eg: all Raspberry Pi models), this install script will OVERRIDE the reported version to 3.3. This currently allows (at the time of writing) up to 1.19.2 (with or without Sodium/Optifine) to function without issue on Raspberry Pi models but may not work across all non-OpenGL 3.2+ hardware and may not work on newer Minecraft and/or Mod versions. You have been warned.

NOTE: Minecraft 24w14a+ (snapshot of 1.20.5) officially requires Java 21 and a 64bit Operating System. Java 21 is not generally available on 32bit Operating Systems so expect to be unable to play 1.20.5+ on 32bit systems.

To run: Menu -> Games -> Prism Launcher
To run in a terminal: MESA_GL_VERSION_OVERRIDE=3.3 prismlauncher

The Prism Launcher Wiki can be found here: https://prismlauncher.org/wiki/
Optifine alternatives: https://prismlauncher.org/wiki/getting-started/install-of-alternatives/
If you need help installing Optifine: https://prismlauncher.org/wiki/getting-started/installing-optifine/

Note: Prism Launcher officially supports Linux and MacOS ARM through community collaboration.
```

### <img src="/img/app-icons/Minecraft Java Server/icon-64.png" height=32> ***[Minecraft Java Server](https://github.com/Botspot/pi-apps/tree/master/apps/Minecraft%20Java%20Server)***
Thanks to:
Mojang for creating the Minecraft server.
theofficialgman who wrote the script
GYKGAMER for the initial idea/implementation
Crilum for bugtesting<br />
ARM32/ARM64 - 18,625 Users!!
```
This is a simple tool to create a Minecraft server: Vanilla, Fabric, Forge, Paper, Folia, and Purpur are supported

You can play over your local network (or you can create a port forward on your internet router/modem at port 25565 to play over the internet)

To run: Menu -> Games -> Minecraft Java Server
Attach to a server in the background with: screen -r Minecraft_Server
Detach from a running server session with: CTRL+A then D
To start from a terminal: sudo systemctl start minecraft-server
To stop the server: sudo systemctl stop minecraft-server
To start now, start on boot, and stop on shutdown: sudo systemctl enable --now minecraft-server

Refer to the ~/Minecraft-Java-Server/start-server.sh file if you need to add custom JVM arguements

Temurin (Adoptium) Java 8/17/21/25 apt repos are used in this installer for compatibility.

If you uninstall or update this app for whatever reason, your world, mod, and versions folder will remain in ~/Minecraft-Java-Server so there is no data loss.
```

### <img src="/img/app-icons/Minecraft Pi (Modded)/icon-64.png" height=32> ***[Minecraft Pi (Modded)](https://github.com/Botspot/pi-apps/tree/master/apps/Minecraft%20Pi%20(Modded))***
https://discord.com/invite/aDqejQGMMy - Game mods made by TheBrokenRail#5376 on Discord

Ported to Pi-Apps by TheBrokenRail#5376 on Discord with a little help from Botspot.<br />
ARM32/ARM64 - 85,477 Users!!
```
A modded version of Minecraft: Pi Edition with things like survival mode, multiplayer support, and more!

To open the game: Menu > Games > Minecraft Pi (Modded)

Need help? Consider asking on MCPI Modded's Discord server instead: https://discord.gg/3wXu3xtr

Controls:
WASD to move
Mouse to look around
F1 key to hide HUD
F5 to switch to 3rd person view

Notes:
To make a crafting table, press "E" and then go to the Craft menu in the upper left-hand corner. Click on what you want to craft, then click the big button with all of the stuff needed to craft the item to craft it.
Mouse scroll doesn't exist, you need to use your mouse to drag stuff like the crafting menu.

To run: Menu -> Games -> Minecraft Pi (Modded)
To run in a terminal: ~/.local/bin/com.thebrokenrail.MCPIReborn.AppImage
```

### <img src="/img/app-icons/Pac-Man/icon-64.png" height=32> ***[Pac-Man](https://github.com/Botspot/pi-apps/tree/master/apps/Pac-Man)***
https://github.com/ebuc99/pacman - Pac-Man source code from ebuc99 on github https://github.com/ebuc99/pacman<br />
ARM32/ARM64 - 33,202 Users!!
```
Pac-Man clone in SDL2 and C/C++
To run: Menu -> Games -> Pacman (SDL)
To run in a terminal: pacman_sdl
```

### <img src="/img/app-icons/PPSSPP (PSP emulator)/icon-64.png" height=32> ***[PPSSPP (PSP emulator)](https://github.com/Botspot/pi-apps/tree/master/apps/PPSSPP%20(PSP%20emulator))***
http://ppsspp.org - theofficialgman<br />
ARM32/ARM64 - 27,108 Users!!
```
A PSP emulator that can run PSP games in full HD and can upscale textures also.

To run: Menu > Games > PPSSPPSDL
To run in a terminal: PPSSPPSDL
```

### <img src="/img/app-icons/Project OutFox/icon-64.png" height=32> ***[Project OutFox](https://github.com/Botspot/pi-apps/tree/master/apps/Project%20OutFox)***
https://projectoutfox.com/ - Stepmania contributors: https://github.com/stepmania/stepmania/graphs/contributors
Project OutFox contributors: https://projectoutfox.com/about<br />
ARM32/ARM64 - 2,060 Users!
```
Project OutFox is a free BUT CLOSED SOURCE, cross-platform rhythm game. It is a fork of the OPEN SOURCE game, StepMania. It supports common key-based rhythm game formats (including 4-panel and 5-panel dance games among others), as well as keyboard and dance pad controllers.
It is customizable with user-made add-ons such as themes, and provides an integrated editor for creating your own simfiles.

Project OutFox only comes with a couple of songs, so you are expected to add your own content! There are multiple websites out there for hosting songpacks, here is one of them: https://search.stepmaniaonline.net/
There are also official Project OutFox packs here: https://projectoutfox.com/outfox-serenity

To run: Menu -> Games -> Project OutFox
To run in a terminal: ~/ProjectOutFox/*/OutFox

How to customize Project OutFox (adding songpacks, theming, etc):
https://outfox.wiki/user-guide/config/folders/

Your User Data folder is where you place custom content (like songpacks):
~/.project-outfox
```

### <img src="/img/app-icons/PyChess/icon-64.png" height=32> ***[PyChess](https://github.com/Botspot/pi-apps/tree/master/apps/PyChess)***
http://www.pychess.org/ - Rak1ta
Crilum<br />
ARM32/ARM64 - 13,050 Users!!
```
PyChess is a chess client for playing and analyzing chess games. It is intended to be usable both for those totally new to chess as well as advanced users who want to use a computer to further enhance their play.
When you get sick of playing computer players you can login to FICS (the Free Internet Chess Server) and play against people all over the world. PyChess has a built-in Timeseal client, so you won't lose clock time during a game due to lag. PyChess also has pre-move support, which means you can make (or start making) a move before your opponent has made their move.
PyChess has many other features including: - CECP and UCI chess engine support with customizable engine configurations - Polyglot opening book support - Hint and Spy move arrows.

To run: Menu -> Accessories -> pychess
To run in terminal: pychess
```

### <img src="/img/app-icons/Ruffle/icon-64.png" height=32> ***[Ruffle](https://github.com/Botspot/pi-apps/tree/master/apps/Ruffle)***
https://ruffle.rs<br />
ARM32/ARM64
```
Ruffle is a open source Adobe Flash Player emulator aimed at having the best compatibility as the official Adobe Flash Player (which is proprietary, EOL and has many unpatched security vulnerabilities)

Ruffle is a constant work in progress, so except a lot of nigthly updates and bugs/broken features until a stable release in the future.

This will compile the latest branch from source.

Raspberry Pi specific note: Ruffle defaults to the Vulkan rendering backend, which causes issues like graphical issues and break certain Flash content on the Pi's GPU. To solve this, switch to the OpenGL rendering backend which is more stable on the Pi's GPU.

To switch rendering backends:
Menu --> Preferences --> Graphics Backend (Default --> OpenGL)
Then restart the app and you should be good to go.

To run: Menu -> Games -> Ruffle
To run in a terminal: ruffle
```

### <img src="/img/app-icons/Shattered Pixel Dungeon/icon-64.png" height=32> ***[Shattered Pixel Dungeon](https://github.com/Botspot/pi-apps/tree/master/apps/Shattered%20Pixel%20Dungeon)***
https://shatteredpixel.com/ - Evan Debenham for his work on Shattered Pixel Dungeon and keeping it Open Source
Watabou for the original Pixel Dungeon and making it Open Source<br />
ARM32/ARM64 - 9,496 Users!
```
Shattered Pixel Dungeon is a Roguelike Dungeon Crawler RPG with pixel art graphics.
Every game is a unique challenge, with four different playable characters, randomized levels and enemies, and hundreds of items to collect and use.
The game is simple to get into, but strategy is required if you want to win!

To run: Menu -> Games -> Shattered Pixel Dungeon
To run in a terminal: shattered-pixel-dungeon

Saves and configs are stored in: ~/.local/share/.shatteredpixel/shattered-pixel-dungeon
```

### <img src="/img/app-icons/Steam/icon-64.png" height=32> ***[Steam](https://github.com/Botspot/pi-apps/tree/master/apps/Steam)***
https://store.steampowered.com/about/download<br />
ARM64 ONLY - 60,634 Users!!
```
This emulates the Linux x86_64 version of Steam using Box86 and Box64.

In most cases, you WILL need to REBOOT before running Steam for the first time to prevent errors.
To run: Menu -> Games -> Steam
To run in a terminal: /usr/local/bin/steam
```

### <img src="/img/app-icons/Steam Link/icon-64.png" height=32> ***[Steam Link](https://github.com/Botspot/pi-apps/tree/master/apps/Steam%20Link)***
Botspot<br />
Package app - 22,278 Users!!
```
The Steam Link app brings desktop gaming to your Raspberry Pi. Just pair a controller to your device, connect to a computer running Steam on the same local network, and start playing your existing Steam games.
To run: Menu -> Games -> Steam Link
To run in a terminal: steamlink
```

### <img src="/img/app-icons/StepMania/icon-64.png" height=32> ***[StepMania](https://github.com/Botspot/pi-apps/tree/master/apps/StepMania)***
https://www.stepmania.com/ - Stepmania contributors: https://github.com/stepmania/stepmania/graphs/contributors<br />
ARM32/ARM64 - 2,273 Users!
```
StepMania is a free and open source, cross-platform rhythm game. It supports common key-based rhythm game formats (including 4-panel and 5-panel dance games among others), as well as keyboard and dance pad controllers.
It is customizable with user-made add-ons such as themes, and provides an integrated editor for creating your own simfiles.

Stepmania by default only comes with three songs, so you are expected to add your own content! There are multiple websites out there for hosting songpacks, here is one of them: https://search.stepmaniaonline.net/

To run: Menu -> Games -> Stepmania
To run in a terminal: /usr/local/stepmania-5.1/stepmania

How to customize stepmania (adding songpacks, theming, etc):
https://github.com/stepmania/stepmania/wiki/Customization

Your User Data folder is where you place custom content (like songpacks):
~/.stepmania-5.1
```

### <img src="/img/app-icons/Tetris CLI/icon-64.png" height=32> ***[Tetris CLI](https://github.com/Botspot/pi-apps/tree/master/apps/Tetris%20CLI)***
https://web.archive.org/web/20250801161441/https://github.com/k-vernooy/tetris - DEB packages hosted by ryanfortner<br />
ARM32/ARM64 - 19,167 Users!!
```
ASCII/CLI rendition of the Tetris game.

As one of the most recognizable and influential video game brands in the world, it’s no wonder why there are hundreds of millions of Tetris products being played, worn, and enjoyed by fans in their everyday lives. For over thirty-five years, the game and brand have truly transcended the barriers of culture and language, resulting in a fun and exciting playing experience for everyone, everywhere!

To run: Menu -> Games -> Tetris CLI
To run in a terminal: tetris-cli
```

### <img src="/img/app-icons/Unciv/icon-64.png" height=32> ***[Unciv](https://github.com/Botspot/pi-apps/tree/master/apps/Unciv)***
https://github.com/yairm210/Unciv - Added by Md. Touhidur Rahman
  Github: https://github.com/touhidurrr
  Website: https://touhidur.xyz

Temurin Installation Script by theofficialgman
  Github: https://github.com/theofficialgman

Enhanced Descriptions and Script Reviews by cycool29
  Github: https://github.com/cycool29

Tested by Botspot
  Github: https://github.com/Botspot<br />
ARM32/ARM64 - 8,004 Users!
```
An open-source, mod-friendly Android+Desktop remake of Civ V

A reimplementation of the most famous civilization-building game ever—fast,
small, no ads, free forever!

Build your civilization, research technologies, expand your cities and
defeat your foes!

To run: Menu -> Games -> Unciv
To run in a terminal: ~/Unciv/Unciv.sh
```

### <img src="/img/app-icons/WorldPainter/icon-64.png" height=32> ***[WorldPainter](https://github.com/Botspot/pi-apps/tree/master/apps/WorldPainter)***
https://www.worldpainter.net/ - Credits to Irtexo for creating the initial scripts.
Credits to the worldpainter creators : https://www.worldpainter.net/trac/wiki/Credits<br />
ARM32/ARM64 - 5,257 Users!
```
WorldPainter is an interactive map generator for Minecraft.
It allows you to "paint" landscapes using similar tools as a regular paint program.
Sculpt and mould the terrain, paint materials, trees, snow and ice, etc. onto it, and much more.

To run: Menu -> Games -> WorldPainter
To run in a terminal: /opt/worldpainter/worldpainter
```
## Internet

### <img src="/img/app-icons/Angry IP scanner/icon-64.png" height=32> ***[Angry IP scanner](https://github.com/Botspot/pi-apps/tree/master/apps/Angry%20IP%20scanner)***
https://angryip.org - @Itai-Nelken (GitHub)
@ryanfortner (GitHub)<br />
ARM64 ONLY - 42,175 Users!!
```
Scans local networks as well as Internet
IP Range, Random or file in any format.
Exports results into many formats,
Extensible with many data fetchers,
Provides command-line interface,
Free and open-source.

To run: Angry IP Scanner
To run in a terminal: ipscan

Warning, using this improperly may get you in a lot of trouble. Be sure you're within legal limits.
```

### <img src="/img/app-icons/AnyDesk/icon-64.png" height=32> ***[AnyDesk](https://github.com/Botspot/pi-apps/tree/master/apps/AnyDesk)***
https://anydesk.com/en/downloads/raspberry-pi - Botspot<br />
ARM64 ONLY - 11,694 Users!!
```
Remote desktop server and client software
AnyDesk is free for private use and offers flexible license models for organizations.

To run: Menu -> Internet -> AnyDesk
To run in a terminal: anydesk

NOTE: If your system uses Wayland, it cannot accept incoming connections. If you cannot connect to this machine with AnyDesk, either disable Wayland or switch to RustDesk which actually works and is more secure.
On Raspberry Pi OS, Wayland can be disabled by running "sudo raspi-config" in a terminal and navigating to Advanced Options, where Wayland/X11 can be toggled.
Again, RustDesk is recommended. It's open source and works better.
```

### <img src="/img/app-icons/Deskreen/icon-64.png" height=32> ***[Deskreen](https://github.com/Botspot/pi-apps/tree/master/apps/Deskreen)***
https://deskreen.com/ - Thanks to pavlobu and all contibuters for developing Deskreen.
Thanks to Crilum on GitHub for making the scripts.
Thanks to ryanfortner on GitHub for having and hosting the debs!<br />
ARM32/ARM64 - 5,303 Users!
```
Share your screen to any device on the local network that has a web browser.
This is not a remote desktop, but a simple tool for making other devices show what is on your screen. Client devices can only view your screen - they cannot move the mouse or interact with your computer at all. Useful for whenever you want your screen to appear somewhere else quickly, like a movie night, powerpoint presentation, or even a prank!

To run: Menu -> Programming -> Deskreen
To run in a terminal: deskreen

Does not work on Wayland, meaning it is fairly useless on Pi OS Bookworm unless you swiched to X11.
This is privacy-friendly and does not use cloud resources, but it is written in Electron and consumes a lot of CPU processing power when in use. It is not suitable for Pi models older than the Pi4.
```

### <img src="/img/app-icons/Ethernet Hotspot/icon-64.png" height=32> ***[Ethernet Hotspot](https://github.com/Botspot/pi-apps/tree/master/apps/Ethernet%20Hotspot)***
https://github.com/Botspot/ethernet-hotspot - Botspot<br />
ARM32/ARM64 - 1,203 Users
```
Share your WiFi connection with other devices, using an Ethernet cable
This is useful for when you only have one WiFi adapter, but you want multiple devices to use that one internet connection, without buying any additional hardware.
With this script, I'm using a Raspberry Pi's built-in ethernet port to share its internet connection to other downstream devices.

To connect multiple devices downstream, use an ethernet switch.

To run: Menu -> System Tools -> Ethernet Hotspot
To run in a terminal: sudo ethernet-hotspot
```

### <img src="/img/app-icons/Linux Wifi Hotspot/icon-64.png" height=32> ***[Linux Wifi Hotspot](https://github.com/Botspot/pi-apps/tree/master/apps/Linux%20Wifi%20Hotspot)***
https://github.com/lakinduakash/linux-wifi-hotspot - Thanks to:
 - @lakinduakash on GitHub (as well as all contributors) for creating this app
 - @Crilum on GitHub for adding this app to Pi-Apps<br />
ARM32/ARM64 - 14,889 Users!!
```
A feature-rich wifi hotspot creator for Linux which provides both GUI and command-line interface.

Run GUI from Menu: Menu -> System Tools -> Wifi Hotspot
Run GUI from Terminal: wihotspot
Run CLI from Terminal: create_ap

Features:
 - Share your wifi like in Windows - Use wifi and enable hotspot at the same time.
 - Share a wifi access point from any network interface
 - Share wifi via QR code
 - MAC filter
 - View connected devices
 - Includes both CLI and GUI.
 - Supports both 2.4GHz and 5GHz - You can be connected to a 5GHz network and have your hotspot on a 2.4GHz network.
 - Customise wifi channel, Change MAC address, etc.
 - Hide SSID
 - Customize gateway IP address
 - Enable IEEE 80211n, IEEE 80211ac modes

Note: Running Linux Wifi Hotspot from the Menu will turn on your Wifi, becuause trying to start a Hotspot with your Wifi off won't work.
```

### <img src="/img/app-icons/RiiTag-RPC/icon-64.png" height=32> ***[RiiTag-RPC](https://github.com/Botspot/pi-apps/tree/master/apps/RiiTag-RPC)***
https://github.com/RiiConnect24/RiiTag-RPC - RiiTag and RiiTag-RPC created by the team of RiiConnect24.
Script created by libewa.<br />
ARM64 ONLY - 316 Users
```
Show what games you're playing on your Wii and Wii U in Discord.
Make sure to sign up for the service at https://tag.rc24.xyz/

To run in a terminal: riitag-rpc
```

### <img src="/img/app-icons/RustDesk/icon-64.png" height=32> ***[RustDesk](https://github.com/Botspot/pi-apps/tree/master/apps/RustDesk)***
https://rustdesk.com/ - Botspot<br />
ARM32/ARM64 - 20,731 Users!!
```
Open-source secure remote desktop connection software, better than AnyDesk or TeamViewer
RustDesk seems like the best choice and is one of the few that actually works well on Raspberry Pi. (Especially with Wayland)
This will install the server and viewer. You can connect to other RustDesk-enabled computers, or connect to this system from elsewhere. Connections can be made between two devices with access to the Internet, with no need for port forwarding or other changes to the network configuration. 
They even have a viewer online, in addition to phone and PC apps. You can use any device as a controlling viewer by going to to https://rustdesk.com/web

To run: Menu -> Internet -> RustDesk
To run in a terminal: rustdesk
The background service should start automatically on boot. To run it in a terminal: /usr/bin/rustdesk --service

Note: for faster speeds and higher security, consider setting up your own RustDesk self-hosted server.
```

### <img src="/img/app-icons/SpeedTest-CLI/icon-64.png" height=32> ***[SpeedTest-CLI](https://github.com/Botspot/pi-apps/tree/master/apps/SpeedTest-CLI)***
https://www.speedtest.net/<br />
ARM32/ARM64 - 34,572 Users!!
```
Test your internet speed from a terminal!
Are you familiar with speedtest.net? This tool is created by the same team.
This version is much newer than the speedtest-cli package available in the repositories.

To run: Menu -> Internet -> Run Speedtest
To run in a terminal: speedtest
```

### <img src="/img/app-icons/TeamViewer/icon-64.png" height=32> ***[TeamViewer](https://github.com/Botspot/pi-apps/tree/master/apps/TeamViewer)***
https://github.com/Benmac83/Teamviewer-installer-for-pi - Benmac83 on the Botspot discord server, GYKGamer on GitHub for the heads up on the client/host preview, and theofficialgman for the scripts<br />
ARM32/ARM64 - 18,087 Users!!
```
Remote desktop server and client software.

To run: Menu -> Internet -> TeamViewer
To run in terminal: teamviewer

NOTE: If your system uses Wayland, it cannot accept incoming connections. If you cannot connect to this machine with Teamviewer, either disable Wayland or switch to RustDesk which actually works and is more secure.
On Raspberry Pi OS, Wayland can be disabled by running "sudo raspi-config" in a terminal and navigating to Advanced Options, where Wayland/X11 can be toggled.
Again, RustDesk is recommended. It's open source and works better.
```

### <img src="/img/app-icons/Web Apps/icon-64.png" height=32> ***[Web Apps](https://github.com/Botspot/pi-apps/tree/master/apps/Web%20Apps)***
https://github.com/linuxmint/webapp-manager - linuxmint for maintaining the application
theofficialgman for packaging it for pi-apps<br />
ARM32/ARM64 - 18,397 Users!!
```
Run websites as if they were apps.
This is Linux Mint's official Web Apps program. Using it, you can run any website as a standalone app.

If there are multiple browsers installed on the system, Web Apps will let you choose which one to use. It also lets you select an icon, menu category, and text label. When finished, a new button will appear in the main menu.

To run: Menu -> Internet -> Web Apps
To run in a terminal: webapp-manager
```
## Internet/Browsers

### <img src="/img/app-icons/Better Chromium/icon-64.png" height=32> ***[Better Chromium](https://github.com/Botspot/pi-apps/tree/master/apps/Better%20Chromium)***
Botspot<br />
ARM32/ARM64 - 56,802 Users!!
```
Make the most of your browser.
This is a collection of improvements for various aspects of Chromium.
A window will appear with options. Feel free to pick and choose what you want, and uninstall this app to revert all changes.
Be sure to close Chromium and re-launch it for the changes to take effect.

This script supports Chromium installed as an apt package, as a flatpak, or as a snap package.

Features:
- Dark mode for user interface
- Dark mode for all websites
- Change UI scale (make everything larger)
- Disable annoying keyring password prompt (stores saved passwords in plaintext the same way Pi OS Bookworm does)
- Google Chrome Sync (PLEASE read instructions below)
- Widevine DRM support (for protected media like Netflix or Spotify)
- Performance Improvements (Faster loading and scrolling)
- Reduce writes to the SD card (Uses RAM for cache)

With the exception of Widevine, this script simply adds files to the /etc/chromium.d folder, most of which will add command-line flags to Chromium as it launches. Feel free to inspect the script to see how each of these features works.

Note: To enable Google Chrome Sync, first enable it here, then go to chrome://settings/syncSetup, enable "Allow Chromium sign-in", relaunch the browser, then you can login to Google and synchronize bookmarks, history, passwords, etc.
```

### <img src="/img/app-icons/Brave/icon-64.png" height=32> ***[Brave](https://github.com/Botspot/pi-apps/tree/master/apps/Brave)***
https://brave.com/ - brave browser developers and google<br />
ARM64 ONLY - 29,799 Users!!
```
The new Brave browser blocks ads and trackers that slow you down and invade your privacy.
Discover a new way of thinking about how the web can work.
3x faster than Chrome. Better protection from Google and Big Tech.

To run: Menu -> Internet -> Brave Web Browser
To run in a terminal: brave-browser-stable
```

### <img src="/img/app-icons/Browsh/icon-64.png" height=32> ***[Browsh](https://github.com/Botspot/pi-apps/tree/master/apps/Browsh)***
https://www.brow.sh/<br />
ARM32/ARM64 - 5,161 Users!
```
The modern text-based terminal browser.
Browsh is a modern text-based browser for the terminal. It renders anything that a modern browser can; HTML5, CSS3, JS, video and even WebGL. Its main purpose is to be run on a remote server and accessed via SSH/Mosh or the in-browser HTML service in order to significantly reduce bandwidth and thus both increase browsing speeds and decrease bandwidth costs.

To run: Menu -> Internet -> Browsh
To run in a terminal: browsh

NOTE: This will also install firefox-esr
```

### <img src="/img/app-icons/Chrome/icon-64.png" height=32> ***[Chrome](https://github.com/Botspot/pi-apps/tree/master/apps/Chrome)***
https://www.google.com/chrome - Botspot<br />
ARM64 ONLY - 3,897 Users!
```
Google Chrome browser - stable, beta, unstable, canary versions
This is Google's official Chrome ARM Linux build. Our installer will offer the stable version, but you can also click the checkbox to install Beta, Unstable, and Canary versions if you prefer to run the latest version.

Updates are not handled by Pi-Apps, but through normal apt package updates.

Note: for privacy reasons, we recommend most users continue using Chromium builds. The Chromium build from Pi OS is open source and has minor performance tweaks and better default privacy settings. It also supports Widevine video playback and Google account sync, if you use the Better Chromium app from Pi-Apps.
If you are not on Pi OS and want the Pi OS version of Chromium, go visit the Downgrade Chromium app on Pi-Apps.
```

### <img src="/img/app-icons/Chromium/icon-64.png" height=32> ***[Chromium](https://github.com/Botspot/pi-apps/tree/master/apps/Chromium)***
https://www.chromium.org/Home/ - Botspot<br />
Package app - 783,681 Users!!
```
Open-source version of Google Chrome.
If you are using Raspberry Pi OS, this browser has been optimized by the Raspberry Pi Foundation to include hardware acceleration and other various performance improvements.

To install an older version of Chromium, see the Downgrade Chromium app.
To improve Chromium with features such as Google sync, dark mode, performance improvements, DRM (Widevine) support, and reducing SD card writes, see the Better Chromium app.

To run: Menu -> Internet -> Chromium Web Browser
To run in a terminal: chromium-browser
```

### <img src="/img/app-icons/Downgrade Chromium/icon-64.png" height=32> ***[Downgrade Chromium](https://github.com/Botspot/pi-apps/tree/master/apps/Downgrade%20Chromium)***
https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=308303<br />
ARM32/ARM64 - 6,980 Users!
```
Change Chromium versions easily.
This tool makes it easy to try out older versions of Chromium from Raspberry Pi OS.
The oldest version available on a 32-bit OS is chromium v65; on a 64-bit OS, it's chromium v92.

Looking for the last version that supports Manifest V2 Chrome Extensions? Choose version 139.

Uninstall this app to go back to the latest Chromium version available.
Beware that downgrading Chromium versions can mess up your config folder. To be safe, this app makes a backup of Chromium's config folder. When uninstalling, you will have the opportunity to restore the backup config folder.
Using older browser versions can be a security risk, proceed with caution.

All deb files are downloaded from https://archive.raspberrypi.org/debian/pool/main/c/chromium-browser
```

### <img src="/img/app-icons/Epiphany/icon-64.png" height=32> ***[Epiphany](https://github.com/Botspot/pi-apps/tree/master/apps/Epiphany)***
https://apps.gnome.org/Epiphany/ - open-sorcerrer64<br />
Package app - 13,964 Users!!
```
Epiphany is a lightweight web browser based on the WebKit rendering engine. It is also known as GNOME Web.

Epiphany is the default web browser for GNOME desktop and elementary OS. Epiphany was the default web browser for Raspberry Pi OS (then, Raspbian) until 28th Sep 2016, when ditched for chromium. 

To run: Menu -> Internet -> Epiphany Web Browser
To run in a terminal: epiphany-browser
```

### <img src="/img/app-icons/Firefox Rapid Release/icon-64.png" height=32> ***[Firefox Rapid Release](https://github.com/Botspot/pi-apps/tree/master/apps/Firefox%20Rapid%20Release)***
https://firefox.com - Mozilla Foundation.<br />
ARM32/ARM64 - 41,266 Users!!
```
Latest stable Mozilla Firefox version available. (Downloaded from Mozilla Team Official PPA)
Mozilla Firefox, is a free and open-source web browser developed by the Mozilla Foundation.

To run: Menu -> Internet -> Firefox Web Browser
To run in terminal: firefox
```

### <img src="/img/app-icons/Floorp/icon-64.png" height=32> ***[Floorp](https://github.com/Botspot/pi-apps/tree/master/apps/Floorp)***
https://floorp.app/en/ - Botspot<br />
ARM64 ONLY - 1,281 Users
```
Based on Firefox, includes extra privacy features and customization.
This approaches Vivaldi-level customization, but it's a fork of Firefox instead of Chromium. It has dynamic New Tab backgrounds like Brave does, with a right sidebar like Microsoft Edge. Includes support for multiple workspaces and includes anti-tracking by default.
This version from Pi-Apps will add some extensions: uBlock Origin, h264ify, and UANaughtyList - the same extensions included with the PiOS Bullseye Firefox build.

To run: Menu -> Internet -> Floorp
To run in a terminal: floorp
```

### <img src="/img/app-icons/Flow/icon-64.png" height=32> ***[Flow](https://github.com/Botspot/pi-apps/tree/master/apps/Flow)***
https://www.ekioh.com/flow-browser/ - Botspot<br />
ARM32/ARM64 - 4,234 Users!
```
High-performance browser built from the ground up without relying on Chromium.
This is a closed source web browser specifically designed for running on the Raspberry Pi platform. It makes extensive usage of the GPU, and it outperforms many faster computers on the same benchmark.

This is a preview version, and you are bound to find places where it does not work well. Javascript support is still buggy, and other features are missing. But when Flow Browser works, the result is impressive.

To run: Menu -> Internet -> Flow Browser
To run in a terminal: flow
```

### <img src="/img/app-icons/LibreWolf/icon-64.png" height=32> ***[LibreWolf](https://github.com/Botspot/pi-apps/tree/master/apps/LibreWolf)***
https://librewolf.net/ - Botspot<br />
ARM64 ONLY - 6,174 Users!
```
A custom version of Firefox, focused on privacy, security and freedom.

Note: This is not the LibreWolf arm64 appimage. Installing from here will install LibreWolf to your system as a native app with best performance.

To run: Menu -> Internet -> LibreWolf
To run in a terminal: /opt/librewolf/librewolf
```

### <img src="/img/app-icons/Min/icon-64.png" height=32> ***[Min](https://github.com/Botspot/pi-apps/tree/master/apps/Min)***
https://minbrowser.org/ - @ryanfortner (GitHub)<br />
ARM32/ARM64 - 7,259 Users!
```
A fast, minimal browser that protects your privacy.

To run: Menu -> Internet -> Min
To run in terminal: min
```

### <img src="/img/app-icons/Mullvad/icon-64.png" height=32> ***[Mullvad](https://github.com/Botspot/pi-apps/tree/master/apps/Mullvad)***
https://sourceforge.net/projects/tor-browser-ports/files/<br />
ARM32/ARM64 - 3,561 Users!
```
Mullvad Browser is security-minded browser meant for use with a VPN.
Default settings will block trackers, browser fingerprinting, ads, insecure HTTP connections, and more.

Mullvad Browser is a fork of the Tor browser, and includes uBlock Origin and the Mullvad extensions preinstalled.

To run: Menu -> Internet -> Mullvad Browser
To run in a terminal: ~/mullvad-browser/Browser/start-mullvad-browser
```

### <img src="/img/app-icons/Puffin/icon-64.png" height=32> ***[Puffin](https://github.com/Botspot/pi-apps/tree/master/apps/Puffin)***
https://www.puffin.com/secure-browser - Botspot added this app to Pi-Apps.<br />
ARM64 ONLY - 18,264 Users!!
```
Speeds up web browsing thanks to cloud servers.
This web browser uses cloud servers to load websites for you, instead of making your system do it all. Result: a claimed 1600% browsing speed increase.
Please note that Puffin is a pretty bad browser now, and uses such an old Google Chrome that it fails to load many common websites correctly. Additionally, Puffin's cloud servers can probably see everything you are looking at, so try to avoid giving it any sensitive data.
Puffin is probably best used sparingly only on systems with low RAM, such as the Pi Zero 2 or Pi 3. It can also be useful for reaching websites forbidden by your local network, since browsing traffic is handled on Puffin's servers.

Also don't be surprised if we at Pi-Apps decide to remove Puffin in the future. But for now it still works on 64-bit ARM systems at least. (32-bit support broke in late 2024)

To run: Menu -> Internet -> Puffin Internet Terminal (Demo)
To run in a terminal: puffin-internet-terminal-demo
```

### <img src="/img/app-icons/Tor/icon-64.png" height=32> ***[Tor](https://github.com/Botspot/pi-apps/tree/master/apps/Tor)***
https://www.torproject.org/ - Tor Browser is developed by The Tor Project, Inc.
https://www.torproject.org/about/people/

Tor Browser ARM64 Nightly was put to Pi-Apps by oovlad
https://github.com/ooovlad<br />
ARM32/ARM64 - 56,441 Users!!
```
The Tor Browser is a free web browser built on Firefox that helps you surf the web anonymously by routing your connection through a secure, global network of volunteer servers known as Tor network. Your data is encrypted, and your IP address is hidden by onion routing, protecting you from trackers, advertisers, and prying eyes. With built-in features like tracker blocking and script protection, Tor Browser ensures a safer online experience. Perfect for private browsing, accessing restricted sites, or exploring the web without leaving a trace.

Native aarch64 builds are coming! This is an official nightly aarch64 Linux build.
Note: if you use armhf system (32-bit OS), it will install older (2024-02-12) stable community build (updates for armhf are abandoned by mainainer). Aarch64 nightly version for 64-bit OS is updated in pi-apps every 5 days.

WARNING! This is a build that is currently in development. It is mainly for testing purposes, you should expect bugs. However, this is the only up-to-date Tor Browser package that is available for arm64 at this moment. Once a stable version is released, it will replace the nightly build in one of the next app updates.

To run: Menu -> Internet -> Tor Browser Nightly
To run from terminal: `~/.local/share/tor-browser/start-tor-browser.desktop`

To remove user-data after uninstall use `rm -rf ~/.local/share/tor-browser`
```

### <img src="/img/app-icons/Vivaldi/icon-64.png" height=32> ***[Vivaldi](https://github.com/Botspot/pi-apps/tree/master/apps/Vivaldi)***
https://vivaldi.com - Big thanks to chunky-milk for app idea and install script:
https://github.com/chunky-milk/pi-bashscripts-files/tree/main/vivaldi

Icon, description, and everything else required by pi-apps by Itai-Nelken<br />
ARM32/ARM64 - 15,716 Users!!
```
Fast, private browser with unique features.
Official Vivaldi browser for ARM Linux.

To run: Menu -> Internet -> Vivaldi
To run in a terminal: vivaldi-stable
```

### <img src="/img/app-icons/Zen/icon-64.png" height=32> ***[Zen](https://github.com/Botspot/pi-apps/tree/master/apps/Zen)***
https://zen-browser.app/ - Botspot<br />
ARM64 ONLY - 2,648 Users!
```
Privacy-focused browser based on Firefox
Zen Browser has side tabs by default and is very customizeable if you know a bit of CSS, or are willing to find someone else's mod files. It is said to run fast, and is competely open-source and takes design elements from Arc Browser.

To run: Menu -> Internet -> Zen Browser
To run in a terminal: zen-browser
```
## Internet/Communication

### <img src="/img/app-icons/Caprine/icon-64.png" height=32> ***[Caprine](https://github.com/Botspot/pi-apps/tree/master/apps/Caprine)***
https://github.com/sindresorhus/caprine<br />
ARM32/ARM64 - 6,015 Users!
```
Caprine is an unofficial and privacy focused Facebook Messenger app with many useful features. 
Built with Electron, Caprine features a Dark mode, keyboard shortcuts, ability to toggle last seen/typing indicators, work chat support, code blocks, custom text size, and an interface that adapts to resizing windows.

Caprine is a third-party app and is not affiliated with Facebook. 

To run: Menu -> Internet -> Caprine
To run in a terminal: /opt/Caprine/caprine
```

### <img src="/img/app-icons/Legcord/icon-64.png" height=32> ***[Legcord](https://github.com/Botspot/pi-apps/tree/master/apps/Legcord)***
https://legcord.app/ - @ryanfortner (GitHub)<br />
ARM32/ARM64 - 7,251 Users!
```
Legcord is a custom client designed to enhance your Discord experience while keeping everything lightweight.
It has all features you would expect from the official Discord desktop client, in addition to various ways to improve the experience.

This was formerly named ArmCord until the ARM company threatened a lawsuit. Legcord it is!

To run: Menu -> Internet -> Legcord
To run in a terminal: legcord
```

### <img src="/img/app-icons/Microsoft Teams/icon-64.png" height=32> ***[Microsoft Teams](https://github.com/Botspot/pi-apps/tree/master/apps/Microsoft%20Teams)***
https://github.com/IsmaelMartinez/teams-for-linux - @IsmaelMartinez on GitHub for the creation of the app.<br />
ARM32/ARM64 - 11,990 Users!!
```
Microsoft Teams is a proprietary business communication platform developed by Microsoft, as part of the Microsoft 365 family of products. 
Teams primarily competes with the similar service Slack, offering workspace chat and videoconferencing, file storage, and application integration. 

To run: Menu -> Internet -> Teams
To run in a terminal: /opt/teams-for-linux/run-teams.sh

Build with nativefier. 
```

### <img src="/img/app-icons/Signal/icon-64.png" height=32> ***[Signal](https://github.com/Botspot/pi-apps/tree/master/apps/Signal)***
https://www.signal.org - Botspot<br />
ARM64 ONLY - 5,982 Users!
```
Secure messaging client (phone number required)
Supports text chats, voice calls, and video calls. Signal cannot view the contents of your chats, and when governments demand all data about a particular user, all Signal can provide them with is the sign-up date and the last login date. Impressive.

This is an unofficial build of Signal Desktop for ARM64, hosted on this repo: https://github.com/dennisameling/Signal-Desktop
If you wish to compile it yourself then good luck. Let us know if you figure it out.

To run: Menu -> Internet -> Signal
To run in a terminal: "/opt/Signal Unofficial/signal-desktop-unofficial" --no-sandbox

For new users: you first need to install Signal on a smartphone to set up your account. Then run Signal Desktop and it will show a QR code. Scan the QR code with the phone to authenticate Signal Desktop.
Important note: all messages sent and received BEFORE authorizing Signal Desktop will never appear in the message history on Signal Desktop. So if you want to use Signal Desktop, try to set it up sooner rather than later. To migrate to a new Linux OS and keep your message history, copy your "$HOME/.config/Signal Unofficial" folder to the new system.
```

### <img src="/img/app-icons/Telegram/icon-64.png" height=32> ***[Telegram](https://github.com/Botspot/pi-apps/tree/master/apps/Telegram)***
https://desktop.telegram.org/<br />
ARM64 ONLY - 18,511 Users!!
```
Telegram is a free and open source, cross-platform, cloud-based instant messaging software. This service also provides end-to-end encrypted video calling, VoIP, file sharing and several other features. 

To run: Menu -> Internet -> Telegram Desktop
To run from terminal: flatpak run org.telegram.desktop
```

### <img src="/img/app-icons/Thunderbird/icon-64.png" height=32> ***[Thunderbird](https://github.com/Botspot/pi-apps/tree/master/apps/Thunderbird)***
https://www.thunderbird.net/ - Botspot<br />
Package app - 80,743 Users!!
```
Email client with many features like a tabbed interface, smart spam filter, address book, search and filter tools, encryption, and numerous add-ons.
To run: Menu -> Internet -> Thunderbird
To run in a terminal: thunderbird
```

### <img src="/img/app-icons/Webcord/icon-64.png" height=32> ***[Webcord](https://github.com/Botspot/pi-apps/tree/master/apps/Webcord)***
https://github.com/SpacingBat3/WebCord/ - Discord app by SpacingBat3<br />
ARM32/ARM64 - 52,215 Users!!
```
Fast Discord client for ARM that mimics the official Discord client.
The app runs independent to chromium and can be hidden to the system tray unlike other solutions out there.
To run: Menu -> Internet -> WebCord.
To run in a terminal: webcord
This client is not officially provided or supported by Discord and technically violates ToS, use at your own risk
Made by SpacingBat3 on Github with care :)
```

### <img src="/img/app-icons/Wechat/icon-64.png" height=32> ***[Wechat](https://github.com/Botspot/pi-apps/tree/master/apps/Wechat)***
https://www.wechat.com/en/ - Install script written by RaspberryPiNews on YT
With help from chills340 on Discord
Script edits made by Botspot. Botspot was unable to login and test everything though.<br />
ARM32 ONLY - 652 Users
```
WeChat is a Chinese multi-purpose instant messaging, social media and mobile payment app developed by Tencent. 

It was first released in 2011, it became the world's largest standalone mobile app in 2018, with over 1 billion monthly active users.
WeChat provides text messaging, hold-to-talk voice messaging, broadcast (one-to-many) messaging, video conferencing, video games, sharing of photographs and videos and location sharing.

WeChat Desktop App:
- Run with box86 and wine
- Smooth performance
- Everything from gifs to emojis to images all work

To run: Menu -> Internet -> WeChat
to run in a terminal: WINEPREFIX=$HOME/.config/wechat-prefix wine "$HOME/.config/wechat-prefix/drive_c/Program Files/Tencent/WeChat/WeChat.exe"
```

### <img src="/img/app-icons/WhatsApp/icon-64.png" height=32> ***[WhatsApp](https://github.com/Botspot/pi-apps/tree/master/apps/WhatsApp)***
https://web.whatsapp.com/ - theofficialgman<br />
ARM32/ARM64 - 27,007 Users!!
```
Whatsapp Web webapp

A simple Whatsapp Web chromium webapp.

To run: Menu -> Internet -> WhatsApp
```

### <img src="/img/app-icons/Zoom/icon-64.png" height=32> ***[Zoom](https://github.com/Botspot/pi-apps/tree/master/apps/Zoom)***
https://github.com/Botspot/pi-apps/issues/188<br />
ARM32/ARM64 - 28,043 Users!!
```
Zoom video calls on the Raspberry Pi.
This is the full desktop app, so you can use virtual backgrounds and Gallery View!
This works by running the x86 Zoom Linux app inside the box86/box64 emulator.
Performance is good enough on the Pi4. Turning off HD video in Zoom's settings is recommended.

To run: Menu -> Internet -> Zoom
To run in a terminal: /opt/zoom/ZoomLauncher
```

### <img src="/img/app-icons/Zoom PWA/icon-64.png" height=32> ***[Zoom PWA](https://github.com/Botspot/pi-apps/tree/master/apps/Zoom%20PWA)***
theofficialgman<br />
ARM32/ARM64 - 4,702 Users!
```
Progressive Web App for Zoom
This is chromium-browser running Zoom. Performance is much better that emulated x86/x86_64 Zoom in almost all cases.
Both versions can be installed at the same time and will not interfere with each another.

To run: Menu -> Internet -> Zoom PWA
To run in a terminal: zoom-pwa
```
## Internet/Download & Upload

### <img src="/img/app-icons/CloudBuddy/icon-64.png" height=32> ***[CloudBuddy](https://github.com/Botspot/pi-apps/tree/master/apps/CloudBuddy)***
https://github.com/Botspot/cloudbuddy - Botspot made, Botspot added.<br />
ARM32/ARM64 - 13,536 Users!!
```
CloudBuddy is the ultimate wizard for cloud storage. Google Drive, Onedrive, Dropbox, and many more.
Botspot made this gui frontend for the popular rclone tool to connect to your cloud drives, download from them, upload to them, mount them to your file manager, and more. In addition, CloudBuddy features an interactive file browser to easily generate shareable links and to perform various server-side operations.

To run: Menu -> Internet -> CloudBuddy
To run in terminal: ~/cloudbuddy/main.sh
```

### <img src="/img/app-icons/Deluge/icon-64.png" height=32> ***[Deluge](https://github.com/Botspot/pi-apps/tree/master/apps/Deluge)***
https://www.deluge-torrent.org - Botspot<br />
Package app - 15,737 Users!!
```
Lightweight BitTorrent client
Use this to download torrent files from the Internet. For example, you can download a Torrent version of Raspberry Pi OS.

To run: Menu -> Internet -> Deluge
To run in a terminal: deluge-gtk

Also see the Transmission app.
Note: Torrents can contain illegal material, like pirated movies or cracked games. You use Deluge at your own risk.
```

### <img src="/img/app-icons/Filezilla/icon-64.png" height=32> ***[Filezilla](https://github.com/Botspot/pi-apps/tree/master/apps/Filezilla)***
https://filezilla-project.org/ - Botspot<br />
Package app - 40,680 Users!!
```
Download and upload files via FTP, FTPS, and HTTP
This all allows you to connect to file-sharing servers on your home network or on the world wide web.
To run: Menu -> Internet -> Filezilla
To run in terminal: filezilla
Note: For more cloud-storage, see the CloudBuddy app.
```

### <img src="/img/app-icons/Https File Server/icon-64.png" height=32> ***[Https File Server](https://github.com/Botspot/pi-apps/tree/master/apps/Https%20File%20Server)***
https://github.com/rejetto/hfs - Botspot<br />
ARM32/ARM64 - 2,912 Users!
```
Simple file-sharing webserver. Other computers on your local network can connect to your computer from the web browser and download files you share.
Or, you can enable port forwarding on your router so that anyone on the Internet can download your files.

To run: Menu -> Applications -> HTTPS File Server
To run in a terminal: npm exec --yes hfs@latest
```

### <img src="/img/app-icons/HTTrack Website Copier/icon-64.png" height=32> ***[HTTrack Website Copier](https://github.com/Botspot/pi-apps/tree/master/apps/HTTrack%20Website%20Copier)***
https://httrack.com - Thanks to:
 - Xavier Roche and all contributors for creating HTTrack!
 - Thanks to Crilum on GitHub for adding HTTrack to Pi-Apps!<br />
Package app - 6,728 Users!
```
HTTrack is a free and easy-to-use offline browser utility.

It allows you to download a World Wide Web site from the Internet to a local directory, building recursively all directories, getting HTML, images, and other files from the server to your computer. HTTrack arranges the original site's relative link-structure. Simply open a page of the "mirrored" website in your browser, and you can browse the site from link to link, as if you were viewing it online. HTTrack can also update an existing mirrored site, and resume interrupted downloads. HTTrack is fully configurable, and has an integrated help system. 

This will also install WebHTTrack, which is a graphical version of HTTrack that uses a locally served website as a GUI.

To run HTTrack:
Run from Terminal: httrack

To run WebHTTrack (graphical version of HTTrack):
Run from Terminal: webhttrack
Run from Menu: Menu -> Internet -> WebHTTrack Website Copier
```

### <img src="/img/app-icons/OnionShare/icon-64.png" height=32> ***[OnionShare](https://github.com/Botspot/pi-apps/tree/master/apps/OnionShare)***
https://onionshare.org/ - Botspot<br />
ARM64 ONLY - 1,469 Users
```
Securely and anonymously share files, host websites, and chat with friends using the Tor network.
Two people anywhere in the world with OnionShare can communicate peer-to-peer completely privately.

Read their Security Design document here: https://docs.onionshare.org/2.6.2/en/security.html which explains what attack vectors are protected against, and what precautions are necessary to keep total anonymity.

This installs OnionShare from flatpak.
To run: Menu -> Internet -> OnionShare
To run in a terminal: /usr/bin/flatpak run --command=onionshare org.onionshare.OnionShare
```

### <img src="/img/app-icons/Persepolis Download Manager/icon-64.png" height=32> ***[Persepolis Download Manager](https://github.com/Botspot/pi-apps/tree/master/apps/Persepolis%20Download%20Manager)***
https://persepolisdm.github.io/<br />
ARM32/ARM64 - 2,721 Users!
```
Persepolis is a Download Manager and a GUI For aria2. 

It's written in Python. Persepolis is a Sample of Free and open source software. It's developed For GNU/Linux Distributions, BSDs, macOS and Microsoft Windows. 

To run: Menu -> Internet -> Persepolis Download Manager
To run in a terminal: persepolis
```

### <img src="/img/app-icons/qBittorrent/icon-64.png" height=32> ***[qBittorrent](https://github.com/Botspot/pi-apps/tree/master/apps/qBittorrent)***
https://www.qbittorrent.org - Original qBittorrent authors at https://www.qbittorrent.org

Pi-Apps submitter: petesimon@yahoo.com https://github.com/petesimon<br />
Package app - 5,004 Users!
```
Open-source software alternative to µTorrent.

To run: Menu -> Internet -> qBittorrent
To run in a terminal: qbittorrent

This app is a bittorrent downloading and uploading application simiar to uTorrent, Transmission and Deluge.
- Polished µTorrent-like User Interface
- No Ads
- Well-integrated and extensible Search Engine
- Simultaneous search in many Torrent search sites
- Category-specific search requests (e.g. Books, Music, Software)
- RSS feed support with advanced download filters (incl. regex)
- Many Bittorrent extensions supported:
  - Magnet links
  - Distributed hash table (DHT), peer exchange protocol (PEX), local peer discovery (LSD)
  - Private torrents
  - Encrypted connections
  - and many more...
- Remote control through Web user interface, written with AJAX
- Nearly identical to the regular GUI
- Sequential downloading (Download in order)
- Advanced control over torrents, trackers and peers
- Torrents queueing and prioritizing
- Torrent content selection and prioritizing
- Bandwidth scheduler
- Torrent creation tool
- IP Filtering (eMule & PeerGuardian format compatible)
- IPv6 compliant
- UPnP / NAT-PMP port forwarding support
```

### <img src="/img/app-icons/Snapdrop/icon-64.png" height=32> ***[Snapdrop](https://github.com/Botspot/pi-apps/tree/master/apps/Snapdrop)***
https://snapdrop.net/ - theofficialgman<br />
ARM32/ARM64 - 12,484 Users!!
```
Share files with nearby devices on the local network. Inspired by Apple's Airdrop.
To run: Menu -> Internet -> Snapdrop
To use: Open a web browser on the other computer/smartphone and go to snapdrop.net
Now drag and drop files to the website, and the other device will see the files and download them.
```

### <img src="/img/app-icons/Transmission/icon-64.png" height=32> ***[Transmission](https://github.com/Botspot/pi-apps/tree/master/apps/Transmission)***
https://transmissionbt.com - Botspot<br />
Package app - 94,658 Users!!
```
Lightweight BitTorrent client
Use this to download torrent files from the Internet. For example, you can download a Torrent version of Raspberry Pi OS.

To run: Menu -> Internet -> Transmission
To run in a terminal: transmission-gtk

Also see the Deluge app.
Note: Torrents can contain illegal material, like pirated movies or cracked games. You use Transmission at your own risk.
```

### <img src="/img/app-icons/Xtreme Download Manager/icon-64.png" height=32> ***[Xtreme Download Manager](https://github.com/Botspot/pi-apps/tree/master/apps/Xtreme%20Download%20Manager)***
https://xtremedownloadmanager.com<br />
ARM32/ARM64 - 16,204 Users!!
```
Xtreme Download Manager is a powerful tool to increase download speed up-to 500%, save and convert streaming videos from thousands of websites, resume broken/dead downloads and schedule downloads.

XDM seamlessly integrates with Google Chrome, Mozilla Firefox Quantum, Opera, Vivaldi and many popular browsers, to take over downloads and saving streaming videos from web.

XDM has built in video converter which lets you convert downloaded videos to popular MP4 and MP3 formats.

Support for HTTP, HTTPS, FTP, DASH, HLS, HDS protocols, firewalls, proxy servers, PAC scripts, file redirects, cookies, authorization, download queue, scheduler and many more feature makes XDM a very useful tool

To run: Menu -> Internet -> Xtreme Download Manager
To run in a terminal: /opt/xdman/xdman
```
## Multimedia

### <img src="/img/app-icons/Audacious/icon-64.png" height=32> ***[Audacious](https://github.com/Botspot/pi-apps/tree/master/apps/Audacious)***
https://audacious-media-player.org/ - Botspot<br />
Package app - 43,796 Users!!
```
Lightweight but flexible audio player
This is a playlist-style audio player, allowing you to drag folders and files to the list. It includes numerous audio effects, visualizations, and skins - even several Winamp ones!
To run: Menu -> Sound & Video -> Audacious
To run in a terminal: audacious
```

### <img src="/img/app-icons/Audacity/icon-64.png" height=32> ***[Audacity](https://github.com/Botspot/pi-apps/tree/master/apps/Audacity)***
https://www.audacityteam.org/ - Botspot<br />
Package app - 42,838 Users!!
```
Easy-to-use audio editor with numerous features
Supports live-recording, import/export, editing, effects, plugins, visualizations, keyboard shurtcuts, and much more.
To run: Menu -> Sound & Video -> Audacity
To run in a terminal: audacity
Also see MuseScore2 and Sonic-Pi
```

### <img src="/img/app-icons/Bongo Cam/icon-64.png" height=32> ***[Bongo Cam](https://github.com/Botspot/pi-apps/tree/master/apps/Bongo%20Cam)***
https://github.com/kuroni/bongocat-osu - Install code made by Raspberry Pi News on Youtube
Original app made by kuromi: https://github.com/kuroni/bongocat-osu<br />
ARM32/ARM64 - 3,774 Users!
```
If you want to make a video but don't want to show your face, why not use this animated cat program?
This app displays a cat. It can type on the keyboard or move the mouse. It mirrors your mouse movements.

Default keyboard shortcuts: Z and X to tap on the keyboard, C to wear sunglasses, and V to wave.

To run: Menu -> Sound & Video -> Bongo Cam
To run in a terminal: bongo

Go here for configuration options: https://github.com/kuroni/bongocat-osu/wiki/Settings
NOTE: This app can't see your mouse movements on Wayland desktops. To make it work the best, switch to X11.
```

### <img src="/img/app-icons/Botspot Screen Recorder/icon-64.png" height=32> ***[Botspot Screen Recorder](https://github.com/Botspot/pi-apps/tree/master/apps/Botspot%20Screen%20Recorder)***
https://github.com/Botspot/botspot-screen-recorder - Botspot<br />
ARM32/ARM64 - 2,907 Users!
```
All-in-one screen recording utility for wlroots Wayland compositors like Wayfire, LabWC and Sway.
Botspot Screen Recorder (BSR) makes it easy to record the screen on Wayland Pi OS. Without this, the only real option was to use the wf-recorder command-line tool, which was quite limited in features.
BSR does use wf-recorder in some modes, but it can also record the webcam and the screen at the same time in a "streaming gamer" style. The webcam feed is displayed as a window on the desktop to be captured with the rest of the screen, and it can be stretched and moved in real time. BSR also supports capturing the microphone and system audio both at once, so perfect for making any sort of Linux usage tutorials without needing to buy a physical HDMI capture card.
Of course, video encoding does use some CPU/GPU resources. There is no way around that, but BSR has been optimized as much as possible, also offering downscaling and framerate limiting to help reduce resource usage even further.

To run: Menu -> Sound & Video -> Botspot Screen Recorder
To run in a terminal: ~/.local/share/botspot-screen-recorder/screen-recorder.sh

If you are using Gnome or KDE plasma, this won't work. If you are using X11, this won't work.
If you are not sure what your OS uses, run these 2 commands in a terminal to find out:
echo $XDG_SESSION_TYPE
echo $XDG_CURRENT_DESKTOP
```

### <img src="/img/app-icons/Easy Effects/icon-64.png" height=32> ***[Easy Effects](https://github.com/Botspot/pi-apps/tree/master/apps/Easy%20Effects)***
https://wwmm.github.io/easyeffects/ - Botspot<br />
Package app - 4,760 Users!
```
Useful audio effects that are applied to all system sounds
Is that one video too quiet and you need the volume boosted? Or do you want to add some echo to your favorite music, or are your speakers set up backwards and you need to swap the left and right outputs?
With EasyEffects you can do that.

I (Botspot) have been using this for several months now and find it quite useful.
With a big sound system, the room would shake whenever a YouTube video had some low wind noise, and EasyEffects fixed that with the "Equalizer" plugin where low frequency sounds could be limited.
Also check out the "Autogain" plugin. It turns down the volume during loud portions and raises it when someone is talking quietly. Perfect for class recordings where the teacher always talks very quietly, but occasionally shouts or pounds on the desk, and you don't want to wake up the neighborhood.
There are 24 effects in total, each with many presets and parameters to fiddle with. Also, effects can be applied to system input sounds (microphones), so you could improve how your voice sounds for audio recordings and voice calls.

To run: Menu -> Sound & Video -> Easy Effects
To run in a terminal: easyeffects
```

### <img src="/img/app-icons/FreeTube/icon-64.png" height=32> ***[FreeTube](https://github.com/Botspot/pi-apps/tree/master/apps/FreeTube)***
https://freetubeapp.io/ - Installation Script and added to Pi-Apps by RPICoder<br />
ARM32/ARM64 - 34,111 Users!!
```
Privacy-friendly YouTube player.
Use YouTube without advertisements and prevent Google from tracking you with their cookies and JavaScript.

FreeTube has an interface similar to YouTube, but is slower and more innefficient than YouTubuddy. Try both and see which one you prefer!
Disabling the compositor improves playback performance.

To run: Menu -> Internet -> FreeTube
To run in a terminal: /opt/FreeTube/freetube
```

### <img src="/img/app-icons/Kdenlive/icon-64.png" height=32> ***[Kdenlive](https://github.com/Botspot/pi-apps/tree/master/apps/Kdenlive)***
https://kdenlive.org/ - Botspot<br />
ARM64 ONLY - 4,384 Users!
```
Newest version of a popular video editor, compatible with PiOS Bookworm
Most Linux video editors have issues on Wayland, including the default (old) version of Kdenlive available with sudo apt install.
This version is straight from flatpak, and is kept quite up to date.

Good video tutorial video here: https://youtu.be/zYD0b8LpiQA
To run: Menu -> Sound & Video -> Kdenlive
To run in a terminal: flatpak run --file-forwarding org.kde.kdenlive
```

### <img src="/img/app-icons/Kodi/icon-64.png" height=32> ***[Kodi](https://github.com/Botspot/pi-apps/tree/master/apps/Kodi)***
https://kodi.tv/ - Botspot<br />
ARM32/ARM64 - 31,264 Users!!
```
Kodi is the ultimate entertainment center.
Kodi excels at:
- Movies
- TV Shows
- Music
- Photos
- Games
- Skins and add-ons
- Controllable with mouse, keyboard, web interface, smartphone apps, game controllers, and TV remotes

To run: Menu -> Sound & Video -> Kodi
To run in a terminal: kodi

To make this run on startup, consider using the Autostar app.
```

### <img src="/img/app-icons/LMMS/icon-64.png" height=32> ***[LMMS](https://github.com/Botspot/pi-apps/tree/master/apps/LMMS)***
https://lmms.io - Thanks to:
 - the LMMS community for developing LMMS
 - @Crilum on GitHub for adding LMMS to Pi-Apps <br />
Package app - 9,836 Users!
```
LMMS (Let’s Make Music) is a free, open-source and cross-platform software for making music on your computer, made by musicians, for musicians. It comes with a user-friendly and modern interface.

LMMS also comes with playback instruments, samples, and plugins. It is bundled with ready-to-use content such as a collection of instrument and effect plugins, presets and samples to VST and SoundFont support.

Features:
 - Compose music on Windows, Linux and macOS
 - Sequence, compose, mix and automate songs in one simple interface
 - Note playback via MIDI or typing keyboard
 - Consolidate instrument tracks using Beat+Bassline Editor
 - Fine tune patterns, notes, chords and melodies using Piano Roll Editor
 - Full user-defined track-based automation and computer-controlled automation sources
 - Import of MIDI files and Hydrogen project files

To run: Menu -> Sound & Video -> LMMS
To run in a terminal: lmms
```

### <img src="/img/app-icons/MuseScore/icon-64.png" height=32> ***[MuseScore](https://github.com/Botspot/pi-apps/tree/master/apps/MuseScore)***
https://musescore.org - Botspot
theofficialgman for appimages<br />
ARM32/ARM64 - 5,375 Users!
```
Professional music notation software - LATEST MuseScore 4!
To run: Menu -> Sound & Video -> MuseScore 4
To run in terminal: mscore

NOTE: MuseScore no longer produces any 32bit builds, so ARMhf will not receieve any future updates past version 4.5.2
Please use a 64bit OS for MuseScore
```

### <img src="/img/app-icons/OBS Studio/icon-64.png" height=32> ***[OBS Studio](https://github.com/Botspot/pi-apps/tree/master/apps/OBS%20Studio)***
https://obsproject.com/ - theofficialgman<br />
ARM32/ARM64 - 39,802 Users!!
```
Free and open source software for video recording and live streaming.

Available Versions:
ARM32/ARM64 - Debian Bookworm: 30.2.2
ARM64 - Ubuntu Noble: 30.2.2
ARM64 - Ubuntu Jammy: 30.2.2
ARM32/ARM64 - Debian Bullseye: 29.1.3
ARM64 - Ubuntu Focal: 29.1.3
ARM64 - Ubuntu Bionic: 28.1.2

To run: Menu -> Sound & Video -> OBS Studio
To run in a terminal: obs
```

### <img src="/img/app-icons/Reaper/icon-64.png" height=32> ***[Reaper](https://github.com/Botspot/pi-apps/tree/master/apps/Reaper)***
https://reaper.fm - Thanks to @Crilum on GitHub for adding this app to Pi-Apps<br />
ARM32/ARM64 - 6,091 Users!
```
REAPER is a complete digital audio production application for computers, offering a full multitrack audio and MIDI recording, editing, processing, mixing and mastering toolset.
REAPER supports a vast range of hardware, digital formats and plugins, and can be comprehensively extended, scripted and modified.

REAPER's full, flexible feature set and renowned stability have found a home wherever digital audio is used: commercial and home studios, broadcast, location recording, education, science and research, sound design, game development, and more.

From mission-critical professional environments to students' laptops, there is a single version of REAPER, fully featured with no artificial limitations. You can evaluate REAPER in full for 60 days. A REAPER license is affordably priced and DRM-free.

This is a free 60-day trial of Reaper (Nothing disabled).
This app installs Reaper, as well as ReaPack, the (unofficial) Reaper Package Manager, with over 1300 Plugins/Extentions available.

To run from Teminal: reaper
To run from Menu: Menu -> Sound and Video -> Reaper 
To run ReaPack: Open Reaper, go to the "Extentions" menu, and hover over the "ReaPack" item.
```

### <img src="/img/app-icons/Renoise (Demo)/icon-64.png" height=32> ***[Renoise (Demo)](https://github.com/Botspot/pi-apps/tree/master/apps/Renoise%20(Demo))***
https://renoise.com - Thanks to:
 - Renoise developer for making Renoise, and providing Raspberry Pi builds!
 - @Crilum on GitHub for adding the app to Pi-Apps<br />
ARM64 ONLY - 913 Users
```
Renoise is a cross-platform Digital Audio Workstation with a unique top-down approach to music composition known as a tracker interface.

Already known to be a very feature-complete software, version 3 improves on core features such as the native sampler and instrument. 

This version is only a demo, you can buy the full version at: https://www.renoise.com/shop
Renoise Demo Restrictions

 · Rendering to .wav is disabled
 · Rendering/resampling selections is disabled
 · Rendering/freezing plugin instruments to samples is disabled
 · Nag screens
 · As ReWire Master, only the first stereo input bus will be available
 · As ReWire Slave, Renoise will occasionally generate a small subtle hiss


To Run from Menu: Menu -> Sound and Video -> Renoise
To run in Terminal: renoise
```

### <img src="/img/app-icons/Shellbeats/icon-64.png" height=32> ***[Shellbeats](https://github.com/Botspot/pi-apps/tree/master/apps/Shellbeats)***
https://shellbeats.com/ - Botspot for rewriting the scripts and making the icon,
codemaster010 on github for suggesting it<br />
ARM32/ARM64 - 848 Users
```
Stream or download audio from youtube, in your terminal
If you play a lot of music from youtube in the background, then Shellbeats is for you.
It only streams the audio, using much less internet bandwidth and CPU compared to playing the video.

Shellbeats supports searching, streaming, downloading, and more.

To run: Menu -> Sound & Video -> Shellbeats
To run in a terminal: shellbeats
```

### <img src="/img/app-icons/SimpleScreenRecorder/icon-64.png" height=32> ***[SimpleScreenRecorder](https://github.com/Botspot/pi-apps/tree/master/apps/SimpleScreenRecorder)***
https://www.maartenbaert.be/simplescreenrecorder/ - App Made by: MaartenBaert
Suggestion from Kolpix<br />
Package app - 14,664 Users!!
```
Feature-rich screen recorder for X11 and OpenGL
NOTE: THIS WILL NOT WORK on Wayland desktops! For that, go try out the Botspot Screen Recorder app.


Simple Screen Recorder is, despite its name, an actually feature-rich screen recorder. The name reflects the fact that it is simple to use unlike many other free screen recording applications available. It can be easily configured to start recording from an intuitive wizard-like interface.

It can record the entire screen or part of it directly.  The recording can be paused and resumed at any time. Many different file formats and codecs are supported. To perform an X11 recording, all it takes is selecting an area on the root window with the mouse, choosing an output file and pressing record, either by using the mouse or using a hotkey.

It has a Qt-based graphical user interface.

Its complexity becomes apparent in its powerful features. It allows one to record X11 screen areas and fullscreen OpenGL applications including sound supporting both ALSA, PulseAudio, JACK and OSS. It uses libavformat to encode the recorded material into a variety of video formats. Scaling the recorded video is possible as well as configuring the encoding quality for the codec chosen directly from the user interface.

To run: Menu -> Sound & Video -> SimpleScreenRecorder
To run in a terminal: simplescreenrecorder
```

### <img src="/img/app-icons/Sonic Pi/icon-64.png" height=32> ***[Sonic Pi](https://github.com/Botspot/pi-apps/tree/master/apps/Sonic%20Pi)***
https://sonic-pi.net/<br />
ARM32/ARM64 - 5,775 Users!
```
Write code to make music. Latest version of Sonic Pi.

To run: Menu -> Programming -> Sonic Pi
To run in a terminal: sonic-pi

IMPORTANT NOTE: Sonic Pi on Raspberry Pi OS Bookworm ignores your choice of audio output device. If Sonic Pi fails to play any sound, you need to install a package to let you fix it.
sudo apt install qpwgraph
Then run qpwgraph, find the SuperCollider node, disconnect its connection to the wrong audio output device and then connect it to the right one. It may be necessary to repeat this process after a reboot..
```

### <img src="/img/app-icons/Sound Recorder/icon-64.png" height=32> ***[Sound Recorder](https://github.com/Botspot/pi-apps/tree/master/apps/Sound%20Recorder)***
https://wiki.gnome.org/Apps/SoundRecorder - Botspot<br />
Package app - 11,351 Users!!
```
Record audio from the microphone
This is a very simple app but it gets the job done easier than a more complicated choice such as VLC or Audacity.
You have to plug in an audio input device such as a webcam or USB microphone or USB sound card, then make sure it is set as default by right-clicking on the microphone icon on your taskbar.

To run: Menu -> Sound & Video -> Sound Recorder
To run in a terminal: gnome-sound-recorder

Tips:
1. In testing, the recorded audio quality was just a loud buzzing sound and impossible to hear anything else. If this happens to you, try changing the Audio Channel to Mono instead of Stereo.
2. You are supposed to leave the recorded audio in the app, and to actually save the audio somewhere, you are supposed to "export" it to a folder of your choice. But this is extra work and duplicates the data for no good reason, so here is the folder for saved recordings: ~/.local/share/org.gnome.SoundRecorder
```

### <img src="/img/app-icons/WACUP (new WinAmp)/icon-64.png" height=32> ***[WACUP (new WinAmp)](https://github.com/Botspot/pi-apps/tree/master/apps/WACUP%20(new%20WinAmp))***
https://getwacup.com/ - Botspot for the scripts
ralf1307 (github) issue #192 for the suggestion.<br />
ARM32/ARM64 - 2,946 Users!
```
The classic Winamp music player, revived and modernized - runs in Wine
WACUP (WinAmp Community Update Project) is a continuation of Winamp 5.x led by a former Winamp developer. It keeps the look and feel of the original while fixing bugs and adding features.https://getwacup.com/
Supports classic and modern Winamp skins, the Milkdrop visualizer, a media library, playlists, internet radio, CD ripping, and most existing Winamp plugins. Plays nearly every audio format, including MP3, FLAC, AAC, OGG, WAV, and module/chiptune files.

This is a Windows app, so it runs through Wine (installed automatically).

To run: Menu -> Wine -> Programs -> WACUP -> WACUP
To run in a terminal: wine "C:\Program Files\WACUP\wacup.exe"
```

### <img src="/img/app-icons/Waveform/icon-64.png" height=32> ***[Waveform](https://github.com/Botspot/pi-apps/tree/master/apps/Waveform)***
https://tracktion.com/products/waveform-free - Thanks to @Crilum on GitHub for adding this app to Pi-Apps!<br />
ARM32/ARM64 - 2,705 Users!
```
Waveform is a proprietary Digital Audio Workstation specializing in creative and inspirational workflows.

Waveform is a rapidly evolving application specifically designed for the needs of modern music producers. Specializing in creative and inspirational workflows and avoiding features not explicitly needed allow the app to remain surprisingly fun and intuitive.

This is a 90-day free trial of Waveform, but you can get a free licence by creating an account at https://www.tracktion.com/welcome/waveform-free. Once you have an account, you can use it to activate Waveform.
This app will also work with Pro licenses.

To run from Menu: Menu -> Sound and Video -> Waveform 11
To run from Terminal: Waveform11
```

### <img src="/img/app-icons/YouTube Player/icon-64.png" height=32> ***[YouTube Player](https://github.com/Botspot/pi-apps/tree/master/apps/YouTube%20Player)***
https://github.com/trizen/pipe-viewer - Botspot<br />
ARM64 ONLY - 6,973 Users!
```
Simple YouTube search engine, downloader and player.
- No web browser required! Easily search for videos and play them with a double-click.
- Extremely lightweight - just a perl script.
- Perfect for systems with low RAM or no web browser installed.
- Supports searches, playlist URLs, and direct YouTube links.

Right-click a search result for more options - for example downloading, adding to your watchlist, or showing yt-dlp output in a terminal in case you are having trouble getting videos to play.
NOTE: this app is a re-skin of an app called GTK+ Pipe Viewer.

To run: Menu -> Sound & Video -> YouTube Player
To run in a terminal: gtk-pipe-viewer
```
## Office

### <img src="/img/app-icons/AbiWord/icon-64.png" height=32> ***[AbiWord](https://github.com/Botspot/pi-apps/tree/master/apps/AbiWord)***
https://github.com/AbiWord/abiword -  open-sorcerer64<br />
Package app - 10,918 Users!!
```
A free and open-source alternative to Microsoft Word.  

AbiWord is a lightweight word processor compatible with a wide variety of file formats. It doesn't have all the bells and whistles of Microsoft Word or Libre Office's Writer, but it is more than enough for the average user.
The source code is available at https://gitlab.gnome.org/World/AbiWord

NOTE: AbiWord uses .abw extension by default.

To run: Menu -> Office -> Abiword.
To run in terminal: abiword.
```

### <img src="/img/app-icons/Gnumeric/icon-64.png" height=32> ***[Gnumeric](https://github.com/Botspot/pi-apps/tree/master/apps/Gnumeric)***
https://gnome.pages.gitlab.gnome.org/gnumeric-web/ - Botspot<br />
Package app - 5,293 Users!
```
Fast, reliable spreadsheet program
Ons of the spreadsheet programs specifically written for Linux, Gnumeric is lightweight, fast, and very responsive. It can save as .gnumeric files, .ods files, or even the familiar Microsoft Office .xls filetype.

To run: Menu -> Office -> Gnumeric
To run in a terminal: gnumeric
```

### <img src="/img/app-icons/Libreoffice MS theme/icon-64.png" height=32> ***[Libreoffice MS theme](https://github.com/Botspot/pi-apps/tree/master/apps/Libreoffice%20MS%20theme)***
https://github.com/Botspot/libreoffice-ms-theme - Botspot made this script and theme.<br />
ARM32/ARM64 - 20,515 Users!!
```
Make Libreoffice to look like Microsoft office - icon theme and tabbed interface.
The icon theme was obtained from here: https://www.deviantart.com/charliecnr/art/Office-2013-theme-for-LibreOffice-512127527
And the tabbed interface is a hidden feature within Libreoffice.
Currently, the tabbed interface works for Calc, Impress, and Writer. Base and Math don't support it, and it doesn't display correctly on Draw for some reason.
```

### <img src="/img/app-icons/LibreOffice/icon-64.png" height=32> ***[LibreOffice](https://github.com/Botspot/pi-apps/tree/master/apps/LibreOffice)***
https://www.libreoffice.org - Botspot<br />
Package app - 263,899 Users!!
```
Free office suite including a word editor, slideshow, spreadsheet, database, and image editor
To run: Menu -> Office -> LibreOffice
To run in a terminal: libreoffice
To make it look and feel like Microsoft Office, see the "Libreoffice MS Theme" app!
```

### <img src="/img/app-icons/NixNote2/icon-64.png" height=32> ***[NixNote2](https://github.com/Botspot/pi-apps/tree/master/apps/NixNote2)***
https://github.com/baumgarr/Nixnote2 - Botspot<br />
Package app - 3,776 Users!
```
Take notes, organize your schedule, and save websites with this offline and open-source Evernote client.
To run: Menu -> Internet -> NixNote2
To run in a terminal: nixnote2
```

### <img src="/img/app-icons/Notejot/icon-64.png" height=32> ***[Notejot](https://github.com/Botspot/pi-apps/tree/master/apps/Notejot)***
https://github.com/lainsce/notejot - Thanks to:
 - @lainsce on GitHub for creating the app!
 - @Crilum on GitHub for adding this app to Pi-Apps<br />
ARM64 ONLY - 3,839 Users!
```
A minimalist note-taking app with Markdown support

Run from Menu: Menu -> Accessories -> Notejot
Run from Terminal: flatpak run io.github.lainsce.Notejot
```

### <img src="/img/app-icons/Obsidian/icon-64.png" height=32> ***[Obsidian](https://github.com/Botspot/pi-apps/tree/master/apps/Obsidian)***
https://obsidian.md/ - Botspot<br />
ARM64 ONLY - 8,178 Users!
```
Powerful knowledge base using plain text Markdown files (for note-taking & project management)

Note-taking is incredibly personal. Tried every app, but something always irks you? You deserve better.
For those who can't custom-build a solution for themselves, Obsidian is as close as you can get, with plugins, themes, and custom CSS at your disposal. 

With Obsidian, your data sits in a local folder. Never leave your life's work held hostage in the cloud again.

Vibrant Community
With more than 50,000 members in our Discord chat and 30,000 members on our forum, Obsidian has one of the largest note-taking communities.
Our community welcomes anyone who uses Obsidian or is interested in Obsidian, no matter your language, country, or field. Come join us!

To run from Menu: Menu -> Office -> Obsidian
To run from Terminal: obsidian
```

### <img src="/img/app-icons/OnlyOffice/icon-64.png" height=32> ***[OnlyOffice](https://github.com/Botspot/pi-apps/tree/master/apps/OnlyOffice)***
https://www.onlyoffice.com/ - Botspot<br />
ARM64 ONLY - 3,194 Users!
```
Open source Microsoft Office alternative, with a better interface than LibreOffice
OpenOffice combines the best features of WPS Office and LibreOffice: it has a more familiar interface, and it's actually open source. It can edit documents, spreadsheets, presentations, and PDFs.

To run: Menu -> Office -> ONLYOFFICE
To run in a terminal: onlyoffice-desktopeditors

NOTE: You may encounter slow performance because OnlyOffice cannot run natively in Wayland. It uses a Qt5 window with CEF for the GUI, all as a X11 window.
```

### <img src="/img/app-icons/Open-Typer/icon-64.png" height=32> ***[Open-Typer](https://github.com/Botspot/pi-apps/tree/master/apps/Open-Typer)***
https://open-typer.github.io/<br />
ARM32/ARM64 - 2,074 Users!
```
Open-Typer is an open source typing tutor application which aims to make learning to touch type easier.
Using Qt, Open-Typer runs on many devices, while still maintaining ease of use.

To run: Menu -> Education -> Open-Typer
To run in terminal: /opt/Open-Typer.AppImage
```

### <img src="/img/app-icons/ProjectLibre/icon-64.png" height=32> ***[ProjectLibre](https://github.com/Botspot/pi-apps/tree/master/apps/ProjectLibre)***
https://www.projectlibre.com/projectlibre-desktop/ - Botspot<br />
ARM32/ARM64 - 2,169 Users!
```
A desktop replacement for Microsoft Project - a project management software
It is capable of sharing files with Microsoft Project and has very similar functionality (Gantt, PERT diagram, histogram, charts, reports, detailed usage), as well as tree views which aren't in MS Project.
Compatible with Microsoft Project 2010, 2013, and 2016.

To run: Menu -> Office -> ProjectLibre
To run in a terminal: projectlibre
```

### <img src="/img/app-icons/WPS Office/icon-64.png" height=32> ***[WPS Office](https://github.com/Botspot/pi-apps/tree/master/apps/WPS%20Office)***
https://www.wps.com - Botspot figured out how to install WPS Office on PiOS64. (dependency handling)
Botspot figured out how to install WPS Office on PiOS32. (chroot setup)<br />
ARM32/ARM64 - 13,598 Users!!
```
This is a Chinese clone of Microsoft Office.
It includes Word, Excel, PowerPoint, a PDF viewer, and a web browser. It appears to be free software and you don't need to create an account to use it.
Compared to LibreOffice, WPS Office runs faster, looks better, and seems to be more stable.

This script will prevent the program from connecting to the Internet, just in case it contains telemetry or spyware.

To run: Menu -> Office -> WPS Office
To run in a terminal: it depends! Please read the information below.

This app installs differently, depending on if you are using a 32-bit OS or a 64-bit OS.
If you are using a 32-bit OS:
- This only works on Raspberry Pi boards that support the 64-bit kernel.
- A 64-bit Debian Bullseye chroot will be created. (/opt/wps-office-chroot)
- The total installation will take 2.1GB of space.
- To run in a terminal: schroot -c wps-office-chroot -- wps
- If you trust WPS Office and want to use its Internet features, then run this command: sudo cp /etc/resolv.conf /opt/wps-office-chroot/etc/resolv.conf

If you are using a 64-bit OS:
- WPS will be directly installed with apt.
- The total installation will take 1.3GB of space.
- To run in a terminal: wps
- If you trust WPS Office and want to use its Internet features, edit the menu button and get rid of the "firejail --net=none" part.
```
## Programming

### <img src="/img/app-icons/Antigravity/icon-64.png" height=32> ***[Antigravity](https://github.com/Botspot/pi-apps/tree/master/apps/Antigravity)***
https://antigravity.google/ - Creator of the App: Google LLC
Publisher on pi-apps: Infiloo (https://guns.lol/infiloo)
Significant edits made by botspot to fix the <br />
ARM64 ONLY - 2,211 Users!
```
Google's AI agent IDE powered by Gemini 3 Pro for autonomous, end-to-end software development.

Intended for the following programming languages: Python, Go, Java, C/C++, C#, PHP, Ruby.

To run: Menu -> Programming -> Antigravity
To run in a terminal: antigravity

Description and Features
Google Antigravity is an agent-first Integrated Development Environment (IDE) designed to handle complex, multi-step software tasks autonomously. It fundamentally changes the development workflow by allowing developers to manage and orchestrate an AI agent rather than writing every line of code manually.

Key Usage:

Orchestration: Provide the agent with a high-level task (a detailed prompt) in the built-in Agent Manager, such as "Build a simple web application with user authentication."

Review and Approve: The agent generates an Implementation Plan and a Task List. The developer reviews these plans and approves the steps before execution begins.

Autonomous Execution: The agent autonomously writes, tests, and debugs the code, interacting with the editor, terminal, and integrated browser as needed.

Outstanding Features:

Agent-First Architecture: AI agents can perform complex tasks across the entire development stack (code, terminal, browser).

High Transparency: Provides detailed artifacts (plans, code diffs, logs, screenshots) for full visibility and control over the AI's actions.

Gemini 3 Integration: Leverage the power of advanced large language models for sophisticated code generation and problem-solving.

NOTE: This app uses an extremely insane workaround to run Google's closed-source language server (language_server_linux_arm) on ARM64 kernels that don't use 48-bit address space. It compiles a custom lightweight kernel and runs the language server inside a QEMU KVM virtual machine, then forwards all inputs (prompts) and outputs (responses) through network sockets to the rest of the IDE. If the chat in Antigravity seems broken, this extremely hacky workaround is likely at fault. Open an issue on pi-apps and we'll try to fix it for you.
```

### <img src="/img/app-icons/Arduino/icon-64.png" height=32> ***[Arduino](https://github.com/Botspot/pi-apps/tree/master/apps/Arduino)***
https://www.arduino.cc/en/main/software<br />
ARM32/ARM64 - 47,594 Users!!
```
Arduino IDE 1.8.X. Now called Arduino IDE Legacy, based on the Java and Python Frameworks.
Arduino IDE 2.X has not been released for ARMhf/ARM64 Linux, based on the Electron and Javascript/Typescript Frameworks.

Use this to flash your code to Arduino microprocessors.
To run: Menu -> Programming -> Arduino IDE.
To run in a terminal: arduino
```

### <img src="/img/app-icons/BlueJ Java IDE/icon-64.png" height=32> ***[BlueJ Java IDE](https://github.com/Botspot/pi-apps/tree/master/apps/BlueJ%20Java%20IDE)***
https://bluej.org - open-sorcerer64<br />
Package app - 41,987 Users!!
```
A simple but powerful Java IDE.

BlueJ is an integrated development environment for the Java programming language, developed mainly for educational purposes.

To run: Menu -> Programming -> BlueJ Java IDE
To run in a terminal: bluej
```

### <img src="/img/app-icons/Codex/icon-64.png" height=32> ***[Codex](https://github.com/Botspot/pi-apps/tree/master/apps/Codex)***
https://codexnotes.com/<br />
ARM32/ARM64 - 4,431 Users!
```
A free note-taking software for programmers and Computer Science students.

To run: Menu -> Accessories -> Codex
To run in a terminal: ~/codex/Codex
```

### <img src="/img/app-icons/Electron Fiddle/icon-64.png" height=32> ***[Electron Fiddle](https://github.com/Botspot/pi-apps/tree/master/apps/Electron%20Fiddle)***
https://www.electronjs.org/fiddle - Thanks to:
 - All contributers to Electron, and Electron Fiddle.
 - Crilum on GitHub for making the scripts.<br />
ARM32/ARM64 - 2,322 Users!
```
Electron Fiddle lets you create and play with small Electron experiments. 

It greets you with a quick-start template after opening – change a few things, choose the version of Electron you want to run it with, and play around.
Then, save your Fiddle either as a GitHub Gist or to a local folder.
Once pushed to GitHub, anyone can quickly try your Fiddle out by just entering it in the address bar.

To run: Menu -> Accesories -> Electron Fiddle
To run in a terminal: electron-fiddle
```

### <img src="/img/app-icons/Github-CLI/icon-64.png" height=32> ***[Github-CLI](https://github.com/Botspot/pi-apps/tree/master/apps/Github-CLI)***
https://cli.github.com/ - Added to pi-apps by Itai-Nelken<br />
ARM32/ARM64 - 13,994 Users!!
```
gh is GitHub on the command line.
It brings pull requests, issues, and other GitHub concepts to the terminal next to where you are already working with git and your code.

To run in a terminal: gh
```

### <img src="/img/app-icons/Github Desktop/icon-64.png" height=32> ***[Github Desktop](https://github.com/Botspot/pi-apps/tree/master/apps/Github%20Desktop)***
https://desktop.github.com/ - Github Desktop contributors: https://github.com/desktop/desktop/graphs/contributors
@shiftkey: continued maintenance of the Linux fork
@theofficialgman: port to ARMhf/ARM64 now upstreamed at the Linux fork<br />
ARM32/ARM64 - 21,767 Users!!
```
Github Desktop is a GUI git client.
Focus on what matters instead of fighting with Git. Whether you're new to Git or a seasoned user, GitHub Desktop simplifies your development workflow.

To run: Menu -> Accessories -> Github Desktop
To run in a terminal: github-desktop
```

### <img src="/img/app-icons/Gnome Builder IDE/icon-64.png" height=32> ***[Gnome Builder IDE](https://github.com/Botspot/pi-apps/tree/master/apps/Gnome%20Builder%20IDE)***
https://apps.gnome.org/Builder/<br />
ARM64 ONLY - 1,352 Users
```
Builder is an actively developed Integrated Development Environment for GNOME.
It combines integrated support for essential GNOME technologies such as GTK+, GLib, and GNOME APIs with features that any developer will appreciate, like syntax highlighting and snippets.

You can rely on predictable releases of Builder with each new release of GNOME every six months.
```

### <img src="/img/app-icons/Intellij IDEA/icon-64.png" height=32> ***[Intellij IDEA](https://github.com/Botspot/pi-apps/tree/master/apps/Intellij%20IDEA)***
https://www.jetbrains.com/idea/ - Thanks to GlacierPark19 for suggesting this app be added.
Botspot made it.<br />
ARM32/ARM64 - 5,854 Users!
```
IntelliJ IDEA is an IDE designed to maximize developer productivity.
It does the routine and repetitive tasks for you by providing clever code completion, static code analysis, and refactorings, and lets you focus on the bright side of software development, making it not only productive but also an enjoyable experience.

WARNING for all 32-bit OS users: All JetBrains applications are deprecated on 32-bit OS. Move to a 64-bit OS to be able to use the latest version.

To run: Menu -> Programming -> IntelliJ IDEA
To run in a terminal: /opt/ideaIC/bin/idea.sh
```

### <img src="/img/app-icons/jGRASP IDE/icon-64.png" height=32> ***[jGRASP IDE](https://github.com/Botspot/pi-apps/tree/master/apps/jGRASP%20IDE)***
https://www.jgrasp.org/index.html - Botspot created and theofficialgman edited and updated.<br />
ARM32/ARM64 - 1,613 Users!
```
An IDE with visualizations for improving software comprehensibility.
This IDE is used by many learning institutions and colleges for their classes.

To run: Menu -> Programming -> jGRASP
To run in a terminal: jgrasp
```

### <img src="/img/app-icons/Mu/icon-64.png" height=32> ***[Mu](https://github.com/Botspot/pi-apps/tree/master/apps/Mu)***
https://codewith.mu/ - Botspot<br />
Package app - 99,937 Users!!
```
A simple Python editor for beginner programmers.
This is probably the simplest Python code editor available, with an intuitive UI designed to make sense on first run. Mu is the recommended Python IDE by the Raspberry Pi Foundation.

To run: Menu -> Programming -> mu
To run in a terminal: mu-editor
```

### <img src="/img/app-icons/Notepad ++/icon-64.png" height=32> ***[Notepad ++](https://github.com/Botspot/pi-apps/tree/master/apps/Notepad%20++)***
https://notepad-plus-plus.org/ - App added to pi-apps by RPICoder<br />
ARM32/ARM64 - 22,266 Users!!
```
Notepad++ is a free source code editor and Notepad replacement that supports several languages. 
To run: Menu -> Accessories -> Notepad++

This app runs with the help of box86 and wine.
```

### <img src="/img/app-icons/Processing IDE/icon-64.png" height=32> ***[Processing IDE](https://github.com/Botspot/pi-apps/tree/master/apps/Processing%20IDE)***
https://processing.org/ - added by pi-dev500
updated by theofficialgman<br />
ARM32/ARM64 - 4,181 Users!
```
Simple Java IDE
Processing 4 is an IDE + Programming Language used for Visual Arts.
It is an Open-Source and Free Software (FOSS) which is built from Java and is used to create graphics.

To run: Menu -> Programming -> Processing IDE
To run in a terminal: ~/.local/share/processing-*/processing
```

### <img src="/img/app-icons/Pycharm CE/icon-64.png" height=32> ***[Pycharm CE](https://github.com/Botspot/pi-apps/tree/master/apps/Pycharm%20CE)***
https://www.jetbrains.com/pycharm/ - Thanks to gam3t3chelectronicshobbyhouse a.k.a 'Gam3t3ch' for "Installing PyCharm on Raspberry Pi 4" from element14. Also, fabianmendes for introducing it into pi-apps.<br />
ARM32/ARM64 - 22,612 Users!!
```
Python IDE for Professional and Educational Developers.

PyCharm is now one powerful, unified product! Its core functionality, including Jupyter Notebook support, will be free, and a Pro subscription will be available with additional features. Starting with the 2025.1 release, every user will get instant access to a free one-month Pro trial, so you’ll be able to access all of PyCharm’s advanced features right away. After the trial, you can choose whether to continue with a Pro subscription or keep using the core features for free.

Previously, PyCharm was offered as two separate products: the free Community Edition (which was used in Pi-Apps) and the Professional Edition with extended capabilities. Now, with a single streamlined product, you no longer need to choose. Everything is in one place, and you can seamlessly switch between core and advanced features within the same installation whenever you need to.

You must configure the IDE to run each script ("py" file), or create a new environment.
For Educational purposes, the "EDUtools" plugin can be installed. Go to the right corner from the Pycharm start up portal: Configurate > Plugins > Search for: EDUtools > Install it and restart the IDE. Then you will able to select "Learn and Teach" for courses.

WARNING for all 32-bit OS users: All JetBrains applications are deprecated on 32-bit OS. Move to a 64-bit OS to be able to use the latest version.

To run: Menu -> Programming -> Pycharm
To run in a terminal: /opt/pycharm-community/bin/pycharm.sh
```

### <img src="/img/app-icons/Scratch 2/icon-64.png" height=32> ***[Scratch 2](https://github.com/Botspot/pi-apps/tree/master/apps/Scratch%202)***
https://github.com/Botspot/scratch2 - Botspot<br />
ARM32 ONLY - 3,708 Users!
```
Scratch 2 was removed from RPiOS in January. Install it back with this app!
Scratch 2 is significantly faster than Scratch 3. It uses far less CPU, and generally will run better than Scratch 3 on older Pies.
To run: Menu -> Programming -> Scratch 2.
To run in a terminal: scratch2
```

### <img src="/img/app-icons/Scratch 3/icon-64.png" height=32> ***[Scratch 3](https://github.com/Botspot/pi-apps/tree/master/apps/Scratch%203)***
https://scratch.mit.edu - Botspot<br />
Package app - 142,078 Users!!
```
Enjoy learning computer programming with drag-n-drop blocks!
This is Raspberry Pi's official electron build of Scratch 3 and it runs offline.
To run: Menu -> Programming -> Scratch 3
To run in a terminal: /usr/lib/scratch3/scratch-desktop
Note: Consider trying Turbowarp or Scratch 2 - both run faster than this version.
```

### <img src="/img/app-icons/Sphero SDK/icon-64.png" height=32> ***[Sphero SDK](https://github.com/Botspot/pi-apps/tree/master/apps/Sphero%20SDK)***
https://sdk.sphero.com - Sphero SDK maintainers
zShqdows (GitHub)
ryanfortner (GitHub) for some improvements<br />
ARM32/ARM64 - 807 Users
```
Software Development Kit for the Sphero RVR Robot

This app can be used with the Sphero RVR Robot to code IR sensors, color sensors, LEDS, and much more, even programming servo's, and robotics arms to pick up and move items to another location.

To run this app: Most of the Instructions are provided after install. 
Make sure to do - cd ~/sphero-sdk-raspberrypi-python/

(BEFORE INSTALLATION: ENABLE SERIAL PORT, THEN DISABLE SERIAL CONSOLE IN RASPBERRY PI CONFIG)

After reading the instructions, and rebooting, connecting to RVR is simple, using jumper wires, 
Connect GND from the Raspberry Pi to GND on RVR.
Connect TX from the Raspberry Pi to RX on RVR.
Lastly, connect RX from the Raspberry Pi to TX on the RVR.

There you go! You are now ready to run your programs.
```

### <img src="/img/app-icons/StackEdit/icon-64.png" height=32> ***[StackEdit](https://github.com/Botspot/pi-apps/tree/master/apps/StackEdit)***
https://stackedit.io/ - theofficialgman<br />
ARM32/ARM64 - 1,973 Users!
```
Full-featured, open-source Markdown editor.
StackEdit uses the same markdown library as Stack Overflow and is fully compatible with Github README.md files as well.
This is Botspot's preferred tool to write the README for all his repositories.
To run: Menu -> Programming -> StackEdit
```

### <img src="/img/app-icons/Sublime Merge/icon-64.png" height=32> ***[Sublime Merge](https://github.com/Botspot/pi-apps/tree/master/apps/Sublime%20Merge)***
https://www.sublimemerge.com/ - Added to pi-apps by theofficialgman<br />
ARM64 ONLY - 995 Users
```
Git Client, done Sublime. Line-by-line Staging. Commit Editing. Unmatched Performance.

To run: Menu -> Programming -> Sublime Merge
To run in a terminal: smerge
```

### <img src="/img/app-icons/Sublime Text/icon-64.png" height=32> ***[Sublime Text](https://github.com/Botspot/pi-apps/tree/master/apps/Sublime%20Text)***
https://www.sublimetext.com/ - Added to pi-apps by Itai Nelken<br />
ARM32/ARM64 - 14,325 Users!!
```
Cross-platform source code editor with a Python application programming interface.
It natively supports many programming languages and markup languages. Additional features can be added with plugins.

On armhf based Operating Systems, this runs Sublime Text 2 with the Box86 emulator.
However on arm64 based Operating Systems this runs the latest Sublime Text 4 without any emulation.

To run: Menu -> Programming -> Sublime Text
To run in a terminal if you are using a 32-bit OS: box86 ~/'Sublime Text 2'/sublime_text
To run in a terminal if you are using a 64-bit OS: subl
```

### <img src="/img/app-icons/Thonny/icon-64.png" height=32> ***[Thonny](https://github.com/Botspot/pi-apps/tree/master/apps/Thonny)***
https://thonny.org - Added to pi apps by justaPancakeGuy<br />
Package app - 356,187 Users!!
```
Thonny is a simple Python IDE with features useful for learning programming.

It comes with a debugger which is able to visualize all the conceptual steps
taken to run a Python program (executing statements, evaluating expressions,
maintaining the call stack). There is a GUI for installing 3rd party packages
and special mode for learning about references.
```

### <img src="/img/app-icons/Turbowarp/icon-64.png" height=32> ***[Turbowarp](https://github.com/Botspot/pi-apps/tree/master/apps/Turbowarp)***
https://turbowarp.org/ - App added to pi-apps by Raspberry Pi News (bit.ly/rpnsite)

Made by the TurboWarp dev team (https://github.com/TurboWarp/)<br />
ARM32/ARM64 - 7,807 Users!
```
Scratch 3 Desktop, but runs much faster. Also known as 'TurboWarp'
TurboWarp is a Scratch mod that compiles projects to JavaScript to make them run really fast. Also has dark mode, addons, and more. It even works when you're offline, just like the original Scratch Desktop.

To run: Menu -> Programming -> TurboWarp
To run in a terminal: /opt/TurboWarp/turbowarp-desktop
```

### <img src="/img/app-icons/Visual Studio Code/icon-64.png" height=32> ***[Visual Studio Code](https://github.com/Botspot/pi-apps/tree/master/apps/Visual%20Studio%20Code)***
https://code.visualstudio.com/ - Install script written by RaspberryPiNews on YT
Small change to description by CleanMachine1
Original program made by Microsoft<br />
ARM32/ARM64 - 53,802 Users!!
```
Visual Studio Code is a free source-code editor made by Microsoft.
Features include support for debugging, syntax highlighting, intelligent code completion, snippets, code refactoring, and embedded Git
It supports most popular coding languages including Python, JavaScript, and more.
Note: If you are using Raspberry Pi OS, you don't need to install this app. Just run "sudo apt install code" in the terminal. Pi-Apps will still continue to ship VSCode so that non-PiOS users can still have access to it.

To run: Menu -> Programming -> Visual Studio Code
To run in a terminal: code
```

### <img src="/img/app-icons/VSCodium/icon-64.png" height=32> ***[VSCodium](https://github.com/Botspot/pi-apps/tree/master/apps/VSCodium)***
https://vscodium.com/ - Added to pi-apps by @ryanfortner (Github)<br />
ARM32/ARM64 - 9,966 Users!
```
Visual Studio Code builds without the telemetry and tracking.
Microsoft's vscode source code is open source (MIT-licensed), but the product available for download (Visual Studio Code) is licensed under this not-FLOSS license and contains telemetry/tracking.

To run: Menu -> Programming -> VSCodium
To run: codium
```

### <img src="/img/app-icons/Zed/icon-64.png" height=32> ***[Zed](https://github.com/Botspot/pi-apps/tree/master/apps/Zed)***
https://zed.dev/ - Original project:
Zed Industries
https://github.com/zed-industries/zed

Pi-Apps packaging:
Alex Bowles<br />
ARM64 ONLY - 140 Users
```
Your last next editor

Zed is a minimal code editor crafted for speed and collaboration with humans and AI.

To run:  Menu -> Programming -> Zed
To run in a terminal: zed
```
## System Management

### <img src="/img/app-icons/All Is Well/icon-64.png" height=32> ***[All Is Well](https://github.com/Botspot/pi-apps/tree/master/apps/All%20Is%20Well)***
https://github.com/spectrumgamer75/All-is-well<br />
ARM32/ARM64 - 36,399 Users!!
```
ALL IS WELL is a bash script that allows users to easily update and upgrade their repositories and packages on linux.
It will also fix any broken packages and dependencies. Forget about typing all update/upgrade commands  manually, when ALL IS WELL!

To run: Menu -> Accessories -> All Is Well
To run in a terminal: ~/All-is-well/aiw/aiwrpi.sh 'All Is Well'
```

### <img src="/img/app-icons/Autostar/icon-64.png" height=32> ***[Autostar](https://github.com/Botspot/pi-apps/tree/master/apps/Autostar)***
https://github.com/Botspot/autostar - Botspot made, Botspot added.<br />
ARM32/ARM64 - 19,937 Users!!
```
Simple utility to make programs run on boot. The sky's the limit.
People use this to:
- Launch a website automatically, on boot.
- Start a backup.
- Launch your favorite apps on boot so they are ready to use sooner.
- See what other apps have added autostart entries, and customize/disable them.

To run: Menu -> Preferences -> AutoStar
To run in terminal: ~/autostar/main.sh
```

### <img src="/img/app-icons/BleachBit/icon-64.png" height=32> ***[BleachBit](https://github.com/Botspot/pi-apps/tree/master/apps/BleachBit)***
https://www.bleachbit.org/<br />
ARM32/ARM64 - 20,052 Users!!
```
BleachBit is a free and open-source disk space cleaner, privacy manager, and computer system optimizer.

Like CCleaner on Windows, BleachBit frees space by deleting unimportant files and helps maintain your privacy by deleting sensitive data. 
And, just like CCleaner, there’s more you can do with BleachBit than just clicking a single button.

Better than free, BleachBit is open source.

Comparison to APT version:
- Nicer GUI look
- With Abort function
- With many function not included in APT version (Shred path from clipboard,make chaff and etc)
- Clean deeper
- Official dark theme support
- Support showing debug messages

To run: Menu -> Accessories -> BleachBit
To run in a terminal: bleachbit
```

### <img src="/img/app-icons/btop++/icon-64.png" height=32> ***[btop++](https://github.com/Botspot/pi-apps/tree/master/apps/btop++)***
https://github.com/aristocratos/btop - Thanks to:
 - aristocratos and all contributers.
 - Crilum on GitHub for writing the scripts.<br />
ARM32/ARM64 - 18,641 Users!!
```
Awesome terminal resource monitor and task manager, similar to htop.

To run in a terminal: btop

btop shows CPU, memory, network, and disk usage, along with a task manager.
btop is also very user customizable, with different layouts and ways of displaying CPU, memory, network and disk usage.

If you want to look at screenshots of btop, go to the GitHub README.
```

### <img src="/img/app-icons/Clam Antivirus/icon-64.png" height=32> ***[Clam Antivirus](https://github.com/Botspot/pi-apps/tree/master/apps/Clam%20Antivirus)***
https://gitlab.com/dave_m/clamtk<br />
ARM32/ARM64 - 25,781 Users!!
```
Open-source antivirus for your pi
Run with the command "clamtk" or go to Menu > Utility > ClamTK.
 ∙ Open source
 ∙ Install it, set a schedule and forget it
 ∙ Scans your entire filesystem
 ∙ Moves suspicious files to quaratine 
 ∙ Has a GUI to control it
```

### <img src="/img/app-icons/CommanderPi/icon-64.png" height=32> ***[CommanderPi](https://github.com/Botspot/pi-apps/tree/master/apps/CommanderPi)***
https://github.com/Jack477/CommanderPi<br />
ARM32/ARM64 - 57,538 Users!!
```
Easy RaspberryPi4 GUI system management
Using CommanderPi, you can change overclock settings, bootloader settings, switch kernels, and view performance diagnostics.
To run: Menu -> Accessories -> CommanderPi
To run in a terminal: ~/CommanderPi/src/start.sh
```

### <img src="/img/app-icons/Disk Usage Analyzer/icon-64.png" height=32> ***[Disk Usage Analyzer](https://github.com/Botspot/pi-apps/tree/master/apps/Disk%20Usage%20Analyzer)***
https://apps.gnome.org/Baobab/ - Botspot<br />
Package app - 144,764 Users!!
```
Ever wonder where you put that big file, or why your SD card is full? Now you can, with a glance at a pie chart.
To run: Menu -> System Tools -> Disk Usage Analyzer
To run in a terminal: baobab
```

### <img src="/img/app-icons/Fastfetch/icon-64.png" height=32> ***[Fastfetch](https://github.com/Botspot/pi-apps/tree/master/apps/Fastfetch)***
https://github.com/fastfetch-cli/fastfetch<br />
ARM32/ARM64 - 8,029 Users!
```
Fastfetch is a neofetch-like tool for fetching system information and displaying it prettily.
It is written mainly in C, with performance and customizability in mind.

To run in a terminal (with default options): fastfetch

Run with all supported modules and find what interests you: fastfetch -c all.jsonc
Find all data that fastfetch detects: fastfetch -s <module> --format json
Display help messages: fastfetch --help
Generate config file based on command line arguments: fastfetch --arg1 --arg2 --gen-config
```

### <img src="/img/app-icons/GParted/icon-64.png" height=32> ***[GParted](https://github.com/Botspot/pi-apps/tree/master/apps/GParted)***
https://gparted.org - Botspot<br />
Package app - 174,428 Users!!
```
Graphically manage disk partitions
With GParted you can resize, copy, and move partitions without data loss, enabling you to:
- Grow or shrink your C: drive
- Create space for new operating systems
- Attempt data rescue from lost partitions

To run: Menu -> System Tools -> GParted
To run in a terminal: sudo gparted
```

### <img src="/img/app-icons/Mission Center/icon-64.png" height=32> ***[Mission Center](https://github.com/Botspot/pi-apps/tree/master/apps/Mission%20Center)***
https://missioncenter.io/<br />
ARM64 ONLY - 2,260 Users!
```
Beautiful and powerful task manager

Features:
   * Monitor overall or per-thread CPU usage
   * See system process, thread, and handle count, uptime, clock speed (base and current), cache sizes
   * Monitor RAM and Swap usage
   * See a breakdown how the memory is being used by the system
   * Monitor Disk utilization and transfer rates
   * Monitor network utilization and transfer speeds
   * See network interface information such as network card name, connection type (Wi-Fi or Ethernet), wireless speeds and frequency, hardware address, IP address
   * Monitor system fans (even the pi5's active cooler)
   * See a breakdown of resource usage by app and process
   * Supports a minified summary view for simple monitoring
   * Use hardware accelerated rendering for all the graphs in an effort to reduce CPU and overall resource usage
   * Uses GTK4 and Libadwaita
   * Written in Rust
```

### <img src="/img/app-icons/Neofetch/icon-64.png" height=32> ***[Neofetch](https://github.com/Botspot/pi-apps/tree/master/apps/Neofetch)***
https://github.com/dylanaraps/neofetch - App Credit: dylanaraps - (GitHub: https://github.com/dylanaraps)
Patches: theofficialgman<br />
ARM32/ARM64 - 43,952 Users!!
```
An aesthetically pleasing bash script to show system information.

To run in a terminal: 'neofetch'

This version of Neofetch is better than what can be found by default from APT. It correctly detects CPU and GPU info on ARM systems - details which are hidden in the official version.
```

### <img src="/img/app-icons/Pika Backup/icon-64.png" height=32> ***[Pika Backup](https://github.com/Botspot/pi-apps/tree/master/apps/Pika%20Backup)***
https://github.com/sophie-h/pika-backup - Thanks to:
 - @sophie-h on GitHub for creating this app
 - @Crilum on GitHub for adding this app to Pi-Apps<br />
ARM64 ONLY - 4,785 Users!
```
An easy way to backup all your drives. 

Doing backups the easy way. Plugin your USB drive and let the Pika do the rest for you.

 - Create backups locally and remote
 - Set a schedule for regular backups
 - Save time and disk space because Pika
 - Backup does not need to copy known data again
 - Encrypt your backups
 - List created archives and browse through their contents
 - Recover files or folders via your file browser

Pika Backup is designed to save your personal data and does not support complete system recovery. Pika Backup is powered by the well-tested BorgBackup software.

To run: Menu -> Accessories -> Pika Backup
To run in a terminal: flatpak run org.gnome.World.PikaBackup
```

### <img src="/img/app-icons/Pi Power Tools/icon-64.png" height=32> ***[Pi Power Tools](https://github.com/Botspot/pi-apps/tree/master/apps/Pi%20Power%20Tools)***
https://github.com/Botspot/Pi-Power-Tools<br />
ARM32/ARM64 - 46,850 Users!!
```
Easily edit RaspiOS image files with a suite of useful tools.
All features: Advanced Mount, Shrink, Expand, Flash, Boot in a VM, Download, Mount (View), Edit partitions, and Repair.

To run: Menu -> Accessories -> Pi Power Tools
To run in a terminal: ~/Pi-Power-Tools/home
```

### <img src="/img/app-icons/Plasma Discover/icon-64.png" height=32> ***[Plasma Discover](https://github.com/Botspot/pi-apps/tree/master/apps/Plasma%20Discover)***
https://apps.kde.org/discover/ - Botspot<br />
Package app - 17,875 Users!!
```
Easy to use app store for flatpak and apt packages
This is your classic GUI "app store", featuring screenshots, written reviews, and a one-click button to install new apps. It's geared toward desktop users and is not Raspberry Pi or ARM specific. Everything offered in it should work, and it is a good place to find easy-to-install apps that do not really need Pi-Apps to simplify the install process.

To run: Menu -> System Tools -> Discover
To run in a terminal: plasma-discover

By default, Discover will show a mix of apt packages and flatpaks, which can get pretty confusing. Also it seems to prefer apt packages, even though flatpak versions are generally newer.
To only see apt packages, run this: plasma-discover --backends packagekit
To only see flatpaks: plasma-discover --backends flatpak
```

### <img src="/img/app-icons/Snap Store/icon-64.png" height=32> ***[Snap Store](https://github.com/Botspot/pi-apps/tree/master/apps/Snap%20Store)***
https://snapcraft.io/store - Installation script and made by RPICoder<br />
ARM64 ONLY - 45,436 Users!!
```
Snaps are app packages for desktop, cloud and IoT that are easy to install, secure, cross‐platform and dependency‐free.
This makes it easy to find and install Snaps.

Beware that Snap packages can be slow and buggy, especially on Raspberry Pi computers. Many would advise finding non-Snap ways to install apps you use often.

To run: Menu -> Internet -> App Center
To run in a terminal: /snap/bin/snap-store
```

### <img src="/img/app-icons/Synaptic/icon-64.png" height=32> ***[Synaptic](https://github.com/Botspot/pi-apps/tree/master/apps/Synaptic)***
https://www.nongnu.org/synaptic/ - Botspot<br />
Package app - 80,250 Users!!
```
Advanced APT-package-management tool
To run: Menu -> Preferences -> Synaptic Package Manager
To run in terminal: sudo synaptic
```

### <img src="/img/app-icons/Syncthing/icon-64.png" height=32> ***[Syncthing](https://github.com/Botspot/pi-apps/tree/master/apps/Syncthing)***
https://syncthing.net - @theofficialgman on GitHub for the scripts<br />
ARM32/ARM64 - 5,926 Users!
```
A sync manager that syncs folders to different devices no matter where you are!

To run: Menu -> Internet -> Syncthing
To run in a terminal: syncthing
```

### <img src="/img/app-icons/SysMonTask/icon-64.png" height=32> ***[SysMonTask](https://github.com/Botspot/pi-apps/tree/master/apps/SysMonTask)***
https://github.com/KrispyCamel4u/SysMonTask - @KrispyCamel4u (GitHub) for the program
@ryanfortner (GitHub) for the scripts<br />
ARM32/ARM64 - 14,264 Users!!
```
Linux system monitor similar to the Windows task manager, written in Python.

To run: Menu -> System Tools -> SysMonTask
To run in a terminal: sysmontask
```

### <img src="/img/app-icons/Systemd Pilot/icon-64.png" height=32> ***[Systemd Pilot](https://github.com/Botspot/pi-apps/tree/master/apps/Systemd%20Pilot)***
https://github.com/mfat/systemd-pilot - Botspot<br />
ARM32/ARM64 - 2,999 Users!
```
Desktop application for managing systemd services. it can be described as a gui for systemctl.
Features:
- List system services on local machine or remote hosts
- Quickly deploy a new service using a template
- Start, Stop, Restart services, show status
- Easy search. Just start typing and the app will find relevant services
- Lightweight and easy on system resources (just a single Python script)

To run: Menu -> Preferences -> Systemd Pilot
To run in a terminal: systemd-pilot
```

### <img src="/img/app-icons/System Monitoring Center/icon-64.png" height=32> ***[System Monitoring Center](https://github.com/Botspot/pi-apps/tree/master/apps/System%20Monitoring%20Center)***
https://github.com/hakandundar34coding/system-monitoring-center - @hakandundar34coding (GitHub)
@ryanfortner (GitHub)<br />
ARM32/ARM64 - 39,922 Users!!
```
Graphical Linux System Monitor that provides information about CPU/RAM/Disk/Network/GPU performance, sensors, processes, users, startup programs, services and system info.

To run: Menu -> System Tools -> System Monitoring Center
To run in a terminal: system-monitoring-center
```

### <img src="/img/app-icons/Timeshift/icon-64.png" height=32> ***[Timeshift](https://github.com/Botspot/pi-apps/tree/master/apps/Timeshift)***
https://github.com/linuxmint/timeshift - app created by: teejee2008 
https://github.com/teejee2008/

maintenance taken on by linuxmint:
https://github.com/linuxmint/timeshift

Added and updated on pi-apps: Itai-Nelken and theofficialgman
https://github.com/Itai-Nelken/
https://github.com/theofficialgman<br />
ARM32/ARM64 - 13,425 Users!!
```
System restore tool for Linux that provides functionality similar to the System Restore feature in Windows and the Time Machine tool in Mac OS.
Creates filesystem snapshots using rsync+hardlinks, or BTRFS snapshots. Supports scheduled snapshots, multiple backup levels, and exclude filters. Snapshots can be restored while system is running or from Live CD/USB.

To run GUI: Menu -> Tools -> Timeshift
To run CLI interface from terminal: timeshift
```

### <img src="/img/app-icons/Update Buddy/icon-64.png" height=32> ***[Update Buddy](https://github.com/Botspot/pi-apps/tree/master/apps/Update%20Buddy)***
https://github.com/Botspot/update-buddy<br />
ARM32/ARM64 - 29,556 Users!!
```
Automatically check for APT updates on boot.
If anything can be upgraded, asks permission to upgrade.
To run: should run automatically on startup.
To run in a terminal: ~/update-buddy/onstartup.sh
```
## Terminals

### <img src="/img/app-icons/Alacritty Terminal/icon-64.png" height=32> ***[Alacritty Terminal](https://github.com/Botspot/pi-apps/tree/master/apps/Alacritty%20Terminal)***
https://alacritty.org/ - theofficialgman for building the debs.
barnumbirr on github for making the debian sources.<br />
ARM32/ARM64 - 6,893 Users!
```
A fast, cross-platform, OpenGL terminal emulator

Run from Menu: Menu -> System Tools -> Alacritty
Run from Terminal: alacritty
```

### <img src="/img/app-icons/Cool Retro Term/icon-64.png" height=32> ***[Cool Retro Term](https://github.com/Botspot/pi-apps/tree/master/apps/Cool%20Retro%20Term)***
https://github.com/Swordfish90/cool-retro-term<br />
ARM32/ARM64 - 12,015 Users!!
```
Simulates an old CRT terminal.
Yes, it's a usable pi@raspberrypi terminal emulator.

To run: Menu -> System Tools -> Cool Retro Term
To run in terminal: ~/cool-retro-term/cool-retro-term

Note: This is fully hardware accelerated as long as you have the GPU driver enabled in raspi-config (this is on by default).
```

### <img src="/img/app-icons/Guake Terminal/icon-64.png" height=32> ***[Guake Terminal](https://github.com/Botspot/pi-apps/tree/master/apps/Guake%20Terminal)***
https://guake.github.io/ - Botspot<br />
ARM32/ARM64 - 5,076 Users!
```
Guake is a top-down terminal, inspirated by the famous terminal used in Quake.

You can show and hide your terminal with a single key stroke, execute a command, and then go back to your previous task without breaking your workflow.

To run: Press F12. (Guake runs automatically on startup)
To run manually: Menu -> System Tools -> Guake Terminal
To run in a terminal: guake
```

### <img src="/img/app-icons/kitty/icon-64.png" height=32> ***[kitty](https://github.com/Botspot/pi-apps/tree/master/apps/kitty)***
https://sw.kovidgoyal.net/kitty/ - Original project:
Kovid Goyal
https://github.com/kovidgoyal/kitty

Pi-Apps packaging:
Alex Bowles<br />
ARM64 ONLY - 757 Users
```
The fast, feature-rich, GPU based terminal emulator.

Enjoy smooth performance, tabs and splits, advanced rendering, and extensive customisation. Perfect if you spend a lot of time in the terminal and want something faster and more capable than the default.

To run: Menu -> System Tools -> kitty
To run in a terminal: kitty
```

### <img src="/img/app-icons/Microsoft PowerShell/icon-64.png" height=32> ***[Microsoft PowerShell](https://github.com/Botspot/pi-apps/tree/master/apps/Microsoft%20PowerShell)***
https://learn.microsoft.com/powershell/ - Made by Microsoft [ Open Source Code ]
Ported by TurquoiseTNT<br />
ARM32/ARM64 - 10,431 Users!!
```
PowerShell is a cross-platform (Windows, Linux, and macOS) automation and configuration tool/framework that works well with your existing tools and is optimized for dealing with structured data (e.g. JSON, CSV, XML, etc.), REST APIs, and object models. It includes a command-line shell, an associated scripting language and a framework for processing cmdlets.

To run: Menu -> Accessories -> Microsoft PowerShell
In terminal: pwsh
```

### <img src="/img/app-icons/Tabby/icon-64.png" height=32> ***[Tabby](https://github.com/Botspot/pi-apps/tree/master/apps/Tabby)***
https://tabby.sh/ - Thanks to:
 - Eugeny and all contributors for creating Tabby!
 - @Jai-JAP on GitHub for armv7l and aarch64 upstream build support<br />
ARM32/ARM64 - 7,635 Users!
```
A terminal for a more modern age 
Tabby (formerly Terminus) is a highly configurable terminal emulator, SSH and serial client for Windows, macOS and Linux.

Run from Terminal: tabby
Run from Menu: Menu -> Accessories -> Tabby
```
## Tools

### <img src="/img/app-icons/AndroidBuddy/icon-64.png" height=32> ***[AndroidBuddy](https://github.com/Botspot/pi-apps/tree/master/apps/AndroidBuddy)***
https://github.com/Botspot/androidbuddy - Botspot<br />
ARM32/ARM64 - 20,154 Users!!
```
Share your keyboard, mouse, screen, internet connection, files, and more with your Android phone.

AndroidBuddy is useful for:
- Reducing eye strain and improving posture by using the phone on a larger screen.
- Moving big videos to your computer to delete them from the phone
- Sharing your fast ethernet connection with the phone (save data costs, can be much faster than WiFi)
- Responding to texts with a full size keyboard
- Copying and pasting links and other text between computer and phone
- Using the phone's internet connection. If your computer cannot find the WiFi network, or you want to use the phone's mobile data, this works even if Mobile Hotspot is not part of your cell plan.

To run: Menu > Accessories > AndroidBuddy
To run in a temrinal: ~/.local/share/androidbuddy/main.sh

NOTE: To use AndroidBuddy, your Android phone must be connected to your computer with a USB cable. If you know adb and scrcpy and want to help add Bluetooth support, contact Botspot.
```

### <img src="/img/app-icons/AntiMicroX/icon-64.png" height=32> ***[AntiMicroX](https://github.com/Botspot/pi-apps/tree/master/apps/AntiMicroX)***
https://antimicrox.github.io/ - Thanks to:
 - All contributers for creating AntiMicroX.
 - ryanfortner for his information on how to build AntiMicroX.
 - Crilum on GitHub for writing the install/uninstall scripts.<br />
ARM32/ARM64 - 9,979 Users!
```
A graphical program used to map keyboard buttons and mouse controls to a gamepad.

Useful for playing games with no gamepad support.

Run from Menu: Menu -> Accesories -> AntiMicroX
Run from Terminal: antimicrox
```

### <img src="/img/app-icons/BalenaEtcher/icon-64.png" height=32> ***[BalenaEtcher](https://github.com/Botspot/pi-apps/tree/master/apps/BalenaEtcher)***
https://etcher.balena.io/ - @theofficialgman (GitHub)
@Itai-Nelken (GitHub)
@ryanfortner (GitHub)<br />
ARM64 ONLY - 59,095 Users!!
```
Flash SD cards with a disk image. Many file types supported.
To run: Menu -> Accessories -> balenaEtcher
To run in a terminal: balena-etcher
```

### <img src="/img/app-icons/ckb-next/icon-64.png" height=32> ***[ckb-next](https://github.com/Botspot/pi-apps/tree/master/apps/ckb-next)***
https://github.com/ckb-next/ckb-next - @ryanfortner (GitHub)<br />
Package app - 1,063 Users
```
ckb-next is an open-source Linux driver for Corsair keyboards and mice.
Features include:
- Customizable key bindings
- Lighting and animation settings
- Adjustable DPI for mice
- and more!

To run: Menu -> Preferences -> ckb-next
To run in a terminal: ckb-next

**DISCLAIMER**: this is NOT an official Corsair product and does not come with a warranty. Also, not all Corsair products are fully supported. Use at your own risk.
```

### <img src="/img/app-icons/FF Multi Converter/icon-64.png" height=32> ***[FF Multi Converter](https://github.com/Botspot/pi-apps/tree/master/apps/FF%20Multi%20Converter)***
https://github.com/l-koehler/FF-converter - Thanks to Crilum on GitHub for writing the scripts.
Thanks to ilstad and l-koehler on GitHub and all Contributors for creating FF Converter!<br />
ARM32/ARM64 - 10,083 Users!!
```
Simple file conversions for audio, video, images and documents.

It uses FFmpeg for audio/video files, the ImageMagick software suite for image conversions and unoconv for document files.

The goal of FF Converter is to gather the most popular multimedia types in one application and provide conversion options for them easily through a user-friendly graphical interface.

To run: Menu -> Office -> FF Converter
To run in a terminal: ffconverter
```

### <img src="/img/app-icons/Flameshot/icon-64.png" height=32> ***[Flameshot](https://github.com/Botspot/pi-apps/tree/master/apps/Flameshot)***
https://flameshot.org/ - Flameshot.org for creating the tool + all github contributors
CleanMachine1 for the install scripts and suggestion
Itai-Nelken for finding the .deb files for installing
Chunky-Milk for hosting the .deb file in their Github<br />
ARM32/ARM64 - 18,093 Users!!
```
A simple tool to take screenshots of your screen or just parts of the screen. It is similar to Microsoft's Snipping Tool.

To run: Menu -> Graphics -> Flameshot
To use: find the flameshot icon in your taskbar (system tray) and click it to open Flameshot.
To run in a terminal: flameshot
```

### <img src="/img/app-icons/Geekbench 5/icon-64.png" height=32> ***[Geekbench 5](https://github.com/Botspot/pi-apps/tree/master/apps/Geekbench%205)***
https://www.geekbench.com/<br />
ARM32/ARM64 - 10,115 Users!!
```
Geekbench 5 is a cross-platform benchmark that measures your system's performance with the press of a button. 
How will your mobile device or desktop computer perform when push comes to crunch? 
How will it compare to the newest devices on the market? 
Find out today with Geekbench 5.

To run in a terminal: geekbench5
```

### <img src="/img/app-icons/Geekbench 6/icon-64.png" height=32> ***[Geekbench 6](https://github.com/Botspot/pi-apps/tree/master/apps/Geekbench%206)***
https://www.geekbench.com/<br />
ARM64 ONLY - 17,707 Users!!
```
Geekbench 6 is a cross-platform benchmark that measures your system's performance with the press of a button. 
How will your mobile device or desktop computer perform when push comes to crunch? 
How will it compare to the newest devices on the market? 
Find out today with Geekbench 6.

To run in a terminal: geekbench6
```

### <img src="/img/app-icons/Geekbench 7/icon-64.png" height=32> ***[Geekbench 7](https://github.com/Botspot/pi-apps/tree/master/apps/Geekbench%207)***
https://www.geekbench.com/<br />
ARM64 ONLY - 485 Users
```
Geekbench 7 is a cross-platform benchmark that measures your system's performance with the press of a button. 
How will your mobile device or desktop computer perform when push comes to crunch? 
How will it compare to the newest devices on the market? 
Find out today with Geekbench 7.

To run in a terminal: geekbench7
```

### <img src="/img/app-icons/Gnome Maps/icon-64.png" height=32> ***[Gnome Maps](https://github.com/Botspot/pi-apps/tree/master/apps/Gnome%20Maps)***
https://apps.gnome.org/Maps/ - Botspot<br />
Package app - 10,497 Users!!
```
Minimalistic maps program, requires an Internet connection
Gnome Maps gives you quick access to maps all across the world. It allows you to quickly find the place you’re looking for by searching for a city or street, or locate a place to meet a friend.

Maps uses the collaborative OpenStreetMap database, made by hundreds of thousands of people across the globe.

To run: Menu -> Accessories -> Maps
To run in a terminal: gapplication launch org.gnome.Maps
```

### <img src="/img/app-icons/iDescriptor/icon-64.png" height=32> ***[iDescriptor](https://github.com/Botspot/pi-apps/tree/master/apps/iDescriptor)***
https://idescriptor.github.io/ - Botspot<br />
ARM64 ONLY - 234 Users
```
Open-source management tool for iPads and iPhones
This is a native Linux alternative to iTunes and macOS. Simply connect your iDevice using a USB cable (or wireless pairing) and start browsing files, installing apps, viewing the display, or more advanced actions like checking battery health.

Features include:
- iFuse Filesystem Mount: Mount the device's filesystem and use it as a regular drive for reading and writing files.
- Wireless Gallery Import: Import photos wirelessly (requires the Shortcuts app on the iDevice).
- App Store: Download and install apps directly from the Apple Store (requires Apple ID sign-in).
- AirPlay / Live Screen: Cast your device screen to your computer.
- Virtual Location: Simulate GPS locations on your iDevice.
- Device Backups: Experimental support for backing up data from devices running iOS 13 and newer.
- Hardware Info: Read detailed battery information and check the authenticity of connected USB cables.
- SSH Terminal: Open a terminal on your jailbroken iDevice.

To run: Menu -> Accessories -> iDescriptor
To run in a terminal: flatpak run io.github.idescriptor.iDescriptor
```

### <img src="/img/app-icons/Imager/icon-64.png" height=32> ***[Imager](https://github.com/Botspot/pi-apps/tree/master/apps/Imager)***
https://www.raspberrypi.com/software/ - Botspot<br />
Package app - 683,625 Users!!
```
Raspberry Pi's official SD card imaging utility.
This includes many features and customizations you can make to the image before flashing, and is overall very reliable.
To run: Menu -> Accessories -> Imager
To run in terminal: rpi-imager
```

### <img src="/img/app-icons/KeePassXC/icon-64.png" height=32> ***[KeePassXC](https://github.com/Botspot/pi-apps/tree/master/apps/KeePassXC)***
https://keepassxc.org/ - @ryanfortner (GitHub) for the scripts
@raspbian-addons maintainers for the deb<br />
ARM32/ARM64 - 8,067 Users!
```
KeePassXC is a modern, secure, and open-source password manager that stores and manages sensitive information.

To run: Menu -> Accessories -> KeePassXC
To run in a terminal: keepassxc
```

### <img src="/img/app-icons/More RAM/icon-64.png" height=32> ***[More RAM](https://github.com/Botspot/pi-apps/tree/master/apps/More%20RAM)***
https://forums.raspberrypi.com/viewtopic.php?t=327238 - Botspot<br />
ARM32/ARM64 - 95,305 Users!!
```
Of course Pi-Apps lets you download more RAM!
Have you ever been using your Raspberry Pi when the screen froze? Most likely, your system ran out of RAM.
On default Raspberry Pi OS, freezes happen easily and suddenly. When the RAM fills up, the entire system becomes unresponsive. Many people think the only solution is to buy a Pi with more RAM, but THAT'S NOT TRUE and this app proves it.

This app uses ZRAM to increase the capacity of your RAM. ZRAM is a kernel module to compress data on-the-fly and store it in RAM. Here, we're using it to compress your RAM, then put it back into RAM. (only when necessary)

Some types of data compress better than others. On average, the ZSTD algorithm reaches a 3:1 compression-ratio, but in some cases it can approach 5:1! When used as Swap, this means that theoretically, one RAM chip can store 5 times as much memory! While real-world loads are unlikely to be compressible that much, the results are still impressive. In a recent test, Chromium was instructed to open 200 tabs. (mostly youtube videos)
When everything finished loading, Chromium had consumed 7GB of RAM. However, this test was performed on a Raspberry Pi with only 4GB of RAM! Without ZRAM, the screen would have frozen within seconds. But with ZRAM, the system was still very responsive.

What does this app do?
- This app will disable the default Swapfile. (By default, RPiOS comes with a pitiful 100MB swapfile that does barely anything) Disabling Swap reduces the number of writes to the SD card, boosting performance while increasing its lifetime.
- This app will set up ZRAM to extend the usable RAM, when necessary. How much ZRAM? It's calculated based on a 4:1 ratio of your devices available RAM. On a 1GB Pi, there will be 4GB of ZRAM; on a 4GB Pi there will be 16GB of ZRAM. Remember: this relies on data compression, so some situations may not be able to reach the full 4:1 compression ratio.
- This app will adjust a few kernel parameters to optimize RAM usage.
- Bonus feature: RAM-based temporary file storage. Use the new /zram folder instead of the /tmp folder to avoid writing to storage.
Of course, uninstalling this app will revert everything back to how it was.

How do I know if it's working? There are a few ways to check.
- You can run the htop command to see RAM and Swap usage. Htop will refresh itself every second, just like the Task Manager.
- You can install Conky from Pi-Apps. This will display the RAM and Swap usage on the desktop. Conky refreshes twice every second.
- To see more detailed ZRAM information and statistics, run the zramctl command.

Is this app better than the ZRAM tutorials on the Internet? Yes, much better. Not only is this app maximally optimized for low-RAM devices, it is the only configuration to regularly clear out orphaned page files. (this is a common issue with zram normally: because the kernel treats it as swap, memory from dead processes is not cleared out)
This page-flushing is achieved by splitting ZRAM into 4 equal parts. They rotate through a cleaning phase every 5 minutes, keeping active memory pages but dropping the inactive ones.

Overall, this app is designed to get the most out of ZRAM. Even if your device never gets close to running out of RAM, installing this app will unlock more room for file-caching, thereby improving performance while reducing reads and writes to storage.
```

### <img src="/img/app-icons/Nautilus/icon-64.png" height=32> ***[Nautilus](https://github.com/Botspot/pi-apps/tree/master/apps/Nautilus)***
https://apps.gnome.org/Nautilus/ - Botspot<br />
Package app - 93,812 Users!!
```
Feature-rich file manager for the GNOME desktop
To run: Menu -> Accessories -> Nautilus
To run in terminal: nautilus
```

### <img src="/img/app-icons/Nemo/icon-64.png" height=32> ***[Nemo](https://github.com/Botspot/pi-apps/tree/master/apps/Nemo)***
https://github.com/linuxmint/nemo - open-sorcerer64
linuxmint<br />
Package app - 23,270 Users!!
```
File manager and graphical shell for Cinnamon, also works well on other desktop environments.

Nemo is the official file manager for the Cinnamon desktop. It allows one to browse directories, preview files, and launch applications associated with them.
It is also responsible for handling the icons on the Cinnamon desktop. It works on local and remote filesystems. Several icon themes and components for viewing different kinds of files are available in separate packages.

To run: Menu -> Accessories -> Files
To run in terminal: nemo
```

### <img src="/img/app-icons/Node.js/icon-64.png" height=32> ***[Node.js](https://github.com/Botspot/pi-apps/tree/master/apps/Node.js)***
https://nodesource.com/ - Script by ilobilo
Script improved by Itai-Nelken<br />
ARM32/ARM64 - 27,647 Users!!
```
JavaScript code outside a web browser.
Node.js is used for all npm packages and is the foundation of Electron.
As usual, this app will keep it updated to the latest LTS release.

To run in a terminal: node
```

### <img src="/img/app-icons/Ollama GUI/icon-64.png" height=32> ***[Ollama GUI](https://github.com/Botspot/pi-apps/tree/master/apps/Ollama%20GUI)***
https://ollama.com - Botspot<br />
ARM64 ONLY - 8,142 Users!
```
Run LLMs like ChatGPT locally without the Internet
ChatGPT is a large language AI model that requires several GPUs to run, but other AI models are a lot smaller. Some have been compressed enough to fit in 8GB of RAM, meaning that you could ask a local AI questions without any internet connection. On a low-power computer, the writing speed will be slow, and the accuracy is worse than larger cloud models, but it is still useful in situations where you need some information and have high privacy standards or have no Internet connection.

I (Botspot) have optimized the install script here on Pi-Apps to do a lot more then just install the Ollama command-line tool. Installing Ollama from Pi-Apps will:
1. Install Ollama and set it to run with a low priority, to help with system responsiveness.
2. Pre-download the best 2 LLMs: Codellama:7b and Phi3:mini. Codellama is geared towards programming - perfect for getting help with linux commands or writing code. Phi3 is the best general-purpose ChatGPT equivalent I could find that runs decently.
3. This also installs my fork of a simple Python-based GUI that you can run from the menu. It is easier to navigate and has more features than the default command-line interface.

Feel free to search for more LLMs here: https://ollama.com/library
One you may want to try out is deepseek-r1:8b or llama3. Once you know the name of a model you want, just paste it into the download box in Ollama GUI's Settings.

NOTE: The pre-included models use about 6-7 GB of RAM. To prevent the screen from freezing up, make sure your device has that much available RAM before running this. It is recommended to close web browsers especially, and to install the More RAM app from Pi-Apps first, to give you a bit more buffer room. If your screen does freeze, don't panic, ollama usually times out and removes the model from RAM in about 5 minutes.

To run: Menu -> Education -> Ollama GUI
To run the GUI in a terminal: /opt/ollama-gui/ollama-gui-runner.sh
To run Ollama's CLI interface in a terminal: ollama
```

### <img src="/img/app-icons/Organic Maps/icon-64.png" height=32> ***[Organic Maps](https://github.com/Botspot/pi-apps/tree/master/apps/Organic%20Maps)***
https://organicmaps.app/ - Botspot<br />
ARM64 ONLY - 3,141 Users!
```
Free offline maps for everyone
The Linux version of Organic Maps has not reached feature parity with the Android and iPhone versions yet, and has not been optimized for mobile devices yet. Organic Maps is the ultimate companion app for travelers, tourists, hikers, and cyclists:

- Detailed offline maps with places that don't exist on other maps, thanks to OpenStreetMap
- Cycling routes, hiking trails, and walking paths
- Contour lines, elevation profiles, peaks, and slopes
- Turn-by-turn walking, cycling, and car navigation with voice guidance
- Fast offline search on the map
- Bookmarks and tracks export and import in KML, KMZ, GPX formats
- Dark Mode to protect your eyes
- Countries and regions don't take a lot of space
- Free and open-source

To run: Menu -> Education -> Organic Maps
To run in a terminal: flatpak run --branch=stable --arch=aarch64 --command=OMaps app.organicmaps.desktop
```

### <img src="/img/app-icons/Packet/icon-64.png" height=32> ***[Packet](https://github.com/Botspot/pi-apps/tree/master/apps/Packet)***
https://github.com/nozwock/packet<br />
ARM64 ONLY - 391 Users
```
A partial implementation of Google's Quick Share protocol that lets you send and receive files wirelessly from Android devices using Quick Share, or another device with Packet.

Packet may require Bluetooth to be enabled for some devices. The devices must be connected to a Wi-Fi network with mDNS.
```

### <img src="/img/app-icons/Passkey Fixer/icon-64.png" height=32> ***[Passkey Fixer](https://github.com/Botspot/pi-apps/tree/master/apps/Passkey%20Fixer)***
https://github.com/pando85/passless - passless by pando85 (https://github.com/pando85/passless)
Added to Pi-Apps by Botspot<br />
ARM64 ONLY - 25 Users
```
Use passkeys in Chromium and Firefox without a phone or a hardware security key
This installs passless, a software FIDO2 authenticator that your browser sees as a USB security key. (like Yubikey) No browser extension is needed, and this should work on all browsers and other apps.

How to use it: there is nothing to launch. passless runs in the background after you log in. When a website offers to create a passkey or sign in with one, choose the "security key" option in the browser's dialog, then click Accept on the notification that appears.

Your passkeys are stored encrypted in ~/.password-store/fido2, compatible with the pass password manager. The encryption key's passphrase is kept in your login keyring, the same way Chromium protects its saved passwords, so you never have to type it.

If no notification server is installed (Raspberry Pi OS has none), xfce4-notifyd is added so approvals show Accept/Deny buttons.

Notes:
- If Chromium asks you to turn on Bluetooth, just choose Cancel and it should work. On my device I can just ignore chromium's bluetooth question and just click Accept on the notification.
- A software authenticator is less secure than a hardware security key: anyone who gets full access to your user account can copy the passkeys.
- To check on the service from a terminal: systemctl --user status passless
```

### <img src="/img/app-icons/PeaZip/icon-64.png" height=32> ***[PeaZip](https://github.com/Botspot/pi-apps/tree/master/apps/PeaZip)***
https://peazip.github.io - @ryanfortner (GitHub)<br />
ARM64 ONLY - 13,555 Users!!
```
PeaZip is free file archiver utility, based on Open Source technologies of 7-Zip, p7zip, Brotli, FreeArc, PAQ, Zstandard, and PEA projects.

Cross-platform, full-featured but user-friendly alternative to WinRar, WinZip and similar general purpose archive manager applications, open and extract 200+ archive formats: 001, 7Z, ACE, ARC, ARJ, BR, BZ2, CAB, DMG, GZ, ISO, LHA, PAQ, PEA, RAR, TAR, UDF, WIM, XZ, ZIP, ZIPX, ZST - view full list of supported archive file formats for archiving and for extraction.

To run: PeaZip
To run in a terminal: flatpak run --file-forwarding io.github.peazip.PeaZip
```

### <img src="/img/app-icons/Pi-Apps Terminal Plugin (bash)/icon-64.png" height=32> ***[Pi-Apps Terminal Plugin (bash)](https://github.com/Botspot/pi-apps/tree/master/apps/Pi-Apps%20Terminal%20Plugin%20(bash))***
https://github.com/Itai-Nelken/PiApps-terminal_bash-edition - Created and added to pi-apps by Itai-Nelken<br />
ARM32/ARM64 - 8,481 Users!
```
Pi-apps terminal is a script that lets you use pi-apps from the terminal, its written in bash.
It has all the commands you will ever need:
'install' - install a app available in pi-apps.
'remove' - uninstall a app installed by pi-apps (uninstall also works).
'multi-install' - install multiple apps.
'multi-remove' - uninstall multiple apps (multi-uninstall also works).
'list-all' - list all the apps in pi-apps (note that this will also list apps that are not available for your OS).
'list-installed' - list all the apps installed by pi-apps.
'list-uninstalled' - list all the uninstalled apps.
'list-corrupted' - list all the corrupted apps.
'search' - usage: search "search-term". search a app available in pi-apps (note that this will show results from the description of the 'apps as well as their name).
'website' - usage: website "app-name". print the website of a app available in pi-apps.
'update' - update all pi-apps components.
'update-apps' - update all pi-apps apps only.
'gui' - launch pi-apps regularly.

and it makes life easier by eliminating the use of quotes for apps with a space in their name (unless you are using 'multi-install' or 'multi-uninstall').
```

### <img src="/img/app-icons/PiGro/icon-64.png" height=32> ***[PiGro](https://github.com/Botspot/pi-apps/tree/master/apps/PiGro)***
https://zestful-pigroxtrmo.wordpress.com/<br />
ARM32/ARM64 - 23,593 Users!!
```
A system configuration tool inspired by openSUSE's YaST but with the user-friendliness of Linux Mint. PiGro equips Raspberry Pi OS with graphical interfaces for tasks that would otherwise require the terminal. It is also optimized for Ubuntu, Ubuntu Mate, and MX Linux.

Features:
- System Monitor
- Easy access to system areas with elevated privileges
- Powerful update tools
- Desktop Environment (DE) Theme Changer
- Autostart Tool
- Software Center for APT, Pi-Apps & Flatpak
- Tuning & Overclocking section

To run: Menu -> System Tools -> PiGro
To run in a terminal: pigro-jci
```

### <img src="/img/app-icons/PiSafe/icon-64.png" height=32> ***[PiSafe](https://github.com/Botspot/pi-apps/tree/master/apps/PiSafe)***
https://github.com/RichardMidnight/pi-safe<br />
ARM32/ARM64 - 9,919 Users!
```
Create compressed image files.  Flash SD cards from a disk image. Many file types supported.
To run: Menu -> Accessories -> PiSafe
To run in a terminal: pisafe
```

### <img src="/img/app-icons/QR Code Reader/icon-64.png" height=32> ***[QR Code Reader](https://github.com/Botspot/pi-apps/tree/master/apps/QR%20Code%20Reader)***
https://github.com/hongquan/CoBang - Botspot<br />
ARM64 ONLY - 2,066 Users!
```
CoBang app - simple lightweight QR code and barcode scanner, uses the webcam.
Not sure if this is compatible with the Raspberry Pi Cameras, but it should work with those if you set one up as a normal video output device.
It also supports importing a picture of a QR code.

To run: Menu -> Graphics -> CoBang
To run in a terminal: flatpak run vn.hoabinh.quan.CoBang

Quick tip: In testing, it seems that the scanned URL is displayed below the bottom edge of the window. It is still there, but you cannot see it. And the scrollbar is one of those auto-hiding ones. To see the URL, you just need to scroll down, or increase the height of the program window.
```

### <img src="/img/app-icons/Scrcpy/icon-64.png" height=32> ***[Scrcpy](https://github.com/Botspot/pi-apps/tree/master/apps/Scrcpy)***
https://github.com/Genymobile/scrcpy<br />
ARM32/ARM64 - 29,828 Users!!
```
Connect and control your Android smartphone.
This is similar to a remote desktop, where you can view the device's screen and navigate it normally.

To run: Menu -> System Tools -> Scrcpy
To run in a terminal: scrcpy

Notes:
- For more info, run "scrcpy --help"
- The Android device requires at least API 21 (Android 5.0).
- Make sure you enabled ADB debugging on your device.
- The device needs to be connected to the same local network, or via USB.
- On some devices, you also need to enable an additional option to control it using keyboard and mouse.
- If you have issues, try to run the app a couple of times through Terminal.
```

### <img src="/img/app-icons/Screenshot/icon-64.png" height=32> ***[Screenshot](https://github.com/Botspot/pi-apps/tree/master/apps/Screenshot)***
https://gitlab.gnome.org/Archive/gnome-screenshot - Botspot<br />
Package app - 70,846 Users!!
```
Simple interface for capturing screenshots, similar to the Windows Snipping Tool.
NOTE: This does not work on Wayland!! Use Flameshot.

To run: Menu -> Accessories -> Screenshot
To run in terminal: gnome-screenshot
```

### <img src="/img/app-icons/TiLP/icon-64.png" height=32> ***[TiLP](https://github.com/Botspot/pi-apps/tree/master/apps/TiLP)***
http://lpg.ticalc.org/prj_tilp/ - @ryanfortner (GitHub)<br />
Package app - 2,489 Users!
```
TiLP is a linking program for Texas Instruments graphing calculators. It can transfer apps, programs, and more to a calculator.

To run: Menu -> Accessories -> TILP
To run in a terminal: tilp
```

### <img src="/img/app-icons/tldr/icon-64.png" height=32> ***[tldr](https://github.com/Botspot/pi-apps/tree/master/apps/tldr)***
https://tldr.sh/ - the main developer - dbrgn (Danilo Bargen)<br />
ARM32/ARM64 - 6,314 Users!
```
The tldr project is a collection of community-maintained help pages for command-line tools, that aims to be a simpler, more approachable complement to traditional man pages.

Run it by typing "tldr <command>" into terminal.

Maybe you are new to the command-line world? Or just a little rusty? Or perhaps you can't always remember the arguments to lsof, or tar?

It also is more digestable than man pages which blasts pages of useless stuff at you every time you use it.
```

### <img src="/img/app-icons/USBImager/icon-64.png" height=32> ***[USBImager](https://github.com/Botspot/pi-apps/tree/master/apps/USBImager)***
https://bztsrc.gitlab.io/usbimager/<br />
ARM32/ARM64 - 21,918 Users!!
```
A very minimal GUI app that can write compressed disk images to USB drives.
USBImager is a very useful and minimal app that works like etcher and Raspberry Pi imager but needs less resources, (it's less then 400kb).

To run from terminal, type: usbimager.
```

### <img src="/img/app-icons/VeraCrypt/icon-64.png" height=32> ***[VeraCrypt](https://github.com/Botspot/pi-apps/tree/master/apps/VeraCrypt)***
https://veracrypt.io/ - nielsbaloe on Github suggested this be added.
Botspot added it.<br />
ARM32/ARM64 - 11,507 Users!!
```
Open source disk encryption software
- Creates a virtual encrypted disk within a file and mounts it as a real disk.
- Encrypts an entire partition or storage device such as USB flash drive or hard drive.
- Encrypts a partition or drive where Windows is installed (pre-boot authentication).
- Encryption is automatic, real-time(on-the-fly) and transparent.
- Parallelization and pipelining allow data to be read and written as fast as if the drive was not encrypted.
- Encryption can be hardware-accelerated on modern processors.
- Provides plausible deniability, in case an adversary forces you to reveal the password: Hidden volume (steganography) and hidden operating system.
- More information about the features of VeraCrypt may be found in the documentation.

To run: Menu -> Accessories -> VeraCrypt
To run in a terminal: veracrypt
```

### <img src="/img/app-icons/VMware Horizon Client/icon-64.png" height=32> ***[VMware Horizon Client](https://github.com/Botspot/pi-apps/tree/master/apps/VMware%20Horizon%20Client)***
https://www.vmware.com/products/horizon<br />
ARM32 ONLY - 1,048 Users
```
VMware Horizon Client allows your end users to connect to their VMware Horizon View VM from a device of choice.

The Horizon Client app communicates with the View Connection Server, which acts as a broker between the client device and View desktops. Users enter credentials into Horizon Client and the View Connection Server authenticates them and then finds their virtual desktops.

IT administrators can also use Horizon Client and the View Connection Server to deliver Microsoft Remote Desktop Session Host (RDSH) desktops and applications from an RDSH farm or to deliver VMware ThinApp applications within Horizon View.

To run: Menu -> Internet -> VMware Horizon Client
To run in a terminal: vmware-view
```

### <img src="/img/app-icons/Windows Flasher/icon-64.png" height=32> ***[Windows Flasher](https://github.com/Botspot/pi-apps/tree/master/apps/Windows%20Flasher)***
https://github.com/Botspot/wor-flasher - Botspot<br />
ARM32/ARM64 - 58,768 Users!!
```
Install Windows 10 or Windows 11 on a Raspberry Pi SD card.
This tool is a 100% legal way to use any Debian or Ubuntu Linux operating system to flash a RPi's SD card with the necessary files to run Windows 10 or 11.

Usage is simple:
- Choose an operating system version. (Windows 11, Windows 10, Custom version)
- Choose what model Pi will be running Windows. (RPi4 or RPi3)
- Choose a language.
- Choose a storage drive to flash.
- Click Flash.
It's as simple as that. WoR-flasher takes care of the rest - downloading hundreds of files from Microsoft, generating a Windows image with them, importing the custom RPi drivers, enabling the WinPE environment, and much more. When finished, WoR-flasher will tell you exactly what to do next.

To run: Menu -> Accessories -> WoR-Flasher
To run the graphical interface in a terminal: ~/wor-flasher/install-wor-gui.sh
To run the command-line interface in a terminal: ~/wor-flasher/install-wor.sh

If you encounter problems, we recommend you run WoR-flasher in a terminal to catch any errors.
```

### <img src="/img/app-icons/Xfburn/icon-64.png" height=32> ***[Xfburn](https://github.com/Botspot/pi-apps/tree/master/apps/Xfburn)***
https://docs.xfce.org/apps/xfburn/start - @Rak1ta (GitHub)<br />
Package app - 39,515 Users!!
```
Xfburn is a tool to help burning CDs and DVDs. It fits well in the Xfce Desktop Environment but can be used anywhere.

To run: Menu -> Multimedia -> Xfburn
To run in terminal: xfburn
```
## Tools/Crypto

### <img src="/img/app-icons/Ducopanel/icon-64.png" height=32> ***[Ducopanel](https://github.com/Botspot/pi-apps/tree/master/apps/Ducopanel)***
https://github.com/ponsato/ducopanel - @ponsato (GitHub) for the program
@ryanfortner (GitHub) for the scripts<br />
ARM64 ONLY - 1,430 Users
```
Desktop app to manage Duino-Coin miners and tools.

You can upload the code to any Arduino board, mine with all the boards or with the ones you choose, mine with the PC (choosing the cores you want), and much more.
You can also connect to your official wallet and perform any operation without leaving the application, as well as see the live status of the network and servers.
This development makes everything related to DuinoCoin even easier, based exclusively on the official tools.

ElectronJs has been used for this purpose.

To run: Menu -> Accessories -> Ducopanel
To run in a terminal: ducopanel
```

### <img src="/img/app-icons/Feather Wallet/icon-64.png" height=32> ***[Feather Wallet](https://github.com/Botspot/pi-apps/tree/master/apps/Feather%20Wallet)***
https://featherwallet.org - Botspot
and austin2804 on discord for the description<br />
ARM32/ARM64 - 1,070 Users
```
Store Monero cryptocurrency with Feather Wallet - better experience than Monero GUI
Monero is a privacy currency, allowing easy money transfers to others without oppresive governments, hackers, or foreign adversaries knowing how much you sent or to whom.
Feather wallet allows you to store your currency securely. Usually this requires downloading the whole blockchain (Around 60gb for a pruned node), but Feather Wallet allows you to connect to remote nodes and will fetch the blockchain data very fast so you can get transacting quickly. It will check a list of nodes speed and pick the fastest one. Chances are if you have used the offical Monero GUI wallet you have experienced crashes, and sometimes annoying bugs. If you want a less buggy, more simple wallet Feather wallet is for you! It just works....

This site compares Feather to the official Monero wallet software: https://docs.featherwallet.org/guides/features

To run: Menu -> Internet -> Feather Wallet
To run in a terminal: /opt/feather.AppImage
```

### <img src="/img/app-icons/Monero GUI/icon-64.png" height=32> ***[Monero GUI](https://github.com/Botspot/pi-apps/tree/master/apps/Monero%20GUI)***
https://getmonero.org - Botspot<br />
ARM64 ONLY - 1,135 Users
```
Store Monero cryptocurrency with the official wallet software.
Monero is a privacy currency, allowing easy money transfers to others without oppresive governments, hackers, or foreign adversaries knowing how much you sent or to whom.
The Monero wallet software allows you to store your currency securely. Usually this requires downloading the whole blockchain (over 400GB for Bitcoin), but Monero wallet has "simple mode" which avoids taking up your disk space.

To run: Menu -> Internet -> Monero GUI
To run in a terminal: monero-wallet-gui
To run the CLI version in a terminal: monero-wallet-cli
```

### <img src="/img/app-icons/XMRig/icon-64.png" height=32> ***[XMRig](https://github.com/Botspot/pi-apps/tree/master/apps/XMRig)***
https://xmrig.com/ - Thanks to
 - Everyone who has contributed to XMRig!
 - Crilum on Github for writing install/uninstall scripts!
 - @GYKgamer on Github for suggesting this!<br />
ARM32/ARM64 - 3,739 Users!
```
Advanced cryptocurrency miner - for Monero and beyond
Supports RandomX, KawPow, CryptoNight, AstroBWT and GhostRider algorithms.

See the website for more information.

If you need an XMR wallet, go to https://wallet.mymonero.com/, create a wallet, and save the mnumonic somewhere safe. You will need the Wallet Address for Mining.

To run in a terminal: xmrig
This is assuming you set up the config file. Otherwise, you can add flags like this: 
xmrig -o gulf.moneroocean.stream:10032 -u YOUR_WALLET_ADDRESS

If you use the MoneroOcean pool, you can view the miner's performance by visiting https://moneroocean.stream

NOTE:
This is not a Bitcoin miner! Most XMRig users mine Monero - a cryptocurrency with exceptional privacy, security, and decentralization measures.
Monero is probably the best currency for PC mining, as its mining algorithm is specifically designed to thwart specialized mining equipment.
```
## Tools/Emulation

### <img src="/img/app-icons/Botspot Virtual Machine/icon-64.png" height=32> ***[Botspot Virtual Machine](https://github.com/Botspot/pi-apps/tree/master/apps/Botspot%20Virtual%20Machine)***
https://github.com/Botspot/bvm - Botspot<br />
ARM64 ONLY - 16,167 Users!!
```
Run Windows 11 in a high-speed virtual machine on Linux
BVM is a virtual machine optimized for Windows 11 on ARM hardware like Raspberry Pi. It downloads, converts, configures, installs, and debloats the OS automatically, and all that's needed from you is to watch and wait patiently.
The VM has copy and paste transfer support, audio and internet passthrough (including Wi-Fi btw), file synchronization, and optimized graphics. It runs about as fast as Windows installed on real hardware, but with more drivers and better flexibility.

In case that's not enough, BVM makes Windows 11 install 100% automatically, it removes Microsoft's bloatware apps and advertising, it disables the Microsoft account requirement, and it makes a few more tweaks to reduce RAM usage to around 900 MB on standby.
Highly recommended: Go install the More RAM app from Pi-Apps, to help avoid freezes due to low available RAM. It makes a big difference, especially with devices having 4GB of RAM or less.

To run the simplified graphical interface: Menu -> Office -> Botspot Virtual Machine
To see the help options for the full command-line interface: ~/.local/share/bvm/bvm help

NOTE: Report all issues and ask questions by clicking on the github.com link at the top of this window, then click on the Issues tab. It's also a good idea in general to read through the latest announcements to learn how to use BVM, along with other tips and tricks.
All frequently asked questions are answered here: https://github.com/Botspot/bvm/discussions/35
```

### <img src="/img/app-icons/Box64/icon-64.png" height=32> ***[Box64](https://github.com/Botspot/pi-apps/tree/master/apps/Box64)***
https://box86.org/ - ptitseb for creating box64
debs made by Pi-Apps-Coders development team<br />
ARM64 ONLY - 157,696 Users!!
```
Easily emulate x86_64 linux apps on ARM64.

Box64 lets you run x86_64 Linux programs (such as games) on non-x86_64 Linux systems, like ARM (host system needs to be 64bit little-endian).

Because Box64 uses the native versions of some "system" libraries, like libc, libm, SDL, OpenGL, and Vulkan, it's easy to integrate and use with most applications, and performance can be surprisingly high in many cases.

Box86/Box64 Game compatibility list: https://box86.org/app/

To run in a terminal: box64
```

### <img src="/img/app-icons/Box86/icon-64.png" height=32> ***[Box86](https://github.com/Botspot/pi-apps/tree/master/apps/Box86)***
https://box86.org/ - ptitseb for creating box64
debs made by Pi-Apps-Coders development team<br />
ARM32/ARM64 - 152,023 Users!!
```
Easily emulate x86 linux apps on ARM32.

Box86 lets you run x86 Linux programs (such as games) on non-x86 Linux, like ARM (host system needs to be 32bit little-endian).

Because Box86 uses the native versions of some "system" libraries, like libc, libm, SDL, OpenGL, and Vulkan, it's easy to integrate and use, and performance can be surprisingly high in some cases.

Box86/Box64 Game compatibility list: https://box86.org/app/

To run in a terminal: box86
```

### <img src="/img/app-icons/Hangover/icon-64.png" height=32> ***[Hangover](https://github.com/Botspot/pi-apps/tree/master/apps/Hangover)***
https://github.com/AndreRH/hangover - @AndreRH<br />
ARM64 ONLY
```
Hangover runs simple Win64 and Win32 applications on arm64 Linux. Only the application is emulated instead of a whole Wine installation.

Hangover can be used in place of the Wine app on Pi-Apps. It may be worth trying this to see if something that did not run on the emulated Wine will run here.
For example, one app (tested by Botspot) failed to launch the installer on emulated Wine (x64), got stuck installing on Hangover with the Box64 emulator, and successfully installed with the FEX emulator selected. (see how to select an emulator below)

If you have Wine installed already, clicking Install here will uninstall Wine first. Do note that installed applications and configuration left over from Wine in ~/.wine will need to be removed or renamed, as it appears Hangover cannot import it.

Examples on how to run:
$ wine your_x86_64_application.exe # Uses FEX for 64-bit apps
$ wine your_x86_application.exe # To use Box64 for 32-bit apps
$ HODLL=libwow64fex.dll wine your_x86_application.exe # To use FEX for 32-bit apps
$ HODLL=xtajit.dll taskset -c 1 wine your_x86_application.exe # To use QEMU for 32-bit apps (limited to 1 core to workaround a bug)

For more information see https://github.com/AndreRH/hangover/blob/master/README.md
```

### <img src="/img/app-icons/QEMU/icon-64.png" height=32> ***[QEMU](https://github.com/Botspot/pi-apps/tree/master/apps/QEMU)***
https://www.qemu.org/ - Added to Pi-Apps by Itai-Nelken
debs compiled and packaged using QEMU2DEB (tool by Itai-Nelken) by ryanfortner.<br />
ARM32/ARM64 - 16,156 Users!!
```
QEMU is a generic and open source machine emulator and virtualizer.
QEMU 6.1 for Buster, system QEMU for other distros (Bullseye is currently using 7.0).

To see all QEMU commands you can run: open a terminal, type 'qemu', and press the Tab key a couple times.
```

### <img src="/img/app-icons/Vdesktop/icon-64.png" height=32> ***[Vdesktop](https://github.com/Botspot/pi-apps/tree/master/apps/Vdesktop)***
https://github.com/Botspot/vdesktop - Botspot<br />
ARM64 ONLY
```
Boot any Linux image in a window, at native speed
Vdesktop boots a whole operating system from an image file, SD card, USB drive, or web link, and shows its desktop in a window. It is a container and not a virtual machine, so there is nothing to slow it down. Graphics acceleration, sound, internet, and copy and paste all work.
This is great for trying out another distro, testing a script on a clean install, or looking at an old SD card without having to reboot.

- More than 30 systems have been tested, including Raspberry Pi OS, Ubuntu, Kali, Manjaro, openSUSE, and Tails.
- Your image is not modified. All changes are stored separately, so you can go back to the original at any time, or keep several versions of the same system.
- Installation discs (.iso files) work too, and can install to a virtual drive.
- Many images on the web can boot without downloading them completely first.

To run: Menu -> System Tools -> Vdesktop
To run in a terminal: ~/.local/share/vdesktop/app/vdesktop
To see all options for the terminal: ~/.local/share/vdesktop/app/vdesktop help

NOTE: Windows, Android, and other systems that need their own kernel will not work. To run Windows, use the Botspot Virtual Machine app.
Systems made for Intel/AMD processors can boot, but they are emulated and much slower.
```

### <img src="/img/app-icons/Waydroid/icon-64.png" height=32> ***[Waydroid](https://github.com/Botspot/pi-apps/tree/master/apps/Waydroid)***
https://waydro.id/ - Botspot<br />
ARM64 ONLY - 3,129 Users!
```
Boot a full Android OS on systems running Wayland based desktop environments.
No virtualization or emulation involved, just a namespaces container, so the performance is indistinguishable from natively installing Android on the same hardware.

Installed apps will be added to the Menu, and can be run separately from the familiar Android UI.
This won't work on operating systems using X11, you must switch to Wayland.

To run: Menu -> Accessories -> Waydroid
To run in a terminal: waydroid show-full-ui

NOTE for touchscreen users: make sure to go into your touchscreen settings and enable multi touch, not mouse emulator.

SECURITY NOTE: For better compatibility with game controllers, this script enables udev and uevent access to Waydroid during installation. These options are usually off by default for people who want to test Android malware in a sandbox. To disable:
waydroid prop set persist.waydroid.udev false
waydroid prop set persist.waydroid.uevent false
```

### <img src="/img/app-icons/Wine (x64)/icon-64.png" height=32> ***[Wine (x64)](https://github.com/Botspot/pi-apps/tree/master/apps/Wine%20(x64))***
https://www.winehq.org/ - Wine Developers: https://wiki.winehq.org/Who%27s_Who
Box64 Developer: @ptitSeb on GitHub
Script Writer and Packager: @theofficialgman and other pi-apps contributors on GitHub<br />
ARM64 ONLY - 61,527 Users!!
```
Run x86 and x64 Windows apps with a box64-emulated version x86/x64 wine-9.17 (WOW64 mode enabled).
To run: wine path/to/file.exe
To configure wine: go to 'Wine configuration' in main menu or type in terminal: wine winecfg
Not all Windows applications will work under Wine. It's a good idea to check online if your program can run, or if something can be tweaked to make it work.

Note: x86 32bit applications use the new Wine WOW64 mode. The WOW64 mode allows for running x86 Windows applications on x86_64 without any x86 Linux userspace.
Note: This mode is experimental in Wine and Box64 support for x86 code still need some work. However, many applications already work.

Note: the applications installed with wine will appear under the wine category in the main menu, and they will stay there even after uninstalling wine.

Need support with running a game or app with wine and box64? Ask it on the Pi Labs Discord: https://discord.gg/JKNQXprqUd

Box86/Box64 Game compatibility list: https://box86.org/app/
```

### <img src="/img/app-icons/Wine (x86)/icon-64.png" height=32> ***[Wine (x86)](https://github.com/Botspot/pi-apps/tree/master/apps/Wine%20(x86))***
https://www.winehq.org/ - Wine Developers: https://wiki.winehq.org/Who%27s_Who
Box86 Developer: @ptitSeb on GitHub
Script Writer and Packager: @theofficialgman and other pi-apps contributors on GitHub<br />
ARM32 ONLY - 53,540 Users!!
```
Run x86 Windows apps with a box86-emulated version of x86 wine-9.17.
To run: wine path/to/file.exe
To configure wine: go to 'Wine configuration' in main menu or type in terminal: wine winecfg
Not all Windows applications will work under Wine. It's a good idea to check online if your program can run, or if something can be tweaked to make it work.

Note: the applications installed with wine will appear under the wine category in the main menu, and they will stay there even after uninstalling wine.

Need support with running a game or app with wine and box86? Ask it on the Pi Labs Discord: https://discord.gg/JKNQXprqUd

Box86/Box64 Game compatibility list: https://box86.org/app/
```
