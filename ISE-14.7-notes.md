### Clocking Wizard fails with "failed executing Tcl generator"
If the clocking wizard fails see [this](https://support.xilinx.com/s/question/0D52E00006iHmPvSAK/problem-with-xilinx-core-generator-and-clocking-wizard-36-in-ise-147?language=en_US).

Executive summary: mv java java.old;ln -sf java6 java

## Ready to go Docker image

This [project](https://github.com/vmunoz82/ise14) will make it easier to set up a working environment with the needed tools to develop on Xilinx FPGAs, it setups the latest ISE version (circa 2013), that is useful when you are playing with Series-6 or below families (Virtex, Spartan, CoolRunner, XC9500, etc). 
