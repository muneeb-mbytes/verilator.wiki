## VERILATOR

Verilator is a free,high performance and open-source software tool which converts a Hardware description language to a cycle-accurate behavioral model in C++ or System C that after compiling can be executed.

* Verilator is not a traditional simulator but a compiler.

* It can handle all versions of Verilog and also some SystemVerilog and achieves that speed by generating highly optimized C++ code from a given hardware design and is closer to synthesis than event-driven simulation.

* Verilog was the new Synthesis Language and C++ or System verilog is the Test-bench Language



## History Of Verilator

* Verilator was born in 1994 by by Paul Wasson

* In 2001, Wilson Snyder took the kit, added a SystemC mode, and called it Verilator2. This was the first packaged public release.

* In 2002, Wilson Snyder created Verilator 3.000 by rewriting Verilator from scratch in C++. This added many optimizations, yielding about a 2-5x performance gain.

* In 2009, major SystemVerilog and DPI language support was added.

* In 2018, Verilator 4.000 was released with multithreaded support.

* In 2019, Verilator joined the CHIPS Alliance.

* In 2022, Verilator 5.000 was released with IEEE scheduling semantics, fork/join, delay handling, DFG performance optimizations, and other improvements.



## WHY Verilator?

* Outperforms many commercial simulators as Verilator promotes Faster RTL Development as verilog is a standard language and the waveforms look the same across RTL or SystemC, no new tools with faster verification development

* Supports automatically partitioning designs into single and multi threaded output models improving the performance.

* Community driven, Professionally supported and Openly Licensed that is its guided by the CHIPS Alliance and Linux Foundations.

* Also one of the key tools in the ASIC and FPGA ecosystem, which Antmicro is actively using and developing.

* Widely used by industries and academic deployment like Arm and RISC-V vendor IP 

![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/04e41d31-3389-43e4-a7d4-ce764d88732e)



## How a Verilator works?

![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/b2d70b92-9fc4-4167-b141-0211a6162c1b)

* The verilator executable is invoked with parameters similar to GCC (GNU Compiler collection is a compiler supporting various programming languages) or other simulators such as Cadence Verilog-XL/NC-Verilog, or Synopsys VCS.

* So the Verilator reads the specified SystemVerilog or RTL code, lints it,optionally adds coverage and waveform tracing support, and compiles the design into a source-level multi threaded C++ or SystemC model.

* Then the resulting model’s code is output as .cpp and .hfiles.

**Note:** This is referred to as “Verilating”, and the process is “to Verilate” where as the output is a “Verilated” model.

* For simulation, a small-user written C++ wrapper file is required, the“wrapper”. This wrapper defines the C++ main function and instantiates the Verilated model as a C++/SystemC object.

* The C++ wrapper thus creates a runtime library provided by Verilator and are compiled  to create a simulation executable performing the actual simulation during simulation runtime.

* The executable may also generate waveform traces of the design that may be viewed. It may also create coverage analysis data for post-analysis.


![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/753031b6-1b41-49ec-aac4-9e686d5322e0)


## Verilator example with detailed steps

Let us consider a simple example and run it using Verilator. Steps are as follows:

### Step 1
 
SV design code and testbench code is written in Verilator

Simple addition is taken as an example

![Screenshot from 2024-01-11 12-03-48](https://github.com/muneeb-mbytes/verilator/assets/109358747/42c3fd64-259b-4334-a21d-200f8c923272)

![Screenshot from 2024-01-11 12-04-27](https://github.com/muneeb-mbytes/verilator/assets/109358747/9887cbd0-1491-49f7-b1d0-34d03ef585cd)


### Step 2

To run the above testbench follow the two below commands

Command 1:

![Screenshot from 2024-01-11 12-50-17](https://github.com/muneeb-mbytes/verilator/assets/109358747/f259b85f-d92b-46da-b773-30d95f12ea7f)

--binary: telling Verilator to do everything needed to create a simulation executable.
It creates a new directory called obj_dir which contains executable file.


Command 2

![Screenshot from 2024-01-11 12-50-45](https://github.com/muneeb-mbytes/verilator/assets/109358747/9ba6ae52-9539-4605-b197-4f687dc4aaa4)

Upon running the executable file using the above command we get the display statement containing message “hello”.

# Step 3

 To open gtkwave follow the below commands

 Install gtkwave using **sudo apt-get install gtkwave**

![Screenshot from 2024-01-11 13-09-28](https://github.com/muneeb-mbytes/verilator/assets/109358747/dc7bc420-a6c2-46b7-a477-5df542bf00bf)


# Step 4

Waveform window opens which looks as shown below:

![Screenshot from 2024-01-11 13-02-04](https://github.com/muneeb-mbytes/verilator/assets/109358747/85b7ad14-ec2f-4d4d-b992-b050ee513009)








































## Disadvantages:

Verilator does not support the stratified scheduler, an algorithm that specifies the correct order of execution of SystemVerilog designs. This algorithm is dynamic by nature, and does not fit with Verilator’s static approach. Because of this, it doesn’t support UVM as well.

