## Inheritance:

``` SV
                                          
//--------------------------------------------------------------------------------------------
//Inheritance:
//
//Inheritance is the mechanism which allows child class to inherit properties of parent
//class.
//--------------------------------------------------------------------------------------------

class A; // creating a class
  int a=5;   //class property
  function void disp(); // class method
    $display("1.Value of a = %0d",a);
  endfunction:disp

  endclass:A

//-------------------------------------------------------
//'extends' is the keyword which helps child class B
//to inherit the properties of base class A.
//
//-------------------------------------------------------
class B extends A; // inheritance

  int a = 6; //class B properties
  
  function void display(); //child class method
    $display("2.Value of a = %0d",a);
  endfunction:display

endclass:B

module inh_sam();
   B b1; // creating handle for class B
   initial begin
    b1 = new;    //creating an object
    b1.a = 10;  // accessing the class property
    b1.disp(); //accessing the class method of parent class 
    b1.display(); //accessing the class method of child class
    
  end
endmodule:inh_sam


``` 
### Output:

![WhatsApp Image 2024-01-11 at 12 04 38 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/7915d706-243f-42ad-afdb-369a95e63fc9)



## Encapsulation:

### local:

``` SV

class parent;
   int a=10;
   local int b = 20;
  local int c = 30;

   function void display();
     $display("parent class: a= %0d, b= %0d, c= %0d", a,b,c);
   endfunction

 endclass:parent

 class child extends parent;

  function void display();
    $display("child class: a= %0d", a);
//     $display("child class: b= %0d, c= %0d", b,c); //cannot access local variable
  endfunction

 endclass:child


 module prot();

  parent p;
  child c;

  initial begin
    p = new();
    c = new();
    p.display();
//    p.c = 40;     //Cannot access local/protected member "p.d"
    c.display();
  end

endmodule:prot


``` 
### Output:

![WhatsApp Image 2024-01-11 at 3 07 04 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/93359c56-222b-48e9-a8bc-8900ac31df92)



### Protected:

``` SV

class parent;
   int a=10;
   protected int b = 20;
   protected int c = 30;

   function void display();
     $display("parent class: a= %0d, b= %0d, c= %0d", a,b,c);
   endfunction

 endclass:parent

 class child extends parent;

  function void display();
    $display("child class: a= %0d, b= %0d, c= %0d", a,b,c);
  endfunction

 endclass:child


 module prot();

  parent p;
  child c;

  initial begin
    p = new();
    c = new();
    p.display();
//    p.c = 40;     //Cannot access local/protected member "p.d"
    c.display();
  end

endmodule:prot

``` 

### Output:

![WhatsApp Image 2024-01-11 at 3 07 27 PM](https://github.com/muneeb-mbytes/verilator/assets/73732585/49a201c8-1999-4bc8-9465-2d4d9cbfa8cc)



