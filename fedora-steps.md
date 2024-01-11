# Steps to install Verilator
()
* sudo dnf install verilator
*sudo dnf install git help2man perl python3 make autoconf g++ flex bison ccache.
     
* sudo dnf install libgoogle-perftools-dev numactl perl-doc
* git clone https://github.com/verilator/verilator
* unset VERILATOR_ROOT    # For bash
* unsetenv VERILATOR_ROOT  # For csh
* cd verilator
*  autoconf
* /configure
* make
* sudo make install
* sudo dnf install gtkwave