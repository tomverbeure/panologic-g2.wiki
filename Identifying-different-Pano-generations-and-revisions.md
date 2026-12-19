## Models

![](https://cdn.hackaday.io/images/2674841551022642969.jpg)

The first generation (G1) Pano was based on the largest Xilinx Spartan-3E 
family chip and supported a single VGA monitor.  

The second generation (G2) was based on a large Xilinx Spartan-6 and supported two monitors.

Finally there is a rare version of the G2 which only supported a single DVI monitor which we call the G1 plus.

| Generation | FPGA | Flash | RAM | Block RAM | Ethernet | USB<br>ports | USB<br>Controller | Audio<br>in | Monitors |
| -     |-|   -  | - | - | - | - | -| - |-|
| [G1](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#first-generation-g1) | Spartan 3<br>[XC3S1600E-5](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fpga-features)| 1 MB|32 MB |648kBits /<br> 72K bytes |10/100 | 3  | Yes| Yes | 1 x VGA DB15 |
| [G1 Plus](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#generation-one-plus-g1_plus) |Spartan 6<br>[XC6SLX100-?](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fpga-features)| 8 MB|128 MB| 4,824 kBits /<br> 536k bytes | 10/100/1000 | 4 | No| No | 1 x DVI |
| [G2, Rev B](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#second-generation-rev-b-g2_b) |  Spartan 6<br>[XC6SLX150-2](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fpga-features)| 16 MB|128 MB | 4,824 kBits /<br> 536k bytes| 10/100/1000 | 4 | No| No | 1 x DVI<br>1 x Micro HDMI |
| [G2, Rev C](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#second-generation-rev-c-g2_c) | Spartan 6<br>[XC6SLX100-3](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fpga-features)|  8 MB|128 MB| 4,824 kBits /<br> 536k bytes| 10/100/1000 | 4 |No | No | 1 x DVI<br>1 x Micro HDMI |
| [Fujitsu DZ22](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fujitsu-zero-client-dz22-2) | Spartan 6<br>[XC6SLX150-?](https://github.com/tomverbeure/panologic-g2/wiki/Identifying-different-Pano-generations-and-revisions#fpga-features) | 16 MB|128 MB | 4,824 kBits / <br> 536k bytes |10/100/1000 | 4 | No |Yes | Includes 22 inch LCD<br>1 x external DVI |

## FPGA Features
| FPGA | Equlvalent<br>Logic Cells| Distributed<br>RAM KBits | Block RAM<br>KBits | 18 x 18 Multipliers<br>or DSP slices | DCMs |
| - | - | - | - | - | - |
|XC3S1600E | 33,192K | 321 | 648| 36 | 8 |
| XC6SLX100 | 101,261K | 976 | 4824 | 180 | 12 |
| XC6SLX150 | 147,443K | 976 | 4824 | 180 | 12 |

## First Generation (G1)
![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog1.png)

The first generation (G1) Pano was based on the largest Xilinx Spartan-3E 
family chip and supports a single VGA monitor, 3 high speed (2.0) USB ports, 10BASE-T/100BASE-T Ethernet, 
audio input, and audio output.

## Second Generation

[![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_small.png)](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2.png)

The second generation supports two monitors, 4 high speed (2.0) USB ports, 
gigabit Ethernet, and audio output.  The second generation does not have an 
audio input.

There are three major revisions of the second generation Pano with Rev B & C being the most common.

Revision A and B of the G2 devices were based on the Spartan-6 XC6SLX150-2 which 
is the largest chip in the family.  Revision C is based on the 
smaller XC6SLX100-3 which is still quite large by hobbyist standards. The 
XC6SLX100 has fewer configurable logic blocks (CLBs) than the XC6SLX150, but 
the rest of the resources (on chip block RAMs, DSPs, etc) are the same.  It is 
interesting that the Rev C uses a higher speed grade FPGA than the Rev B.

As far as is known both revisions are identical other that size of the FPGA and 
SPI chips.  Any design that fits in the Rev C should also work on earlier 
revisions.  

Of course the bit stream must be generated for the correct chip.

## Second Generation Rev B (G2_B) 

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_b.png)

This is the most desirable revision of the G2 since it has has the largest 
FPGA and SPI flash chips.

This revision can run all known projects for the second generation G2 including 
Linux.

The device revision should be printed on a stick on label with the MAC address.


## Second Generation Rev C (G2_C)

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_c.png)

This revision can run all known projects for the second generation G2 except
Linux.  

For some reason the DDR on rev C does not work for Linux.  The SPI 
flash is large enough to support Linux with compression if the DDR issue
is resolved.  

The device revision should be printed on a stick on label next to the MAC address.

# Rare Pano Versions 

The following versions rarely appears on the market.  

So far there are no known open source projects that target these devices. If 
anyone has done any any work with these rare birds please drop by the 
[Gitter](https://gitter.im/panologic/community) chat room and let us know your 
findings.

## Second Generation Rev A (G2_A)

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_a.png)

The Rev A G2 has a significantly different [PCB](https://github.com/skiphansen/pano_blocks/blob/master/assets/panog2_rev_a_vrs_b_pcb.png) 
layout than the Rev B and C.  The compatibility of the Rev A with the Rev B 
and C is currently unknown. 

The device revision should be printed on a sticker on label with the MAC address.

Steve Gagnon found what is apparently an early prototype Rev A on ebay.

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_early_rev_a.png)

## Generation One Plus (G1_Plus)

![](https://github.com/skiphansen/pano_blocks/blob/master/assets/g1_5_back_small.png)
![](https://github.com/skiphansen/pano_blocks/blob/master/assets/g1_5_front_small.png)

This is a very rare model of the Pano that apparently existed between the 
first and second generation devices.  The generation labels were assigned by 
the hacker community not Pano and we didn't know much about these devices when 
the names were picked.  Hence this device is now generation 1 plus.

The model is very similar to the G2 device, but it only support a single DVI monitor.

The JTAG connector pinout is the same as a G2.  The power supply connector is 
the same as a G1.

Projects which target a Rev C G2 are compatible but with only a single monitor.  Which of the 2 video ports the DVI port corresponds to is unknown.

## Fujitsu Zero Client DZ22-2

![](https://github.com/skiphansen/pano_blocks/blob/master/assets/dz22_1.png)
![](https://github.com/skiphansen/pano_blocks/blob/master/assets/dz22_2.png)

This is an 22 in LCD monitor with a built in Pano device similar to the G2.  

**Links**
- Zeljko Stevanovic's [reverse engineering](https://github.com/zsteva/panologic-fujitsu) project with pictures of the controller.  
- Skip's [reverse engineering](https://github.com/skiphansen/panog2_dz22) project.
- Brief [video](https://www.youtube.com/watch?v=FunpjWlPepY) showing how to open it.

## Fujitsu Zero Client DZ19-2

<img width="494" height="500" alt="image" src="https://github.com/user-attachments/assets/23855387-edd1-44d5-80e2-53b6a938ae32" />

This is an 19 in LCD monitor with a built in Pano device simular to the G1.  

## Fujitsu D602 Zero Client

<img width=25% alt="image" src="https://github.com/user-attachments/assets/b02291b9-5af8-4b6c-a0d5-95f05dd85495" />

The Fujitsu D602 Zero Client is a Xilinx XC3S1600E chip mounted on a Pano Logic G1 board directly inside a 22" display. 

Very rare, one showed up in Germany for sale by a hacker who had already cut an access port for the JTAG connector.


## Rectangular first Generation

<img src="https://github.com/skiphansen/pano_blocks/blob/master/assets/g0_5_rear.jpg" width="500">
<img src="https://github.com/skiphansen/pano_blocks/blob/master/assets/g0_5_front.jpg" width="500">

This model is assumed to be a first generation in a rectangular sheet metal box rather than the usual die cast cube.  This assumption is based on the 3 USB ports and VGA connector.

These found their way to ebay in 2023.  The seller couldn't even find a model number on them.  He had more then 10 which were in new in the original Pano box.

