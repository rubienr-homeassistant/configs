sudo pacman -S nodejs npm
pio run -e esp32c3dev

pio run -e esp32c3dev -t upload --upload-port /dev/serial/by-id/YOUR_DEVICE


| Device pin            | Connect to SuperMini | Purpose                                   |
|------------------------|---------------------|-------------------------------------------|
| Mic VDD                | 3.3V                | Mic power                                 |
| Mic GND                | GND                 | Common ground                             |
| Mic SD                 | GPIO3               | Audio data into ESP32                     |
| Mic WS                 | GPIO4               | Word select                               |
| Mic SCK (or BCLK)      | GPIO6               | Audio clock                               |
| Mic L/R                | GND                 | Select left audio channel; no GPIO needed |
| SK6812 DIN, when added | GPIO5               | LED data                                  |


                    USB-C
                 ┌───────────┐
 LED DIN GPIO5  ○│           │○ 5V
 Mic SCK GPIO6  ○│           │○ GND   Mic GND, L/R
         GPIO7  ○│  ESP32-C3 │○ 3.3V  Mic VDD
 avoid   GPIO8  ○│           │○ GPIO4 Mic WS
 BOOT    GPIO9  ○│           │○ GPIO3 Mic SD
         GPIO10 ○│           │○ GPIO2 avoid
 RX      GPIO20 ○│           │○ GPIO1
 TX      GPIO21 ○│           │○ GPIO0
                 └───────────┘