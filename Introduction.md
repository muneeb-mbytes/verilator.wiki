## VERILATOR

Verilator is a free,high performance and open-source software tool which converts a Hardware description language to a cycle-accurate behavioral model in C++ or System C that after compiling can be executed.

* Verilator is not a traditional simulator but is like a compiler which compiles the code.

* It can handle all versions of Verilog and also some SystemVerilog and achieves that speed by generating highly optimized C++ code from a given hardware design and is closer to synthesis than event-driven simulation.

* Verilog was the new Synthesis Language and C++ or System verilog is the Test-bench Language

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/108125369/18f637c0-97a7-44b6-bf9f-764a8104005c">


## History Of Verilator

* Verilator was born in 1994 by by Paul Wasson

* In 2001, Wilson Snyder took the kit, added a SystemC mode, and called it Verilator2. This was the first packaged public release.

* In 2002, Wilson Snyder created Verilator 3.000 by rewriting Verilator from scratch in C++. This added many optimizations, yielding about a 2-5x performance gain.

* In 2009, major SystemVerilog and DPI language support was added.

* In 2018, Verilator 4.000 was released with multithreaded support.

* In 2019, Verilator joined the CHIPS Alliance.

* In 2022, Verilator 5.000 was released with IEEE scheduling semantics, fork/join, delay handling, DFG performance optimizations, and other improvements.



## Why Verilator and Where is it used?

* Outperforms many commercial simulators as Verilator promotes Faster RTL Development and verilog is a standard language where the waveform looks the same across RTL or SystemC.

* Supports automatically partitioning designs into single and multi threaded output models improving the performance.

* Community driven, Professionally supported and Openly Licensed that is its guided by the CHIPS Alliance and Linux Foundations.

* Also one of the key tools in the ASIC and FPGA ecosystem, which Antmicro is actively using and developing.

* Widely used by industries and academic deployment like Arm and RISC-V vendor IP 

**Note:**

Single threaded processes contain the execution of instructions in a single sequence. In other words, one command is processes at a time.

Multi threaded processes allow the execution of multiple parts of a program at the same time.


<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/108125369/04e41d31-3389-43e4-a7d4-ce764d88732e">

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/7e514282-d1fe-415a-8f8f-7620c33ba77d">


## How a Verilator works?

![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/b2d70b92-9fc4-4167-b141-0211a6162c1b)

* The verilator executable is invoked with parameters similar to GCC (GNU Compiler collection is a compiler supporting various programming languages) or other simulators such as Cadence Verilog-XL/NC-Verilog, or Synopsys VCS.

* So the Verilator reads the specified SystemVerilog or RTL code, lints it (statically analysing the designs for issues or errors),optionally adds coverage and waveform tracing support, and compiles the design into a source-level multi threaded C++ or SystemC model.

* Then the resulting model’s code is output as .cpp and .hfiles.

**Note:** This is referred to as “Verilating”, and the process is “to Verilate” where as the output is a “Verilated” model.

* For simulation, a small-user written C++ wrapper file is required, the“wrapper”. This wrapper defines the C++ main function and instantiates the Verilated model as a C++/SystemC object.

* The C++ wrapper thus creates a runtime library provided by Verilator and are compiled  to create a simulation executable performing the actual simulation during simulation runtime.

* The executable may also generate waveform traces of the design that may be viewed. It may also create coverage analysis data for post-analysis.


<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/108125369/753031b6-1b41-49ec-aac4-9e686d5322e0">


## Verilator example with detailed steps

Let us consider a simple example and run it using Verilator. Steps are as follows:

### Step 1
 
SV design code and testbench code is written in Verilator

Simple addition is taken as an example

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/42c3fd64-259b-4334-a21d-200f8c923272">

![Screenshot from 2024-01-12 09-59-59](https://github.com/muneeb-mbytes/verilator/assets/109358747/03f62d91-189c-4c05-81d5-dcb6d7adb7a5)


### Step 2

To run the above testbench follow the two below commands

Command 1:

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/f259b85f-d92b-46da-b773-30d95f12ea7f">

--binary: telling Verilator to do everything needed to create a simulation executable.
It creates a new directory called obj_dir which contains executable file.


Command 2

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/9ba6ae52-9539-4605-b197-4f687dc4aaa4">

Upon running the executable file using the above command we get the display statement containing message “hello”.

### Step 3

 To open gtkwave follow the below commands

 Install gtkwave using **sudo apt-get install gtkwave**

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/dc7bc420-a6c2-46b7-a477-5df542bf00bf">


### Step 4

Waveform window opens which looks as shown below:

<p align="center"><img src="https://github.com/muneeb-mbytes/verilator/assets/109358747/85b7ad14-ec2f-4d4d-b992-b050ee513009">










































