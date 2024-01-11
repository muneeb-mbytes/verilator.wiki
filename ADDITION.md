
## Addition example:

``` SV
'timescale 1ns/1ns   
module adder(a,b,sum);
input wire [3:0]a,b;
ouput reg [3:0]sum;

assign sum=a+b;

endmodule