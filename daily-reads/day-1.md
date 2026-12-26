# How we got here: two kinds of chip and one moving bill

Intel once expected its Pentium 4 design to
[reach 10 GHz](https://www.internetnews.com/it-management/intel-demos-3-5ghz-pentium-4/), or ten billion ticks a second
of the clock that paces a processor's work. In November 2004 the design
[stopped at 3.8 GHz](https://www.computerworld.com/article/1711338/intel-reaches-pentium-4-speed-limit-at-3-8-ghz.html),
and a 4 GHz version was
[dropped](https://www.computerworld.com/article/1711338/intel-reaches-pentium-4-speed-limit-at-3-8-ghz.html).
By March 2024, after 19 more years of work, desktop chips had reached
[6.2 GHz](https://www.pcworld.com/article/2264250/intel-launches-the-fastest-pc-processor-ever-at-6-2ghz.html).

The design had hit a wall, and that is one turn in a longer story. Again and again, engineers
removed the limit that hurt most, and the cost turned up somewhere else, often in
software. It seems the bill was often left to the next generation.

Two kinds of chip share the story. A microprocessor is a processor on a chip, like the one
in a PC. A microcontroller puts
[a processor and its memory](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)
on one chip, with inputs and outputs, for small jobs such as
[running a toy or a microwave oven](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
What follows traces the bill through both, from the 1940s to the end of 2026. It leaves out
many chips and several arguments, which are in the detailed histories of the
[microprocessor](../detailed/01-microprocessor-evolution.md) and the
[microcontroller](../detailed/02-microcontroller-evolution.md).

## Getting it all onto one chip

ENIAC, an early computer [shown to the public in February 1946](https://penntoday.upenn.edu/news/worlds-first-general-purpose-computer-turns-75),
depended on
[about 18,000 vacuum tubes](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78),
the glass parts that came before transistors. Every day or two,
[one of them failed and had to be swapped](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78).
Transistors, which are switches made of solid material, had
[replaced tubes in new computer designs by 1960](https://www.computerhistory.org/siliconengine/transistorized-computers-emerge/).
In that same year Fairchild had
[working integrated circuits](https://www.computerhistory.org/siliconengine/practical-monolithic-integrated-circuit-concept-patented/):
several components made and wired together on a single piece of silicon.

Even so, the processor, the part that fetches and carries out instructions, was still
[a board full of parts](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html)
in a small computer. Shrinking it further needed a transistor that
packed tightly. That was the MOS type (metal-oxide-semiconductor), in which a voltage on
an insulated gate turns the current on and off. Bell Labs had the first working one and
[gave up on it, partly because it was slow](https://www.computerhistory.org/siliconengine/metal-oxide-semiconductor-mos-transistor-demonstrated/).
But by 1964 MOS circuits were
[denser and cheaper to make](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors)
than those built with a rival type, the bipolar transistor. Making the gate from silicon instead of
aluminum then helped with speed, by
[a factor of three to five](https://www.computerhistory.org/siliconengine/silicon-gate-technology-developed-for-ics/),
according to the Computer History Museum.

Now somebody had to want the result. By Intel's account, a calculator company called
Busicom asked it for
[twelve custom chips for one printing model](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).
Intel offered
[four, one of them controlled by a program](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).
The company's reasoning was economic. If behavior is built into the circuits,
[every new product means paying for another chip design](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).
A general chip can be
[made in quantity, and software gives it its job](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).
Put another way, part of the bill for each new product would move from designing circuits
to writing software.

The programmable part was the Intel 4004, on general sale from
[November 1971](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors).
It had
[2,300 transistors and a cheap package with 16 pins](https://www.computerhistory.org/siliconengine/microprocessor-integrates-cpu-function-onto-a-single-chip/).
Was it the first microprocessor? It was the first on sale, a point on which
[Guinness World Records](https://www.guinnessworldrecords.com/world-records/first-microprocessor)
and the chip historian
[Ken Shirriff](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html)
agree. Whether it was first in every sense depends on
[a definition that experts do not share](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).

## The program that came built in

Calculators stand at the start of the other story too. In
[September 1971](http://www.datamath.org/Chips/TMS0100.htm), two months before the 4004 went on
general sale, Texas Instruments (TI) announced a calculator chip that held its own program. A TI patent
describes a memory with room for
[320 instructions](https://patents.google.com/patent/US4074351A/en). The writer Steven
Leibson gives the title of first microcontroller to
[TI's calculator chips](https://eejournal.com/article/a-history-of-early-microcontrollers-part-1-calculator-chips-came-first).
If the chip must be one sold for general use, the evidence points to TI's TMS1000,
[announced in 1974](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
Shirriff [puts that one first](https://www.righto.com/2020/11/reverse-engineering-ram-storage-in.html),
counting single-chip computers on commercial sale. Once again the answer depends on the
definition.

The TMS1000 was cheap:
[$2](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)
apiece in large orders, although Leibson gives
[$2 or $3](https://eejournal.com/article/a-history-of-early-microcontrollers-part-2-the-texas-instruments-tms1000). A toy and a burglar alarm might
[each hold one](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/),
but the two chips would differ. The program sat in ROM, memory that can be read but not
changed, and it was
[written into the silicon at the factory](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt).
Every new use therefore
[called for its own version](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt).

The argument for the 4004 had been that software would spare each new product the price of
another chip design. The TMS1000 shows a cost that remained: its software was part of the
silicon, so a new use still meant a new version from the factory.

![Two chips of the same shape lie side by side, one marked toy and one marked alarm. Each carries a different pattern of squares, which stands for its program.](../visuals/02-lesson-mask.svg)

*Look at the two patterns: the chips have the same shape, but each has its own program fixed inside. The patterns are invented. Sources: [TI's manual of 1975, on a version for each use](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt), [Computer History Museum, on toys and alarms](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).*

Intel's MCS-48 family, introduced in
[1976](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/),
offered a choice: it came
[with either of two program memories](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
The 8048 was written in the factory. The 8748 used EPROM, a memory that the customer could
[clear with ultraviolet light and fill again](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/eprom.html).
Now [a prototype or a small batch](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/)
could skip the factory step. The freedom had a price, because the light needed a way in:
[an expensive window](https://computerhistory.org/blog/pioneers-of-semiconductor-non-volatile-memory-nvm-the-first-four-decades/),
[made of quartz](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/eprom.html).

## Too few pins, too few addresses

Back to the microprocessor, which had met a limit of its own. Putting a processor on one
chip moved the trouble to the edge of the chip. Intel's 8008
had to pass
[14 bits of address and 8 of data through 18 pins](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html).
Signals had to take turns, and Federico Faggin, who had worked on the 4004, counted
[around 20 helper chips](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html)
for each processor. So much for one chip.

Intel's 8080 of April 1974 had 40 pins, which the company says made it
[simpler to connect to everything else](https://www.intel.com/content/www/us/en/newsroom/news/50-years-ago-the-influential-intel-8080.html).
It also had a larger address space, the range of memory locations a processor can name:
[64 KB instead of 16 KB](https://www.intel.com/pressroom/kits/quickreffam.htm), by
Intel's figures. (Here 1 KB is 1,024 bytes, and MB and GB also count in powers of two.)

Price gave way next. In 1975 the 6502, from a company called MOS Technology, cost
[$25 when an 8080 cost almost $200](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor).
It went into the
[Apple II and the Commodore PET](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor).
A rival, the Z80, had a different attraction: it could
[run programs already written for the 8080](https://spectrum.ieee.org/chip-hall-of-fame-zilog-z80-microprocessor).
A guess: these two chips spread computing for those two separate reasons, a low
price and a ready supply of software. The second reason will come back.

What none of this fixed was the ceiling of 64 KB.

Intel's intended flagship was a processor called the iAPX 432. While that was
[still being developed](https://www.righto.com/2020/06/a-look-at-die-of-8086-processor.html),
the company brought out a simpler stand-in, the 8086, in
[June 1978](https://www.righto.com/2020/06/a-look-at-die-of-8086-processor.html).
It could reach
[1 MB](https://www.intel.com/pressroom/kits/quickreffam.htm), but only by looking at
memory through
[windows of 64 KB, called segments](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/).
This was kind to existing 8080 programmers, whose code was
[already built around 16-bit addresses](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/).
It seems to have been less kind to anyone whose data did not fit in one window, because their
program then had to juggle several. If so, the hardware limit had become a
software chore.

![A long bar stands for 1 MB of memory, and a frame marked 64 KB covers a small part of it.](../visuals/01-history-win.svg)

*Look at the frame: the 8086 reached its memory only through windows like this one. A true 64 KB would be a sixteenth of the bar, so the frame is drawn too wide. Sources: [Intel, on the 1 MB](https://www.intel.com/pressroom/kits/quickreffam.htm), [Hackaday, on the windows](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/).*

IBM chose a close relative, the 8088, for its PC. By the account of the IBM
engineer David Bradley, the team
[wanted more address space](https://ardent-tool.com/5150/PC_origins.html) than the older chips
gave. Those were 8-bit chips, which work on eight bits of data at a time. The 8088's narrower
connection to memory
[made the surrounding parts cheaper](https://ardent-tool.com/5150/PC_origins.html).
Leibson argued in 2022 that
[price mattered more than anything else](https://eejournal.com/article/how-the-intel-8088-got-its-bus).
The PC was shown in
[August 1981](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market),
and because IBM
[held no exclusive rights to the processor or the operating system](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market),
competitors could build compatible machines. The PC had a microcontroller as well: an
[8048 scanned its keyboard](https://archive.org/stream/IBMPCIBM5150TechnicalReference6322507APR84/IBM%20PC%20IBM_5150_Technical_Reference_6322507_APR84_djvu.txt).

The stand-in's design still had to grow. For several programs to share a computer safely,
its hardware has to stop each from touching another's memory. In
[1982](https://www.intel.com/pressroom/kits/quickreffam.htm) the 80286 brought
[that protection](https://archive.org/download/bitsavers_intel80286287ProgrammersReferenceManual1987_27939701/210498-005_80286_and_80287_Programmers_Reference_Manual_1987_djvu.txt) to the family, by Intel's manual, but once it
was switched on, the chip
[had to be reset before it could go back to its older way of working](https://archive.org/download/bitsavers_intel80286287ProgrammersReferenceManual1987_27939701/210498-005_80286_and_80287_Programmers_Reference_Manual_1987_djvu.txt).
The 386 of [1985](https://www.intel.com/pressroom/kits/quickreffam.htm) moved the family
[to 32 bits](https://www.righto.com/2023/10/intel-386-die-versions.html) and
[let programs do without the segment windows](https://www.righto.com/2023/10/intel-386-die-versions.html).
Shirriff argues that this chip
[settled the family's place in the industry](https://www.righto.com/2023/10/intel-386-die-versions.html).
The family is known as x86. That is the name of its instruction set, the list of
commands and rules that software relies on.

## Doing more with every tick

The next cost was waiting. In
[1989](https://www.intel.com/pressroom/kits/quickreffam.htm) the 486 took in two things
the 386 had lacked on its own chip:
[a cache of 8 KB](https://www.custompc.com/retro-tech-the-intel-486), which is a small, fast memory for
data likely to be needed again, and
[the floating-point unit](https://www.custompc.com/retro-tech-the-intel-486), which does arithmetic on
numbers with fractions. A fair
guess is that both moved for the same reason: signals lose time crossing between chips.
The bill came in transistors,
[1.2 million where the 386 had 275,000](https://www.intel.com/pressroom/kits/quickreffam.htm),
by Intel's count.

Meanwhile another school asked whether the instructions themselves were the problem.
By IBM's account, one of its research teams found
[some that went unused, and dropped them](https://www.ibm.com/history/risc).
RISC, short for reduced instruction set computing, offered a few simple ones instead.
The idea was that
[smaller control circuits would let the clock tick faster](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1982/5449.html),
while
[more of the effort would pass to the compiler](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/),
the program that turns source code into instructions. The critics had arguments too:
complex instructions make
[programs shorter, and so save memory](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/).

Designers also learned to overlap work. A pipeline
[begins one instruction while others are still in progress](https://www.lighterra.com/papers/modernmicroprocessors/),
much like an assembly line. Superscalar chips
[start more than one together](https://www.lighterra.com/papers/modernmicroprocessors/).
At a branch, a program can go on in one of two ways. To keep the line full, the processor
guesses which, and starts on the instructions along that path. This is speculative execution: work
done before anyone knows whether it is needed. After
[a wrong guess](https://www.lighterra.com/papers/modernmicroprocessors/), the work is
thrown away.

The Pentium Pro of
[November 1995](https://www.raspberrypi.com/news/90s-retro-tech-intel-pentium-pro-custom-pc-230/) could also run instructions
out of order, letting later ones pass one that was stuck. And it had an answer to RISC. It
[turned x86 instructions into simpler internal steps](https://www.raspberrypi.com/news/90s-retro-tech-intel-pentium-pro-custom-pc-230/)
and scheduled those. Old programs kept working on the new engine, although
[older 16-bit code ran poorly on it](https://halfhill.com/byte/1995-9_p6-weakness.html). All that guessing left a debt, though, and it would take until 2018 to surface.

Old software came up again when memory ran short. An address of 32 bits
reaches only
[4 GB](https://www.computerworld.com/article/1704794/64-bit-cpus.html), too little for
large servers. Itanium, a new 64-bit design whose first systems
[shipped in 2001](https://www.computerworld.com/article/1704794/64-bit-cpus.html), sold
slowly, and in 2004 Computerworld blamed
[its weak handling of 32-bit programs](https://www.computerworld.com/article/1704794/64-bit-cpus.html).
AMD stretched x86 to 64 bits in
[2003](https://www.computerworld.com/article/1704794/64-bit-cpus.html) and
[left existing 32-bit programs working](https://www.computerworld.com/article/1727179/amd-s-opteron-debuts.html). Intel
[adopted a similar approach a year later](https://www.infoworld.com/article/2295244/intel-unwraps-nocona.html). A guess:
compatibility decided the matter.

## Who may change the program, and when

Through those same years the microcontroller had a question of its own: who may change the
program, and when? A guess, from the steps below: each one brought the last word on the
program nearer to the user.

One way to save money was to leave out the window. One-time programmable chips
[cost less without it](https://computerhistory.org/blog/pioneers-of-semiconductor-non-volatile-memory-nvm-the-first-four-decades/),
but the customer had a single try at writing the program. Another kind of memory, EEPROM,
could be erased
[without ultraviolet light](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller).
Microchip used it in the PIC16C84 of
[1993](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller),
whose lead designer, Rod Drake, said that users could now
["change their code on the fly"](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller).
By IEEE Spectrum's figures it sold for under $5,
[about a quarter of what rivals cost](https://spectrum.ieee.org/chip-hall-of-fame-microchip-technology-pic-16c84-microcontroller).

Flash memory is rewritable too, and
[quick to change](https://www.cpushack.com/Historyofthe8051.html). Jan Waclawek, who wrote a
history of Intel's 8051 microcontroller, says that Atmel
[put flash on an 8051](https://www.cpushack.com/Historyofthe8051.html) in the 1990s, and
that this [brought hobbyists to the chip](https://www.cpushack.com/Historyofthe8051.html).
At first the convenience cost extra. Flash parts were
[priced above the write-once kind](https://www.electronicdesign.com/technologies/embedded/digital-ics/article/21772574/pmos-technology-kicks-flash-mcu-price-below-otp)
[until about 2001](https://design-reuse.com/news/472/microchip-develops-flash-technology-cut-cost-re-programmable-mcus.html).
In November of that year Electronic Design reported that Microchip's could be
[up to 15% cheaper](https://www.electronicdesign.com/technologies/embedded/digital-ics/article/21772574/pmos-technology-kicks-flash-mcu-price-below-otp)
instead.

A program that can be rewritten need not be finished on the day of sale. In 2018 the
consultant Jacob Beningo argued that nearly every product with such a chip inside
[needed a way to take updates](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode)
once in use. That brings a bill of its own. The chip has to hold a second program, the
bootloader, whose task is to
[put the new one into flash](https://community.st.com/s/article/why-do-we-need-a-bootloader-in-a-microcontroller).
A team that writes its own, Beningo warns, faces
[no small piece of work](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode).
A guess: there is a hidden charge as well. A route by which the maker can replace the program
may serve an attacker too.

![A box marked new program stands outside a chip. An arrow leads from it to a small block on the chip marked bootloader, and a second arrow leads down to a larger block marked application, in flash.](../visuals/02-lesson-bootloader.svg)

*Follow the arrows: the new program goes to the bootloader, a second program on the chip, which puts it into flash. Sources: [STMicroelectronics, on the bootloader's task](https://community.st.com/s/article/why-do-we-need-a-bootloader-in-a-microcontroller), [Jacob Beningo, on updates](https://www.digikey.com/en/articles/update-firmware-field-using-microcontroller-dfu-mode).*

The tools came within reach as well. Massimo Banzi, a teacher at an Italian design
institute, had been working with a board called the BASIC Stamp, which cost
[around $100](https://spectrum.ieee.org/the-making-of-arduino) with basic parts. In
[2005](https://spectrum.ieee.org/the-making-of-arduino) came its replacement, a microcontroller
board named Arduino. The price its makers aimed for was
[$30](https://spectrum.ieee.org/the-making-of-arduino). In June 2010 TI priced a kit of
its own, the LaunchPad, at [$4.30](https://www.eejournal.com/article/20100623-07/). A guess: what
changed for good is who can begin. Tools that used to take a company's money were now
something a student could afford.

## The heat bill

Then the microprocessor met the wall that opened this story. Until about 2003, each new
manufacturing process had usually let chips run at a lower voltage. After that,
[voltage no longer fell the way it had](https://spectrum.ieee.org/the-trouble-with-multicore), and a faster clock
now meant more heat than a chip's package could get rid of. In May 2004 Intel
[canceled the next Pentium 4](https://www.nbcnews.com/id/wbna4923373) and
[hurried its dual-core chips along](https://www.nbcnews.com/id/wbna4923373). A core is one
complete instruction-running unit, and a chip can hold several. IBM had
[put two on a chip in 2001](https://www.ibm.com/history/power).

This time the bill went straight to programmers. Before, old programs simply got
faster on new machines. Now the full gain went
[only to software rewritten to work in parallel](https://spectrum.ieee.org/the-trouble-with-multicore),
and programmers had to
[divide the work and keep its pieces coordinated](https://spectrum.ieee.org/the-trouble-with-multicore).

Phones, which need
[parts that use little energy](https://technav.ieee.org/topic/system-on-a-chip/), added a
twist. In
[October 2011](https://www.electronicdesign.com/microcontrollers/little-core-shares-big-core-architecture) Arm announced a scheme that
paired large cores with small ones
[running the same instructions](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/combining-large-and-small-compute-engines---arm-cortex-a7),
so that light jobs could move to the thrifty core. Again software picked up part of the
cost, since an operating system
[has to know that its cores are no longer alike](https://docs.kernel.org/7.3/scheduler/sched-capacity.html).

For a microcontroller, the limit could be a battery. In August 2004, three months after Intel's
cancellation, TI was promoting a chip that drew
[0.8 µA at best while it waited, with a clock still running](https://phys.org/news/2004-08-texas-instruments-ultra-low-power-msp430-technology.html).
One µA is a millionth of an amp. Atmel quoted
[0.65 µA at best, clock included](https://www.presseportal.ch/fr/pm/100005958/100515873), in 2006, for products
such as keyless entry, which
[are asleep most of the time and need a battery to last for years](https://www.presseportal.ch/fr/pm/100005958/100515873).
A guess: what these chips share is the habit of waking fast, doing a little work and going back
to sleep. The figures are the makers' own, and their tests may differ. In
[March 2014](https://eembc.org/press/pressrelease/140304.htm) the benchmark group EEMBC released
one agreed test, which its president called a tool for getting
["to the truth of the manufacturer's claims"](https://design-reuse.com/news/34078/eembc-benchmark-ultra-low-power-microcontroller.html).

## One design, many makers

Somebody also has to design the processor inside each chip. The microcontroller's history
shows two ways of sharing that work.

The first began as one company's product. The 8051, which followed the 8048, came out in
[1980](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html),
and Intel let others make it. One of them was Atmel, whose yearly report for 1998 describes a
chip of this family as
["licensed from Intel"](https://sec.gov/Archives/edgar/data/872448/000089161899001059/0000891618-99-001059.txt).
The other makers' versions
[mostly stayed compatible](https://www.cpushack.com/Historyofthe8051.html), and in Waclawek's view
the choice of makers and that compatibility together
[kept the chip alive](https://www.cpushack.com/Historyofthe8051.html). Leibson cites a flyer
by Keil, a tools firm. Collected in 2006, it named
[over 60 suppliers and more than 1,000 variants](https://eejournal.com/article/a-history-of-early-microcontrollers-part-8-the-intel-8051).
A guess: a ready supply of software was at work again. With code and tools that suited many
makers' chips, the design could outlive any single part.

The wider market was split. In an article of 2009 the firm Embedded Labs gave the numbers for 2007:
[more than 40 vendors and over 50 architectures](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html).
An architecture here is a processor's basic design, as its programs see it. A guess: each one
needed its own tools and its own trained engineers, which tied a customer's code and skills to
one vendor.

The second way was to buy the processor design in. Arm offered its cores to many firms. By its
own account, a customer paid
[a fee for the license, then more as its chips were made](https://newsroom.arm.com/blog/arm-official-history).
In [October 2004](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html)
Arm announced the Cortex-M3, a core meant for this kind of chip. Luminary Micro announced
microcontrollers built on it in March 2006, at prices from
[$1](https://us.design-reuse.com/news/12919/luminary-micro-32-bit-microcontrollers-1-00-launch-products-arm-cortex-m3-processor.html).
By March 2009, says the article from Embedded Labs, the core had
[28 licensees, six of them among the world's ten largest chip companies](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html).

What did sharing cost? A guess, from the facts that follow: three things. The first was a
selling point. With the same processor as their rivals, makers were left to compete
[on the blocks around it](https://design-reuse.com/articles/36581/basics-of-the-cortex-mcu-software-interface-standard.html),
as Trevor Martin of the tools firm Hitex saw it in 2015. The second is easy movement between
makers. A timer or a connection port can still differ from one to another, and Arm's shared software layer
[does not define those blocks](https://arm-software.github.io/CMSIS_6/latest/General/index.html), so it
seems that the code driving them still has to be rewritten when a customer changes vendor. The third is independence. In August 2023
five chip companies, NXP and Infineon among them, said they would
[invest in a joint company](https://www.nordicsemi.com/News/2023/08/Leading-Semiconductor-Industry-Players-Join-Forces-to-Accelerate-RISC-V)
for RISC-V, an instruction set that is
[free of royalties](https://riscv.org/about/). Network World called all five
[dependent on Arm](https://www.networkworld.com/article/3704230/chip-makers-team-up-to-take-on-arm-with-risc-v.html)
and reported that many saw the motive there.

![Three chips, marked maker A, maker B and maker C, each hold the same block marked core. The block below it differs: radio, USB and CAN.](../visuals/02-lesson-shared-core.svg)

*Look at what changes from chip to chip: the core stays the same, and the block below it does not. The makers are invented, and CAN is a network used in cars. Sources: [Trevor Martin, on competing around a shared core](https://design-reuse.com/articles/36581/basics-of-the-cortex-mcu-software-interface-standard.html), [NXP, on CAN in cars](https://www.nxp.com/products/P80C592FFA).*

## One chip becomes several

The next bill was for the silicon itself. A die, one cut piece of silicon, is
[more likely to be faulty when it is large](https://technav.ieee.org/topic/chiplets/).
One way out is the chiplet:
[a die made to share a package with others](https://technav.ieee.org/topic/chiplets/).
AMD's first Epyc server processor, in
[June 2017](https://ir.amd.com/news-events/press-releases/detail/773/amd-epyc-datacenter-processor-launches-with-record-setting-performance-optimized-platforms-and-global-server-ecosystem-support), used
[four dies](https://hexus.net/tech/news/cpu/107080-amd-epyc-7000-series-cpus-released-take-fight-intel-xeons/?page=2). AMD estimated that this cost
[41% less than a single 32-core die](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/).
It was not free. By the company's own estimate, the four took
[852 mm² of silicon, where one would have needed about 777 mm²](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/),
because of the links between them and the parts repeated on each.

Microcontrollers had been moving the other way, taking more functions on board. Philips's
P8xC592, with a data sheet of [1996](https://www.nxp.com/products/P80C592FFA), made
[one chip out of two](https://www.nxp.com/products/P80C592FFA): an 8051-type microcontroller and a
controller for CAN, a network that Bosch had started because
[no existing one gave cars what they needed](https://www.can-cia.org/can-knowledge/history-of-can-technology).
A chip that the firm Chipcon announced in
[September 2005](https://us.design-reuse.com/news/11336/chipcon-true-system-chip-soc-zigbee-solution.html)
put [a radio](https://www.ti.com/product/CC2430) beside
[an 8051 core](https://www.ti.com/product/CC2430). A guess: the bill for this comes as lost
choice. Each extra block helps some buyers and is wasted space for the rest, which may be why
the 8051 came in so many variants.

Silicon can also go into accelerators, blocks built for one kind of work.
Apple's A11 phone chip of September 2017 had what the company calls
[a "neural engine"](https://www.apple.com/newsroom/2017/09/the-future-is-here-iphone-x/)
for machine learning. Here, it seems, the cost is space that sits idle until somebody
writes software for it. By March 2026 the idea had reached cheap microcontrollers. TI says that its
MSPM0G5187 has a block of this kind, is in production and costs
[under $1 each, bought by the thousand](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device).

## An old debt falls due

On
[January 3, 2018](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html),
Google researchers showed that work thrown away after a wrong guess
[can still be traced in the cache](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html).
One attack, Meltdown, allowed a program to
[look into the operating system's memory](https://meltdownattack.com/). Another, Spectre,
could
[make sound programs give away their secrets](https://meltdownattack.com/), and was
confirmed on chips from
[Intel, AMD and Arm](https://meltdownattack.com/).

The repairs cost speed. The loss could be small: one machine
[held on to more than 90% of its speed in most of the programs tried](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware),
while Microsoft warned of
[a heavy toll on older PCs](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware).
In March 2018 Intel said it was
[adding protection to new chips](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware),
yet one variant of Spectre was
[left for software to handle](https://www.macrumors.com/2018/03/15/intel-8th-gen-processors-spectre-meltdown-fix).
The bill had moved once more.

Microcontrollers face a security bill too. In
[June 2018](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print)
Microchip announced the SAM L11. By the company's account, its hardware
[keeps certified code apart from the application](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print),
and it has
[protected storage for keys](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print).
Now the law adds to that bill. In the European Union, the reporting duties of the Cyber
Resilience Act started on
[September 11, 2026](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation),
and all of it applies from
[December 11, 2027](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation).
A maker that sells a device will then also have to
[give security support, such as updates that repair the holes found in it](https://techcrunch.com/2024/12/10/eu-cybersecurity-rules-for-smart-devices-enter-into-force).

Compare that with 1974. The TMS1000's program was
[final when the chip left the factory](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt).
Once the whole act applies, a maker selling in the European Union will have to go on
[working on a device's program after the sale](https://techcrunch.com/2024/12/10/eu-cybersecurity-rules-for-smart-devices-enter-into-force),
at least when security holes are found. There, changing the program will be a duty as well
as a freedom.

## Where things stand

As of December 2026, the processor that took such effort to fit on one chip is often
several chips again. AMD's EPYC 9006 server family, which AMD says
[began shipping to business customers in November](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/),
with
[some models due in 2027](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu),
offers
[up to 256 cores](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu),
and the example the company has shown uses
[eight dies for cores and two for input and output](https://www.servethehome.com/amd-takes-the-lid-off-of-next-gen-epyc-9006-venice-as-zen-6-comes-to-servers/).
Intel's Xeon 6+ goes
[up to 288 cores](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/),
built from
[12 dies for computing and five others](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/),
17 in all.
Not every design has gone that way: Apple's M6 laptop processor is
[a single chip](https://www.cultofmac.com/buying-guides/apple-m6-vs-m5-pro).

Microcontrollers now cover a wide range. STMicroelectronics' STM32N6, whose volume supply
began in
[December 2024](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/), runs by
the maker's figures at
[800 MHz](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus),
or 800 million ticks a second, and has
[4.2 MB of working memory, but no flash on the chip](https://www.digikey.com/en-US/product-highlight/s/stmicroelectronics/stm32n6-series-cpus).
A guess: with its program memory outside again, it strains the old definition. At the small
end, new 8-bit chips still appear. Microchip quotes a family announced in April 2026 at
[prices from $0.32 in volume](https://www.electronicspecifier.com/products/micros/programmable-logic-redefined-for-smarter-fully-integrated-designs/).
A guess: price alone does not explain why such chips last, since a 32-bit chip described below
was reported at an even lower price. Old designs, tested code and familiar
tools probably matter more.

Set the ends of the story side by side. The 4004 had
[2,300 transistors](https://www.intel.com/pressroom/kits/quickreffam.htm). AMD's new family
has [up to 203 billion](https://wccftech.com/amd-epyc-venice-cpus-256-zen-6-cores-203b-transistors-over-5-ghz-stomp-nvidia-vera/),
by a press figure, spread over several dies. A guess: transistors kept coming
after the easy gains in clock speed had gone. Extra cores, special-purpose blocks and
memory placed closer to the processor took over from the clock, and the first two seem to
ask more of software than a faster clock did.

The microcontroller's two ends show something else. The CH32V003, a
[32-bit](https://github.com/openwch/ch32v003) chip from a maker called WCH, was
reported in October 2022 at
[under 10 cents in quantity](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc).
By the makers' own figures, its program memory is
[16 KB](https://github.com/openwch/ch32v003), where the TMS1000 had
[1 KB](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt).
That is 16 times as much for less than a twentieth of the price, before allowing for inflation.
A guess: the microprocessor spent its gains mostly on speed, while the microcontroller also spent
them on becoming cheap enough to go anywhere.

So here is something to think about. If each fix sends the bill somewhere else, and so
much of it has already gone to software, who is best placed to pay the next one?

Looked up on December 23 and 24, 2026.
