### OyaMist PI-XP

The OyaMist PI-XP GPIO extender board breaks out the Raspberry Pi 40-pin header into
18 logical ports:

<img src='https://raw.githubusercontent.com/wiki/oyamist/oyapcb/pi-xp/pi-xp.png'/>

| Quantity | Description | Pins |
| :--------: | ----------- | :----: |
| 1 | 5.2V input | 5V2, GND |
| 1 | 12V input | 12V, GND |
| 2 | 12V outputs (fused) | 12V, GND |
| 3 | I2C | SCL, SDA, 5V2, GND |
| 3 | 1-WIRE | GND, W1, 3V3 |
| 3 | Input | GND, DATA, 3V3 |
| 3 | Output | GND, 3V3, DATA |
| 1 | PWM Fan | PWM, TACH, 12V, GND |
| 1 | 3V3 LED Indicator | 3V3, GND |

#### Power Ports
The 5.2V power input port provides 5.2V power to the Raspberry Pi via GPIO and 
is recommended as a replacement for the Raspberry Pi's own micro-USB power jack.
For example, you can easily provide 5.2V with a 
[LM2596](https://smile.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Daps&field-keywords=LM259)
buck converter from 12V.

