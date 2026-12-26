# The evolution of the microcontroller

**In short:** a microcontroller (MCU) puts a processor, its memory and its input and
output on one cheap chip. Calculator chips did this in 1971, and general-purpose parts
followed from 1974. The microprocessor's story is about speed. This one is about
everything around the processor: program memory that became easy to rewrite, peripherals
that moved on chip, standby currents that fell below a microamp, and tools that became
cheap enough for beginners. Makers' own processor designs then gave way, in many families,
to shared licensed ones. Security hardware, machine-learning blocks and RISC-V cores are
the latest additions. In this section KB and MB count in powers of two, so 1 KB is 1,024
bytes.

## What makes it a microcontroller

Nothing in the parts list sets a microcontroller apart. The Computer History Museum gives it
a processor, ROM and RAM,
[the same as any microprocessor system](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
What differs is the job. One chip is enough because the work is small. The museum's
examples are a microwave oven and a toy,
[which ask little of a processor](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).

The names overlap. One of the museum's pages calls these parts
["single-chip microprocessors (called microcontrollers)"](https://www.computerhistory.org/revolution/digital-logic/12/284).
A 1998 court ruling on who invented them speaks of
["a computer formed on a single integrated circuit chip"](https://case-law.vlex.com/vid/hyatt-v-boone-96-887262718).
Guess: the split became real in practice between 1971 and 1976, when one group of chips
kept its memory outside and the other took it in. This rests on the product dates below.
No source found here says who first used the word.

## Which chip was first

It depends on whether a chip sold for one purpose counts.

**If any single chip with processor, memory and input/output counts,** the answer is a
calculator chip. The earliest one-chip calculator that the sources here describe was
Mostek's MK6010 of
[late 1970](https://eejournal.com/article/a-history-of-early-microcontrollers-part-1-calculator-chips-came-first),
not a part from Texas Instruments (TI). That date is Steven Leibson's, in EE Journal (2022).
The Old Calculator Museum holds a newspaper report on Mostek's chip from
[February 1971](https://oldcalculatormuseum.com/n-busicomhandyle120a.html). No source read here
says whether that chip ran a stored program, so it may not have been a microcontroller. TI
announced its TMS1802NC on
[17 September 1971](http://www.datamath.org/Chips/TMS0100.htm),
and this one did hold a program. TI's patent describes a ROM with room for
[320 instructions, each 11 bits wide](https://patents.google.com/patent/US4074351A/en).

Two writers favour TI. Leibson gives the title to
[the calculator chips that Gary Boone and Michael Cochran designed there](https://eejournal.com/article/a-history-of-early-microcontrollers-part-1-calculator-chips-came-first).
Chip historian Ken Shirriff points to a calculator family, the TMS0100, which he dates to
1971. It is, he says,
[the reason TI is usually named as the MCU's inventor](https://www.righto.com/2020/11/reverse-engineering-ram-storage-in.html).
Leibson gives that family name a later date,
[September 1972, when it also took in the older TMS1802NC](https://eejournal.com/article/a-history-of-early-microcontrollers-part-1-calculator-chips-came-first).

**If it must be sold for general use,** the sources read here point to TI's 4-bit TMS1000,
[announced in 1974](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
Shirriff and Hackaday both put it first, each with a condition. Shirriff's is that the
single-chip computer was
[on commercial sale](https://www.righto.com/2020/11/reverse-engineering-ram-storage-in.html).
Hackaday's is volume:
["the first true MCU that got produced in large volumes"](https://hackaday.com/2024/01/12/the-early-history-of-the-microcontroller-it-came-from-texas).
Leibson puts the same family
[second](https://eejournal.com/article/a-history-of-early-microcontrollers-part-2-the-texas-instruments-tms1000),
after the calculator chips.

**There was a legal dispute too.** Inventor Gilbert Hyatt also claimed the single-chip
computer. In June 1998 a United States appeals court decided the contest
[in Boone's favour](https://www.law.cornell.edu/patent/comments/96_1514.htm). The court
also left standing a finding that Hyatt's application
[failed patent law's test for describing an invention](https://www.law.cornell.edu/patent/comments/96_1514.htm).

In volume a TMS1000 cost
[$2](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/),
or [$2 or $3](https://eejournal.com/article/a-history-of-early-microcontrollers-part-2-the-texas-instruments-tms1000)
by Leibson's account. A toy and a burglar alarm might
[both have one inside](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/),
but not the same one. The program was fixed in the silicon, so each new use
[needed its own version from the factory](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt).

![Two chips of the same shape lie side by side, one marked toy and one marked alarm. Each carries a different pattern of squares, which stands for its program.](../visuals/02-lesson-mask.svg)

*The patterns are invented, and the pins are only indicated. Sources: [TI's manual of 1975](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt), [Computer History Museum](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).*

## Intel's 8048 and the long life of the 8051

Intel introduced its [8-bit](https://archive.org/stream/bitsavers_intel80489sersManualJul78_18547955/9800270D_MCS-48_Family_Users_Manual_Jul78_djvu.txt) MCS-48 family in
[1976](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
It sold one design with
[two kinds of program memory](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
The 8048 had mask ROM, written in the factory. The 8748 had EPROM, which the customer
could erase and use again. It came out before its sister, by
[Leibson's reading of the engineers' oral history](https://eejournal.com/article/a-history-of-early-microcontrollers-part-4-the-intel-8048-and-8748),
and Intel's own text of May 1980 names
[the 8748 as the part of 1976](https://archive.org/stream/bitsavers_intel8051TcrocomputerArchitecturalSpecificationand_7250526/TP-40_8051_Single-Chip_Microcomputer_Architectural_Specification_and_Functional_Description_May1980_djvu.txt).
With the 8748,
[a prototype or a short production run](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)
no longer needed a factory mask. The IBM PC's keyboard was scanned by
[an 8048](https://archive.org/stream/IBMPCIBM5150TechnicalReference6322507APR84/IBM%20PC%20IBM_5150_Technical_Reference_6322507_APR84_djvu.txt).

By Leibson's account, the MCS-48 was about a year old when Intel
[began to define a successor](https://eejournal.com/article/a-history-of-early-microcontrollers-part-4-the-intel-8048-and-8748),
and some customers were already
[short of space for their programs](https://eejournal.com/article/a-history-of-early-microcontrollers-part-4-the-intel-8048-and-8748).
The result, the 8051, was introduced in
[1980](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html).
Intel's January 1981 manual gives it
[4 KB of ROM and 128 bytes of RAM](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt),
[two 16-bit timers](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) and a serial port
(UART). Jan Waclawek, who wrote a history of the part, mentions
[many cheaper MCUs without a UART as late as the 2000s](https://www.cpushack.com/Historyofthe8051.html).
It was not quick. The clock had to tick
[12 times for one instruction cycle](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt), so a
12 MHz part got through a million cycles a second.

Intel puts its own sales of the family at
[100 million by the end of its first ten years](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html).
Three things bear on its long life.

- **Many suppliers, one design.** Intel licensed the design out. Atmel's annual report for
  1998 lists a member of the family as
  ["licensed from Intel"](https://sec.gov/Archives/edgar/data/872448/000089161899001059/0000891618-99-001059.txt).
  A buyer could turn to other makers, whose versions
  [usually stayed compatible with the original](https://www.cpushack.com/Historyofthe8051.html).
  Waclawek holds that these two facts together
  [kept the part alive](https://www.cpushack.com/Historyofthe8051.html). Leibson reports that a
  flyer from the tools firm Keil, picked up in 2006, listed
  [more than 1,000 variants from over 60 suppliers](https://eejournal.com/article/a-history-of-early-microcontrollers-part-8-the-intel-8051).
  Keil's website still names
  [dozens of makers](https://www.keil.com/dd/chips/all/8051.htm).
- **Unchanging jobs.** Typing demands
  [no better chip than it did 30 years earlier](https://eejournal.com/article/a-history-of-early-microcontrollers-part-8-the-intel-8051),
  in the view of John Wharton, whose proposal became the 8051, because the typist sets the
  pace (a 2008 oral history, quoted by Leibson).
- **Life as a building block.** TI's CC2540, a Bluetooth chip,
  [has an 8051 core inside](https://www.ti.com/product/CC2540).

Guess: together these separated the instruction set from Intel's product. Once tools and
code worked with many makers' chips, the end of any one part no longer mattered.

## What the rivals did differently

**Motorola followed the car.** General Motors (GM) was
[the lead customer](https://www.cpushack.com/2016/08/19/cpu-of-the-day-motorola-mc6801-the-second-first-6800-mcu/)
for the MC6801. [Leibson](https://eejournal.com/article/a-history-of-early-microcontrollers-part-5-the-motorola-6801)
and the CPU Shack site both date it to
[1977](https://www.cpushack.com/2016/08/19/cpu-of-the-day-motorola-mc6801-the-second-first-6800-mcu/),
though CPU Shack notes that most sources say 1978. Its
[multiply instruction](https://archive.org/stream/bitsavers_motorola68ReferenceManualMay84_19173732/MC6801RM_AD2_MC6801_Reference_Manual_May84_djvu.txt)
was, by Leibson's account,
[there for GM](https://eejournal.com/article/a-history-of-early-microcontrollers-part-5-the-motorola-6801).
Government limits on pollution and fuel use, he writes, had pushed GM towards
[a carburettor run by electronics](https://eejournal.com/article/a-history-of-early-microcontrollers-part-5-the-motorola-6801).
GM's engineers described
[such a system in 1980](https://saemobilus.sae.org/papers/gm-micro-computer-engine-control-system-800053).
Leibson puts GM's use at
[25,000 Motorola MCUs a day](https://eejournal.com/article/a-history-of-early-microcontrollers-part-5-the-motorola-6801)
by the second half of 1980. No second source was found for that number.
Carleton University dates the 68HC11 to [1984](https://carleton.ca/scs/vintage-computing/item/vin113/).
Motorola and GM [defined it together](https://saemobilus.sae.org/papers/automotive-electronics-microprocessors-hood-852272),
a GM engineer wrote in 1985. It
had [an eight-channel analogue-to-digital converter (ADC)](https://archive.org/stream/bitsavers_motorola68hnicalDataRev6_8429539/1991_68HC11A8_Technical_Data_Rev6_djvu.txt).

**Zilog's Z8** was described in the trade press by
[31 August 1978](https://eejournal.com/article/a-history-of-early-microcontrollers-part-7-the-zilog-z8),
as Leibson found, a year before the date that many online sources give. Results did not have to
pass through one special register, the accumulator. By Zilog's manual,
[any of its 124 general-purpose registers would do](https://archive.org/stream/bitsavers_zilogz8033rPreliminaryTechnicalManual197812_5183766/03-3047-02_Z8_Microcomputer_Preliminary_Technical_Manual_197812_djvu.txt).
In 1995 Zilog named
[keyboards and infrared remote controls](https://www.oocities.org/siliconvalley/peaks/3938/z8otp.htm)
as uses for later parts.

**The PIC may have started as a helper.** General Instrument had a 16-bit processor, the CP1600.
Leibson writes that the PIC1650 of
[1976](https://eejournal.com/article/a-history-of-early-microcontrollers-part-9-the-general-instruments-pic1650)
was
[to be its peripheral chip](https://eejournal.com/article/a-history-of-early-microcontrollers-part-9-the-general-instruments-pic1650).
The maker's own 1977 catalogue already sold it as
[an 8-bit single-chip microcomputer](https://archive.org/stream/gimicroelectronicsdatacatalog1977full/GI%20MicroElectronics%20Data%20Catalog%201977%20-%20Full_djvu.txt).
By Microchip Technology's account, it was
[spun off from General Instrument](https://www.twst.com/interview/gordon-parnell-microchip-technology-incorporated-mchp) in 1989.
By the museum's account, the family's successes were in
[cheap consumer goods](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).

**Atmel's AVR** grew out of
[dissatisfaction with existing MCUs](https://spectrum.ieee.org/chip-hall-of-fame-atmel-atmega8),
felt by two students at a Norwegian university. Their answer was a RISC design, which
buys its efficiency with
[a smaller set of instructions](https://spectrum.ieee.org/chip-hall-of-fame-atmel-atmega8).
Ease of programming was
[one of their aims](https://spectrum.ieee.org/chip-hall-of-fame-atmel-atmega8).
IEEE Spectrum dates the first commercial part, the AT90S8515, to
[1996](https://spectrum.ieee.org/chip-hall-of-fame-atmel-atmega8).
Atmel's annual report for 1998 says that the family was announced in
[June 1997](https://sec.gov/Archives/edgar/data/872448/000089161899001059/0000891618-99-001059.txt).
Atmel itself was
[bought by Microchip in April 2016](https://ir.microchip.com/news-events/press-releases/detail/543/microchip-technology-completes-atmel-acquisition-and-provides-update-on-its-fiscal-fourth-quarter-2016),
and as of December 2026 AVR is
[one of Microchip's 8-bit lines](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic-and-avr).

## Program memory: from factory mask to field update

Guess, summing up the table: each step moved the moment when the program becomes final
closer to the user.

| Memory | Who writes it | What it changed | What it cost |
| --- | --- | --- | --- |
| Mask ROM | The chip factory | The starting point, as in the TMS1000 | [A factory version for each use](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt) |
| EPROM | The developer, who erases it with ultraviolet light | [A prototype no longer needs a factory mask](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) | [An expensive window](https://computerhistory.org/blog/pioneers-of-semiconductor-non-volatile-memory-nvm-the-first-four-decades/), [made of quartz](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/eprom.html) |
| One-time programmable (OTP) | The customer, once | [No window, so a lower price](https://computerhistory.org/blog/pioneers-of-semiconductor-non-volatile-memory-nvm-the-first-four-decades/) | No second chance |
| EEPROM | The developer, electrically | [The ultraviolet lamp is gone](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller) | Not found |
| Flash | The developer, or the product itself | [Quick changes of program](https://www.cpushack.com/Historyofthe8051.html) | [Until about 2001](https://design-reuse.com/news/472/microchip-develops-flash-technology-cut-cost-re-programmable-mcus.html), [a higher price than OTP](https://www.electronicdesign.com/technologies/embedded/digital-ics/article/21772574/pmos-technology-kicks-flash-mcu-price-below-otp) |

Microchip's PIC16C84 of
[1993](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller)
was an 8-bit MCU with EEPROM. Its lead designer, Rod Drake, said that users could now
["change their code on the fly"](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller).
By IEEE Spectrum's figures, rival parts cost
[about four times its price of under $5](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller).
By Waclawek's account, Atmel put
[flash on an 8051, the 89C51](https://www.cpushack.com/Historyofthe8051.html), in the same
decade, which is how
[the hobbyist came to the 8051](https://www.cpushack.com/Historyofthe8051.html).

Flash was dearer at first. By November 2001 the gap could run the other way, by
[as much as 15%](https://www.electronicdesign.com/technologies/embedded/digital-ics/article/21772574/pmos-technology-kicks-flash-mcu-price-below-otp),
according to Electronic Design's report on Microchip's flash parts.

Rewritable memory also changed what happens after sale. Embedded-software consultant
Jacob Beningo argued in 2018 that
[field updates had become a near-universal requirement](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode).
The idea was old: Intel's manual of 1978 offered the 8748 for
[temporary updates in the field](https://archive.org/stream/bitsavers_intel80489sersManualJul78_18547955/9800270D_MCS-48_Family_Users_Manual_Jul78_djvu.txt),
and Waclawek credits flash with
[allowing them in 8051 products](https://www.cpushack.com/Historyofthe8051.html). The price is
a second program on the chip, the bootloader, and, Beningo warns,
[real development work for a team that writes its own](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode).
His way round that work, for updates over USB, is an MCU
[whose ROM already holds a bootloader](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode).
STMicroelectronics (ST) explains its task:
[getting the application into flash](https://community.st.com/s/article/why-do-we-need-a-bootloader-in-a-microcontroller).
Guess: updates also opened a security problem, because a route that lets the maker replace
the program can let an attacker do so.

![A box marked new program stands outside a chip. An arrow leads from it to a small block on the chip marked bootloader, and a second arrow leads down to a larger block marked application, in flash.](../visuals/02-lesson-bootloader.svg)

*The sizes are not to scale. Source: [STMicroelectronics](https://community.st.com/s/article/why-do-we-need-a-bootloader-in-a-microcontroller).*

## 32 bits and a shared core

**The limit** was fragmentation. A 2009 article from the firm Embedded Labs counted, for 2007,
[over 50 architectures from more than 40 vendors](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html),
and even the largest vendor held
[no more than 5% of the market](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html).
Guess: each architecture needed its own compiler, debugger and trained engineers, so code
and skills stayed with one vendor.

Going to 32 bits did not need a shared core. In April 1989 Motorola already had a design of
its own, the 68332, and by its reckoning
[no 32-bit MCU had come earlier](https://www.techmonitor.ai/?p=247211). Guess: what sharing
added was a processor that no single chip maker had to design.

**One answer** was the ARM7TDMI, a 32-bit core that a chip maker could license. Such a
customer paid Arm twice,
[once for the licence and again as its chips were produced](https://newsroom.arm.com/blog/arm-official-history).
That is Arm's own account, and the offer was open to many firms. Atmel was
[years ahead of Philips](https://design-reuse.com/news/4125/philips-arm-microcontroller-line.html),
which still had its ARM7TDMI parts
[in development](https://design-reuse.com/news/4125/philips-arm-microcontroller-line.html)
in October 2002. In favour of standard parts, Philips's marketing director for MCUs
pointed to
[the rising one-off cost of designing a custom chip](https://design-reuse.com/news/4125/philips-arm-microcontroller-line.html).
Atmel's pitch in October 2004 was price. Its ARM7 flash parts started
[just under $3 in volume](https://us.design-reuse.com/news/8934/atmel-sub-3-arm7-flash-microcontroller.html),
for designs
[caught between the 8-bit and 32-bit classes](https://us.design-reuse.com/news/8934/atmel-sub-3-arm7-flash-microcontroller.html).
Philips's chip business later changed its name and its owners. It
[became NXP in 2006](https://www.electronicdesign.com/technologies/discrete-power-semis/article/21857311/philips-semiconductors-becomes-nxp),
the year in which private-equity investors
[bought 80.1% of it](https://www.sec.gov/Archives/edgar/data/0001396945/000110465907055809/a07-20146_16k.htm).

**A later answer** was a core meant for the job. In January 2004 Arm was discussing one with
its partners: an ARM7 variant that its chief executive, Warren East,
[rated above the ARM7TDMI for control work](https://design-reuse.com/news/7053/arm-preps-core-32-bit-microcontroller-market.html).
The Cortex-M3 was announced on
[19 October 2004](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html).
By Arm's account it changed three things that matter in a small controller:

- [Interrupt handling was part of the package](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html),
  through a built-in controller.
- A program took
  [74% of the memory](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html)
  that purely 32-bit code would need, because the Thumb-2 instruction set also has 16-bit
  forms.
- [A single wire was enough for debugging](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html),
  which leaves more pins free.

In March 2006 Luminary Micro announced parts with the core, which it called
[the first anywhere in silicon](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html),
at prices from
[$1](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html).
That May, Electronic Design described them as
["the first 32-bit microcontrollers based on the ARM Cortex-M3 processor"](https://www.electronicdesign.com/technologies/components/electromechanical/article/21750070/luminary-micro-debuts-first-cortexm3based-mcus).
By the same 2009 article, six of the world's ten largest chip companies
[had licensed the core by March 2009](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html),
out of 28 licensees in all.

**What was lost.** No source found here weighs this up. Guess: the facts below point to three
losses.

- **The core as a selling point.** Makers were left to compete
  [on peripherals](https://design-reuse.com/articles/36581/basics-of-the-cortex-mcu-software-interface-standard.html),
  as Trevor Martin of the tools firm Hitex saw it in 2015, because the processor was the
  part they had in common.
- **The full portability that a shared core seems to promise.** A timer or a port can still
  differ from one maker to the next. Arm's shared software layer, CMSIS, covers how programs
  reach such blocks,
  [not what the blocks are](https://arm-software.github.io/CMSIS_6/latest/General/index.html).
  Guess: this is why changing vendor still means rewriting the code that drives timers,
  ports and converters.
- **Independence.** In August 2023 five chip companies, among them the MCU makers NXP and
  Infineon, said they would
  [put money into a joint RISC-V company](https://www.nordicsemi.com/News/2023/08/Leading-Semiconductor-Industry-Players-Join-Forces-to-Accelerate-RISC-V).
  Network World describes all five as
  [dependent on Arm](https://www.networkworld.com/article/3704230/chip-makers-team-up-to-take-on-arm-with-risc-v.html),
  and reports that many looked there for the motive.

## Low power becomes the product

TI's MSP430 is a clear example. TI traces it to
[Freising, Germany](https://ti.com/document-viewer/lit/html/SSZTAF0/GUID-3B8E2FDA-6DFF-427B-99C5-2130383C0555).
In August 2004 TI was promoting a standby current of
[0.8 µA at best, real-time clock included](https://phys.org/news/2004-08-texas-instruments-ultra-low-power-msp430-technology.html)
and a wake-up of
[under six microseconds](https://phys.org/news/2004-08-texas-instruments-ultra-low-power-msp430-technology.html).
An analyst quoted in the same article saw uses in
[security systems and in several kinds of meter, gas included](https://phys.org/news/2004-08-texas-instruments-ultra-low-power-msp430-technology.html).
For a 2007 version built for metering, TI's promise was a battery lasting
[more than a dozen years](https://www.webwire.com/ViewPressRel.asp?aId=35544).

Rivals quoted the same kind of figure. For Atmel's picoPower AVRs of 2006 it was
[0.65 µA at best, again with the clock counting](https://www.presseportal.ch/fr/pm/100005958/100515873).
They were meant for products such as keyless entry, which spend long periods asleep and need
[a battery to last for years](https://www.presseportal.ch/fr/pm/100005958/100515873).
In [2009](https://www.electronicdesign.com/technologies/industrial/boards/article/21758430/mcu-sleeps-using-20-na)
Microchip quoted its XLP parts at
[0.5 µA in the same state and 0.02 µA in their deepest sleep](https://futurlec.com/News/Microchip/nanoWatt.shtml).
These are makers' figures, and the test conditions may differ. Guess: the shared pattern is
to wake quickly, work briefly and return to a choice of sleep modes. TI's MSP430F235, for
example, has
[five low-power modes](https://www.ti.com/product/MSP430F235).

The next step joined low power to the shared 32-bit core. Norway's Energy Micro announced
its Cortex-M3 EFM32 Gecko in
[October 2009, with samples at lead customers](https://design-reuse.com/news/21860/energy-micro-arm-microcontroller.html).
The company claimed that existing MCUs, from 8-bit to 32-bit, needed
[four times as much energy](https://design-reuse.com/news/21860/energy-micro-arm-microcontroller.html).

Claims like that need a common test. In March 2014 the benchmark group EEMBC released
[ULPBench, which measures ultra-low-power MCUs by one agreed method](https://eembc.org/press/pressrelease/140304.htm).
Its president called it a tool for getting
["to the truth of the manufacturer's claims"](https://design-reuse.com/news/34078/eembc-benchmark-ultra-low-power-microcontroller.html).

## Peripherals move on chip

Guess: the order below is worked out from the dates of the example parts. It is not
taken from one history, and earlier examples of each may exist.

| Peripheral | Example part | Date | Who wanted it |
| --- | --- | --- | --- |
| Timers and serial port | [Intel 8051](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) | [1980](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html) | [John Wharton recalled a demand for both](https://eejournal.com/article/a-history-of-early-microcontrollers-part-8-the-intel-8051) |
| ADC | [Motorola 68HC11](https://archive.org/stream/bitsavers_motorola68hnicalDataRev6_8429539/1991_68HC11A8_Technical_Data_Rev6_djvu.txt) | [1984, by Carleton University](https://carleton.ca/scs/vintage-computing/item/vin113/) | Guess: control work with analogue sensors |
| CAN | [Philips P8xC592](https://www.nxp.com/products/P80C592FFA) | [Data sheet of 1996](https://www.nxp.com/products/P80C592FFA) | [Industrial equipment and cars](https://www.nxp.com/products/P80C592FFA) |
| Motor-drive pulse outputs (PWM) | [TI TMS320F240](https://www.digikey.com/es/ptm/t/texas-instruments/microcontrollers-evolution-of-the-c2000-microcontroller-platform/tutorial?slide=2) | [1997](https://www.digikey.com/es/ptm/t/texas-instruments/microcontrollers-evolution-of-the-c2000-microcontroller-platform/tutorial?slide=2) | [Digital control of motors](https://www.digikey.com/es/ptm/t/texas-instruments/microcontrollers-evolution-of-the-c2000-microcontroller-platform/tutorial?slide=2) |
| USB | [Atmel AT91SAM7S](https://us.design-reuse.com/news/8934/atmel-sub-3-arm7-flash-microcontroller.html) | [2004](https://us.design-reuse.com/news/8934/atmel-sub-3-arm7-flash-microcontroller.html) | [Products that plug into a PC](https://us.design-reuse.com/news/8934/atmel-sub-3-arm7-flash-microcontroller.html) |
| Radio | [Chipcon, later TI, CC2430](https://www.ti.com/product/CC2430) | [Announced September 2005](https://us.design-reuse.com/news/11336/chipcon-true-system-chip-soc-zigbee-solution.html) | [Meter reading and building automation, among others](https://us.design-reuse.com/news/11336/chipcon-true-system-chip-soc-zigbee-solution.html) |

CAN (Controller Area Network) shows how an industry pulls a block on chip. Work began at
Bosch [in 1983](https://www.can-cia.org/can-knowledge/history-of-can-technology), because
[cars needed something that no existing network offered](https://www.can-cia.org/can-knowledge/history-of-can-technology).
The users' group, CAN in Automation, credits Intel with the first controller chip, the
82526 of
[mid-1987](https://www.can-cia.org/can-knowledge/history-of-can-technology). Mercedes-Benz
adopted CAN for
[its top models in 1991](https://www.can-cia.org/can-knowledge/history-of-can-technology).
Philips's P8xC592 saved a chip on the board:
[an 8051-type MCU and a CAN controller, otherwise two Philips parts, became one](https://www.nxp.com/products/P80C592FFA).
By the users' group's account,
[cutting the wiring was not what CAN was for](https://www.can-cia.org/can-knowledge/history-of-can-technology).

Motors and radio followed the same path. On TI's F240 the pulse
generator for driving a motor
[shares the chip with flash and an ADC](https://www.digikey.com/es/ptm/t/texas-instruments/microcontrollers-evolution-of-the-c2000-microcontroller-platform/tutorial?slide=2),
even though TI announced the part as a signal processor.
The CC2430 combined
[a 2.4 GHz transceiver](https://www.ti.com/product/CC2430) with
[an 8051 core](https://www.ti.com/product/CC2430) and flash. Guess: the cost of all this
is choice. Every added block suits some customers and is dead area for others, which may be
why the 8051 alone came in so many variants.

## Who could use them

Seeing inside a running processor once took special hardware. Engineers plugged in an
emulator built around a bond-out chip,
[made with extra connections for that purpose](https://hackaday.com/2025/10/01/lost-techniques-cpu-in-circuit-emulation).
The plug between emulator and board, Gary Swoboda wrote in 2003,
[became the weak point](https://www.electronicdesign.com/technologies/industrial/boards/article/21773486/design-view-design-solution-the-history-behind-vanishing-visibility).
Later both the plug and the bond-out chip fell out of use, because the debugging logic had
moved
[into the ordinary production part](https://www.electronicdesign.com/technologies/industrial/boards/article/21773486/design-view-design-solution-the-history-behind-vanishing-visibility).
A PC could then do the debugging,
[connected by JTAG](https://www.electronicdesign.com/technologies/industrial/boards/article/21773486/design-view-design-solution-the-history-behind-vanishing-visibility),
a test interface shared across the industry.

Teaching produced a cheaper way in. Massimo Banzi, who taught at a design institute in
Ivrea, Italy, had been using the BASIC Stamp. A working set cost
[around $100](https://spectrum.ieee.org/the-making-of-arduino), and it
[could not keep up with some of his students' ideas](https://spectrum.ieee.org/the-making-of-arduino).
The replacement, Arduino, came out in
[2005](https://spectrum.ieee.org/the-making-of-arduino) with a target price of
[$30](https://spectrum.ieee.org/the-making-of-arduino). Atmel's ATmega8
[powered the early boards](https://spectrum.ieee.org/chip-hall-of-fame-atmel-atmega8).
Sales had passed
[a quarter of a million by October 2011](https://spectrum.ieee.org/the-making-of-arduino),
clones aside.

A chip maker then went lower still. In June 2010 TI priced its MSP430 LaunchPad kit at
[$4.30](https://www.eejournal.com/article/20100623-07/), with
[a USB emulator on the board](https://www.eejournal.com/article/20100623-07/).
Guess: the lasting change is who can start. A tool that once needed a company budget
became something a student could buy, and vendors began to treat learners as future
customers.

![Three bars show prices: a BASIC Stamp set at around $100, Arduino's target price of $30 and TI's LaunchPad kit of 2010 at $4.30. Each bar is much shorter than the one above it.](../visuals/02-lesson-kits.svg)

*The bars are to scale. The three are different products, and inflation is not counted. Sources: [IEEE Spectrum](https://spectrum.ieee.org/the-making-of-arduino), [EE Journal](https://www.eejournal.com/article/20100623-07/).*

## The last ten years

**Security.** On a small core with Arm's TrustZone, Microchip says, hardware
[walls the application off from certified code](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print).
Microchip announced the SAM L11 with it in
[June 2018](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print),
along with
[protected storage for keys, and secure boot](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print).
NXP announced the LPC5500 that October and
expected to make it in volume from
[early 2019](https://www.nxp.com/company/about-nxp/newsroom/NW-LPC5500-FLASH). Law now
pushes the same way. Under the European Union's Cyber Resilience Act, reporting duties began
on
[11 September 2026](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation),
and the whole act applies from
[11 December 2027](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation).
Selling a device will then also commit its maker to
[security support, such as patches for the holes found](https://techcrunch.com/2024/12/10/eu-cybersecurity-rules-for-smart-devices-enter-into-force).

**Machine learning.** Running a trained model, known as inference, is the one job of a
[neural processing unit (NPU)](https://aws.amazon.com/what-is/npu/), as Amazon Web Services
defines it. The one in ST's STM32N6 has
[nearly 300 units that multiply and add](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/),
and is rated at up to
[600 billion operations a second](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus).
Volume supply of the chip began in December 2024,
[14 months after the first chosen customers had parts](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/).
By March 2026 the idea had reached the cheap end. TI says its
MSPM0G5187 has an NPU, costs
[under $1 each when bought by the thousand](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device)
and is
[in production](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device).

![One chip drawn as nine blocks in three rows. The rows hold processor core, program memory and RAM; timers, serial port and ADC; and motor pulses, then CAN, USB and radio, and last security and NPU.](../visuals/02-lesson-blocks.svg)

*Simplified: not a real layout, not to scale, and not every chip has every block. Sources: the links in this section.*

**RISC-V**, an instruction set that anyone may
[use without paying royalties](https://riscv.org/about/), has entered in four ways.

- **As the main core.** GigaDevice announced its GD32V series in
  [August 2019](https://www.gigadevice.com/about/news-and-event/news/gigadevice-unveils-the-gd32v-series-with-risc-v-core)
  and claims to have been
  [first with a 32-bit general-purpose RISC-V MCU](https://www.gigadevice.com/about/news-and-event/news/gigadevice-unveils-the-gd32v-series-with-risc-v-core).
  Renesas makes
  [a similar claim](https://www.renesas.com/en/about/newsroom/renesas-introduces-industry-s-first-general-purpose-32-bit-risc-v-mcus-internally-developed-cpu-core)
  for parts it released in
  [March 2024](https://www.renesas.com/en/about/newsroom/renesas-introduces-industry-s-first-general-purpose-32-bit-risc-v-mcus-internally-developed-cpu-core)
  with a core of its own. Guess: both can stand only if Renesas means the first with a
  core designed in-house.
- **As a route to very low prices.** WCH's
  [32-bit](https://github.com/openwch/ch32v003) CH32V003 was reported in October 2022 at
  [under 10 cents in quantity](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc).
- **Beside Arm.** Raspberry Pi's RP2350 lets software choose between
  [two Arm cores and two RISC-V cores](https://www.raspberrypi.com/products/rp2350/).
  Nordic's nRF54L parts give RISC-V
  [a supporting role next to an Arm core](https://www.nordicsemi.com/Nordic-news/2024/11/Nordic-Semiconductor-launches-nRF54L15-nRF54L10-and-nRF54L05-next-generation-wireless-SoCs?lang=ja).
- **In cars, but not yet on sale.** Infineon announced its AURIX RC1 in
  [November 2026](https://www.automotiveworld.com/news/infineon-unveils-its-first-risc-v-microcontroller-family/),
  with samples planned for
  [the first half of 2027](https://www.vlsi.kr/en/infineon-aurix-rc1-flash-en/).

## Why 8-bit parts are still sold

The clearest arguments come from people who sell them. Wayne Freeman of Microchip named
two in 2016:
[price and energy use](https://www.electronicdesign.com/technologies/embedded/digital-ics/processors/microcontrollers/article/21802087/11-myths-about-8-bit-microcontrollers).
A buyer, he said, should
[add up everything the design needs](https://www.electronicdesign.com/technologies/embedded/digital-ics/processors/microcontrollers/article/21802087/11-myths-about-8-bit-microcontrollers),
not only the MCU. He also pointed to peripherals that react in hardware,
[sparing the programmer the interrupt code](https://www.electronicdesign.com/technologies/embedded/digital-ics/processors/microcontrollers/article/21802087/11-myths-about-8-bit-microcontrollers).
By his working from Gartner's sales figures, 8-bit MCUs held
[a three-to-one lead over 32-bit ones in the designs of 2015](https://www.electronicdesign.com/technologies/embedded/digital-ics/processors/microcontrollers/article/21802087/11-myths-about-8-bit-microcontrollers).
That is old, and no current count was found.

New parts still appear. Microchip quotes its PIC16F13276 family of April 2026 at
[$0.32 upwards in volume](https://www.electronicspecifier.com/products/micros/programmable-logic-redefined-for-smarter-fully-integrated-designs/).
For existing PIC16 and PIC18 designs, the company calls this family and the PIC18-Q35,
launched with it, ["drop-in compatible"](https://www.electronicspecifier.com/products/micros/programmable-logic-redefined-for-smarter-fully-integrated-designs/).
Guess: price alone cannot explain it, since a 32-bit part has been reported at under 10
cents. Existing designs, proven code and known tools probably count for more.

## What is current now

As of December 2026. Specifications are the makers' own. "Not found" means that no readable
source gave the detail. "In production" is the maker's statement on the date shown.
"Stocked" means that a distributor listed the part as in stock.

| Part and use | Core | Top clock | Program memory; RAM | Status and date |
| --- | --- | --- | --- | --- |
| Low cost, 8-bit: Microchip PIC16F13276 | [8-bit PIC](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic16f13256-8-bit-microcontroller) | [32 MHz](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic16f13256-8-bit-microcontroller) | [28 KB flash; 2 KB](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic16f13256-8-bit-microcontroller) | [Stocked](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic16f13256-8-bit-microcontroller); [announced April 2026](https://www.electronicspecifier.com/products/micros/programmable-logic-redefined-for-smarter-fully-integrated-designs/) |
| Low cost with NPU: TI MSPM0G5187 | [Arm Cortex-M0+](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device) | Not found | Not found | [In production, March 2026](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device) |
| Low power: ST STM32U3 | [Arm Cortex-M33](https://www.digikey.com/en/product-highlight/s/stmicroelectronics/stm32u3-ultra-low-power-embedded-microcontrollers) | Not found | [Up to 2 MB flash; 640 KB](https://www.digikey.com/en/product-highlight/s/stmicroelectronics/stm32u3-ultra-low-power-embedded-microcontrollers) | [Stocked](https://www.digikey.com/en/product-highlight/s/stmicroelectronics/stm32u3-ultra-low-power-embedded-microcontrollers) |
| General use: Raspberry Pi RP2350 | [Two Arm Cortex-M33 or two RISC-V](https://www.raspberrypi.com/products/rp2350/) | [150 MHz](https://www.raspberrypi.com/products/rp2350/) | External flash, [as on a SparkFun board](https://www.sparkfun.com/rp2350), or [2 MB in the package of some versions](https://www.raspberrypi.com/products/rp2350/); [520 KB](https://www.raspberrypi.com/products/rp2350/) | On general sale since [March 2025](https://www.raspberrypi.com/news/rp2350-now-available-to-buy-a-high-performance-secure-microcontroller-for-your-next-project/) |
| Wireless, 2.4 GHz: Nordic nRF54L15 | [Arm Cortex-M33 with RISC-V helper](https://www.nordicsemi.com/Nordic-news/2024/11/Nordic-Semiconductor-launches-nRF54L15-nRF54L10-and-nRF54L05-next-generation-wireless-SoCs?lang=ja) | [128 MHz](https://www.nordicsemi.com/Nordic-news/2024/11/Nordic-Semiconductor-launches-nRF54L15-nRF54L10-and-nRF54L05-next-generation-wireless-SoCs?lang=ja) | [1.5 MB non-volatile; 256 KB](https://www.nordicsemi.com/Nordic-news/2024/11/Nordic-Semiconductor-launches-nRF54L15-nRF54L10-and-nRF54L05-next-generation-wireless-SoCs?lang=ja) | [In volume production, by a post of May 2025](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/nrf54l-series-fourth-package-now-in-production-with-more-coming) |
| Wireless, Wi-Fi 6: Espressif ESP32-C5 | [One main RISC-V core](https://www.espressif.com/en/products/socs/esp32-c5), with [a low-power helper CPU](https://www.espressif.com/en/news/ESP32-C5_Mass_Production) | [240 MHz](https://www.espressif.com/en/news/ESP32-C5_Mass_Production) | Flash not found; [384 KB](https://www.espressif.com/en/news/ESP32-C5_Mass_Production) | [In production since April 2025](https://www.espressif.com/en/news/ESP32-C5_Mass_Production) |
| Automotive: Renesas RH850/U2C | [Four RH850, including two lockstep cores](https://www.renesas.com/en/about/newsroom/renesas-expands-auto-mcu-portfolio-28nm-rh850u2c-vehicle-control-and-automotive-safety-applications) | [320 MHz](https://www.renesas.com/en/about/newsroom/renesas-expands-auto-mcu-portfolio-28nm-rh850u2c-vehicle-control-and-automotive-safety-applications) | [Up to 8 MB flash](https://www.renesas.com/en/about/newsroom/renesas-expands-auto-mcu-portfolio-28nm-rh850u2c-vehicle-control-and-automotive-safety-applications); [up to 1.5 MB](https://www.renesas.com/en/products/rh850-u2c) | [On sale, by the maker's release of March 2026](https://www.renesas.com/en/about/newsroom/renesas-expands-auto-mcu-portfolio-28nm-rh850u2c-vehicle-control-and-automotive-safety-applications) |
| High performance: ST STM32N6 | [Arm Cortex-M55](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | [800 MHz](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | [No flash on chip; 4.2 MB](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | [Listed as active](https://www.digikey.ca/en/products/detail/stmicroelectronics/STM32N657Z0H3Q/25935643) in December 2026, though the version checked was out of stock |

Two announced families point ahead. ST's STM32V8 pairs
[an 800 MHz Cortex-M85](https://www.digikey.ee/en/product-highlight/s/stmicroelectronics/stm32v8-high-performance-mcus)
with
[up to 4 MB of built-in non-volatile memory](https://www.digikey.ee/en/product-highlight/s/stmicroelectronics/stm32v8-high-performance-mcus).
A distributor page dated July 2026 still showed it as
["Coming Soon"](https://www.digikey.ee/en/product-highlight/s/stmicroelectronics/stm32v8-high-performance-mcus).
The other is Infineon's RC1, described above.

Guess, from the table: "microcontroller" now covers a very wide range. RAM runs from 2 KB
to 4.2 MB, and at the top end program memory has moved off the chip again, which weakens
the old definition.

## What changed most

| Part | Year | Word size | Top clock | Program memory | RAM | Price |
| --- | --- | --- | --- | --- | --- | --- |
| TI TMS1000 | [1974](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) | [4-bit](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt) | [0.4 MHz](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt) | [1 KB](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt) | [32 bytes](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt) | [$2](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) or [$3](https://eejournal.com/article/a-history-of-early-microcontrollers-part-2-the-texas-instruments-tms1000) in volume |
| Intel 8051 | [1980](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html) | [8-bit](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) | [12 MHz](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) | [4 KB](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) | [128 bytes](https://archive.org/stream/bitsavers_intel8051M1_25397633/MCS-51_Users_Manual_Jan81_djvu.txt) | Not found |
| Luminary LM3S101 | [2006](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) | [32-bit](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) | [20 MHz](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) | [8 KB](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) | [2 KB](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) | [$1](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html) |
| WCH CH32V003 | [2022](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc) | [32-bit](https://github.com/openwch/ch32v003) | [48 MHz](https://github.com/openwch/ch32v003) | [16 KB](https://github.com/openwch/ch32v003) | [2 KB](https://github.com/openwch/ch32v003) | [Under $0.10 in quantity](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc) |
| ST STM32N6 | [2024, volume supply](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/) | [32-bit](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/) | [800 MHz](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | [None on chip](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | [4.2 MB](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus) | Not found |

Guess, worked out from the table: RAM grew most, by more than 130,000 times from the first row
to the last. Clock grew about 2,000 times. The other direction is just as telling. The
CH32V003 has 16 times the program memory of the TMS1000 for less than a twentieth of the
price, before allowing for inflation. The microprocessor used its gains mainly to become
faster. The microcontroller also used them to become cheap enough to put anywhere.

Looked up 23 and 24 December 2026.
