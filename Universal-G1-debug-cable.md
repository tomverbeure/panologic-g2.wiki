# VGA Standard Connector

<a href="https://github.com/user-attachments/assets/89fb784e-0a72-4e0e-a901-8d12203afdf4"><img width="50%" alt="image" src="https://github.com/user-attachments/assets/89fb784e-0a72-4e0e-a901-8d12203afdf4" /></a>

# Pano VGA Connector

<img width="433" height="387" alt="image" src="https://github.com/user-attachments/assets/a1b1292f-eba7-4942-bfc7-0280f867c951" />

# VGA Monitor Breakout Cable

This DIY cable allow both a monitor and either a Joystick or a serial port to
be connected the a G1's VGA port at the same time.

All known Pano devices support the Display Data Channel (DDC) signal on the monitor port(s),
these two signals can be repurposed for other uses if the monitor type is hardcoded
into the projects logic.

<img src="https://github.com/skiphansen/pano_man/blob/master/assets/cable.png"/>

# VGA Monitor & Joystick or Serial Port Breakout Cable


<img src="https://github.com/skiphansen/pano_man/blob/master/assets/JoystickAdapterCable_small.png"/>

|Signal  | Pano| Monitor | [Panoman Joystick](https://github.com/skiphansen/pano_man#gpio-joystick-interface)<br>Female DB9<br>|Debug Serial Port<br>Male DB9|
| - | - | - | -|-|
| red    | 1    | 1       | -        ||
| green  | 2    | 2       | -        ||
| blue   | 3    | 3       | -        ||
| ID2    | 4    |         | 3: left  |-|
| GND    | 5    |         | 8: Gnd  | GND<br>FTDI Black |
| RGND   | 6    | 6       | -        ||
| GGND   | 7    | 7       | -        ||
| BGND   | 8    | 8       | -        ||
| +5V    | 9    | 	  | 7: I2C pwr |-|
| SGND   | 10   | 10      | -        ||
| ID0    | 11   |         |  4: right |-|
| DDC SDA  | 12   |        | 2: down   | Pano->PC<br>FTDI Yellow |
| HSYNC   | 13   | 13       | -        |||
| VSYNC   | 14   | 14       | -        | ||
| DDC SCL | 15   | 3       | 1: up     | PC -> Pano<br>FTDI Orange |

Notes
1. DB9 pins 5,6, and 9 are N/C on the Joystick.
2. The recommended serial addapter is a FTDI [TTL-232R-3V3](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/TTL-232R-3V3/768-1015-ND/1836393) but any
5 volt logic level compatible serial port may be used instead.


