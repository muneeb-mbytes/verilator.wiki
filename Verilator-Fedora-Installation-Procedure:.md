# Steps to install Verilator
(``Ctrl+Alt+T`` to open a Terminal)

* ```bash
sudo dnf install git help2man perl python3 make autoconf g++ flex bison ccache numactl perl-doc
```
_(In the below image, the packages were already installed. When prompted for password, enter password and when prompted to yes or no, ``y/n``, type ``y``)_
![image](https://github.com/muneeb-mbytes/verilator/assets/126483491/eaa76f8c-890d-4d88-8a47-26fe287a0f66)

* git clone https://github.com/verilator/verilator
* unset VERILATOR_ROOT    # For bash
* unsetenv VERILATOR_ROOT  # For csh
* cd verilator
*  autoconf
* /configure
* make
* sudo make install
* sudo dnf install gtkwave

# Steps to run Verilator

* verilator --binary < filename >.sv

( For more arguments: https://verilator.org/guide/latest/exe_verilator.html# )
* For including waveforms: verilator --binary --trace < filename >.sv

(Note: Make sure you include $dumpfile(“dump.vcd”); $dumpvars; in your testbench file.)
*  Once the target has been verilated, an object will be generated in /obj_dir/.
*   Run the object: ./obj_dir/V < filename >
*  Access waveforms: gtkwave dump.vcd
