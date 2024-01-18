
## Addition example:

**DESIGN**

``` SV
`timescale 1ns/1ns   
module adder(a,b,sum);
input wire [3:0]a,b;
output reg [3:0]sum;

assign sum=a+b;
endmodule
```

**TESTBENCH**
``` SV
`timescale 1ns/1ns
`include "adder.sv"
module adder_tb;
reg [3:0]a,b;
wire [3:0]sum;

adder add(.a(a),.b(b),.sum(sum));
initial begin
$dumpfile("dump.vcd");
$dumpvars();

a=5;
b=10;

#10

a=2;
b=4;

#10

a=4;
b=3;


#10

a=6;
b=9;
$display("THIS IS A SIMPLE CODE FOR ADDING TWO NUMBERS");
#15 $finish;
end
endmodule

```

### OUTPUT:

![image](https://github.com/muneeb-mbytes/verilator/assets/126642704/ad2df773-9b09-4558-ba66-75608024c2aa)

### WAVEFORM

![image](https://github.com/muneeb-mbytes/verilator/assets/126642704/ff0f5d1a-e767-4b8c-b629-137a81806f99)


