 ## break:

``` SV
                                          
module break_sv;

int array[5];

initial 
begin
  // In the following loop break is used at index 2 so that 
  // the loops stops at index 2 and comes out of loop.
  foreach(array[i])
    if(i==2)begin
      $display("----Calling break----"); 
      break;
    end
      else
      begin
        array[i]=i;
        $display("array[%0d]=%0d",i,array[i]);
      end
    end
    endmodule


``` 
### Output:
![WhatsApp Image 2024-01-11 at 8 15 31 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/6a800f8f-a073-45c1-a726-365274bbd2ba)


## Continue:

``` SV
                                          
module continue_sv;

  int array[5];

    initial 
        begin
foreach(array[i])
    begin
      if(i==2)begin
        $display("-----Calling Continue----");
        continue;
      end
        else
          array[i]=i;
          $display("array[%0d]=%0d",i,array[i]);
        end
      end
      endmodule


``` 
### Output:

![WhatsApp Image 2024-01-11 at 8 17 14 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/d265b6db-20aa-438a-8a26-9ecf73764789)


 ## disable task:

``` SV
                                          
module nested_loop;
  initial 
  begin
    $display("\t ----nested loop output ---\n");
    nes();
  end

  task nes();
      for (int i=1;i<=3;i++)
      begin
        for(int j=1;j<=3;j++)
        begin
          if(i==2)
          begin
            disable nes;
          end
          $display("\t i= %0d , j= %0d ",i,j);
        end
      end
    endtask
endmodule:nested_loop


``` 
### ERROR:

![WhatsApp Image 2024-01-11 at 8 22 18 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/0cf024cb-ad31-4974-ac87-3a6de6ba3c15)
