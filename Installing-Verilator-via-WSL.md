## WSL(Ubuntu) Installation
* Install Windows Subsystem for Linux by running your PowerShell in Administrator mode. 
<img src = "https://github.com/muneeb-mbytes/verilator/assets/67193041/d3d07287-cfdc-4c66-824f-b4e47ea504ae" width = "50%" height = "50%"> <br>
By default, Ubuntu is the default Linux distribution that will get installed.
```cmd
wsl --install
```
* Reboot your system after Installation
* After reboot you must enter a username and password for your Ubuntu system when prompted.<br>
💡Note: You can launch Ubuntu from: 
  * By typing Ubuntu in Windows Search.<br> <img src = "https://github.com/muneeb-mbytes/verilator/assets/67193041/e303aaf0-7e6b-4663-94a4-f86c992d011d" width = "50%" height = "50%">
  * ``Ctrl+Shift+4`` in terminal which opens a new tab running Ubuntu.<br> <img src = "https://github.com/muneeb-mbytes/verilator/assets/67193041/cbe204aa-296f-4bea-8232-fd19e5292423" width = "50%" height = "50%">
  * cmd(Command Prompt) by typing ``Ubuntu``.<br> <img src = "https://github.com/muneeb-mbytes/verilator/assets/67193041/750b156f-97bb-4832-a669-1f159499928a" width = "50%" height = "50%">
***

## Accessing Files
* The working directory for Linux can be accessed from here:<br><img src = "https://github.com/muneeb-mbytes/verilator/assets/67193041/6995d02a-6946-4b0c-92c6-050f41c8855f" width = "20%" height = "20%">
<br>Linux > Ubuntu > Home > "your_username"<br>
💡Note: Right click on "your_username" folder and save it to quick access to make it easier to transfer files to your Linux Working Directory

### Before Installing Verilator
⚠️**It is a best practice to update and upgrade your OS for common tools and utilities before proceeding. The commands for update and upgrade are:**
```bash
sudo apt-get update
sudo apt-get upgrade
```

## Verilator Installation
### Installing Prerequisites
```bash
sudo apt-get install git gcc perl python3 make autoconf g++ flex bison ccache \
libgoogle-perftools-dev numactl perl-doc \
libfl2 \
libfl-dev \
zlib1g zlib1g-dev help2man
```
### Installing Verilator via Git Quick Install
```bash
git clone https://github.com/verilator/verilator
cd verilator
autoconf
./configure
make
sudo make install
```
### Installing gtkwave
```bash
sudo apt-get install gtkwave
```