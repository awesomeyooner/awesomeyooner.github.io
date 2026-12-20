---
title: "Tiny Thinker"
date_label: "Feb. 2026"
github: "https://github.com/awesomeyooner/Tiny-Thinker"
excerpt: "STM32F4 Breakout Board<br/><img src='/images/portfolio/tiny-thinker/image.jpg' style='width: 500px; height: auto;'>"
collection: portfolio
---

4-Layer PCB designed in KiCAD and assembled by JLCPCB. 

![tinythinker](/images/portfolio/tiny-thinker/image.jpg)

This board is focused around the **STM32F446RCT6**, chosen because of its use in the [STM32 Nucleo-64 Board](https://www.st.com/en/evaluation-tools/nucleo-f446re.html). I chose RCT6 over RET6 since it was cheaper with the biggest difference being less FLASH

This was my first ever PCB, and I learned mostly from channels like [Phils Lab](https://www.youtube.com/@PhilsLab), [Robert Feranec](https://www.youtube.com/@RobertFeranec), and Rick Hartley's [Seminar on Proper Grounding](https://www.youtube.com/live/ySuUZEjARPY?si=KKdLlK47_GuH5cIr)

## Features

- USB C Connector with ESD Protection
- Onboard 5V regulator
- Power Multiplexing for handling USB power and external **5V**
- Power LED Indicator + USER Toggleable LED
- Two `2x20` Header pins for breaking out pins, and for **expansion boards** 
