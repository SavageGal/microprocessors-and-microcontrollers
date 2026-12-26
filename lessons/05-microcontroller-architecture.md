# Microcontroller architecture, from idea to working product

A microcontroller carries its own memory and peripherals beside the processor. The effort goes into predictable timing, quick answers, cheap sleep and years of support. Most examples come from one named chip family, and other families may differ.

## The work, step by step

Read the line in order. Each step names one job and shows it on a real chip, and some end with the bill, the cost that comes with the choice. The order is for reading and is not a rule that every maker follows. Step 11 overlaps with others, and step 13 can lead back to a new version of the chip.

![Timeline](../interactive/05-order-of-work.json)

More sources: Step 1 ([MSPM0L1306, ti.com](https://www.ti.com/product/mspm0l1306)); Step 2 ([RP2350, raspberrypi.com](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/)); Step 4 ([wait states, ti.com](https://www.ti.com/document-viewer/TMS570LC4357-SEP/datasheet/GUID-68060CB7-3214-4F99-B770-79505ED700BE), [reading more and ahead, manualslib.com](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9), [running from RAM, espressif.com](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/memory-types.html)); Step 5 ([the RISC-V study, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2311.08320)); Step 6 ([waking the core, arxiv.org](https://arxiv.org/html/2311.09645v2), [what an ADC does, espressif.com](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/index.html), [noise, manualslib.com](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=21)); Step 7 ([brown-out, microchip.com](https://onlinedocs.microchip.com/oxy/GUID-2D8BBA90-9B0E-4610-9FDC-FC84B7F5C2D2-en-US-4/GUID-3314AF2A-8DAE-4CEA-8361-897799173E17.html)); Step 8 ([leaving a deep sleep, digikey.com](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification)); Step 9 ([RP2350 packages, raspberrypi.com](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)); Step 10 ([lockstep, microchip.com](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-E658F3C3-4DAE-4871-B3FC-30F1AD4D8D43.html), [the reset, microchip.com](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-0A448D03-10F7-411A-B4AC-E73BA4A1176A.html)); Step 11 ([what an FPGA is, wevolver.com](https://www.wevolver.com/article/fpga-vs-microcontroller)); Step 13 ([the leak, hackaday.com](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current), [ESP32 errata, espressif.com](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/index.html)); Step 14 ([STM32, st.com](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108)).

## How the parts work together

The timeline took the parts one at a time. This map shows how they are joined. Look at the three colored arrows first. The pink one asks the core for help. The two yellow ones, one of them dashed, show work that gets done without the core.

![Diagram](../interactive/05-inside-paths.json)

This is a simplified map that joins features of several chip families. It is not a real layout, and no single product is shown.

Sources: Processor core ([two stages, arm.com](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0), [RP2350, raspberrypi.com](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)); Flash ([24 MHz, ti.com](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734), [reading ahead, ti.com](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-B6E3AFA2-7D26-4F4C-87BD-8288C2E3392C), [RP2040, raspberrypi.com](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)); RAM ([variables, interrupt.nordicsemi.com](https://interrupt.nordicsemi.com/blog/zero-to-main-1), [MSPM0L1117, ti.com](https://ti.com/document-viewer/MSPM0L1117/datasheet/GUID-AD1831BE-18C3-44F8-AD34-6219C034E9C1), [six banks, raspberrypi.com](https://raspberrypi.com/products/rp2040/)); Shared bus ([arm.com](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0)); Interrupt and direct link ([the 2023 study, arxiv.org](https://arxiv.org/html/2311.09645v2), [nRF52840, nordicsemi.com](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html)); DMA ([ti.com](https://ti.com/document-viewer/MSPM0G1106/datasheet/GUID-9D0862A3-ACA9-4329-ACEF-6FC77364079B)); ADC ([what it does, espressif.com](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/index.html), [noise, manualslib.com](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=21), [megaAVR, microchip.com](https://onlinedocs.microchip.com/oxy/GUID-F670183D-C025-46C7-B7F5-9BAD389BF43F-en-US-3/GUID-04AF294D-E707-4940-A7F5-6C14FF0E9EDB.html)); Pin switch ([ti.com](https://ti.com/document-viewer/MSPM0L1228-Q1/datasheet/GUID-FD94ACD2-9EC9-47BF-8059-8CE66E5C5A91)); Clocks, reset and supply ([ESP32, espressif.com](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/clk_tree.html), [MSPM0L1306-Q1, ti.com](https://ti.com/document-viewer/MSPM0L1306-Q1/datasheet/GUID-CCFB24C4-A071-482B-AFD3-8A4A54C038F5), [brown-out, microchip.com](https://onlinedocs.microchip.com/oxy/GUID-2D8BBA90-9B0E-4610-9FDC-FC84B7F5C2D2-en-US-4/GUID-3314AF2A-8DAE-4CEA-8361-897799173E17.html)).

## How an interrupt reaches its code

Follow the pink arrow of the map into the core. The chart describes two Arm cores, the Cortex-M3 and M4, and other cores may differ. Registers here are the small stores inside the core that hold the values in use. Look for the two shortcuts that help when requests collide. The chart leaves out what happens to the interrupted program.

![Flow chart](../interactive/05-interrupt.json)

A guess: for a control loop, a slower response that is always the same is often worth more than a faster one that wanders. So ask three things about a latency figure. Does it count software, which memory was assumed, and does it vary?

Source: [Joseph Yiu of Arm, on interrupt latency](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors)

## Four depths of sleep

Step 8 said that a chip can switch itself off in stages. The table shows the four modes of TI’s MSPM0. Read down the table to see more and more go quiet. The third column also gives the limits. SRAM is the chip’s RAM.

| Mode | What stops or stays | What comes with it |
| --- | --- | --- |
| Sleep | The processor’s clock stops | A guess: least saving, quickest return |
| Stop | Processor, SRAM and one group of peripherals are off but keep their contents | The bus clock of the other group is held to 4 MHz |
| Standby | The same, with SRAM and registers kept (MSPM0L1306) | The ADC is off too, and what remains gets 32 kHz at most |
| Shutdown | The core regulator is off | Memory is lost, and the chip wakes by reset, the debug link or certain pins |

The deepest mode is not always the best one, since a deeper sleep takes longer to leave. After a nap that is too short, the lighter mode would have used less energy.

Sources: [the four modes, ti.com](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52), [standby on the MSPM0L1306, ti.com](https://www.ti.com/product/mspm0l1306), [time to wake, digikey.com](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification), [short naps, zephyrproject.org](https://docs.zephyrproject.org/latest/services/pm/system.html)

## When a microcontroller is the wrong choice

All this work can still end in the wrong kind of chip for a product. The chart asks about three groups of needs, one after the other. The order of the questions is only for reading. Each “Yes” names something to consider, not a final answer.

![Flow chart](../interactive/05-wrong-choice.json)

Sources: [Jacko Wilbrink, on Linux, memory and price](https://circuitcellar.com/research-design-hub/the-mpu-vs-mcu-decision/), [Linux without a memory management unit, kernel.org](https://docs.kernel.org/admin-guide/mm/nommu-mmap.html), [Raspberry Pi, on using both](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/), [FPGAs, wevolver.com](https://www.wevolver.com/article/fpga-vs-microcontroller), [John Blyler, on custom chips](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/the-technical-and-business-side-of-custom-socs-vs-discrete-ic-boards)

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. A few things, such as the start of a program and the attacks on secure boot, appear only here.

![Flash cards](../interactive/05-flash-cards.json)

More sources: What a microcontroller carries, on RP2040 ([raspberrypi.com](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)); eFuse, on the fingerprint ([espressif.com](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html)); JTAG, on the STM32F205 ([manualslib.com](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=17)).

## Check yourself

Eight questions run from the pipeline to the choice of chip. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/05-quiz.json)

Facts looked up December 23 and 24, 2026, and one detail about three TI chips on December 26. Figures from chip makers are their own claims.
