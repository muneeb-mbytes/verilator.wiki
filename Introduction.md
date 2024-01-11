WHAT

Verilator is a free,high performance and open-source software tool which converts a Hardware description language to a cycle-accurate behavioral model in C++ or System C.
 It achieves that speed by generating highly optimized C++ code from a given hardware design.


![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/027df68d-f698-4861-972f-61a3bce247f4)



WHY Verilator?

Outperforms many commercial simulators.

Single and multi threaded output models.

Widely used by industries and academic deployment like Arm and RISC-V vendor IP 

Community driven, Professionally supported and Openly Licensed that is its guided by the CHIPS Alliance and Linux Foundations.

Also one of the key tools in the ASIC and FPGA ecosystem, which Antmicro is actively using and developing.

![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/16132b5c-bbf7-4e27-ad1d-a97a6375886d)




![image](https://github.com/muneeb-mbytes/verilator/assets/108125369/b2d70b92-9fc4-4167-b141-0211a6162c1b)


Disadvantages:

Verilator does not support the stratified scheduler, an algorithm that specifies the correct order of execution of SystemVerilog designs. This algorithm is dynamic by nature, and does not fit with Verilator’s static approach. Because of this, it doesn’t support UVM as well.

