# Steps to install Verilator

* ``Ctrl+Alt+T`` to open a Terminal

* Copy paste the below text into the terminal
```bash 
sudo dnf install git help2man perl python3 make autoconf g++ flex bison ccache numactl perl-doc
```
_(In the below image, the packages were already installed. When prompted for password, enter password and when prompted to install, ``y/n``, type ``y``)_
![image](https://github.com/muneeb-mbytes/verilator/assets/126483491/eaa76f8c-890d-4d88-8a47-26fe287a0f66)

* Create a clone of verilator
```bash
git clone https://github.com/verilator/verilator
```
![image](https://github.com/muneeb-mbytes/verilator/assets/126483491/b11ef41d-7490-4796-b10f-57818318fee9)

* If your terminal uses bash, run
```bash
unset VERILATOR_ROOT    # For bash
```

* However, if your terminal uses csh, run
```csh
unsetenv VERILATOR_ROOT  # For csh
```

* Enter verilator directory
```bash
cd verilator
```
* Autoconf will create the configuration tool for verilator
```bash
autoconf
```
* Run the configuration tool
```bash
./configure
```
* Build verilator
```bash
make
```
* Install the verilator binary
```bash
sudo make install
```
* Install gtkwave
```bash
sudo dnf install gtkwave
```

# How to use verilator

Verilate:- _The process of compiling a SystemVerilog/Verilog file into a binary/C++ file._

In order to observer the output of an sv/v code, we must first verilate it. This can be done using the following command:

```bash
verilator --binary <filename>.sv
```
To include waveform generation: 
```bash
verilator --binary --trace <filename>.sv
```
(Note: Please include the below block in your testbench file if you want waveform generation)
```verilog
initial begin
  $dumpfile(“dump.vcd”); 
  $dumpvars;
end
```
(Please refer to https://verilator.org/guide/latest/exe_verilator.html for more arguments like --binary and --trace)

* Once the target file has been verilated, an object will be generated in ``obj_dir/``.
* Run the object: 
```bash
./obj_dir/V<filename>
```
* To run waveforms:
```bash
gtkwave dump.vcd
```
