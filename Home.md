# Welcome to the Pano Logic Hackers WIKI
![](https://github.com/skiphansen/fpga_test_soc/blob/master/fpga/panologic_g2/assets/pano.png) 

Please **feel free** to edit this wiki! To fix or add something just click the "edit" button
at the top right of the page.  To add a new page (Please!) just click the "New Page" button.

For questions or encouragement join us on [Discord](https://discord.gg/DsxYY4Mxjz).

## Background
Pano Logic was a Bay Area startup that manufactured tiny thin clients that 
were connected to a central server.  All Pano devices have a Ethernet 
interface, a few USB ports, audio output port, and one or two 
video ports.

Unfortunately for Pano Logic, but fortunate for FPGA hobbyists Pano Logic 
when out of business in 2012.  Shortly thereafter **TONS** of both new and 
used Pano Logic devices started showing up on ebay for very little money 
since they were pretty much useless without support.  Even today (December
2026) both versions of the Pano Logic devices are still readily available 
on [ebay](https://www.ebay.com/sch/i.html?_nkw=pano+logic) for little.

Tom Verbeure has spent a lot of time reverse engineering the Pano Logic 
devices and created a absolute mind blowing raytracing demo that runs on a 
G1 device.  It was this [Hackaday article](https://hackaday.com/2018/12/07/racing-the-beam-on-a-thin-client-in-fpgas/) on his project that really got the Pano hacking scene rolling.

There are several models of the Pano devices that range from the largest chip in the Xilinx Spartan-3E family to the largest chip in the Spartan 6 family.  Please see this [page](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions) for more information on the features of the various models of the Pano Logic devices.

## 2026 Update

The good news is that AI coding assistants are very good at Verilog and even quite knowledgeable about 13+ year 
old tools like ISE.

FPGA hacking for the hobbyist has always had a steep learning curve which has probably been insurmountable
for many. AI assistants are flattening the learning curve dramatically. Complete projects can now be completed 
in a couple of weeks with Avpanasyuk's 
[mandelbrot](https://youtu.be/cceourbEtZw) and David Kuder's [pantotune](https://github.com/dkgrizzly/panotune) 
being excellent examples.

Surprisingly Panos are still readily available on [ebay](https://www.ebay.com/sch/i.html?_nkw=pano+logic)!

The bad news is that it's becoming increasingly difficult to install ISE natively on modern systems.  One
solution is to install ISE in a [docker](https://github.com/LIV2/ise-docker) container, another 
is to use the Xilinx/AMD's VM.

## Community
- [Discord](https://discord.gg/DsxYY4Mxjz).
- [Gitter](https://gitter.im/panologic/community) Legacy chat room.


## Articles
- [CyroZaps Wiki](https://pano-wiki.cyrozap.com/wiki:g2_zero_client) which started it all.
- [Original Hackaday](https://hackaday.com/2013/01/11/ask-hackaday-we-might-have-some-fpgas-to-hack/) article from 2013.
- Hackaday article on Tom's [Raytracker](https://hackaday.com/2018/12/07/racing-the-beam-on-a-thin-client-in-fpgas/).
- Hackaday article on Skip's [Pacman](https://hackaday.com/2019/01/11/pac-man-fever-comes-to-the-pano-logic-fpga/) project.
- Hackaday article on Wenting's [VerilogBoy](https://hackaday.com/2019/03/23/game-boy-recreated-in-verilog) project.
- Wenting's write up on bringing up the [LPDDR](https://hackaday.io/project/57660-verilogboy-gameboy-on-fpga/log/159790-a-detour-to-the-pano-logic-g1-1-lpddr) on the G1. 
- Wenting's write up on adding a [DDR Cache](https://zephray.me/post/pano_logic_repurpose_note_2_cache) to the G1.
- Wenting's write up on adding a [UART and Hard Fault handler](https://zephray.me/post/pano_logic_repurpose_note_3_uart_hard_fault) to the G1.
- Wenting's write up on bringing up the [USB](https://zephray.me/post/pano_logic_repurpose_note_4_usb) on the G1.
- Hackaday article on Tom's [Joystick adapter](https://hackaday.com/2019/02/11/two-joysticks-talk-to-fpga-arcade-game-over-a-vga-cable/).
- Hackaday article on Skip's [pano_progfpga](https://hackaday.com/2019/04/19/pano-logic-fgpa-hacking-just-got-easier/) project.
- Ttsiodras's blog [post](https://www.thanassis.space/myowncpu.html) about porting the LEON (a SPARC derivative) processor to the G2.
- Hackaday [article](https://hackaday.com/2019/11/01/sparc-cpu-in-a-cheap-fpga/) about Ttsiodras's LEON port.
- Benitoss's posts showing how to program a Pano using a USB-Blaster and [URJTAG](http://www.forofpga.es/viewtopic.php?f=179&t=191) or [OpenOCD](http://www.forofpga.es/viewtopic.php?f=179&t=238).
- Tom's [presentation](https://www.youtube.com/watch?v=gWjCJI_u8SU) on his ray tracer at !!Con West 2019.
- Tom account of bringing up [DDR2](https://twitter.com/tom_verbeure/status/1186086149778853888) on the G2.


## Projects for the first generation (G1) Pano logic
- Tom's reverse engineering [project](https://github.com/tomverbeure/panologic).
- Tom's hackaday.io [project](https://hackaday.io/project/136227-pano-logic-zero-client-g1)
- Tom's [Ray tracer](https://github.com/tomverbeure/rt).
- Skip's [pacman](https://github.com/skiphansen/pano_man).
- Bzobi's pacman [fork](https://github.com/bzboi/pano_man) with support for many additional games.
- Wenting's [VerilogBoy](https://github.com/zephray/VerilogBoy).
- Skip's [prog_fpga](https://github.com/skiphansen/pano_progfpga) project.
- Skip's [Z80 CP/M](https://github.com/skiphansen/pano_z80).
- Skip's [Hello World](https://github.com/skiphansen/pano_hello_g1).
- Skip's [OPL3](https://github.com/skiphansen/panog1_opl3) Yamaha YMF262 FM synthesis port.
- David Kuder's [Panopticon](https://github.com/dkgrizzly/panopticon) project 
- David Kuder's [pantotune](https://github.com/dkgrizzly/panotune) Player for streaming media.
- David Kuder's [panovnc](https://github.com/dkgrizzly/panovnc) VNC (RFB) thin client.

## Projects for the second generation (G2) Pano logic
- Tom's reverse engineering [project](https://github.com/tomverbeure/panologic-g2).
- Skip's [prog_fpga](https://github.com/skiphansen/pano_progfpga) project.
- Skip's [NES Emulator](https://github.com/skiphansen/panog2_nes) project.
- Skip's [OPL3](https://github.com/skiphansen/panog2_opl3) Yamaha YMF262 FM synthesis port.
- Ultra embedded's [test SoC](https://github.com/ultraembedded/fpga_test_soc).
- Skip's [USB sniffer](https://github.com/skiphansen/usb_sniffer/tree/master/fpga/panologic_g2#panologic-based-usb-20-sniffer).
- Skip's other [USB sniffer](https://github.com/skiphansen/panog2_usb_sniffer) project (WIP with working Ethernet and TCP/IP stack).
- Litex based [Linux](https://github.com/timvideos/litex-buildenv/wiki/HowTo-Linux-on-Pano-Logic-G2)!
- Prebuilt Linux [image](https://github.com/skiphansen/panog2_linux) and bitfile.
- Ttsiodras's multicore [LEON3](https://github.com/ttsiodras/grlib-gpl) (a SPARC derivative) and GRMON port.
- Skip's reverse engineering project for the [Fujitsu DZ22-2](https://github.com/skiphansen/panog2_dz22) Zero Client.
- Magnus's [fpgaprog](https://github.com/Saanlima/Pano_G2C/tree/master/fpgaprog) utility for the Pano G2.
- Magnus's [sources](https://github.com/Saanlima/Pano_G2C/tree/master/bscan_spi_xc3sprog) xc3sprog bit files for the Pano G2.
- Skip's [panog2_ldr](https://github.com/skiphansen/panog2_ldr) Network based loader and flasher for Pano G2 devices
- Skip's [USB support](https://github.com/skiphansen/panog2_usb) project (work in progress see repo for details)
- David Kuder's [Pano Term](https://github.com/dkgrizzly/pano_term) for the DZ22 (should work on an G2 as well).
- Skip's [SD card support](https://github.com/skiphansen/panog2_sdcard) proof of concept.
- Avpanasyuk's [mandelbrot](https://github.com/avpanasyuk/pano-mandelbrot) fly-through wall panel: 1080p60 zoom.  A [demo](https://youtu.be/cceourbEtZw) is available.
- David Kuder's [pantotune](https://github.com/dkgrizzly/panotune) Player for streaming media.
- Mike Wolak's [pano-g2-amiga](https://github.com/mikewolak/pano-g2-amiga) An A1200-class Amiga.
- David Kuder's [panobsd](https://github.com/dkgrizzly/panobsd) 4.4BSD-Lite2 (LiteBSD) running on a Hazard3 RISC-V core.
- David Kuder's [panovnc](https://github.com/dkgrizzly/panovnc) VNC (RFB) thin client.

## Information
- Tim Jones's G2 reverse engineering [information](https://twj42.github.io/PanoLogicG2_ReverseEngineering/).
- Schematics for the [G1](https://github.com/twj42/PanoLogicG2_ReverseEngineering/blob/master/files/G1_Schematics.zip). 
- The schematics for the [DZ-22](https://files.gitter.im/5db27fe4d73408ce4fcef29f/JYmW/PanoLogic_net_monitor_schematics.pdf).
- Schematics for the G2 have not been located, but the [DZ-22](https://files.gitter.im/5db27fe4d73408ce4fcef29f/JYmW/PanoLogic_net_monitor_schematics.pdf) is very similar.
- Cyrozap's Wireshark [dissector](https://github.com/cyrozap/Pano-Logic-TNP-Dissector.git) for the Pano Logic Thin Network Protocol]

## Other FPGA board to hack
- [EBAZ4205](https://github.com/xjtuecho/EBAZ4205/wiki) cryptomining control board based on Xlinx Zynq xc7010.

