### Clocking Wizard fails with "failed executing Tcl generator"
If the clocking wizard fails see [this](https://support.xilinx.com/s/question/0D52E00006iHmPvSAK/problem-with-xilinx-core-generator-and-clocking-wizard-36-in-ise-147?language=en_US).

Executive summary: mv java java.old;ln -sf java6 java

### Using Linux ISE 14.7 with larger spartan6 parts (not fully tested). 
1. Download https://github.com/tinylabs/pano_ise_14.7_patch/raw/main/ise_14.7_pano_patch.tar
2. Extract files.
3. Copy into /ise_install_path/ISE_DS/ISE/spartan6/data
4. Linux ISE will now recognize the larger parts!