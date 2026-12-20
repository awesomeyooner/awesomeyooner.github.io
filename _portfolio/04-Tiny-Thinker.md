---
title: "Tiny Thinker"
date_label: "Feb. 2026"
github: "https://github.com/awesomeyooner/Tiny-Thinker"
excerpt: "STM32F4 Breakout Board<br/><img src='/images/portfolio/tiny-thinker/TopDown_IRL.jpg' style='width: 500px; height: auto;'>"
collection: portfolio
---

Barebones STM32 board I made to learn PCB design.

This was my first ever PCB, and I learned mostly from channels like [Phils Lab](https://www.youtube.com/@PhilsLab), [Robert Feranec](https://www.youtube.com/@RobertFeranec), and Rick Hartley's [Seminar on Proper Grounding](https://www.youtube.com/live/ySuUZEjARPY?si=KKdLlK47_GuH5cIr)

## Resources

Instead of putting them here, I've put all my notes in this [repo!](https://github.com/awesomeyooner/KiCAD-Library/blob/main/docs/notes/Getting-Started.md)

I hope they're useful!

## Features

This is a 4-Layer PCB centered around the **STM32F446RCT6** (same as STM32F446RET6 but with less flash) with the following stackup:

- **L1** - SIGNAL (with GND Pour)
- **L2** - GND Plane
- **L3** - GND Plane
- **L4** - 3.3V PWR Plane + SIGNAL

Implemented Features:
- USB C FS (Device only)
- 5V Power Multiplexing (5V from USB + 5V from external source)
- User-toggleable LED
- PWR LED
- 2 2x20 Header pins for stackable expansion boards

This board breaks out the following:
- SPI1 and SPI2 (with CS)
- I2C1
- CAN1 (No Transciever)
- SWDIO
- USB_FS
- 8 x TIM Channels
- 4 x ADC Channels
- 4 x GPIO

## Pictures

### Schematic
![Schematic](/images/portfolio/tiny-thinker/Schematic.png)

### Layout and Routing
![Layout](/images/portfolio/tiny-thinker/Layout.png)

### CAD
![TopDown_CAD](/images/portfolio/tiny-thinker/TopDown_CAD.png)

![ISO_CAD](/images/portfolio/tiny-thinker/ISO_CAD.png)

### Assembled Product
![TopDown_IRL](/images/portfolio/tiny-thinker/TopDown_IRL.jpg)

![TopDown_IRL](/images/portfolio/tiny-thinker/ISO_IRL.jpg)
