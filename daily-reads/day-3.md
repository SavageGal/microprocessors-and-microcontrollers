# From idea to chip: the doors that close

In 1994 Intel took
[a charge of $475 million](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-95-000004/EX-13.txt)
over a division bug in its Pentium processor. The money covered
[replacement chips, and stock that had lost its value](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-95-000004/EX-13.txt).
Ken Shirriff, who analyzed the chip, traces the trouble to
[a mathematical mistake](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html)
that left gaps in a lookup table, a list of ready-made values that the chip consults. Intel's
own explanation was
[a script that went wrong](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html).
The Pentium was even able to test its own table. The test could not catch this fault, because
[the error was in what the table was supposed to contain](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html).

How does a mistake get that far? A chip begins as a list of wishes, when anything can still
change. Each decision then closes a door, and a mistake can be shut in with it. The last big
door is called tape-out. The finished design files are handed over, and from them the factory
[makes its masks](https://newsletter.semianalysis.com/p/the-eda-primer-from-rtl-to-silicon),
the plates that carry the chip's patterns. A closed door can sometimes be forced open again,
at a price.

This story follows two kinds of chip through those doors. A microprocessor runs the
instructions of a program. A microcontroller contains a processor
too, but it shares the chip with
[memory for the program and its data](https://aws.amazon.com/compare/the-difference-between-microprocessors-and-microcontrollers/)
and with
[helper circuits of its own, called peripherals](https://aws.amazon.com/compare/the-difference-between-microprocessors-and-microcontrollers/),
such as timers and converters. In the examples below, the two set out along the same road and
part over one question: what to do about waiting. Most of the detail is left out. It is in the
full sections on [microprocessors](../detailed/04-microprocessor-architecture.md) and
[microcontrollers](../detailed/05-microcontroller-architecture.md).

## A wish becomes a number

Nobody can build "faster". A team needs figures to aim at, and for a processor the usual
starting point is how long a program takes to run. Three things multiply together to give that
time:
[the number of instructions, the clock cycles that each one takes, and the length of a cycle](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html).
A clock cycle is one tick of the signal that keeps the chip in step.

The first is mostly decided by
[the instruction set and the compiler](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html),
the program that translates source code into instructions. The hardware team is left with the
other two, and they pull against each other. A cycle
[has to be long enough for the work that must fit inside it](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html).

AMD's first Zen core shows what a target looks like. A core is one complete unit for running
instructions. AMD said it wanted
[40% more instructions out of each clock cycle](https://ir.amd.com/news-events/press-releases/detail/709/amd-demonstrates-breakthrough-performance-of-next-generation-zen-processor-core)
than the previous generation,
[Excavator](https://www.top500.org/news/optimism-abounds-at-amd-as-zen-flexes-its-performance-muscles/),
had managed. Power was to
[count for as much as speed](https://www.networkworld.com/article/954598/inside-amds-development-of-the-zen-cpu.html),
said AMD's Mike Clark, although earlier projects had usually left it until late. His account
appeared in August 2016, when the design work was
[about four years old](https://www.networkworld.com/article/954598/inside-amds-development-of-the-zen-cpu.html).
A guess: such a team has to picture the software and the competing chips of several years
later. If so, the
first door closes on a forecast.

Space and time set limits as well. A die, one cut piece of silicon, is more likely to contain
a flaw when it is large, and so
[a smaller share of large dies work](https://arxiv.org/html/2503.15753v1).
["Area is money"](https://www.intel.com/content/www/us/en/newsroom/news/turning-power-into-intelligence-12th-gen-chips.html)
is how Arik Gihon puts it. He led power management for Intel's 12th-generation Core chips. As
for time, Harry Foster of Siemens, which sells tools for checking designs, warns about the
newest processes, the recipes by which factories make chips. There, one respin can
[cost a whole product generation](https://blogs.sw.siemens.com/verificationhorizons/2025/09/03/why-first-silicon-success-is-getting-harder-for-system-companies).
A respin is another round of making the chip, with
[at least some new masks](https://patents.google.com/patent/US10735004B1/en).

A microcontroller can start from a different list. Launching its RP2040 microcontroller in
January 2021, Raspberry Pi named three aims:
[a price within everyone's reach, quick whole-number arithmetic and pins that can adapt](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/).
Eben Upton of Raspberry Pi added more in 2025:
[a quick link to the outside world, ample memory and behavior that can be predicted](https://www.sunfounder.com/blogs/news/eben-upton-x-sunfounder-on-rp2040-pico-and-growing-the-raspberry-pi-ecosystem).

Such wishes become numbers too, though of another kind. Texas Instruments (TI) gives its
MSPM0L1306 a standby current of
[1.0 µA with a timer running](https://www.ti.com/product/mspm0l1306), where 1 µA is a millionth
of an ampere, and a working range of
[−40 to 125 °C](https://www.ti.com/product/mspm0l1306). The chip maker NXP promises the products
in its supply program for
[at least 10 or 15 years](https://www.nxp.com/productlongevity),
[starting from launch](https://www.nxp.com/productlongevity), as of December 2026.

So in these examples one list asks mainly how much work gets done within a budget of power and
silicon. The other asks how cheaply, how predictably and for how many years.

## The contract with software

The next door is the instruction set, the list of operations that programs may ask for. It
works as a contract. One such contract can have
[many different chips behind it](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html),
says the manual of RISC-V, an open instruction set. The contract settles
[which operations every chip has to provide](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html)
and
[how memory must behave](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html). The
internal design, or microarchitecture, stays
[free where that is possible](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html).
A guess: this is why the same program works on a small core and on a large one, only at a
different speed.

![A box marked software stands on a wide bar marked instruction set, with three chips of different widths below the bar.](../visuals/04-lesson-contract.svg)

*Look at the wide bar: the software rests on it and never touches the chips below. The number
and the sizes of the chips are only an illustration. Source: the
[RISC-V manual](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html).*

What a team signs here decides how much freedom it keeps. There are three broad choices, and
the first two follow Arm's own description from 2015. A team can license a finished core,
which comes with
[some settings to choose](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors)
but an internal design that
[cannot be altered](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors).
It can license only the instruction set. The core is then
[all its own work](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors),
in return for
[a larger engineering bill](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors),
[tests that Arm sets](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors)
and
[no freedom to change Arm's instructions](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors).
Or it can build on an open instruction set. RISC-V has
[one base that is required and extensions that are optional](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html),
and it keeps some instruction codes, the bit patterns that stand for instructions,
[free for private ones](https://docs.riscv.org/reference/isa/v20250508/unpriv/extending.html).
A guess: a team that adds private instructions has to support them in software itself.

Microcontrollers come to the same door, and one of them leaves it ajar. Raspberry Pi's later
chip, RP2350, carries two Arm Cortex-M33 cores and
[two open RISC-V cores](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html).
At start-up,
[one pair can take the place of the other](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html).

The same chip also shows how far an old decision can reach. Raspberry Pi says that RP2350
inherited several parts of RP2040's design,
[the memories and the ADC among them](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/).
An ADC, or analog-to-digital converter, gives
[a number that stands for a voltage](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/index.html).
The new chip also stayed on
[the same 40 nm process](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/),
where the figure in nanometers names the recipe. A move would have meant
[getting and learning a new set of ready-made blocks](https://www.raspberrypi.com/news/rp2350-the-brains-of-raspberry-pi-pico-2/).

## Hiding the wait

Now the roads part, at a door marked waiting. A value in main memory is
[several hundred cycles](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html) away. A
register, a tiny store inside the core, answers in
[about one](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html). What should a core do while it waits for memory?

A large processor tries to hide the wait. One tool is the cache, a small, fast memory close to
the core. It works because programs
[tend to return to the same data, and to data stored next to it](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html).
Caches come in levels. For AMD's Zen 4 the writer Jason Patterson lists about
[4 cycles for the first, 14 for the second and 49 for the third](https://www.lighterra.com/papers/modernmicroprocessors/).
A guess: there are several levels because a small cache is quick to answer, while in a large
one the data is missing less often.

Another tool is overlap. A pipeline
[works on several instructions at once](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html),
each at a different stage, much like an assembly line. An out-of-order core goes further and
lets instructions change places. An instruction still waiting for data
[does not delay later ones whose data is there](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).

The Berkeley Out-of-Order Machine, or BOOM, is
[an open-source core](https://boom-core.org/) whose steps are documented in public. Other cores
do some of this in their own ways. At a branch, where a program can go one of two ways, BOOM
does not stop to find out. It guesses, and then
[guesses again with a more complex predictor that takes longer](https://docs.boom-core.org/en/latest/sections/branch-prediction/index.html).
An operation with an input missing
[waits in a queue](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html),
and a later one
[can overtake it](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html). Yet
results become final in the order of the program, which
[a structure called the reorder buffer keeps](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).
The programmer can therefore
[think as if every instruction had waited its turn](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).

![Three columns of numbered instructions. The program order is 1, 2, 3, the running order is 1, 3, 2, and the final order is 1, 2, 3 again.](../visuals/04-lesson-overtake.svg)

*Follow number 3: it runs before number 2, which is waiting, and still takes its proper place at
the end. The column marked "commit" shows the order in which results become final. Sources: [Berkeley report on BOOM, 2017](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html)
and [BOOM's documentation](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).*

None of this is free. The reorder buffer of AMD's Zen 5 has
[448 entries](https://chipsandcheese.com/p/running-gaming-workloads-through), and analyst
Chester Lam still
[found it full on many occasions](https://chipsandcheese.com/p/running-gaming-workloads-through)
in the three games he tested. Patterson puts the gain from reordering, over a similar core that
works in order, at
[roughly 20 to 40%](https://www.lighterra.com/papers/modernmicroprocessors/), and counts
[a harder design job](https://www.lighterra.com/papers/modernmicroprocessors/) as part of the
price. There is a side effect as well. A cache makes timing uneven, because
[the core has to wait whenever the data is not there](https://docs.kernel.org/arch/arm/tcm.html).

## Knowing the wait

A guess: reordering instructions would not pay in a microcontroller, because the machinery
takes silicon and energy and leaves delays harder to predict. Arm's Cortex-M0+ core goes the opposite
way. Its pipeline has two stages, with
[none set aside for decoding](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0),
the step that works out what an instruction asks for. Arm's Thomas Ensergueix set out the gains
in 2013. Power falls because the design
[needs one row of registers fewer](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0)
between its stages,
and branches
[take one cycle less](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0).
For a given job, he claimed, the core is
[over 40% more energy-efficient](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/five-things-you-may-not-know-about-arm-cortex-m0)
than the Cortex-M0. A guess: with more work in each stage, the clock cannot be pushed as high.

The program brings a delay of its own. It is often kept in flash, a memory that holds its
contents when the power is off, and flash can be slower than the core. If a memory cannot
answer within one processor clock, the core sits out
[extra cycles, called wait states](https://www.ti.com/document-viewer/TMS570LC4357-SEP/datasheet/GUID-68060CB7-3214-4F99-B770-79505ED700BE).
How many depends on the clock speed, counted in megahertz (MHz), or millions of cycles a second.
TI's data sheet for the MSPM0G3507-Q1 and two sister chips gives the numbers:
[none up to 24 MHz, one up to 48 MHz and two up to 80 MHz](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734).

![Three rows of tiles show one read from flash on TI's MSPM0G3507-Q1. Up to 24 MHz the data comes at once, up to 48 MHz after one wait, and up to 80 MHz after two.](../visuals/05-lesson-wait-states.svg)

*Look at the pink "wait" tiles: on these TI chips, each faster clock range adds one. The tiles are equally wide,
although a cycle is shorter at a higher clock speed. Source:
[TI's data sheet](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734).*

The wait stands in a table, where a designer can plan for it.

Microcontrollers can hide part of it too. The same TI chips have
[logic that reads ahead and a small cache for instructions](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-B6E3AFA2-7D26-4F4C-87BD-8288C2E3392C).
The STM32F205, from the chip maker ST, reads
[128 bits of flash at a time](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9)
and adds
[a queue that reads ahead and a cache for branches](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9).
By ST's account, the chip then runs
[as if there were no wait states, up to 120 MHz](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9).
The yardstick is CoreMark, [a test program for processor cores](https://www.eembc.org/coremark/). A
guess: this holds on average, while a jump to code outside the cache still has to wait. Some
parts with Arm's Cortex-M7 core also have
[tightly coupled memory](https://onlinedocs.microchip.com/oxy/GUID-BE362C91-6400-481F-9D86-10A1C40CA77C-en-US-8/GUID-87C2CF9F-75CC-4D13-8FA6-288FE57E34DF.html),
whose access time
[is the same every time](https://onlinedocs.microchip.com/oxy/GUID-BE362C91-6400-481F-9D86-10A1C40CA77C-en-US-8/GUID-87C2CF9F-75CC-4D13-8FA6-288FE57E34DF.html).

The choice of process can take flash off the list altogether. According to the journalist Bryon
Moyer, writing in July 2026,
[28 nm is as far as flash built into logic chips has gone](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).
On newer processes he expects two other kinds of memory, magnetic RAM and resistive RAM,
[to replace it](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/). A guess:
that leaves two ways out. One is a newer kind of memory on the chip,
[as in Renesas's RX74M](https://www.renesas.com/en/about/newsroom/renesas-launches-rx74m-and-rx74n-flagship-32-bit-mcus-first-rx-family-built-22nm-process-and).
The other is to keep the program outside. RP2040 already does this, though on an older 40 nm
process. It has
[no flash on the chip](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html)
and can use
[up to 16 MB outside it](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/),
where 1 MB is 1,024 × 1,024 bytes.

## Answering on time

The same question comes back when the outside world knocks. An interrupt is a signal that makes
a core drop what it is doing and run a short routine, called a handler. Interrupt latency is
the time
[from the request to the handler's first instruction](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
Arm's Joseph Yiu gives
[16 cycles for the Cortex-M0, 15 for the M0+ and 12 for the M3 and M4](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
All of these assume
[memory without wait states](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors),
and none
[includes software](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).

Speed is only half of it. If the answer takes a different time on each occasion, the variation
is called
[jitter](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
On the M0 and M0+, Arm offers makers of special designs a way to remove it. It is a trade:
[every response becomes as slow as the slowest one](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
A guess: for a control loop, which measures and corrects something again and again, steady often
beats fast. An out-of-order core hides part of a wait by
[letting later instructions go ahead](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
Arm's option gives up speed so that
[every response takes equally long](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).

A further step is to leave the core asleep. Waking it for each small event
[takes time and energy](https://arxiv.org/html/2311.09645v2), and families from
[at least four makers](https://arxiv.org/html/2311.09645v2) let one peripheral trigger another
directly. In Nordic's nRF52840,
[an event in one block can start a task in another](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html)
with
[no part played by the processor](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html).
Even sleep is a trade, since
[a deeper sleep takes longer to leave](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification).

## Trying it before it exists

By this point the design is a stack of choices. How can a team learn that one of them is wrong
while the door is still open?

Processor architects try ideas on a simulator, a program that plays the part of the planned
machine and keeps count of its clock cycles. It is slow. In one set of tests, work took
[about 29,000 times as long](https://ar5iv.labs.arxiv.org/html/2011.04567) in the simulator gem5
as on the real machine. A guess: one second of real work would then fill about eight hours,
which leaves architects to study samples of a program.

A model can also mislead. In his 2018 thesis at Berkeley, Christopher Celio argued that
gains had become so slight that
[a software model may get them wrong](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).
His answer was
[to run the design's own code](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).
An open tool called FireSim does this on FPGAs, chips with
[circuits that can be changed after manufacture](https://www.wevolver.com/article/fpga-vs-microcontroller).
By its makers' figures it reaches
[tens to hundreds of megahertz](https://docs.fires.im/en/latest/firesim-basics/).

Raspberry Pi's team used an FPGA copy of RP2040
[to write and try out its software](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).
The copy ran at
[48 MHz, against 133 MHz for the chip](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).
The company says that simulating a single second of a chip's work
[can take several hours](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/).

Such a copy has a blind spot. An FPGA stands in for
[a chip's digital part](https://www.raspberrypi.com/news/the-journey-to-raspberry-silicon/),
the part that works in ones and zeros. A guess: the ADC, the pins, the oscillators that make
the clock and the regulators that steady the supply are therefore first tried together in
silicon, and faults gather there. The pins will come back in this story.

## Trying to break it

Once a design has been picked, it becomes code, written at what is called the register-transfer
level, or RTL. The code states
[each register's next value, and the logic that derives it from other registers](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html).

![Two registers marked now feed a block of logic, which feeds one register marked next.](../visuals/04-lesson-rtl.svg)

*Read it from left to right: two registers hold values now, and logic works out what a third
will hold next. The number of registers is only an example. Source:
[Dartmouth, on RTL](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html).*

Then the team tries to prove the code wrong, which is called verification. That can take more
people than the writing did. A 2022 survey by Siemens and Wilson Research Group found some
processor projects with
[five verification engineers for every designer](https://blogs.sw.siemens.com/verificationhorizons/2022/12/12/part-8-the-2022-wilson-research-group-functional-verification-study/).

There are three main methods. Simulation
[can run a complete processor design](https://arxiv.org/html/2508.02236), but it
[cannot try every case](https://www.mdpi.com/2079-9292/7/6/81). Formal proof puts mathematics in
place of test cases. It
[misses no case within the question it is given](https://www.mdpi.com/2079-9292/7/6/81),
although a large design
[can have more states than it can handle](https://www.mdpi.com/2079-9292/7/6/81). A state is one
combination of the values that the registers can hold. Emulation runs the RTL on special
hardware. In tests by the company Zero ASIC in 2024, using FPGAs, it ran at
[over 7,000 times the speed of simulation](https://arxiv.org/html/2407.20537), but a big chip
[may need hours or days of setting up](https://arxiv.org/html/2604.15073v1).

Arm's engineers made a test out of the contract itself. They turned
[the official text of the instruction set into code](https://alastairreid.github.io/papers/CAV_16)
and compared processors with it. By their report, this found bugs in all
[eight Arm processors they tried](https://alastairreid.github.io/papers/CAV_16). It has gaps
too. One of its authors, Alastair Reid, lists
[the memory system](https://alastairreid.github.io/isa-formal-limitations) and
[the fetching of instructions](https://alastairreid.github.io/isa-formal-limitations) among
them.

When is it enough? Complete verification is
["a myth"](https://semiengineering.com/when-is-verification-done-2), in the words of Sean
Safarpour of Synopsys. Teams settle for a bar, a level that will count as enough.
One open-source project for secure chips,
[OpenTitan](https://opentitan.org/book/doc/introduction.html), makes its bar public. The bar is set in
terms of coverage, a measure of how much the tests have reached. For its last stage of
verification, OpenTitan asks for
[100%](https://opentitan.org/book/doc/project_governance/checklist/index.html) of two kinds,
[one measured on the code and one on cases that engineers have listed](https://opentitan.org/book/doc/contributing/dv/methodology/index.html).
[Agreed exceptions](https://opentitan.org/book/doc/project_governance/development_stages.html)
are allowed. It also wants
[at least a week in which the nightly tests never fail](https://opentitan.org/book/doc/project_governance/checklist/index.html).

Coverage tells how much has been tried. It cannot tell whether the intention was right, and
that brings back the Pentium. By Shirriff's analysis, its error lay in
[what the table was supposed to contain](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html),
so a test built on the same intention had nothing to object to.

## The layout talks back

Code is not yet a shape. In a step called synthesis, software picks small standard circuits,
called cells, that
[as a group do what the code says](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html).
The result is
[the netlist](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html),
which lists the cells and how they connect. Later steps find
[a place for every cell](https://openroad.readthedocs.io/en/latest/main/README.html) and draw
the wires. The designers tell the tools
[which limits to respect](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html),
among them
[how long a clock cycle may last](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html).

Do the signals arrive in time? A check called static timing analysis
[searches for paths that break the limits](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html).
The remedies are small, such as
[a cell of another size, or an extra buffer](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html),
a cell that only passes a signal on.

Sometimes no small remedy will do, and a door that closed long before has to be opened again.
BOOM's second version is an example. Working from
[trial layouts](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html), its team
named the register file, the block that holds the core's registers, as
[the main thing holding back the clock](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
The internal design had to change. After layout, the cycle shrank from
[65 to 50](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html), counted in the
delays of a standard inverter, a very simple logic circuit. In return the core completed
[up to 20% fewer instructions per clock](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
The two factors from the start of this story were pulling against each other again.

The same report holds a warning about early numbers. After synthesis alone, the new design had
looked like
[37 delays](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html), not 50.

At sign-off,
[the final check before manufacture](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html),
the questions become plain. Within the limits stated for the chip, could
[heat or a low voltage](https://openlane2.readthedocs.io/en/latest/usage/timing_corners.html) make a
signal arrive too late? Has every shape been drawn
[as the foundry, the factory that will make the chip, demands](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html)?
Does the drawing
[still match the netlist](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html)?

## What comes back

Tape-out closes the last big door, and in time the first samples arrive. Getting them to run is
called bring-up. In August 2024 Intel reported that two processors made on a process it calls 18A
[were able to start an operating system](https://intel.com/content/www/us/en/newsroom/news/intel-foundry-achieves-major-milestones.html),
[within six months of tape-out](https://intel.com/content/www/us/en/newsroom/news/intel-foundry-achieves-major-milestones.html).
Faults are hard to track down at this stage, as
[most of what happens inside stays out of sight](https://ar5iv.labs.arxiv.org/html/1907.12901).
Engineers can rewire a sample with a focused beam of ions, to
[find out if a repair works](https://patents.google.com/patent/US10735004B1/en) before they order
new masks.

What becomes of a fault that is found? The examples show three answers.

It can be repaired in a new version. Here the pins come back. Raspberry Pi launched RP2350 in a
version called A2, and reported
[a design fault in its pads](https://www.raspberrypi.com/news/rp2350-a4/), the circuits at the
pins, that kept them from switching off cleanly. With a 3.3 V supply, an input pin could leak
[up to 120 µA](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current)
when its voltage was neither clearly low nor clearly high. Board designers could add
[a pull-down resistor of 8.2 kΩ or less](https://hackaday.com/2024/09/20/raspberry-pi-rp2350-e9-erratum-redefined-as-input-mode-leakage-current),
which draws the pin toward zero volts. In July 2025 the company announced version A4. It says
that the
[slightly changed pads are free of this leak](https://www.raspberrypi.com/news/rp2350-a4/) and
that A4
[can take A2's place directly](https://www.raspberrypi.com/news/rp2350-a4/).

It can be worked around. AMD's quad-core Barcelona chips had
[a fault in their B2 version](https://www.pcgameshardware.de/CPU-CPU-154106/News/AMD-TLB-Fehler-Auch-bekannt-als-The-Layoff-Bug-1451316/),
in the small cache that helps to convert memory addresses. On the related Phenom, the remedy in
firmware, the software stored with the hardware, cost
[2 to 11.7%](https://www.legitreviews.com/amd-phenom-tlb-patch-benchmarked-and-explained_618/2)
of speed in one set of tests.

Or it can stay. The November 2026 version of Intel's list of known faults for its
13th-generation Core chips marks one of them
["No Fix"](https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processor-specification-update/summary-tables-of-changes/).
That means no repair is planned, though the BIOS, a PC's start-up software,
[may be able to soften it](https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processor-specification-update/errata-details/).

In these examples the cost landed on the board designer, who could add a resistor, or on the
user, who lost speed. With the Pentium it landed on the maker.

## More than silicon

A working chip is not yet a product. For a microcontroller, start-up code, documents and years
of supply belong to it as well.

Software can keep one door open after the sale, if somebody planned for it. A bootloader is a
small program that
[runs at reset, sets the application in place and then starts it](https://interrupt.nordicsemi.com/blog/how-to-write-a-bootloader-from-scratch).
The application is the program that does the product's own job. A bootloader with an updater of
its own
[can still replace new firmware that does not work](https://interrupt.nordicsemi.com/blog/how-to-write-a-bootloader-from-scratch).

Other doors are meant to be locked. On the STM32F205, the highest protection level
[closes the JTAG port permanently](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=17).
JTAG is
[a connection for debugging](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html),
the hunt for faults. A guess: the same step makes a failed unit from the field hard to examine.

Documents are a kind of promise. TI marks early samples of its MSPM0 chips with an X and warns
that they
[may differ from the final electrical figures](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-3F8C32B0-AD84-4262-BFE3-EAC8450A6B9D).
Even a final number needs its conditions. The standby figure of 1.0 µA on TI's web page for the
MSPM0L1306
[names no temperature in that line](https://www.ti.com/product/mspm0l1306). In the data sheet of
the MSPM0L1305, standby with one timer running at 3.3 V is
[typically 1.0 µA at 25 °C, with a maximum of 25 µA at 125 °C](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000327702).

Supply is a promise too. As of December 2026, the chip maker Espressif commits
to its ESP32 microcontroller for
[at least 15 years from January 2016](https://www.espressif.com/en/products/longevity-commitment).
A guess: this matters because a customer's product may have to be approved again if a chip
disappears.

## Where things stand

As of December 2026, the first version to come back from the factory, called first silicon, is
often not the last. In that year's survey by Siemens
and Wilson Research Group, the normal case was
[two attempts or more](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).
Reported success with first silicon
[fell to 5% of custom-chip projects, from 14.4% in 2024](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).
That covers custom chips in general, not processors alone. Siemens sells tools for the problem,
and its own Harry Foster warns
[against reading too much into the first-silicon figure](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).

What a design costs is less clear. No audited figure for a leading design was found, and
the estimates are far apart. The research firm International Business Strategies put a 5 nm design at
[$542.2 million in 2018](https://semiengineering.com/what-will-that-chip-cost) and at
[$416 million in 2022](https://semiengineering.com/transistors-reach-tipping-point-at-3nm/). The
articles that report those sums do not say in their text what they cover. A team led from the
University of Washington estimated in 2023
[about $35 million at 7 nm](https://ar5iv.labs.arxiv.org/html/2307.02666) for one AI chip. Its
model counts
[masks, tools, licenses, packaging, server design and labor](https://ar5iv.labs.arxiv.org/html/2307.02666),
and does not list software. Teams vary as much. By the estimate of Marc Swinnen of Ansys, a new
Apple chip takes
[hundreds of designers 18 months](https://semiengineering.com/what-will-that-chip-cost). BOOM's
test chip sits at the other end:
[two graduate students](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html) took
it through tape-out, and they
[built on open tools and designs](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).

The two kinds of chip, which parted over waiting in these examples, can meet again in one project. The operating
system Linux is
[badly suited to quick control of single pins](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/),
Raspberry Pi said when it launched RP2040. The company added that
[many home and industrial projects pair one of its computers with a microcontroller](https://www.raspberrypi.com/news/raspberry-pi-silicon-pico-now-on-sale/),
which takes care of the pins.

So here is something to think about. No amount of coverage could show that the intention behind
the Pentium's table was wrong. Somebody had to question the intention itself. Whose job should
that be, and at which door?

Looked up on December 23 and 24, 2026. One detail about three TI chips, how they hide part of their wait for flash, was added on December 26.
