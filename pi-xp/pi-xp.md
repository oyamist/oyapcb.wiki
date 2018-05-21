## OyaMist PI-XP

The PI-XP is designed as a passive backplane with no active components. 
Active electronics (e.g., Raspberry Pi, relay boards, etc.) are plugged into
the PI-XP backplane as needed. This design permits field replacement of
all active electronics, which have shorter expected lifetimes 
than the backplane itself.

<a href='https://raw.githubusercontent.com/wiki/oyamist/oyapcb/pi-xp/pi-xp-front.png'>
  <img src='https://raw.githubusercontent.com/wiki/oyamist/oyapcb/pi-xp/pi-xp-front.png' width=400px/>
  <i>Front (cable headers)</i>
</i>

<a href='https://raw.githubusercontent.com/wiki/oyamist/oyapcb/pi-xp/pi-xp-back.png'>
  <img src='https://raw.githubusercontent.com/wiki/oyamist/oyapcb/pi-xp/pi-xp-back.png' width=400px/>
  <i>Back (Raspberry Pi socket)</i>
</a>

The OyaMist PI-XP GPIO extender board breaks out the Raspberry Pi 40-pin header into
20 logical ports:

| Quantity | Description | Pins | Parts |
| :--------: | ----------- | :----: | :----: |
| 1 | Raspberry Pi socket | pins 1-40 | [PC SOCKET](https://www.digikey.com/product-detail/en/harwin-inc/M20-7832046/952-2150-ND/3728114) |
| 1 | 5.2V input | 5V2, GND | [CONN HDR](https://www.digikey.com/product-detail/en/molex-llc/0705430001/WM4800-ND/114915) |
| 1 | 12V input | 12V, GND | [EuroStyle TERM BLK HDR](https://www.digikey.com/product-detail/en/amphenol-anytek/OQ0653500000G/609-4278-ND/2509128) |
| 2 | 12V outputs (fused) | 12V, GND | [EuroStyle TERM BLK HDR](https://www.digikey.com/product-detail/en/amphenol-anytek/OQ0653500000G/609-4278-ND/2509128) |
| 3 | I2C | SCL, SDA, 5V2, GND | [0.1" Pin Header](https://www.digikey.com/product-detail/en/sullins-connector-solutions/PRPC040SAAN-RC/S1011EC-40-ND/2775214) |
| 3 | 1-WIRE | GND, 3V3, W1 | [0.1" Pin Header](https://www.digikey.com/product-detail/en/sullins-connector-solutions/PRPC040SAAN-RC/S1011EC-40-ND/2775214) |
| 3 | Input | GND, IN, 3V3 | [0.1" Pin Header](https://www.digikey.com/product-detail/en/sullins-connector-solutions/PRPC040SAAN-RC/S1011EC-40-ND/2775214) |
| 3 | Output | GND, 3V3, OUT | [0.1" Pin Header](https://www.digikey.com/product-detail/en/sullins-connector-solutions/PRPC040SAAN-RC/S1011EC-40-ND/2775214) |
| 1 | PWM Fan | PWM, TACH, 12V, GND | [PWM Fan Header](https://www.digikey.com/product-detail/en/molex-llc/0470533000/WM9797-ND/3262217) |
| 1 | 3V3 LED Indicator | 3V3, GND | [Indicator LED](https://www.digikey.com/product-detail/en/lumex-opto-components-inc/SSL-LX5093BGD/67-1496-ND/273361) |
| 1 | 5A Fuse Holder | 12V, GND | [5A Fuse Holder](https://www.digikey.com/product-detail/en/keystone-electronics/3552/36-3552-ND/2137307), [5A Fuse](https://www.digikey.com/product-detail/en/littelfuse-inc/36915000000/F5464CT-ND/3306854) |


### Power Ports
The OyaMist PI-XP is designed to work with 12V DC power. This voltage satisfies
the US National Electrical Code limitation of 15V for outdoor low-voltage circuits
subject to wet contact.

The 12V power input is fused and is split 
into the two 12V power outputs. One 12V power outpu can be dedicated to powering
the Raspberry Pi via a buck converter. 
The other power output can be used to power pumps, etc. Requires:

* 12V/5A fuse 
* 12V power input

The 5.2V power input port provides 5.2V power to the Raspberry Pi via GPIO and 
is recommended as a replacement for the Raspberry Pi's own micro-USB power jack.
An [LM2596](https://smile.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Daps&field-keywords=LM259)
buck converter can easily provide the required 5.2V from 12V.

### Indicator LED
The indicator LED is optional and provides visual feedback that the backplane is
receiving power from the Raspberry Pi. There is no current limiting resistor, 
so be sure to use a ~3.2V indicator LED. 

### PWM Fan
The PWM fan port takes a 4-pin 12V PWM fan header. The 12V,GND pins are
required for fan operation. 
The PWM pin is connected to GPIO pin 12 and can be used for fan speed control. The TACH
pin is not connected. Requires:

* 12V/5A fuse 
* 12V power input

### I&#x00B2;C
The I&#x00B2;C ports provide 5V2 for up to three [I&#x00B2;C](https://en.wikipedia.org/wiki/I%C2%B2C) devices

### 1-Wire
The 1-Wire ports provide 3V3 for up to three [1-Wire](https://en.wikipedia.org/wiki/1-Wire) devices.
Use of 1-Wire ports requires installation of 4.7K resistor.

### Input Ports
The three output ports provide signals to GPIO pins.
A 3V3 pin provides power as required.

| Port  | Pins  |
| :---: | :---: |
| OUT1  | GND, GPIO40, 3V3 |
| OUT2  | GND, GPIO38, 3V3 |
| OUT3  | GND, GPIO36, 3V3 |

### Output Ports
The three output ports provide signals from GPIO pins.
A 3V3 provides power for devices 
(e.g., [FeatherWing Relay](https://www.adafruit.com/product/2895?gclid=EAIaIQobChMIydTciJ6S2wIVRDyBCh2iGgWUEAQYAyABEgJC3fD_BwE)) as required.

| Port  | Pins  |
| :---: | :---: |
| OUT1  | GND, 3V3, GPIO29 |
| OUT2  | GND, 3V3, GPIO31 |
| OUT3  | GND, 3V3, GPIO33 |

### Manufacture
PCB manufacturers such as [OSHPARK](https://oshpark.com/) will accept the 
[PI-XP Kicad Specification](https://github.com/oyamist/oyapcb/blob/master/pi-xp/pi-xp.kicad_pcb)
and manufacture the PI-XP for you.

### Assembly
Although you can assemble all the parts listed for the PI-XP, 
the only required part is the 40-pin socket for the Raspberry Pi.
You can assemble as many or as few of the headers as you need.

### Accessories

* [PI-XP Case](https://github.com/oyamist/oya3d/blob/master/STL/PI_XP_Case.stl) protects backplane and provides cable tie points.
* [PI-XP Soldering Jig](https://github.com/oyamist/oya3d/blob/master/STL/SolderPI_XP.stl) holds components in place for soldering.
