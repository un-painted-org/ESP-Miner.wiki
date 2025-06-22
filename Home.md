> [!CAUTION]
> Customized firmware for the Lucky Miner LV07 (and LV06)
>


## Welcome

Have you had enough of secret firmware? Here you can find reverse engineered open source firmware for the Lucky Miner LV07, based on the official ESP-Miner!

Wenn du lieber eine Anleitung auf Deutsch hast: https://github.com/un-painted-org/ESP-Miner/wiki/Anleitung-(German)

> [!NOTE]
> **Looking for Lucky Miner LV06?**
>
> My [Web Flasher](https://github.com/un-painted-org/ESP-Miner/wiki#option-1-web-flasher) is also prepared for the LV06 with [my latest LV06 Release](https://github.com/un-painted-org/ESP-Miner/releases/tag/v2.7.1-LV07). Please also take a look at https://github.com/matlen67/LuckyMiner-LV06

> [!NOTE]
> **Looking for Lucky Miner LV08?**
>
> Please take a look at https://github.com/mrbonkerz/ESP-Miner-LVXX

## Support / Discussions

German thread:  [Lucky Miner LV07 - Firmware gesucht](https://bitcointalk.org/index.php?topic=5521980.0)

English thread: [Lucky Miner LV07 - Firmware wanted](https://bitcointalk.org/index.php?topic=5521984.0)

@ https://bitcointalk.org/
 
## Releases 
https://github.com/un-painted-org/ESP-Miner/releases/  ![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/un-painted-org/esp-miner/total?color=gold)


(History: The first development branch was based on firmware customized by TCH: https://github.com/un-painted/ESP-Miner-TCH/ )

## Credits
Thanks to [@skot](https://github.com/skot/) and [@TinyChipHub](https://github.com/TinyChipHub/) for disclosing the entire source code. And thanks to [@WantClue](https://github.com/WantClue) for the Web Flasher.

## Donations (BTC only)

If you want to buy me a coffee:
* ```
  bc1qfxp9rgaxftfshe4t0w0pm3akzn4gn8tkkstx2e
  ```   
* https://blockstream.info/address/bc1qfxp9rgaxftfshe4t0w0pm3akzn4gn8tkkstx2e

## Flashing instructions

> [!NOTE]
> If you switch from v2.3.3-TCH-LV07 to this firmware, ota flashing with the `esp-miner.bin` and `www.bin` is possible, as the cvs file is compatible.

**Attention: The LV07 must be flashed with a USB-UART adapter** (e.g. a CP2104) via the JTAG pins of the ESP32 microcontroller on the PCB. You will also need a few dupont cables (male-female). Or buy a [clamp from Aliexpress](https://github.com/un-painted-org/ESP-Miner/wiki/Lucky-Clamp-for-Lucky-Miner-LV06).

### Preparation

Under Windows, you must install the driver for the CP210x: https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads

### Option 1: Web Flasher

https://un-painted-org.github.io/bitaxe-web-flasher/

### Option 2: bitaxetool

https://osmu.wiki/axeos/install-onto-bitaxe/#2-bitaxetool

Flash your LV07 miner: 
```
bitaxetool /dev/ttyUSB0 -f esp-miner-factory-lv07-v2.4.5_LV07-v1.0.bin
``` 

or with your custom cvs-file:
```
bitaxetool /dev/ttyUSB0 -c config-lv07.cvs -f esp-miner-factory-lv07-v2.4.5_LV07-v1.0.bin
``` 
(device may be different on your machine)

