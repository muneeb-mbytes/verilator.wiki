**In this page you can find some simple examples to understand VERILATOR tool**

**Step 1: Open Verilator tool**

**Step 2: Open the terminal**

**Step 3: Write a design file**
```sv
module dff
```

**Step 4: Write a testbench to test your design**
```sv
TB
```
**Step 5: To run, Follow this below two commands**

**Command 1:**
verilator --binary --trace [testbench_file_name]  
```
verilator --binary --trace dff_tb.sv
```
* It creates a new directory called obj_dir which contains executable file.

--binary: telling Verilator to do everything needed to create a simulation executable

--trace : To get the waveform

**Command 2**

./obj_dir/V[testbench_file_name]

```
./obj_dir/Vdff_tb
```

**Step 6: Now to see the waveform, Follow the below command**

gtkwave [waveform_filename]
```
gtkwave dump.vcd
```



        

