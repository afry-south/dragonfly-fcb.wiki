# Introduction
This tutorial aims to get new developers started with the development environment for the Dragonfly FCB project. This includes configuration and usage of the Eclipse CDT IDE, GCC ARM Embedded Toolchain, OpenOCD debug suite etc.

The development environment setup presented is mainly aimed at Windows systems, but there definetly does seems to be Linux equivalents. For more detailed information, consult the respective software's support site, Google, StackOverflow etc.

### Page contents
* [Installing Eclipse CDT with GCC ARM Eclipse Plug-ins](#installing-eclipse-cdt-with-gcc-arm-eclipse-plug-ins)
* [Workspace configuration](#workspace-configuration)
* [Installing the GCC ARM Embedded Toolchain](#installing-the-gcc-arm-embedded-toolchain)
* [Build Tools (Windows users only)](#build-tools-windows-users-only)
* [Cloning the source code project with Git](#cloning-the-source-code-project-with-git)
* [Setup the board programming interface](#set-up-the-board-programming-interface)
* [Setting up debugging with ST-Link/V2 and OpenOCD in Eclipse](#setting-up-debugging-with-st-linkv2-and-openocd-in-eclipse)
* [USB COM Port](#usb-com-port)
* [Adding peripheral register debug with GNU ARM Eclipse Packs plug-in](#adding-peripheral-register-debug-with-gnu-arm-eclipse-packs-plug-in)
* [QEMU system emulator (not yet used)](#qemu-system-emulator-not-yet-used)
* [More information](#more-information)

# Installing Eclipse CDT with GCC ARM Eclipse Plug-ins
1. Make sure you have the latest version of Java installed on your computer.
2. Download the latest version of the _Eclipse CDT_ IDE package from https://eclipse.org/cdt/. If you previously have an Eclipse installation, make sure you have the _C/C++ Development Tools_ plug-in feature installed (go to _Help->Install new software..._). If you're using Linux, do not try to install using a package manager since you will likely get an outdated version of Eclipse.
3. Install the _GNU ARM Eclipse Plug-ins_ by going to _Help->Install new software..._. In the _Install_ windows, press _Add..._ and fill in:
<br>Name: _GNU ARM Eclipse Plug-ins_
<br>Location: _http://gnuarmeclipse.sourceforge.net/updates_
4. Select the top-level item named _GNU ARM C/C++ Cross Development Tools_ and press _Next_ to start the installation procedure

# Workspace configuration
Before using your Eclipse workspace, some recommended settings for it are provided here. The settings are accessed in Eclipse by going to _Window->Preferences_. Most of the suggested settings listed in this section can also be set as project-specific settings. If you do not wish to set these settings for the entire workspace, wait until you have the project in place and edit these settings for the project only then.

### Set auto-save when build and text encoding
In the _Preferences_ menu, go to _General->Workspace_

* Enable automatic save when building: Check the _Save automatically before build_ box
* Select text encoding to UTF-8: Look under _Text file encoding_ and select _Other: UTF-8_
* Set line delimeter type to Unix: Look under _New text file line delimiter_ and select _Other: Unix_

### Editor Settings
In the _Preferences_ menu, go to _General->Editors->Text Editors_.

* Set tab width to 4
* Uses spaces instead of tabs: Check the _Insert spaces for tabs_ box
* Enable line numbering: Check the _Show line numbering_ box
* Enable print margin: Check the _Show print margin_ box and set the margin to 80

### Set code style formatter
In the _Preferences_ menu, go to _C/C++->Code style->Formatter_. Since we are using a GNU compiler, it seems appropriate to set _Active profile_ to _K&R_.

### Build console settings
In the _Preferences_ menu, go to _C/C++->Build->Console_.

* Check the _Always clear console before building_, _Open console when building_, _Bring console to top when building_ and _Wrap lines on the console_ boxes.
* Increase _Limit console output_ to 5000 lines.

### Enable launching of previously launched application
In the _Preferences_ menu, go to _Run/Debug->Launching_. Under _Launch operation_, set _Always launch previously launched application_. This makes Eclipse use the previously launched debug configuration by default.

# Installing the GCC ARM Embedded Toolchain
Download and install the latest release of  the GCC ARM Embedded Toolchain from https://launchpad.net/gcc-arm-embedded

### Windows
1. Download the latest release's .exe file and start the installation.
2. It is recommended to **not** change the install path,since the GNU ARM Eclipse plug-in tries to automatically discover the toolchain in this default location.
3. In the final window be sure you disable adding the toolchain path to the environment.

### Linux
_The instructions below have been copied from the GNU ARM Eclipse Plug-in website._

The following steps were performed on Ubuntu 14.04 LTSx64. Adjust them accordingly for other distributions.

Since the toolchain executables are 32-bit apps, when running on 64-bit machines, be sure you install the following 32-bit libraries (for different versions check the toolchain README for the actual list):
`sudo apt-get install lib32z1 lib32ncurses5 lib32bz2-1.0`

On Ubuntu 15.04 the following libraries are required:
`sudo apt-get install lib32ncurses5`

On Ubuntu 12 LTSx64 all 32-bit libraries were packed in ia32-libs, so you can also use, but be prepared to get a lot of useless libraries:
`sudo apt-get install ia32-libs`

* Download the latest Linux install tarball file (currently gcc-arm-none-eabi-4_8-2014q1-20140314-linux.tar.bz2)
* Locate the file (usually in the Home/Downloads folder)
* Decide on a location to install the toolchain; the recommended folder is /usr/local
* Unpack the archive in the destination folder

Note: It is highly recommended to do not use a different install path, since the plug-in tries to automatically discover the toolchain in this default location.
`cd /usr/local`
`sudo tar xjf ~/Downloads/gcc-arm-none-eabi-4_8-2014q1-20140314-linux.tar.bz2`

# Build Tools (Windows users only)
These build tools are only required if you're running Eclipse on a Windows system and provides **make** and **rm** operations required by the Eclipse external builder.

1. Download the Build Tools from here for 32 or 64 bit Windows:  http://sourceforge.net/projects/gnuarmeclipse/files/Build%20Tools/
2. Install the Build Tools

Build Tools adds a Windows registry key during installation which is automatically detected by Eclipse.

# Cloning the source code project with Git
The source code is version controlled using git, hosted on github.com. Using a git client, such as _GitBash_ or `cygwin`, the following command is used to download a local copy of the master branch source code. Make sure you name your project folder _dragonfly-fcb_, since the project makes use of workspace-relative paths for includes and source.

`git clone https://github.com/afconsult-south/dragonfly-fcb.git [path/to/local/eclipse/workspace]/dragonfly-fcb`

You also have to clone project _dragonfly_ to get some include files used by both FCB and FMS.

`git clone https://github.com/afconsult-south/dragonfly.git [path/to/local/eclipse/workspace]/dragonfly`

Alternatively, a git client with a GUI can be used, such as _SourceTree_. There is also a git plug-in (EGit) for Eclipse, which could be used for an even more Eclipse-integrated environment.

### EGit Eclipse plug-in for Git
1. In Eclipse, go to _Help->Install new software..._.
2. Enter _http://download.eclipse.org/egit/updates_ in the _Work with_ field and press enter.
3. Install the _Eclipse Git Team Provider_ plug-in
4. Make sure the project is connected to the version control system by right-clicking the project in Eclipse and going to _Team->Share project_. If the project is already shared, all version control operations should already be visible, but if not, share the project.

If your repository has already been cloned to the hard drive, go to `File->Import->Git->Projects from Git->Next->Existing local repository` and select the folder where the `.git` folder of your cloned repository resides.

# Building the project
Import the project to the Eclipse workspace by going to _File->Import..._ and selecting _General->Existing Projects into workspace_.

If everything has been performed correctly at this stage, you should be able to build the project in Eclipse. Go to _Project->Build All_ to perform a build, or press `Ctrl B`

As a sidenote, it is recommended to create your own working set to include only relevant files in the Eclipse project view.

# Set up the board programming interface

### Windows
To program the STM32F3Discovery board, the following is needed:
* The latest _ST-Link/V2 Drivers_ (Windows executable)
* The _STM32 ST-Link Utility_
Both are available on ST's site: [Link to ST](http://www.st.com/content/st_com/en/products/development-tools/hardware-development-tools/development-tool-hardware-for-mcus/debug-hardware-for-mcus/debug-hardware-for-stm32-mcus/st-link-v2.html)

After building the project, an executable file should be available in the current configuration folder (Debug for instance). This is the executable that can now be programmed to the board microcontroller using the ST-Link/V2 SWD interface. This is done by:

1. Connect the board's USB ST-Link port to your computer's USB port.
2. Start the _STM32 ST-Link Utility_ program
3. Press _Target->Connect_
4. Press _Target->Program_ and locate the .hex or .bin file you want to program to the device.

### Linux
Although no official drivers exist for Linux, OpenOCD provides support for the ST-Link/V2. Read more: http://gnuarmeclipse.livius.net/blog/openocd-install/#ST-LINKV2

# Setting up debugging with ST-Link/V2 and OpenOCD in Eclipse
OpenOCD (Open On-Chip Debugger) is a debugging software suite supporting many debug probes and interfaces. It does not have a stable binary or branch to use. However, the guys at GNU ARM Eclipse have provided stable releases that work well with GNU ARM Eclipse, which can be downloaded here: http://sourceforge.net/projects/gnuarmeclipse/files/OpenOCD/

1. Download and install OpenOCD using the link above.
2. _Probably preconfigured but check for correct values:_ In Eclipse, specify where the OpenOCD executable is located on your machine. Go to _Window->Preferences_ and proceed to _Run/Debug->String Substitution_ and edit the _openocd_path_ Value to your OpenOCD installation bin folder (on Windows this will be something like `C:/Program Files/GNU ARM Eclipse/OpenOCD/0.9.0-201505190955/bin`).
3. Rebuild the project and make sure the executable .elf file is present.
4. To create a debug configuration, go to _Run->Debug Configurations_. Create a new _GDB OpenOCD Debugging_ debug/launch configuration
5. In the _Main_ tab, the project name and executable .elf file should already be present if project was built earlier
6. Go to the _Debugger_ tab and verify that _Config options:_ contains `-f board/stm32f3discovery.cfg`
7. Try to start the debugging in Eclipse with your OpenOCD configuration (your device must be connected).

## Troubleshooting OpenOCD
If you get the following error message:

    Error: open failed
    in procedure 'init'
    in procedure 'ocd_bouncer'

try inserting the USB cable in to another port on your PC. The root cause is that the [ST-Link/V2 doesn't work well in USB 3.0 ports on Windows 7, but some ports in the PC aren't 3.0](http://www.mikrocontroller.net/topic/369229).

If you're getting an error message containing `LIBUSB_ERROR_ACCESS`, then try running Eclipse as superuser: `sudo ./eclipse`

# USB COM Port
## Drivers
### Windows
To communicate with the STM32F3Discovery FCB over a COM port, the _STM32 Virtual COM Port Driver_ must be installed. There are separate drivers for 32 and 64 bit Windows, which can be downloaded from the repository (STM32_VCP_Drivers.zip file).

### Linux
Make sure the USB device is has correct permissions if the device /dev/ttyACM0 does not show up when connected.

    sudo vi /etc/udev/rules.d/99-stlink.rules

with the following content

    ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", ENV{ID_MM_DEVICE_IGNORE}="1"
    ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", ENV{MTP_NO_PROBE}="1"
    ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0666"
    ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", MODE="0666"

and restart the daemon

     sudo udevadm control --reload-rules

## Terminal program
1. Download and install Putty, Termite or equivalent program for serial COM port communication. Link to Termite: http://www.compuphase.com/software_termite.htm
2. Connect an USB cable from your PC to the USB connector labelled _USB USER_ on the STM32F3Discovery device. A new COM port number should appear in your terminal program. If you are unsure of which COM port to use, check under _Ports_ in the _Device Manager_ in Windows. In Linux, use for instance `dmesg | grep tty`.
3. Select the correct COM port in your terminal program and configure communication according to the specifications listed below:
* Baudrate: 115200
* Data bits: 8
* Stop bits: 1
* Flow control: None
* Parity: No

If communication has been established, entering `help` will show a list of available commands.

# Adding peripheral register debug with GNU ARM Eclipse Packs Plug-in
1. Make sure the _GNU ARM C/C++ Packs_ was previously installed when installing the GNU ARM Eclipse Plug-in. If not, go to _Help->Install new software..._ and search the GNU ARM Eclipse Plug-in site for it.
2. Open the C/C++ Packs Perspective in Eclipse and press Refresh to fill in a list with available packs. This may take a few minutes.
3. Download the packs for _STM32F3 Series_ under STMicroelectronics by opening the packs folder installing the content (right click and press install).
4. Associate the project with the STM32F3Discovery device by going to project _Properties->C/C++ Build->Settings/Devices_ and selecting _STM32F3-Discovery_ under _Boards_. 

# QEMU system emulator (Currently, the STM32F3 board is not supported!)
IMPORTANT NOTE: GNU ARM Eclipse QEMU does not seem to support our board at the moment... However, development seems to be under way and hopefully won't be too long before the amount of supported board is expanded for ARM Cortex-Mx cores.

Note: Before installing and configuring QEMU, the GNU ARM Eclipse Packs Plug-in must already be installed and configured. See the topic on _Adding peripheral register debug with GNU ARM Eclipse Packs Plug-in_ in this Wiki page.

1. Download and install the latest GNU ARM Eclipse supported QEMU version from here: http://sourceforge.net/projects/gnuarmeclipse/files/QEMU/
2. In Eclipse, go to _Window->Preferences->Run/Debug-QEMU_ and press _Restore Defaults_ to set the QEMU installation path. If a path is not found, try to restart Eclipse first. Verify that both executable name and folder fields are correct.
3. Build the project and make sure executable file(s) are created.
4. Create a new debug configuration by going to _Run->Debug configurations..._ and create a new _GDB QEMU Debugging_ configuration. Everything should already be filled out, but make sure the .elf executable is entered under the _Main_ tab and that the correct device is entered under _Debugger_ (if not, a list of supported boards and devices appear when starting a QEMU debug session). 
Board: STM32F3-Discovery
Device: STM32F303VC

# More information
* The _GNU ARM Eclipse_ website provides detailed information on Eclipse, the GNU ARM Eclipse plug-in, debugging, QEMU and more. Link: http://gnuarmeclipse.livius.net/
* The _GCC ARM Embedded_ site provides information on the toolchain. Link: https://launchpad.net/gcc-arm-embedded
* EGit Eclipse plug-in site: http://www.eclipse.org/egit/