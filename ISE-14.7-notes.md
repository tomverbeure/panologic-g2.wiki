## Clocking Wizard fails with "failed executing Tcl generator"
If the clocking wizard fails see [this](https://support.xilinx.com/s/question/0D52E00006iHmPvSAK/problem-with-xilinx-core-generator-and-clocking-wizard-36-in-ise-147?language=en_US).

Executive summary: mv java java.old;ln -sf java6 java

### Using Linux ISE 14.7 with larger spartan6 parts (not fully tested). 
1. Download and unzip the Windows ISE 14.7 version
2. Import the ova 14.7_VM.ova into virtualbox.
3. Add a shared folder between guest vm and host.
4. Launch the Oracle VM using virtualbox.
5. On guest OS: Copy the Spartan6 folder from /opt/Xilinx/14.7/ISE_DS/ISE/spartan6 to shared folder.
6. On host OS: Backup /install_path/ISE_DS/ISE/spartan6
7. Copy over spartan6 from shared dir to /install_path/ISE_DS/ISE/spartan6
8. Linux ISE will now recognize the larger parts!