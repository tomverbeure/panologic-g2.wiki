# Differences Between Pano Generations

![](https://cdn.hackaday.io/images/2674841551022642969.jpg)

## First Generation (G1)
![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog1.png)

The first generation (G1) Pano was based on the largest Xilinx Spartan-3E 
family chip and supports a single VGA monitor, 3 high speed (2.0) USB ports, 10BASE-T/100BASE-T Ethernet, 
audio input, and audio output.

## Second Generation (G2)

The second generation (G2) supported two monitors, 4 high speed (2.0) USB ports, 
gigabit Ethernet, and audio output.  The second generation does not have an 
audio input.

[![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_small.png)](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2.png)

Revision A and B of the G2 devices were based on the Spartan-6 XC6SLX150-2 which 
is the largest chip in the family.  The revision C G2 device is based on the 
smaller XC6SLX100-3 which is still quite large by hobbyist standards. The 
XC6SLX100 has fewer configurable logic blocks (CLBs) than the XC6SLX150, but 
the rest of the resources (on chip block RAMs, DSPs, etc) are the same.  It is 
interesting that theRev C uses a higher speed grade FPGA than the Rev B.

As far as is known both revisions are identical other that size of the FPGA and 
SPI chips.  Any design that fits in the Rev C should also work on earlier 
revisions.  

Of course the bit stream must be generated for the correct chip.

## Second Generation (G2) Rev B

This is the most desirable revision of the G2 since it has has the largest 
FPGA and SPI flash chips.

This revision can run all known projects for the second generation G2 including 
Linux.

The device revision should be printed on a stick on label with the MAC address.

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_b.png)

## Second Generation (G2) Rev C

This revision can run all known projects for the second generation G2 except
Linux.  

For some reason the DDR on rev C does not work for Linux.  The SPI 
flash is large enough to support Linux with compression if the DDR issue
is resolved.  

The device revision should be printed on a stick on label next to the MAC address.

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_c.png)

# Rare Pano Versions 

The following versions rarely appears on the market.  

So far there are no known open source projects that target these devices. If 
anyone has done any any work with these rare birds please drop by the 
[Gitter](https://gitter.im/panologic/community) chat room and let us know your 
findings.

## Second Generation (G2) Rev A

The Rev A G2 has a significantly different [PCB](https://github.com/skiphansen/pano_blocks/blob/master/assets/panog2_rev_a_vrs_b_pcb.png) 
layout than the Rev B and C.  The compatibility of the Rev A with the Rev B 
and C is currently unknown. 

The device revision should be printed on a sticker on label with the MAC address.

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_rev_a.png)

Steve Gagnon found what is apparently an early prototype Rev A on ebay.

![](https://raw.githubusercontent.com/skiphansen/pano_blocks/master/assets/panog2_early_rev_a.png)

## Generation One Plus (G1.5)

This is a very rare model of the Pano that apparently existed between the 
first and second generation devices.  The generation labels were assigned by 
the hacker community not Pano and we didn't know much about these devices when 
the names were picked.  Hence this device is now generation 1.5!

The model is very similar to the G2 device, but it only support a single DVI monitor.

![](https://github.com/skiphansen/pano_blocks/blob/master/assets/g1_5_back_small.png)
![](https://github.com/skiphansen/pano_blocks/blob/master/assets/g1_5_front_small.png)

The JTAG connector pinout is the same as a G2.  The power supply connector is 
the same as a G1.

## Fujitsu Zero Client DZ22-2

This is an 22 in LCD monitor with a built in Pano device simular to the G2.  
See Zeljko Stevanovic's [Github repo](https://github.com/zsteva/panologic-fujitsu) 
for pictures of the controller.  

Here's a brief [video](https://www.youtube.com/watch?v=FunpjWlPepY) showing how 
to open it.

![](https://github.com/skiphansen/pano_blocks/blob/master/assets/dz22_1.png)
![](https://github.com/skiphansen/pano_blocks/blob/master/assets/dz22_2.png)

## Fujitsu Zero Client DZ19-2

This is an 19 in LCD monitor with a built in Pano device simular to the G2.  
This one is so rare that I can't even find a picture of one on the Internet,
I wonder if it was actually produced.
