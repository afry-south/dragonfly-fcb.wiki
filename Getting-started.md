### Checking out the code
1. Install a git client (such as Git Bash or SourceTree)

### Installation and configuration
1.	Download ARM GCC (https://launchpad.net/gcc-arm-embedded/)
2.	Download CooCox CoIDE (http://www.coocox.org/)
3.	Download STM32 ST-LINK Utility (http://www.st.com/web/en/catalog/tools/PF258168)
4.	Install ARM GCC
5.	Install CoIDE
6.	Configure CoIDE to point to ARM GCC  (In CoIDE, go to: Project->Select Toolchain Path)
7.	Install STM32 ST-LINK Utility
8.	Plug in USB cable from PC to ST-LINK on discovery board
9.	If STM32 ST-LINK isn't discovered by Windows, try another USB port.

### To come
Set up environment with GCC for ARM, Eclipse IDE, OpenOCD Debugger and Git. More details on compiler/linker commands, project settings and git usage (see also ToolsTipsTricks).
Read more: http://gnuarmeclipse.livius.net/

## What you will need
- Java
- Eclipse CDT
- GCC ARM Embedded Toolchain
- GNU ARM Eclipse Plug-in (downloadable through Eclipse Plug-in Manager)
- GNU ARM Eclipse Build Tools (needed by Windows systems only)
- OpenOCD Debugger
- ST-Link/V2 Drivers
- STM32 ST-Link Utility
- Egit plig-in for Git

## Installing Eclipse CDT with GCC ARM Eclipse Plug-ins
1. Make sure you have the latest version of Java installed on your computer.
2. Download the latest version of the _Eclipse CDT_ IDE package from https://eclipse.org/cdt/. If you previously have an Eclipse installation, make sure you have the _C/C++ Development Tools_ plug-in feature installed (go to _Help->Install new software..._).
3. Install the _GNU ARM Eclipse Plug-ins_ by going to _Help->Install new software..._. In the _Install_ windows, press _Add..._ and fill in:
<br>Name: _GNU ARM Eclipse Plug-ins_
<br>Location: _http://gnuarmeclipse.sourceforge.net/updates_
4. Select the top-level item named _GNU ARM C/C++ Cross Development Tools_ and press _Next_ to start the installation procedure

## Workspace configuration

## Build Tools
These build tools are only required if you're running Eclipse on a Windows system and provides **make** and **rm** operations required by the Eclipse external builder.

1. Download the Build Tools from here for 32 or 64 bit Windows:  http://sourceforge.net/projects/gnuarmeclipse/files/Build%20Tools/
2. Install the Build Tools

That should be it as the Build Tools adds a Windows registry key during installation which is automatically detected by Eclipse.

## Installing the GCC ARM Toolchain

## Checking out the source code project

## Setting up debugging with ST-Link/V2 and OpenOCD in Eclipse
Eclipse OpenOCD debug settings bla bla

## Egit plugin for Git

## COM Port
### Windows
To communicate with the STM32F3Discovery FCB over a COM port, the _STM32 Virtual COM Port Driver_ must be installed. There are separate drivers for 32 and 64 bit Windows, which can be downloaded from the repository (STM32_VCP_Drivers.zip file).

### Linux
Try to use the built-in com port driver

### Terminal
Termite, Putty or equivalent

## More information
* The _GNU ARM Eclipse_ website provides detailed information on Eclipse, the GNU ARM Eclipse plug-in, debugging and more. Link: http://gnuarmeclipse.livius.net/
* The _GCC ARM Embedded_ site provides information on the toolchain. Link: https://launchpad.net/gcc-arm-embedded