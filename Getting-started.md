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

### COM Port
To communicate with the STM32F3Discovery FCB over a COM port, the _STM32 Virtual COM Port Driver_ must be installed. It can be downloaded from here: [http://www.st.com/web/en/catalog/tools/PF257938](http://www.st.com/web/en/catalog/tools/PF257938)