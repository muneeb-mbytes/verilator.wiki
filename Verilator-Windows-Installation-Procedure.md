Steps to be followed

1. Make sure virtual box and ubuntu is installed in windows, else [click here](https://github.com/muneeb-mbytes/verilator/wiki/Virtual-box-and-Ubuntu-Installation-Procedure)  for installation steps.

2. open terminal in ubuntu by right click in mouse

![WhatsApp Image 2024-01-11 at 1 03 52 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/1ee08dee-7650-4cc4-982d-9ca96de7a9f6)

3. type, sudo apt-get install git help2man perl python3 make autoconf g++ flex bison ccache 

   type, password and proceed to Yes as shown in below snapshot

![WhatsApp Image 2024-01-11 at 1 09 00 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/261fab77-72b9-4db3-a2e0-4687af1dcf6f)

4. type, sudo apt-get install libgoogle-perftools-dev numactl perl-doc 

   type, Y (as per below snapshot)

![WhatsApp Image 2024-01-11 at 2 09 00 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/13b82b59-ff5e-4816-8ee6-10a106c2232b)

5. type sudo apt-get install libfl2 

![WhatsApp Image 2024-01-11 at 2 10 39 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/5d0acf1d-ac11-454d-a17a-0a48f1535296)

6. type, sudo apt-get install libfl-dev

![WhatsApp Image 2024-01-11 at 2 12 44 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/8a29c3b9-c6e3-42b4-b022-6b527a5e6965)

7. type, git clone https://github.com/verilator/verilator

![WhatsApp Image 2024-01-11 at 2 14 46 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/04c382cc-0828-4abc-b73f-e15aa4a51c1d)

8. type, unset VERILATOR_ROOT

   type, cd verilator

   type, autoconf

   type, ./configure

![WhatsApp Image 2024-01-11 at 2 17 33 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/6b417c61-16a7-46f3-8d2d-4d4783b910d0)
 
9. type, make

![WhatsApp Image 2024-01-11 at 2 20 32 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/100a7a81-9a8b-4add-a7a8-b8319f56cb7e)

10. type, make test

![WhatsApp Image 2024-01-11 at 2 43 06 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/7d6bbf2a-aa50-4389-8a69-dd7623a9ec16)

11. type, sudo make install

![WhatsApp Image 2024-01-11 at 2 46 06 PM](https://github.com/muneeb-mbytes/verilator/assets/126808524/4b9a3908-44aa-4cf5-ab09-e655d5a4bd76)

                                               **NOW YOU ARE READY TO GO**

   