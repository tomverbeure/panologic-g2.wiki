# Welcome to the Pano Logic Hackers wiki
![](https://github.com/skiphansen/fpga_test_soc/blob/master/fpga/panologic_g2/assets/pano.png) 

Please **feel free** to edit this wiki! To fix or add something just click the "edit" button
at the top right of the page.  To add a new page (Please!) just click the "New Page" button.

## Background
Pano Logic was a Bay Area startup that manufactured tiny thin clients that 
were connected to a central server.  The Pano devices have a Ethernet 
interface, a few USB ports, audio input and output ports, and one or two 
video ports.

Unfortunately for Pano Logic, but fortunate for FPGA hobbyists Pano Logic 
when out of business in 2012.  Shortly thereafter **TONS** of both new and 
used Pano Logic devices started showing up on ebay for very little money 
since they were pretty much useless without support.  Even today (April 
2022) both versions of the Pano Logic devices are still readily available 
on ebay for little.  

Tom Verbeure has spent a lot of time reverse engineering the Pano Logic 
devices and created a absolute mind blowing raytracing demo that runs on a 
G1 device.  It was this [Hackaday article](https://hackaday.com/2018/12/07/racing-the-beam-on-a-thin-client-in-fpgas/) on his project that really got the Pano hacking scene rolling.

## Models

The first generation (G1) Pano was based on the largest Xilinx Spartan-3E 
family chip and supported a single VGA monitor.  

The second generation (G2) supported two monitors.  Revision A and B 
of the G2 devices were based on the Spartan-6 LX150 which is the largest 
chip in the family.  The revision C G2 device is based on the smaller 
LX100 device which is still quite large by hobbyist standards.

| Generation | FPGA | Flash | RAM | Ethernet | USB<br>ports | USB<br>Controller | Audio<br>in | Monitors |
| -     |-|   -  | - | - | - | - | -| - |
| [G1](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#first-generation-g1) | Spartan 3<br>XC3S1600E-5| 1 MB|32 MB |10/100 | 3  | Yes| Yes | 1 x VGA DB15 |
| [G1+](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#generation-one-plus-g15) |Spartan 6<br>XC6SLX100-?| 8 MB|128 MB| 10/100/1000 | 4 | No| No | 1 x DVI |
| [G2, Rev B](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#second-generation-g2-rev-b) |  Spartan 6<br>XC6SLX150-2| 16 MB|128 MB | 10/100/1000 | 4 | No| No | 1 x DVI<br>1 x Micro HDMI |
| [G2, Rev C](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#second-generation-g2-rev-c) | Spartan 6<br>XC6SLX100-3|  8 MB|128 MB| 10/100/1000 | 4 |No | No | 1 x DVI<br>1 x Micro HDMI |
| [Fujitsu DZ22](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fujitsu-zero-client-dz22-2) | Spartan 6<br>XC6SLX150-? | 16 MB|128 MB | 10/100/1000 | 4 | No |Yes | Includes 22 inch LCD<br>1 x external DVI |

See this [page](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions) for glamour shots and information on how to tell the models apart.

## FPGA Features
| FPGA | Equlvalent<br>Logic Cells| Distributed<br>RAM KBits | Block RAM<br>KBits | 18 x 18 Multipliers<br>or DSP slices | DCMs |
| - | - | - | - | - | - |
|XC3S1600E | 33,192K | 321 | 648| 36 | 8 |
| XC6SLX100 | 101,261K | 976 | 4824 | 180 | 12 |
| XC6SLX150 | 147,443K | 976 | 4824 | 180 | 12 |

## Community
- [Gitter](https://gitter.im/panologic/community) chat room for Panologic hackers.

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


## Projects for the first generation (G1) Pano logic
- Tom's reverse engineering [project](https://github.com/tomverbeure/panologic).
- Tom's [Ray tracer](https://github.com/tomverbeure/rt).
- Skip's [pacman](https://github.com/skiphansen/pano_man).
- Bzobi's pacman [fork](https://github.com/bzboi/pano_man) with support for many additional games.
- Wenting's [VerilogBoy](https://github.com/zephray/VerilogBoy).
- Skip's [prog_fpga](https://github.com/skiphansen/pano_progfpga) project.
- Skip's [Z80 CP/M](https://github.com/skiphansen/pano_z80).
- Skip's [Hello World](https://github.com/skiphansen/pano_hello_g1).
- Skip's [OPL3](https://github.com/skiphansen/panog1_opl3) Yamaha YMF262 FM synthesis port.
- David Kuder's [Panopticon](https://github.com/dkgrizzly/panopticon) project 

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
- Tom account of bringing up [DDR2](https://twitter.com/tom_verbeure/status/1186086149778853888) on the G2.

## Information
- Tim Jones's G2 reverse engineering [information](https://twj42.github.io/PanoLogicG2_ReverseEngineering/).
- G1 [Schematics!](https://github.com/twj42/PanoLogicG2_ReverseEngineering/blob/master/files/G1_Schematics.zip)

## Other FPGA board to hack
- [EBAZ4205](https://github.com/xjtuecho/EBAZ4205/wiki) cryptomining control board based on Xlinx Zynq xc7010.


