# Microcontroller architecture, from idea to working product

**In short:** a microcontroller (MCU) carries
[its own program memory and RAM](https://aws.amazon.com/compare/the-difference-between-microprocessors-and-microcontrollers/)
and [its own peripherals](https://aws.amazon.com/compare/the-difference-between-microprocessors-and-microcontrollers/),
such as timers and converters, beside the processor. The examples here show where the
design effort goes: predictable timing, hiding slow flash, answering interrupts on time,
letting peripherals run alone and sleeping cheaply. They also show that the product is more
than silicon, since start-up code, drivers, documents and years of supply belong to it. Most
examples come from one named family, and other families may differ. The section on the
science explains flash and SRAM, the two kinds of memory met most often here. KB and MB
count in powers of two, so 1 KB is 1,024 bytes.

## The needs that shape the specification

Raspberry Pi's RP2040 is a useful example, because its makers have said what they wanted.
At its launch in January 2021 the company named three aims:
[a price that shuts nobody out, fast whole-number arithmetic and adaptable pins](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/).
It gave the size of the chip as
[2 mm²](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/).
In 2025 the company's Eben Upton also named
[quick access to the outside world, plenty of memory and predictable behaviour](https://www.sunfounder.com/blogs/news/eben-upton-x-sunfounder-on-rp2040-pico-and-growing-the-raspberry-pi-ecosystem).

Needs like these end up as numbers. The figures here are the makers' own.

| Need | Example of how it is stated |
| --- | --- |
| Price | RP2350, in its smaller package, [10 cents above RP2040](https://www.raspberrypi.com/news/rp2350-now-available-to-buy-a-high-performance-secure-microcontroller-for-your-next-project/) (March 2025) |
| Energy | TI's MSPM0L1306: [1.0 µA in standby with a timer running](https://www.ti.com/product/mspm0l1306) |
| Response | Arm's Cortex-M4: [12 cycles to reach an interrupt handler](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors), with ideal memory |
| Temperature | MSPM0L1306: [−40 to 125 °C](https://www.ti.com/product/mspm0l1306) |
| Supply life | NXP: [10 or 15 years at least](https://www.nxp.com/productlongevity) for products in its programme, [counted from launch](https://www.nxp.com/productlongevity) (as of December 2026) |

**A family, not a part.** Texas Instruments (TI) presents its MSPM0 line as a grid. By its
own description of July 2025, parts
[match pin for pin across eight package options](https://www.ti.com/document-viewer/lit/html/SLAT162B/GUID-045BFC39-C1C0-4758-9F78-4998FDBC7B53),
and software carries over between
[three speed grades, from 24 to 80 MHz](https://www.ti.com/document-viewer/lit/html/SLAT162B/GUID-045BFC39-C1C0-4758-9F78-4998FDBC7B53).
Guess: the customer can then change memory size or speed late in a project without a new
board, while the maker spreads one set of blocks and tools over many products.

Reuse also runs from one generation to the next. Raspberry Pi says RP2350 took over RP2040's
[memories, clock multiplier, USB transceiver (PHY) and ADC](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/).
An ADC, or analogue-to-digital converter,
[turns a voltage into a number](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/index.html).
The new chip also stayed on
[the same 40 nm process](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/),
since moving would have meant
[acquiring and learning a new stock of ready-made blocks](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/).

## A core chosen for predictable timing

Guess: the out-of-order machinery of a large processor would be a poor bargain here, since
it costs area and energy and makes timing harder to foresee. Arm's Cortex-M0+ shows the
opposite approach.

**A short pipeline.** The Cortex-M0+ has two stages.
[No stage is set aside for decoding](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0):
fetch does part of that work and execute does the rest. Arm's Thomas Ensergueix described
the gains in 2013. Power falls, because
[a whole rank of registers disappears](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
Branches
[finish a cycle sooner](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
All told, he claimed, the core does a given job with
[over 40% better energy efficiency](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0)
than the Cortex-M0. Guess: the price is a lower top clock speed, as each stage has
more to do.

**One path or two.** The Cortex-M0 and M0+ fetch instructions and data over
[a single bus](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0),
an arrangement named after von Neumann. The two kinds of traffic then compete, and
[timing can become less even](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
For a small, low-power core Ensergueix still finds that
[a fair bargain](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
A Harvard design keeps
[program and data in two memories](https://www.uvm.edu/%7Ecbcafier/cs2210/content/07_memory_hierarchy/memory_and_datapath.html).
The M0+ can take a middle course, with
[a second port that answers in one cycle](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
On RP2040 that port
[leads to](https://docs.google.com/presentation/d/1nNapVT6eSYD9KlVOoVExaO6bH5WRqGk3/htmlpresent)
[one block, which holds the pin registers and some helper hardware for the two cores](https://docs.rs/rp2040-pac/latest/rp2040_pac/sio/index.html).

**Predictable memory.** A cache makes timing uneven, because
[a miss means a wait](https://docs.kernel.org/arch/arm/tcm.html). Some
Cortex-M7 parts also have
[tightly coupled memory (TCM)](https://onlinedocs.microchip.com/oxy/GUID-BE362C91-6400-481F-9D86-10A1C40CA77C-en-US-8/GUID-87C2CF9F-75CC-4D13-8FA6-288FE57E34DF.html),
RAM whose access time
[never changes](https://onlinedocs.microchip.com/oxy/GUID-BE362C91-6400-481F-9D86-10A1C40CA77C-en-US-8/GUID-87C2CF9F-75CC-4D13-8FA6-288FE57E34DF.html).
The Linux project, writing about Arm chips that have it, names
[interrupt handlers](https://docs.kernel.org/arch/arm/tcm.html) as a typical use.

On RP2350 even the instruction set is a choice. The chip holds two Arm Cortex-M33 cores and
[two open RISC-V cores](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html),
and [start-up is when one pair can replace the other](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html).

## Feeding the core from slow flash

When memory cannot deliver within one processor clock, the core has to sit out
[extra cycles, called wait states](https://www.ti.com/document-viewer/TMS570LC4357-SEP/datasheet/GUID-68060CB7-3214-4F99-B770-79505ED700BE).
TI's data sheet for the MSPM0G3507-Q1 and two sister chips shows how soon they begin.

| Wait states | [Highest processor clock](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734) |
| --- | --- |
| 0 | 24 MHz |
| 1 | 48 MHz |
| 2 | 80 MHz |

![Three rows of tiles show one read from flash. Up to 24 MHz the data comes at once, up to 48 MHz after one wait, and up to 80 MHz after two.](../visuals/05-lesson-wait-states.svg)

*Each tile is one clock cycle. All are drawn equally wide, although a cycle is shorter at a higher clock speed. Source: [TI's data sheet](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734).*

These chips also [read ahead and cache instructions](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-B6E3AFA2-7D26-4F4C-87BD-8288C2E3392C). Three remedies follow.

1. **Read wider.** ST's STM32F205 takes
   [128 bits from flash at a time](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9).
2. **Read ahead and remember.** The same chip adds
   [a prefetch queue and a cache for branches](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9).
   ST claims
   [the effect of zero wait states up to 120 MHz](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9),
   judged by CoreMark, [a benchmark for processor cores](https://www.eembc.org/coremark/).
   Guess: that is an average, and a branch to code not held in the cache still waits.
3. **Run from RAM.** On the MSPM0L1117, says TI, raising the clock
   [never makes the core wait for SRAM](https://ti.com/document-viewer/MSPM0L1117/datasheet/GUID-AD1831BE-18C3-44F8-AD34-6219C034E9C1).
   ESP32 functions
   [live in flash unless the programmer says otherwise](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/memory-types.html).
   Espressif suggests internal RAM for the few that
   [cannot wait on a cache miss](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/memory-types.html).

**Writing can stop everything.** On Microchip's ATmega168PB, erasing or writing one part
of the flash
[halts the processor until it is done](https://onlinedocs.microchip.com/oxy/GUID-EC8D3BAB-0B5E-454F-AB6E-6A7C91C6F103-en-US-3/GUID-9A174608-DC85-4DC1-B44E-95964739D67F.html).
While the other part is written,
[the first can still be read](https://onlinedocs.microchip.com/oxy/GUID-EC8D3BAB-0B5E-454F-AB6E-6A7C91C6F103-en-US-3/GUID-9A174608-DC85-4DC1-B44E-95964739D67F.html).
The ESP32 [switches its caches off](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/spi_flash/spi_flash_concurrency.html)
while flash is written. An interrupt handler that has not been registered as safe in RAM
[is held back for that time](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/spi_flash/spi_flash_concurrency.html).
Guess: this is an easy fault to miss, because it appears only when a device saves data at the wrong moment.

**Or leave flash out.** RP2040 has
[none on the chip](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)
and supports
[up to 16 MB outside](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/).
Journalist Bryon Moyer wrote in July 2026 that flash built into logic chips
[has got no further than 28 nm](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).
On newer processes he expects magnetic RAM (MRAM) and resistive RAM (RRAM)
[to take its place](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).
Guess: a chip on such a process will either carry a newer kind of memory, as
[Renesas's RX74M already does](https://www.renesas.com/en/about/newsroom/renesas-launches-rx74m-and-rx74n-flagship-32-bit-mcus-first-rx-family-built-22nm-process-and),
or, like RP2040, keep its program outside.

**Buses and DMA.** A direct memory access (DMA) controller
[moves data without the processor](https://ti.com/document-viewer/MSPM0G1106/datasheet/GUID-9D0862A3-ACA9-4329-ACEF-6FC77364079B),
[from the ADC to RAM](https://ti.com/document-viewer/MSPM0G1106/datasheet/GUID-9D0862A3-ACA9-4329-ACEF-6FC77364079B),
for example. Guess: it helps less when it and the core must queue for the same memory.
Raspberry Pi says a transfer on RP2040
[need not hold up either core](https://raspberrypi.com/products/rp2040/), because the RAM
comes in six banks that can be reached separately. Such freedom takes area. In X-HEEP, an
open microcontroller design from the Swiss university EPFL, a bus that serves one requester
at a time is
[about 85% smaller than a fully connected one](https://arxiv.org/html/2401.05548v2) with
the same ports.

## Interrupts: fast, and equally fast every time

Interrupt latency is the time
[from the request to the first instruction of its handler](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
Arm's Joseph Yiu gives these figures, all for
[memory without wait states](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).

| Core | Latency in cycles |
| --- | --- |
| Cortex-M0 | [16](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |
| Cortex-M0+ | [15](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |
| Cortex-M3 and M4 | [12](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors) |

![Three bars show the clock cycles needed to reach an interrupt handler: 16 for the Cortex-M0, 15 for the M0+ and 12 for the M3 and M4.](../visuals/05-lesson-latency.svg)

*Arm's own figures, for memory without wait states. They do not count software. Source: [Arm](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).*

The hardware of these cores
[saves some registers by itself](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors)
on the way in. On the M3 and M4, the 12 cycles
[cover R0 to R3 and R12](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
Yiu describes two shortcuts for requests that collide. If a second one is waiting as the
first handler ends, the M3 and M4
[switch over in as few as six cycles](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
If a more urgent one arrives while registers are still being saved,
[it goes ahead](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).

Three questions help with a number on a data sheet. Does it count software? Yiu's figures
[leave that out](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
Which memory was assumed? Slow buses
[can stretch it](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
And does it vary? That variation is called
[jitter](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
For special designs, Arm offers an option on the M0 and M0+ that removes it
[by making every response as slow as the worst one](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
Guess: for a control loop, a slower response that is always the same is often worth more
than a faster one that wanders.

Hardware help has a price that can be measured. Researchers working on
[an open RISC-V core](https://ar5iv.labs.arxiv.org/html/2311.08320) started from
[about 33 cycles](https://ar5iv.labs.arxiv.org/html/2311.08320). Their extension
[gives the handler a fresh set of registers](https://ar5iv.labs.arxiv.org/html/2311.08320)
and saves the old set in the background. It reached
[6 cycles](https://ar5iv.labs.arxiv.org/html/2311.08320), for
[10% more area](https://ar5iv.labs.arxiv.org/html/2311.08320) than a version with a better
interrupt controller alone. The cycle counts come from
[simulation](https://ar5iv.labs.arxiv.org/html/2311.08320), not from a finished chip.

## Peripherals that work alone, and the noise problem

Waking the core for every small event
[costs time and energy](https://arxiv.org/html/2311.09645v2). Families from
[at least four makers](https://arxiv.org/html/2311.09645v2) therefore let one peripheral
trigger another directly: Nordic, Microchip, Renesas and Silicon Labs. Nordic's nRF52840 links
[an event in one block to a task in another](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html),
with [no processor involved](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html).
For its XMEGA AU parts Microchip goes further and promises
[a delay that a designer can count on exactly](https://onlinedocs.microchip.com/oxy/GUID-496BDDB4-5627-433D-AB86-83A218578BF1-en-US-2/GUID-09E8FBDB-B5DA-4174-8D0B-040CF5832639.html).

A 2023 study shows what is at stake. The researchers simulated a small RISC-V core
answering an event by interrupt, which took
[16 cycles](https://arxiv.org/html/2311.09645v2). Their dedicated linking block needed
[2 or 7, depending on the kind of action](https://arxiv.org/html/2311.09645v2). For the
slower kind they also estimated power. At equal response time, the system drew
[2.5 times less](https://arxiv.org/html/2311.09645v2) while handling the event. At equal
clock speed the gain was
[1.6 times](https://arxiv.org/html/2311.09645v2).

Two families go beyond simple triggers, and a third shows a trap:

- **Decide before waking.** On some of its parts with Arm cores, Microchip says, an ADC can
  keep checking its results against a limit in standby.
  [The core sleeps on until the limit is crossed](https://onlinedocs.microchip.com/oxy/GUID-6F8CE700-48BE-43AB-A572-77DBC3F9A84D-en-US-1/GUID-82901D5E-441A-4B29-A0CF-CC7AF83962BD.html).
- **Make the peripheral programmable.** When RP2040 lacks an interface, a user can
  [write one for its PIO](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html),
  the programmable input and output block.
- **Share with care.** The ESP32's Wi-Fi
  [makes use of the second ADC](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/adc_oneshot.html).
  Guess: such conflicts are found late when a team reads only the feature list.

**Noise.** The rest of the chip can spoil an ADC's readings. ST's guide for its STM32 parts
names two routes. A switching pin
[can disturb an analogue pin through stray capacitance](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=21),
and pins that carry high current
[can make the supply dip](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=21).

The remedies fall to the chip, the program and the board. Microchip's megaAVR can
[convert while the processor sleeps](https://onlinedocs.microchip.com/oxy/GUID-F670183D-C025-46C7-B7F5-9BAD389BF43F-en-US-3/GUID-04AF294D-E707-4940-A7F5-6C14FF0E9EDB.html).
ST asks programmers to
[keep digital signals as still as possible during a conversion](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=35),
and says that averaging several samples
[can buy precision with time](https://www.manualslib.com/manual/1573810/St-Stm32.html?page=35).
On the board, TI suggests keeping the analogue supply and ground
[apart from the digital ones](https://www.ti.com/document-viewer/lit/html/SLAAEO8/GUID-80F4520D-5515-40C6-9E7B-DBBD9A43CE41),
but joining the two grounds in
[a star network](https://www.ti.com/document-viewer/lit/html/SLAAEO8/GUID-80F4520D-5515-40C6-9E7B-DBBD9A43CE41),
which means at a single point. It adds that in a chain of noise sources
[the worst one sets the result](https://www.ti.com/document-viewer/lit/html/SLAAEO8/GUID-2D218214-A454-4F2D-83AE-A82ACDF07763).

## Clocks, reset and supply

**Clocks.** Guess: one chip needs several sources because none is at once accurate, quick,
cheap and frugal. The ESP32 has
[two internal RC oscillators, one main crystal and an optional 32 kHz crystal](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/clk_tree.html).
An RC oscillator
[is usually less exact than a crystal](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/clk_tree.html),
though ESP32 software
[can measure the real frequency of the faster one](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/clk_tree.html).
A crystal can also fail. Microchip's AVR DB parts can detect that and
[keep running](https://onlinedocs.microchip.com/oxy/GUID-40910A7E-D42A-4D4C-B9C2-D8614E3BC666-en-US-6/GUID-BB96A5E4-FA04-4EF9-8188-A56E5D0C1066.html).

**Reset and brown-out.** When the supply sags, a chip
[can behave erratically](https://onlinedocs.microchip.com/oxy/GUID-2D8BBA90-9B0E-4610-9FDC-FC84B7F5C2D2-en-US-4/GUID-3314AF2A-8DAE-4CEA-8361-897799173E17.html).
A brown-out detector guards against this. The designer chooses a voltage, and
[a drop past it brings a restart or an interrupt](https://onlinedocs.microchip.com/oxy/GUID-2D8BBA90-9B0E-4610-9FDC-FC84B7F5C2D2-en-US-4/GUID-3314AF2A-8DAE-4CEA-8361-897799173E17.html),
in Microchip's description. TI's MSPM0L1306-Q1 adds
[early warning at three adjustable levels](https://ti.com/document-viewer/MSPM0L1306-Q1/datasheet/GUID-CCFB24C4-A071-482B-AFD3-8A4A54C038F5).
Guess: the warning gives firmware a moment to save its state before the reset. The board
has a part to play too. Espressif advises
[a resistor and capacitor on the ESP32's enable pin](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html),
to get the timing of power-up and reset right.

**Regulators.** The TI part above
[makes the supply for its own core](https://ti.com/document-viewer/MSPM0L1306-Q1/datasheet/GUID-CCFB24C4-A071-482B-AFD3-8A4A54C038F5),
with a regulator that
[serves every mode from run to standby](https://ti.com/document-viewer/MSPM0L1306-Q1/datasheet/GUID-CCFB24C4-A071-482B-AFD3-8A4A54C038F5).
The related MSPM0L1346 requires
[a 0.47 µF capacitor close to its core-voltage pin](https://ti.com/document-viewer/MSPM0L1346/datasheet/GUID-5F6D03B0-B810-4970-9065-47D20F158156).
The type of regulator shows in the idle current. Nordic lists its nRF5340, at 3 V and 25 °C
in one idle state, at
[1.3 µA with the switching regulator](https://docs.nordicsemi.com/r/bundle/ps_nrf5340/page/chapters/current_consumption/doc/current_consumption.html)
and
[3.3 µA with the linear one](https://docs.nordicsemi.com/r/bundle/ps_nrf5340/page/chapters/current_consumption/doc/current_consumption.html).

## Getting to low energy

TI's MSPM0 switches itself off in steps.

| Mode | What stops or stays | What it costs |
| --- | --- | --- |
| Sleep | [The processor's clock stops](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) | Guess: least saving, quickest return |
| Stop | [Processor, SRAM and one group of peripherals are off but keep their contents](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) | [The bus clock of the other group is held to 4 MHz](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) |
| Standby | [The same, with SRAM and registers kept](https://www.ti.com/product/mspm0l1306) (MSPM0L1306) | [The ADC is off too, and what remains gets 32 kHz at most](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) |
| Shutdown | [The core regulator is off](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) | [Memory is lost](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52), and [it wakes by reset, the debug link or certain pins](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) |

The ESP32 shows two methods. In light sleep, most of the chip
[has its clock stopped and its voltage lowered](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html).
Stopping the clock is called clock gating. In deep sleep, the processors and most RAM
[lose power altogether](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html),
which is power gating. A small coprocessor
[can go on working](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/sleep_modes.html)
meanwhile.

Retention lies in between: an idle memory
[keeps its data and leaks less](https://arxiv.org/html/2401.05548v2). EPFL puts the
saving for a memory bank in X-HEEP at
[about 42.5%](https://arxiv.org/html/2401.05548v2). Guess: cutting power entirely saves more.
Raspberry Pi said in 2024 that RP2040 with all clocks stopped still drew
[about 180 µA](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/),
and that RP2350, which can disconnect much of itself, gets to
[less than a tenth of that](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/).

Deeper is not always better, since
[a deeper sleep takes longer to leave](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification).
One reason is that
[oscillators may have to start again](https://docs.zephyrproject.org/latest/services/pm/system.html).
The Zephyr operating system therefore works with
[a break-even time](https://docs.zephyrproject.org/latest/services/pm/system.html) for each
state. After a shorter nap,
[the lighter state would have used less energy](https://docs.zephyrproject.org/latest/services/pm/system.html).

**Comparing data sheets.** TI's web page for the MSPM0L1306 gives
[1.0 µA in standby](https://www.ti.com/product/mspm0l1306) and names no temperature in
that line. The company's data sheet for the MSPM0L1305 shows how much can lie behind such
a number.

| [Standby, one timer on, 3.3 V](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000327702) | 25 °C | 85 °C | 125 °C |
| --- | --- | --- | --- |
| Typical | 1.0 µA | 2.4 µA | 11 µA |
| Maximum | 1.4 µA | 5.9 µA | 25 µA |

So the hot worst case is 25 times the typical figure at 25 °C. Between makers it is harder
still. Writer John Donovan warned in 2013 that their sleep modes
["may not be directly comparable"](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification).
The benchmark group EEMBC answers with a fixed test. Its Core Profile score covers
[sleep and the cost of entering and leaving it](http://www.eembc.org/ulpmark/ulp-cp/), in
[a cycle that repeats every second](http://www.eembc.org/ulpmark/ulp-cp/).
Guess: a fair comparison matches the voltage, temperature, retained memory, running clocks
and wake-up time, sets typical against typical, and then works out the energy for the
product's own duty cycle.

## Pins, package and a rough world

Guess: a small chip has more functions than pins, which is why they share. TI's
MSPM0L1228-Q1 softens this by
[giving many signals a choice of pins](https://ti.com/document-viewer/MSPM0L1228-Q1/datasheet/GUID-FD94ACD2-9EC9-47BF-8059-8CE66E5C5A91).
A switch at the pin then
[selects a single digital function](https://ti.com/document-viewer/MSPM0L1228-Q1/datasheet/GUID-FD94ACD2-9EC9-47BF-8059-8CE66E5C5A91).
Analogue inputs do not pass through that switch, and TI leaves it
[to the designer to make sure that the two never clash](https://ti.com/document-viewer/MSPM0L1228-Q1/datasheet/GUID-FD94ACD2-9EC9-47BF-8059-8CE66E5C5A91).
Some pins have a second life at start-up. The ESP32 reads
[five of them as settings](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html),
and a large capacitor on one, GPIO0,
[can send it into download mode](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html)
by mistake.

![Blocks on one chip, joined by lines: flash, the processor core and RAM share a bus with DMA, two peripherals and an ADC. An interrupt runs up to the core, a direct link joins the two peripherals, and a pin switch leads from them to the pins.](../visuals/05-lesson-chip-paths.svg)

*A simplified map that joins features of several chip families, so it is no single product. Not a real layout, and not to scale. Sources: the links in this section.*

The package sets the number of pins. RP2350A has
[60 pins, 30 of them general-purpose](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html),
and RP2350B
[80 pins, 48 of them general-purpose](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html).
Guess: the rest go mostly to supplies, clock, debug and external flash.

"Robust" can mean two things. TI notes that
[some users mix them up](https://www.ti.com/document-viewer/lit/html/SLAAET8A/GUID-86A5285F-1392-426D-993D-D550B23AEFAE),
above all in ratings for static discharge.
One is whether the chip survives. Damage there
[is permanent](https://www.ti.com/document-viewer/lit/html/SLAAET8A/GUID-86A5285F-1392-426D-993D-D550B23AEFAE).
The other is whether the running product
[misbehaves](https://www.ti.com/document-viewer/lit/html/SLAAET8A/GUID-86A5285F-1392-426D-993D-D550B23AEFAE)
when disturbed. TI says good hardware and firmware design
[can improve only the second](https://www.ti.com/document-viewer/lit/html/SLAAET8A/GUID-86A5285F-1392-426D-993D-D550B23AEFAE);
the first needs a change to the chip.

## Security and safety

**Secure boot** starts from something that cannot be altered. On the ESP32, the first code
is [in ROM](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html).
In the current scheme, which needs
[chip revision 3.0 or later](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html)
and has to be switched on, this code checks
[the signature of the next stage](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html).
A fingerprint of the public key is
[held in eFuses](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/security/secure-boot-v2.html),
bits that
[can be set once and never cleared](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/efuse.html).

**Isolation** keeps parts of the software away from each other. With TrustZone,
[an optional extension](https://docs.silabs.com/btmesh/9.0.2/series2-trustzone/02-r-basic)
of Arm's architecture, memory is split into secure and non-secure regions. Non-secure code
[cannot read or write the secure memory](https://docs.silabs.com/btmesh/9.0.2/series2-trustzone/02-r-basic).
It can only
[call in at entry points set aside for that](https://docs.silabs.com/btmesh/9.0.2/series2-trustzone/02-r-basic).
Trusted Firmware-M, reference software for the secure side, defines
[three levels](https://docs.zephyrproject.org/latest/services/tfm/overview.html). The
strictest divides the secure side again, so that
[one application service has no way into the next](https://docs.zephyrproject.org/latest/services/tfm/overview.html).
Some code must then exist twice, and
[the extra separation adds overhead](https://docs.zephyrproject.org/latest/services/tfm/overview.html).

**Debug locking** closes the door the developers used. JTAG is
[a debug connection](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html).
On the ESP32, an engineer can use it to
[pause the chip and look into its memory](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html).
On the STM32F205, the highest protection level
[shuts the JTAG port for good](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=17)
and [cannot be undone](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=17).
Guess: the same step makes it hard to examine a failed unit returned from the field.

Such defences can be beaten. Raspberry Pi
[held a hacking challenge](https://www.raspberrypi.com/news/rp2350-a4/) on RP2350, and a
2025 paper describes
[five attacks that defeat its secure boot](https://www.usenix.org/conference/woot25/presentation/muench).
They disturbed the chip with
[voltage, electromagnetic pulses and lasers](https://www.usenix.org/conference/woot25/presentation/muench).
Guess: that means having it in hand. For PSA Certified level 2, a laboratory looks at another
kind: [software attacks from afar, which could reach many devices](https://www.psacertified.org/getting-certified/silicon-vendor/).

**Safety.** A lockstep design
[gives the core a twin](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-E658F3C3-4DAE-4871-B3FC-30F1AD4D8D43.html).
Both work through one program, while a separate circuit checks that they agree. In
Microchip's AVR SD parts, a mismatch
[resets the chip](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-0A448D03-10F7-411A-B4AC-E73BA4A1176A.html).
The open VeeR EL2 core can be built with a second copy, which then runs
[two to four cycles late](https://chipsalliance.github.io/Cores-VeeR-EL2/html/main/docs_rendered/html/dual-core-lock-step.html).
Guess: a single disturbance then hits the two at different points in the program and is
easier to notice. VeeR's
[memories are not doubled](https://chipsalliance.github.io/Cores-VeeR-EL2/html/main/docs_rendered/html/dual-core-lock-step.html).
TI's TMS570LS0714, another lockstep design, also has
[error correction on flash and RAM](https://www.ti.com/product/tms570ls0714) and
[self-test for processor and RAM](https://www.ti.com/product/tms570ls0714).

![A core and its twin both feed a block marked compare. An arrow leads on to a block marked reset, with the words only if they differ.](../visuals/05-lesson-lockstep.svg)

*As in Microchip's AVR SD parts. The sizes are not to scale. Sources: Microchip, [on the twin core](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-E658F3C3-4DAE-4871-B3FC-30F1AD4D8D43.html) and [on the reset](https://onlinedocs.microchip.com/oxy/GUID-DBD827FF-30F8-4370-93C9-7EC3C6244FB4-en-US-7/GUID-0A448D03-10F7-411A-B4AC-E73BA4A1176A.html).*

## From reset to main, and the software beside the chip

What happens before the first line of an application? On
[the SAMD21, a Cortex-M0+ part](https://interrupt.nordicsemi.com/blog/zero-to-main-1), in
order:

1. The hardware loads the stack pointer
   [from address 0](https://interrupt.nordicsemi.com/blog/zero-to-main-1) and the address
   of the first code
   [from address 4](https://interrupt.nordicsemi.com/blog/zero-to-main-1).
2. That code, the reset handler,
   [fills variables in RAM with starting values kept in flash](https://interrupt.nordicsemi.com/blog/zero-to-main-1).
3. It [sets the remaining static variables to zero](https://interrupt.nordicsemi.com/blog/zero-to-main-1).
4. It [calls main](https://interrupt.nordicsemi.com/blog/zero-to-main-1).

Where everything sits is decided by a linker script, which engineer François Baldassari
calls ["a blueprint for your program"](https://interrupt.nordicsemi.com/blog/how-to-write-linker-scripts-for-firmware).

The application need not come first. A bootloader
[runs at reset, puts the application in place and hands over control](https://interrupt.nordicsemi.com/blog/how-to-write-a-bootloader-from-scratch).
It can also be a safety net: if new firmware turns out to be broken,
[an updater in the bootloader can still replace it](https://interrupt.nordicsemi.com/blog/how-to-write-a-bootloader-from-scratch).
The ESP32 has two in a row, one in ROM and
[one in flash](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/startup.html).
Given two slots in flash, its applications can be updated over the air, and after a power
cut
[the old one still starts](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html).
For the bootloader in flash, that page offers only a mode it calls unsafe, in which a cut at
the wrong moment
[can leave the device beyond recovery](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html).
Espressif's
[bootloader page](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/bootloader.html)
still says that it cannot be updated this way at all. Guess: a bootloader therefore deserves
the care given to hardware.

**Drivers.** For Arm Cortex parts, the chip maker supplies a file that lists
[the registers of the peripherals](https://open-cmsis-pack.github.io/svd-spec/main/index.html),
in [a format called CMSIS-SVD](https://open-cmsis-pack.github.io/svd-spec/main/index.html).
From this one source come
[the header files for C code](https://open-cmsis-pack.github.io/svd-spec/main/index.html)
and [the register views in debuggers](https://open-cmsis-pack.github.io/svd-spec/main/index.html).

**The operating system.** Zephyr is an open
[real-time operating system (RTOS)](https://docs.zephyrproject.org/latest/introduction/index.html).
When its scheduler chooses, it takes
[the most urgent task that is ready](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html).
The programmer can also mark a task as cooperative, and then
[the others wait until it gives way](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html).
Two features tie Zephyr to the chip. A devicetree
[describes the hardware as data](https://docs.zephyrproject.org/latest/build/dts/intro-scope-purpose.html),
and each class of driver has
[one common interface](https://docs.zephyrproject.org/latest/kernel/drivers/index.html).
Guess: moving to another chip then changes the description and drivers more than the
application. FreeRTOS, another such system, helps with low power: it can
[stop its regular timer interrupt while idle](https://www.github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch11.md).

Such software can be written while the chip is being made. Raspberry Pi says it developed
RP2040's boot ROM
[on an FPGA](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/), a chip whose
[circuits can be rearranged after it is made](https://www.wevolver.com/article/fpga-vs-microcontroller).
The team then spent
[several months on the development kit](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/)
as mass production was being prepared.

## Proving it, documenting it, supporting it

The general path of verification, tape-out and first silicon is covered in the section on
microprocessor architecture. Guess: four things stand out for a microcontroller.

**Prototypes are quick enough to use.** Raspberry Pi's team could
[write and try out its software](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/)
on an FPGA copy of RP2040, although the copy ran at
[48 MHz and the chip at 133 MHz](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).
Simulation is far slower. One second in the life of a chip
[can take several hours](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).
What an FPGA can imitate is
[the digital part of a chip](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).
Guess: the ADC, oscillators, regulators and pins are thus first tried together in
silicon, and faults gather there.

**The pins are part of the risk.** RP2350 is an example. The company reported that the
version it launched, called A2, had
[a design fault in the pads](https://www.raspberrypi.com/news/rp2350-a4/) that kept them
from switching off cleanly. With a 3.3 V supply, an input pin whose voltage lay between a
clear low and a clear high could leak
[up to 120 µA](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current).
Designers could add
[a pull-down resistor of 8.2 kΩ or less](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current),
or in some uses
[switch the input off between readings](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current).
In July 2025 Raspberry Pi announced a revised version, A4. The company says that its
[slightly altered pads no longer have this leak](https://www.raspberrypi.com/news/rp2350-a4/),
and that A4 [can directly replace A2](https://www.raspberrypi.com/news/rp2350-a4/).

**The documents are a promise.** TI marks early MSPM0 samples with an X and warns that they
[may not match the final electrical figures](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-3F8C32B0-AD84-4262-BFE3-EAC8450A6B9D).
Parts with the production mark
[have been fully characterised](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-3F8C32B0-AD84-4262-BFE3-EAC8450A6B9D),
the company says. For faults, Espressif publishes
[an errata list for the ESP32](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/index.html).
Revision 0.0
[could not survive a direct drop from 240 MHz to 160 or 80 MHz](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/03-errata-description/index.html).
The workaround was to pass through 40 MHz on the way, and
[revision 1.0 fixed it](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/03-errata-description/index.html).
Espressif's revision numbers carry a message for programmers: a new major number means that
[existing software must be updated](https://docs.espressif.com/projects/esp-chip-errata/en/latest/esp32/01-chip-identification/index.html).

**Support lasts for years.** As of December 2026, Espressif promises the ESP32 for
[at least 15 years from January 2016](https://www.espressif.com/en/products/longevity-commitment).
ST commits to
[10 years for STM32, renewed each year](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108),
in a post of December 2025. NXP adds that the end of a period
[does not automatically end production](https://www.nxp.com/productlongevity). Guess: such
promises matter because a customer's product may need requalifying if a chip disappears.

## When a microcontroller is the wrong choice

| If the product needs | Consider | Why |
| --- | --- | --- |
| Linux, or external memory | A microprocessor | Jacko Wilbrink, then of Microchip, gave [these two triggers](https://circuitcellar.com/research-design-hub/the-mpu-vs-mcu-decision/) in 2019. Without a memory management unit, Linux runs only [with limits](https://docs.kernel.org/admin-guide/mm/nommu-mmap.html) |
| [Very fast control loops](https://www.wevolver.com/article/fpga-vs-microcontroller), or highly parallel processing | An FPGA | It can [do many operations at once](https://www.wevolver.com/article/fpga-vs-microcontroller), but generally [draws more power](https://www.wevolver.com/article/fpga-vs-microcontroller) |
| Very large volume, or protection from copying | A custom chip | [Hard to reverse engineer](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/the-technical-and-business-side-of-custom-socs-vs-discrete-ic-boards), writes John Blyler. A speaker whom his article quotes but does not name warns of [a one-off design cost](https://developer.arm.com/community/arm-community-blogs/b/embedded-and-microcontrollers-blog/posts/the-technical-and-business-side-of-custom-socs-vs-discrete-ic-boards) that is heavy in proportion on any process. Guess: volume is what repays it |

Price does not always favour the microcontroller. Wilbrink, who
[marketed microprocessors](https://circuitcellar.com/research-design-hub/the-mpu-vs-mcu-decision/)
when he wrote, warned about memory: once extra chips are needed for it,
[the microprocessor may turn out the cheaper system](https://circuitcellar.com/research-design-hub/the-mpu-vs-mcu-decision/).

The choice need not be one or the other. Linux
[suits quick control of single pins badly](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/),
as Raspberry Pi said when it launched RP2040. In many projects at home and in industry, it
added,
[a microcontroller sits beside one of its computers](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/)
and looks after the pins.

Looked up 23 and 24 December 2026. One detail about three TI chips, how they hide part of their wait for flash, was added on 26 December.
