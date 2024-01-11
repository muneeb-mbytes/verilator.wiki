## Randomization

``` SV
class generator;

  rand bit [2:0] value;

endclass

module randomization();

   generator gen = new();
  initial
  begin
	for(int i=1;i<=2;i++)
	begin
  	void'(gen.randomize());
	/* verilator lint_off STMTDLY */
  	#1 $display("\t[%0t] @ iteration: %0d -----> value: %0d",$time,i,gen.value);
/* verilator lint_on STMTDLY */
	end
  end
endmodule

```


### Output:

![image](https://github.com/muneeb-mbytes/verilator/assets/73732585/18c34721-c556-48d1-bece-a1f933477de4)


## Inline constraint

``` SV
class generator;

  rand bit [2:0] value;

endclass

module only_inline();

   generator gen = new();
  initial
  begin
	for(int i=1;i<=10;i++)
	begin
  	void'(gen.randomize() with {gen.value == 3 ;});
	/* verilator lint_off STMTDLY */
  	#1 $display("\t[%0t] @ iteration: %0d -----> value: %0d",$time,i,gen.value);
/* verilator lint_on STMTDLY */
	end
  end
endmodule

```
### ERROR:

![WhatsApp Image 2024-01-11 at 4 47 40 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/9914b70a-2cc9-484c-aab0-dac045c25931)


## Constraint block

``` SV
class generator;

  rand bit [2:0] value;
  constraint c1 { value == 3;}
endclass

module only_inline();

   generator gen = new();
  initial
  begin
	for(int i=1;i<=2;i++)
	begin
  	void'(gen.randomize());
	/* verilator lint_off STMTDLY */
  	#1 $display("\t[%0t] @ iteration: %0d -----> value: %0d",$time,i,gen.value);
/* verilator lint_on STMTDLY */
	end
  end
endmodule

```
### ERROR:

![WhatsApp Image 2024-01-11 at 4 49 42 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/182689e2-eed3-454a-947b-4da7523e1db6)


This is because it is not supported in Verilator 5.021 devel.
We get a warning called CONSTRAINTIGN

![image](https://github.com/muneeb-mbytes/verilator/assets/73732585/647b8748-9619-4764-b7c0-c308f5ca0bff)
