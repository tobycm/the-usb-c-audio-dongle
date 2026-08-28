---
title: "The USB C Audio Dongle"
github: "https://github.com/tobycm/the-usb-c-audio-dongle"
description: "USB C Audio Dongle done right. Featuring USB C input and a 3.5mm audio jack output."
created_at: "2026-08-26"
---

# August 26 5pm: Researched all of the parts needed for the PCB

## High level part list:

- [MSKSEMI MSMP2451DJ-LF-Z](https://www.lcsc.com/product-detail/C49375219.html): 3.3V buck converter
- [Jiaxing Heroic Elec Tech HT97220SQER](https://www.lcsc.com/product-detail/C2887178.html): Audio Amplifier
- [WCH CH32X035F8U6](https://www.lcsc.com/product-detail/C42442062.html): Microcontroller for USB PD and USB UAC
- [PTC PT8211-S](https://www.lcsc.com/product-detail/C92004.html): Audio DAC

## Software plan:

- CH32X microcontroller has to be coded to negotiate USB UAC with host computer for playing audio. Might as well code stuff like USB descriptors.


Time to find external components with those ICs.

**Total time spent: 1h**

# August 26 11pm: Made a symbol for the chip

After forever, I have finished making the symbol for the MCU that I am planning to use:

![ch32x035 symbol editor](assets/symbol_editor.png)

![pt8211 symbol](assets/pt8211.png)

**Total time spent: 2h**


# August 28 11pm: Finished the schematic

Finally finished the monolith of the schematic: audio amp wired and also mic in analog setup wired.

Spent too much time reading datasheet, op amps stuff are confusing as hell.

![schematic preview](assets/schematic_preview.png)

**Total time spent: 3h**


# August 28 2am: Finished the layout

its over. 3v3 buck has special paths to avoid EMI and noise to the whole system, using 6 layer boards give lots of potential for clean routing and artwork later yayyyyyyy.


![pcb preview](assets/pcb_preview.png)

**Total time spent: 3h**

