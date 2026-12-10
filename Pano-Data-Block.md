## Pano Data Block

The SPI flash block at address 0x000e0000 (G1), 0x8c0000 (G2 Rev B) or 0x6c0000 (G2_C) appears to be a data block which is programmed by the factory with device specific information.

The meaning of most of the data in this block is unknown.

## Data Block Dump with Differences

These are the differences between two G2 Rev B Panos that both programmed with revision 2049.20 of the bitstream.

[![](https://raw.githubusercontent.com/skiphansen/pano_progfpga/master/assets/Pano_Data_g2_diff.png)](https://raw.githubusercontent.com/skiphansen/pano_progfpga/master/assets/Pano_Data_g2_diff.png)


## MAC address

The MAC address of the Pano on the left side is 00:1c:02:70:1d:46, the right is 00:1c:02:70:43:66 from the dump we can guess that the 4 bytes at offset 0x0c of the block are the last 4 bytes of the MAC address.  

Please see the next section rather than relying on this offset based on observations of 2 random Panos.

## Data Format

Disassembly of prog_fpga by Ghirdra reveals that the Pano has "Configuration Registers" which are readable and writable via TNP.  Based on some guess work plus known values such as the board ID reported by discovery and the MAC address we can make a guess of how the configuration data is stored in the data block.

| Byte | Usage | Notes |
| - | - | - |
| 0, 1 | Type | 0x1000 = "CFG WR OPCODE"<br>0x4000 = "WR OPCODE" |
| 2,3 | Configuration register number ||
| 4 -> 7 | 32 bit Value ||

## Configuration registers
| Register | Usage | Notes |
| - | - | - |
| 0x00 | Board ID | G1: 0x00050000<br>G1+: 0x10010001<br>G2: 0x08010000<br>G2_C: 0x08010002<br>DZ22-2: 0x08011000 |
| 0x01 | Chip ID | FPGA Major and Minor Ref|
| 0x04 | Serial 3210 | Serial Number ASCII String (Byte swapped)|
| 0x05 | Serial 7654 ||
| 0x06 | Serial BA98 ||
| 0x07 | Serial FEDC ||
| 0x10 | Upper 2 bytes of MAC Adr ||
| 0x11 | Lower 4 bytes of MAC Adr ||
| 0x18 | Peer IP address||
| 0x30 | ncp_ctrl| Bit map, setting LSB causes DHCP to start |

## New Configuration registers

These Configuration registers are used by the [pano_ldr](https://github.com/skiphansen/panog2_ldr) project.

| Register | Usage | Notes |
| - | - | - |
| 0x6DAC4 | AUTO_BOOT |Autoboot:<br>0: Off<br>1: On<br>2: Delayed |
| 0x6DAC5 | AUTO_BOOT_ADR | golden image SPI flash address|
| 0x6DAC6 | TFTP_SRV | TFTP server IP address |

