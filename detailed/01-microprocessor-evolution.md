# The evolution of the microprocessor

**In short:** ENIAC, an early computer, relied on some 18,000 valves, and the processor
of the later Datapoint 2200 took a board of logic chips. Denser MOS manufacturing put a processor on one chip, on general sale from 1971. Each later
step removed the limit that hurt most at the time: pins and price in the 1970s,
address space and protection in the 1980s, work per clock in the 1990s, and heat
after about 2003. Heat turned the industry from faster clocks to more cores, and the
cost of large dies then turned one chip back into several. Each fix moved a cost
elsewhere, often to software. In this section, KB, MB and GB count in powers of two,
so 1 KB is 1,024 bytes. Dates, capacities and transistor counts of Intel chips come
mainly from the company's own reference table, so they are Intel's claims.

## Before one chip could hold it

ENIAC, [unveiled in February 1946](https://penntoday.upenn.edu/news/worlds-first-general-purpose-computer-turns-75),
relied on [some 18,000 valves](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78),
and [a failed one had to be replaced every day or two](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78).
Transistors displaced them during the 1950s, and
[valves were gone from new computer designs by 1960](https://www.computerhistory.org/siliconengine/transistorized-computers-emerge/).
That same year Fairchild had
[working monolithic integrated circuits](https://www.computerhistory.org/siliconengine/practical-monolithic-integrated-circuit-concept-patented/),
with several components made and wired on one piece of silicon.

A small computer's processor still filled a board. In the Datapoint 2200 it took
[TTL parts by the dozen](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html),
and its designers wanted
[less board area and less heat](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html).

The way forward was the MOS transistor, which began badly. Bell Labs, a telephone
laboratory, saw no use for the first working device, by Atalla and Kahng, and
[abandoned it, partly because it was slow](https://www.computerhistory.org/siliconengine/metal-oxide-semiconductor-mos-transistor-demonstrated/).
Its advantage was packing. By 1964, MOS circuits
[beat bipolar ones on density and on manufacturing cost](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors).
Speed improved when the aluminium gate gave way to
[polycrystalline silicon](https://www.computerhistory.org/siliconengine/silicon-gate-technology-developed-for-ics/).
The Computer History Museum puts the gain at
[three to five times the speed, using half the area](https://www.computerhistory.org/siliconengine/silicon-gate-technology-developed-for-ics/).
Federico Faggin already knew that process when he worked on the 4004. The chip held
[2,300 transistors, yet its inexpensive package had just 16 pins](https://www.computerhistory.org/siliconengine/microprocessor-integrates-cpu-function-onto-a-single-chip/).

## Who wanted a programmable chip

The first customer made calculators. By Intel's account, Busicom asked it for
[twelve custom chips](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html)
for one printing model. Intel answered with
[a set of four, of which one took its behaviour from a program](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).

The argument was about development cost. The company says that building the function
into each chip's logic made
[each new product a costly project of its own](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html),
whereas one general part could be
[made in volume and specialised by software](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html).
By Intel's account, in May 1971 it paid back
[Busicom's $60,000](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html)
and so regained the right to sell the chip for anything except calculators.

The second customer was Datapoint, which wanted its board on a chip. It then
[turned the resulting Intel 8008 down and surrendered its exclusive rights](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html).
Its instruction set outlived the deal. Chip historian Ken Shirriff traces
[today's x86 processors back to the Datapoint 2200](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html).

## Which chip was first

The Intel 4004, if "first" means first on sale.
[Guinness World Records](https://www.guinnessworldrecords.com/world-records/first-microprocessor)
and [Shirriff](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html)
agree on that, and general sale began in
[November 1971](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors).
The wider question stays open because
[experts define the word differently](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).
Three other designs have a claim.

- **Texas Instruments TMX 1795.** It
  [never reached the market](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html).
  The body of Shirriff's 2015 article
  [puts it just ahead of the 4004](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html),
  but as of December 2026 its introduction
  [takes that back](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html)
  and favours the 4004 by a narrow margin.
- **Four-Phase AL1.** Working parts existed by
  [April 1969](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).
  Registers and arithmetic shared one chip, but
  [the control logic did not](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors).
- **Garrett AiResearch MP944.** This set for the F-14 fighter was complete by
  [1970](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).
  Co-designer Ray Holt says it
  [deserves the title](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).
  Writer Steven Leibson excludes both it and the AL1, because each
  [spreads the basic functions over several chips](https://eejournal.com/article/ray-holt-and-the-cadc-the-worlds-first-military-digital-flight-computer).

## The 8-bit generation

**The limit** was the package. The 8008 had to bring
[14 address bits and 8 data bits out through 18 pins](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html).
It therefore shared pins between them, and Faggin counted
[about 20 support chips](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html)
around each one.

**What changed** first was the interface. Intel's 8080 of April 1974 raised the
address range from
[16 KB to 64 KB](https://www.intel.com/pressroom/kits/quickreffam.htm).
Its 40-pin package, the company says, was
[easier to wire to the rest of a system](https://www.intel.com/content/www/us/en/newsroom/news/50-years-ago-the-influential-intel-8080.html).
Motorola's 6800, [announced in March 1974](https://thechipletter.substack.com/p/motorolas-pioneering-8-bit-6800-origins?open=false),
simplified the power supply. Its rivals wanted three voltages, and it
[managed with 5 V](https://thechipletter.substack.com/p/motorolas-pioneering-8-bit-6800-origins?open=false).

Then price fell. MOS Technology's 6502 arrived in 1975 at
[$25, against almost $200 for the 8080 or 6800](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor).
Bill Mensch, of its design team, credits a very small instruction set and
[a tenfold advantage in yield](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor).
It went into the
[Apple II and Commodore PET](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor).
Zilog's Z80 took another route and
[ran existing 8080 programs](https://spectrum.ieee.org/chip-hall-of-fame-zilog-z80-microprocessor),
which suited machines such as the
[TRS-80](https://spectrum.ieee.org/chip-hall-of-fame-zilog-z80-microprocessor).
Guess: these chips spread computing for two different reasons, a price that hobbyists
could pay and a stock of software that already existed. This is a reading of the facts
above.

**Left unsolved:** the 64 KB ceiling.

## 16 and 32 bits, and the PC

The 8086 began as a stand-in. Intel's flagship was to be
[the iAPX 432, still in development](https://www.righto.com/2020/06/a-look-at-die-of-8086-processor.html),
and the simpler chip came out first, on
[8 June 1978](https://www.righto.com/2020/06/a-look-at-die-of-8086-processor.html).
It reached [1 MB](https://www.intel.com/pressroom/kits/quickreffam.htm), but only
through [64 KB segments, which could overlap](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/).
That kept the change small for 8080 programmers, whose code already
[assumed 16-bit addresses](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/).
Guess: the cost fell on anyone whose data did not fit in one segment, since the program
then had to manage segments itself.

Motorola's 68000 of 1979 looked further ahead. It was
[a 32-bit machine inside](https://spectrum.ieee.org/chip-hall-of-fame-motorola-mc68000-microprocessor),
with [24 address lines and 16 data lines](https://spectrum.ieee.org/chip-hall-of-fame-motorola-mc68000-microprocessor)
outside to limit cost. It powered early
[Macintosh and Amiga](https://spectrum.ieee.org/chip-hall-of-fame-motorola-mc68000-microprocessor)
computers, but not the IBM PC.

**The technical reasons.** IBM engineer David Bradley wrote in 1990 that the team's main aim
was [more address space, which ruled out an 8-bit part](https://ardent-tool.com/5150/PC_origins.html).
It took the 8088, a version of the 8086 with an 8-bit data bus, because the narrower
bus [cut the cost of memory and logic](https://ardent-tool.com/5150/PC_origins.html).
Guess: the penalty was bandwidth, since a 16-bit word needs two transfers on an 8-bit
bus.

**The business reasons.** Leibson argued in 2022 that
[price outweighed everything else](https://eejournal.com/article/how-the-intel-8088-got-its-bus),
and that IBM had no real alternative to the 8086 family because
[the 68000 was still at the sample stage](https://eejournal.com/article/how-the-intel-8088-got-its-bus).
IBM showed the PC on
[12 August 1981](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market).
It had secured
[no exclusive rights to the processor or to DOS](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market),
so [rivals could sell compatible machines](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market).
By one account IBM
[no longer controlled the PC standard from 1987](https://www.righto.com/2023/10/intel-386-die-versions.html).
The architecture fared better: Shirriff argues that Intel's 386
[secured x86's place across the industry](https://www.righto.com/2023/10/intel-386-die-versions.html).

## Protection, floating point and cache move on chip

**The limit** was isolation: running several programs safely needs hardware that keeps
their memory apart. By Intel's manual, the 80286 of
[February 1982](https://www.intel.com/pressroom/kits/quickreffam.htm) put
[memory management on the processor chip](https://archive.org/download/bitsavers_intel80286287ProgrammersReferenceManual1987_27939701/210498-005_80286_and_80287_Programmers_Reference_Manual_1987_djvu.txt)
and added [protected mode](https://archive.org/download/bitsavers_intel80286287ProgrammersReferenceManual1987_27939701/210498-005_80286_and_80287_Programmers_Reference_Manual_1987_djvu.txt) beside a mode that copied the 8086. The same
manual sets out a limit. Once in protected mode, the chip
[needed a reset to get back to the older real mode](https://archive.org/download/bitsavers_intel80286287ProgrammersReferenceManual1987_27939701/210498-005_80286_and_80287_Programmers_Reference_Manual_1987_djvu.txt).

The 386 of [October 1985](https://www.intel.com/pressroom/kits/quickreffam.htm) took
[x86 to 32 bits](https://www.righto.com/2023/10/intel-386-die-versions.html). It added
[paging](https://www.righto.com/2023/10/intel-386-die-versions.html), which maps small
blocks of a program's addresses to any physical memory, and it allowed
[flat addressing as well as segments](https://www.righto.com/2023/10/intel-386-die-versions.html).
It still had
[no cache of its own for code or data](https://www.righto.com/2023/10/intel-386-die-versions.html).

The 486 of [April 1989](https://www.intel.com/pressroom/kits/quickreffam.htm) supplied
one, [8 KB of fast memory on the die](https://www.custompc.com/retro-tech-the-intel-486), and absorbed
[the floating-point unit](https://www.custompc.com/retro-tech-the-intel-486), until then a separate
chip. Guess: both moves had one reason in common, that crossing between chips cost time.
The bill was paid in transistors: by Intel's count,
[1.2 million, against 275,000 in the 386](https://www.intel.com/pressroom/kits/quickreffam.htm).

![One chip drawn as six blocks: control logic and registers at the top, the arithmetic logic unit, the cache and the floating-point unit in the middle, and bus and pins across the bottom.](../visuals/01-inside-chip.svg)

*Simplified, and not a real layout. Source for the cache and the floating-point unit: [custompc.com](https://www.custompc.com/retro-tech-the-intel-486).*

## RISC, and the case against it

**The problem.** By IBM's account, John Cocke's research team there found
[instructions that went unused, and dropped them](https://www.ibm.com/history/risc).
Reduced instruction set computing (RISC) proposed a few simple instructions, whose
[small control logic allows a short clock cycle](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1982/5449.html),
and [moved effort from hardware into compilation](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/).

**The evidence.** IBM dates its 801 prototype to
[1980](https://www.ibm.com/history/risc). By IBM's account, its
instructions were simple enough to
[complete in a single cycle](https://www.ibm.com/history/risc). The company
[did not market the 801 itself](https://homes.cs.washington.edu/~lazowska/cra/risc.html).
Berkeley's RISC I needed only
[44,420 transistors](https://www.computerhistory.org/revolution/digital-logic/12/286/1591) by the
Computer History Museum's count, or [44,500](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1983/6347.html)
by a Berkeley report of 1983. Its designers, Patterson and Séquin, judged that
[a one-chip computer could outrun the VAX-11/780 minicomputer](https://thechipletter.substack.com/p/risc-on-a-chip-david-patterson-and).
The first chips fell short. By one later history, some instructions ran
[up to five times slower than expected](https://thechipletter.substack.com/p/risc-on-a-chip-david-patterson-and),
which the team blamed on manufacturing, and a later comparison with the VAX
[used simulation to allow for that](https://thechipletter.substack.com/p/risc-on-a-chip-david-patterson-and).
The same history says that the next chip, RISC-II,
[beat the VAX easily in tests on real hardware](https://thechipletter.substack.com/p/risc-on-a-chip-david-patterson-and).
Guess: the speed claims for RISC I rested on models more than on measured chips.

**The families.** Stanford's project became
[the company MIPS](https://homes.cs.washington.edu/~lazowska/cra/risc.html). Berkeley's
led to SPARC, which
[Sun shipped in machines from 1987](https://homes.cs.washington.edu/~lazowska/cra/risc.html).
IBM returned with the
[RISC System/6000 in 1990](https://www.ibm.com/history/risc). Acorn's ARM1 of 1985 did
the job with
[some 25,000 transistors, against 275,000 in the 386](https://www.righto.com/2015/12/reverse-engineering-arm1-ancestor-of.html),
and drew
[about 0.1 W where the 386 drew nearly 2 W](https://www.righto.com/2015/12/reverse-engineering-arm1-ancestor-of.html).
Today's Arm grew out of that work. By its own account it became a separate company in
[November 1990, owned jointly by Acorn, Apple and VLSI Technology](https://newsroom.arm.com/blog/arm-official-history).

**The other side.** Bill Joy of Sun, hardly neutral, recalled in the mid-1990s
[no shortage of doubters](https://homes.cs.washington.edu/~lazowska/cra/risc.html).
They had arguments. Complex instructions give
[shorter programs that need less memory](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/).
In some RISC designs, part of the speed came from
[register sets that a routine shares with the one it calls](https://homepages.inf.ed.ac.uk/rni/comp-arch/Instr/risc.html).
Guess: that weakens the case for RISC, because this gain came from the registers and not
from simple instructions. Analyst Chester Lam's later view, from 2024,
is that the instruction set mattered less than
[how much a company could spend on the design](https://chipsandcheese.com/p/why-x86-doesnt-need-to-die).

## More than one instruction per clock

Four techniques, taken here in order of complexity, raised the work done per clock.
They were not all new to large machines: IBM's manual for its System/360 Model 91, with
copyright dates of 1966 and 1967, describes
[floating-point hardware that could run independent operations out of order](https://archive.org/download/bitsavers_ibm360funccsA226907236091funcChar_5463652/A22-6907-2_360-91_funcChar_djvu.txt).

1. **Pipelining** [starts one instruction before the last has finished](https://www.lighterra.com/papers/modernmicroprocessors/),
   so throughput can approach one per clock. The 486 had
   [five stages](https://www.custompc.com/retro-tech-the-intel-486).
2. **Superscalar issue** starts several at once. Writer Jason Patterson names IBM's
   POWER1 as
   [the first mainstream example](https://www.lighterra.com/papers/modernmicroprocessors/).
   Intel's Pentium of
   [March 1993](https://www.intel.com/pressroom/kits/quickreffam.htm) had two
   integer pipelines, and
   [complex instructions could use only one of them](https://mark.people.clemson.edu/330/colwell/case_p5.html).
3. **Branch prediction** guesses which way a jump will go, so the pipelines stay full.
   The Pentium
   [kept a table of branches and their targets](https://mark.people.clemson.edu/330/colwell/case_p5.html)
   for this. A [wrong guess](https://www.lighterra.com/papers/modernmicroprocessors/)
   wastes the work.
4. **Out-of-order execution** lets later instructions run while an earlier one waits.
   The Pentium
   [still ran strictly in order](https://www.righto.com/2024/07/pentium-standard-cells.html);
   the [Pentium Pro of November 1995](https://www.raspberrypi.com/news/90s-retro-tech-intel-pentium-pro-custom-pc-230/) did not.

The Pentium Pro also answered RISC. It
[translated x86 instructions into simpler internal ones](https://www.raspberrypi.com/news/90s-retro-tech-intel-pentium-pro-custom-pc-230/),
called micro-operations, and scheduled those. NexGen
[reached the same idea separately](https://www.lighterra.com/papers/modernmicroprocessors/).
Old programs kept working while the core beneath them was replaced.

**The cost:** the new core
[handled older 16-bit code poorly](https://halfhill.com/byte/1995-9_p6-weakness.html). Running
ahead on guesses also left a security problem that became public only in 2018, covered
below.

## 64-bit addresses and vector instructions

**The limit** was memory again. A 32-bit address reaches
[4 GB](https://www.computerworld.com/article/1704794/64-bit-cpus.html), too little for
large servers. Four routes led past it.

- **MIPS R4000**, announced in
  [1991](https://thechipletter.substack.com/p/mips),
  could, its maker said,
  [run application software written for its earlier processors](https://archive.org/download/bitsavers_mipsR4000Pal1992_28498628/R4000_Preliminary_Users_Manual_1992_djvu.txt).
  In January 1992 Silicon Graphics
  [launched workstations and servers built on it](https://techmonitor.ai/?p=258950).
- **DEC Alpha**, in computers from
  [November 1992](https://archive.computerhistory.org/resources/text/DEC/dec.digital_(DEC)_timeline_1957-1997.102630354/64-bit.htm),
  was [64-bit by design, with only a few 32-bit operations](https://ed-thelen.org/comp-hist/ALPHA-Sites-10.1.1.89.833.htm).
  By July 2001 its later owner, Compaq,
  [had chosen Itanium to replace it](https://www.computerworld.com/article/1338333/compaq-to-kill-off-alpha-line.html).
- **Itanium**, whose first systems
  [shipped in 2001](https://www.computerworld.com/article/1704794/64-bit-cpus.html),
  had [labels in its code telling the hardware what could run side by side](https://devblogs.microsoft.com/oldnewthing/20150728-00/?p=90811).
  In 2004 Computerworld blamed its slow sales on
  [poor support for 32-bit programs](https://www.computerworld.com/article/1704794/64-bit-cpus.html).
  Intel set [29 July 2021](https://www.techradar.com/news/intel-bids-farewell-to-itanium-processor-family) as the end of shipments.
- **AMD64** widened x86 instead of replacing it. It arrived with Opteron in
  [April 2003](https://www.computerworld.com/article/1704794/64-bit-cpus.html),
  [also ran the 32-bit programs then in use](https://www.computerworld.com/article/1727179/amd-s-opteron-debuts.html), and
  [doubled the general registers to 16](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/x64-architecture). Intel
  [followed with a Xeon in 2004](https://www.infoworld.com/article/2295244/intel-unwraps-nocona.html).

Guess: compatibility decided it. The two routes that carried old software forward
were taken up; the one that handled it badly sold slowly.

Intel's MMX vector instructions of
[1997](https://www.intel.com/pressroom/archive/releases/1997/dp010897.htm) had a different purpose: speeding up
[multimedia work such as pictures, sound and video](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt).
By Intel's manual, they [packed several integers into one 64-bit value](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt)
and worked on them together, a scheme called
[single instruction, multiple data (SIMD)](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt).
The manual adds that MMX [borrowed the floating-point unit's registers](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt).
Intel said that [existing operating systems and software would work unchanged](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt),
but it told programmers [not to interleave the two kinds of instruction](https://archive.org/download/bitsavers_intelMMX24ctureMMXTechnologyDevelopersManualMar199_3007833/243006-001_Intel_Architecture_MMX_Technology_Developers_Manual_Mar1996_djvu.txt).

## Why cores multiplied

**The limit** was heat. From about 2003, a new process
[no longer brought the usual cut in supply voltage](https://spectrum.ieee.org/the-trouble-with-multicore),
so faster clocks meant more power than a package could shed. Intel had expected the
Pentium 4 design to
[reach 10 GHz](https://www.internetnews.com/it-management/intel-demos-3-5ghz-pentium-4/). In November 2004 it
[stopped at 3.8 GHz](https://www.computerworld.com/article/1711338/intel-reaches-pentium-4-speed-limit-at-3-8-ghz.html)
and [dropped the 4 GHz version](https://www.computerworld.com/article/1711338/intel-reaches-pentium-4-speed-limit-at-3-8-ghz.html).

**What changed** was the use of extra transistors. IBM's Power4 had already put
[two processors on a chip](https://www.ibm.com/history/power) in
[2001](https://www.ibm.com/history/power). In May 2004 Intel
[cancelled Tejas, the next Pentium 4](https://www.nbcnews.com/id/wbna4923373), and
[brought dual-core products forward](https://www.nbcnews.com/id/wbna4923373). The
Pentium D followed in
[May 2005](https://www.intel.com/pressroom/kits/quickreffam.htm).

**The cost** went to programmers. Until then, old code sped up by itself. Now
[only programs rewritten to run in parallel](https://spectrum.ieee.org/the-trouble-with-multicore)
gained fully, and their authors had to
[share out work and keep the parts in step](https://spectrum.ieee.org/the-trouble-with-multicore).

## What phones contributed

A phone needs [parts that use little energy](https://technav.ieee.org/topic/system-on-a-chip/),
which favours putting many functions on one chip. An early success, by Arm's own account, was the Arm-based
[Nokia 6110](https://newsroom.arm.com/blog/arm-official-history). The lasting form is
the system on a chip (SoC), which joins the processor with
[most of a computer's other main parts](https://technav.ieee.org/topic/system-on-a-chip/).

Cores were mixed as well. Arm announced its big.LITTLE scheme in
[October 2011](https://www.electronicdesign.com/microcontrollers/little-core-shares-big-core-architecture). A large core and a small
one [share an instruction set](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/combining-large-and-small-compute-engines---arm-cortex-a7),
so light work can move to the frugal one. The cost is that an operating system
[has to allow for cores of different strength](https://docs.kernel.org/7.3/scheduler/sched-capacity.html).

Servers and PCs followed. Amazon announced its Arm-based Graviton server processor on
[26 November 2018](https://aws.amazon.com/about-aws/whats-new/2018/11/introducing-amazon-ec2-a1-instances).
Apple's M1, an SoC for Macs announced on
[10 November 2020](https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/), has by
the company's description
[four fast and four efficient cores](https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/).
Intel's Alder Lake brought the mix to x86 desktops on
[4 November 2021](https://www.intc.com/news-events/press-releases/detail/1506/intel-unveils-12th-gen-intel-core-launches-worlds-best), and gave up a feature to
do it: [512-bit vectors were switched off](https://www.agner.org/forum/viewtopic.php?f=1&t=79)
because the small cores lacked them.

## Chiplets, stacks and accelerators

**Chiplets** are
[dies designed to work together in one package](https://technav.ieee.org/topic/chiplets/).
[Big dies fail more often than small ones](https://technav.ieee.org/topic/chiplets/),
because each extra square millimetre is another place for a flaw. AMD's first Epyc server processor, of
[June 2017](https://ir.amd.com/news-events/press-releases/detail/773/amd-epyc-datacenter-processor-launches-with-record-setting-performance-optimized-platforms-and-global-server-ecosystem-support), used
[four dies of up to eight cores](https://hexus.net/tech/news/cpu/107080-amd-epyc-7000-series-cpus-released-take-fight-intel-xeons/?page=2). AMD estimated that
this was [41% cheaper than one 32-core die](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/).
The price, again by AMD's estimate, was extra silicon for links and repeated logic:
[852 mm² in total, where one large die would need about 777 mm²](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/).

**Stacking** goes upwards. AMD's 3D V-Cache
[bonds a 64 MB memory die to the processor die](https://spectrum.ieee.org/amd-3d-stacking-intel-graphcore).
Games at 1080p ran
[15% faster on average](https://spectrum.ieee.org/amd-3d-stacking-intel-graphcore). AMD
had [given the same average in 2021 for a 12-core chip held at 4 GHz](https://www.computerbase.de/2021-06/3d-v-cache-technology-amd-stapelt-l3-cache-bei-ryzen-auf-192-mbyte/).
Guess: the figure is therefore probably AMD's own, not an independent result.
AMD says the larger cache answers
[only four cycles later](https://spectrum.ieee.org/amd-3d-stacking-intel-graphcore).
There is an economic reason too:
[a new process now helps logic more than memory cells](https://spectrum.ieee.org/amd-3d-stacking-intel-graphcore),
so cache can sensibly stay on an older one. The cost is extra assembly, including
[blank silicon to support the stack and carry heat](https://spectrum.ieee.org/amd-3d-stacking-intel-graphcore).

**Accelerators** are blocks built for one kind of work. Apple's A11 phone chip,
announced on
[12 September 2017](https://www.apple.com/newsroom/2017/09/the-future-is-here-iphone-x/),
included what the company calls a [two-core "neural engine"](https://www.apple.com/newsroom/2017/09/the-future-is-here-iphone-x/)
for machine learning. RISC pioneer David Patterson argued in 2018 that Moore's Law
is over and that [chips designed for one field of work perform better](https://spectrum.ieee.org/david-patterson-says-its-time-for-new-computer-architectures-and-software-languages).
Guess: the cost is area that does nothing until software is written for it.

## 2018: speed turns out to have a price

Processors run ahead on guesses and discard the wrong ones. On
[3 January 2018](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html)
Google researchers showed that discarded work
[leaves readable traces in the cache](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html).
Meltdown let a program
[read the operating system's memory](https://meltdownattack.com/). Spectre
[turned correctly written programs into sources of private data](https://meltdownattack.com/),
and was confirmed on
[Intel, AMD and Arm processors](https://meltdownattack.com/).

Patches cost speed. By Microsoft's warning, the burden would be heavy for
[older PCs, with Haswell chips and Windows 7 or 8](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware).
Elsewhere it could be mild: a Kaby Lake Core i7 machine
[kept over 90% of its speed in most of the programs tested](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware).
In March 2018 Intel said it was
[building protection into new silicon](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware),
but [one Spectre variant was left to software](https://www.macrumors.com/2018/03/15/intel-8th-gen-processors-spectre-meltdown-fix).
Guess: the lasting change is that side effects of speculation now count as part of a
design's correctness, not only its speed.

## RISC-V: an instruction set nobody has to buy

RISC-V began at Berkeley in
[May 2010](https://riscv.org/about/). The difference is legal as much as technical: the
specification is
[open and free of royalties](https://riscv.org/about/), so anyone may build a core
without a licence fee. A foundation was set up for it in
[2015](https://riscv.org/about/). Its successor, RISC-V International, has been
[a Swiss association since March 2020](https://riscv.org/about/). Guess: the risk of
that freedom is chips that differ too much to share software. The
answer is a profile, a fixed list of features that software can count on. The RVA23
profile was ratified in
[October 2024](https://riscv.org/blog/risc-v-announces-ratification-of-the-rva23-profile-standard/)
and [requires vector and virtual-machine support](https://riscv.org/blog/risc-v-announces-ratification-of-the-rva23-profile-standard/).

At least one chip is reported to meet that profile: SpacemiT's K3, by
[a trade report of May 2026](https://linuxgizmos.com/spacemit-k3-integrates-8-core-risc-v-cpu-cluster-and-60-tops-ai-engine/).

## What is on sale now

As of December 2026. "Process" is the maker's name for it, not a measured size. Cells
that link to a maker's own page give what that company says. "Not found" means that no
readable source gave the detail. "Shipping" means that deliveries to
business customers have begun; "on sale" means that anyone can buy it.

| Product | Instruction set | CPU cores | Process | One chip or several | Status and date |
| --- | --- | --- | --- | --- | --- |
| Desktop: AMD Ryzen 9 9950X3D2 | [x86-64](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) | [16](https://www.servethehome.com/amd-ryzen-9-9950x3d2-dual-edition-review-going-a-bit-higher/) | [TSMC 4 nm; 6 nm for I/O](https://www.back2gaming.com/review/amd-ryzen-9-9950x3d2-dual-edition/) | [Several: two core dies and an I/O die](https://www.servethehome.com/amd-ryzen-9-9950x3d2-dual-edition-review-going-a-bit-higher/), with [cache stacked on both core dies](https://www.storagereview.com/review/amd-ryzen-9-9950x3d2-dual-edition-review-3d-v-cache-on-both-ccds) | On sale from [22 April 2026](https://www.corsair.com/us/en/explorer/gamer/gaming-pcs/amd-ryzen-9-9950x3d2-dual-edition-everything-you-need-to-know/) |
| Laptop: Intel Core Ultra Series 3 | [x86](https://www.servethehome.com/intel-launches-core-ultra-series-3-mobile-processors-panther-lake-roars-to-life/), [64-bit](https://www.intel.com/content/www/us/en/products/sku/245526/intel-core-ultra-x9-processor-388h-18m-cache-up-to-5-10-ghz/specifications.html) | [Up to 16](https://www.servethehome.com/intel-launches-core-ultra-series-3-mobile-processors-panther-lake-roars-to-life/) | [Intel 18A for the compute die](https://www.servethehome.com/intel-launches-core-ultra-series-3-mobile-processors-panther-lake-roars-to-life/) | [Several: three main dies](https://www.servethehome.com/intel-launches-core-ultra-series-3-mobile-processors-panther-lake-roars-to-life/) | On sale from [27 January 2026](https://www.servethehome.com/intel-launches-core-ultra-series-3-mobile-processors-panther-lake-roars-to-life/) |
| Laptop: Apple M6 | [Arm](https://www.notebookcheck.net/Apple-M6-Processor-Benchmarks-and-Specs.1400249.0.html) | [12](https://apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute) | [2 nm](https://apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute) | [One](https://www.cultofmac.com/buying-guides/apple-m6-vs-m5-pro) | On sale in the MacBook Pro from [6 November 2026](https://techcrunch.com/2026/10/27/apple-unveils-new-14-inch-macbook-pro-with-m6-chip/) |
| Server: AMD EPYC 9006 "Venice" | [x86](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/) | [Up to 256](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu) | [TSMC 2 nm](https://www.servethehome.com/amd-takes-the-lid-off-of-next-gen-epyc-9006-venice-as-zen-6-comes-to-servers/); [6 nm for I/O](https://www.servethehome.com/amd-takes-the-lid-off-of-next-gen-epyc-9006-venice-as-zen-6-comes-to-servers/) | [Several: eight core dies and two I/O dies in the example AMD has shown](https://www.servethehome.com/amd-takes-the-lid-off-of-next-gen-epyc-9006-venice-as-zen-6-comes-to-servers/) | Shipping since [10 November 2026](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/), says AMD; [some models due in 2027](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu) |
| Server: Intel Xeon 6+ | [x86](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/) | [Up to 288](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/) | [Intel 18A for the compute dies](https://wccftech.com/intel-18a-clearwater-forest-xeon-6-cpus-288-cores-launched-beats-top-amd-epyc-in-perf-efficiency/); [Intel 3 for the base dies](https://wccftech.com/intel-18a-clearwater-forest-xeon-6-cpus-288-cores-launched-beats-top-amd-epyc-in-perf-efficiency/); [Intel 7 for I/O](https://wccftech.com/intel-18a-clearwater-forest-xeon-6-cpus-288-cores-launched-beats-top-amd-epyc-in-perf-efficiency/) | [Several: 12 compute, three base and two I/O dies](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/) | Shipping since [1 June 2026](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/) |
| Phone: Apple A20 Pro | [Arm](https://www.notebookcheck.net/Apple-A20-Pro-Processor-Benchmarks-and-Specs.1396010.0.html) | [6](https://apple.com/newsroom/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/) | [2 nm](https://apple.com/newsroom/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/) | Not found | On sale in the iPhone 18 Pro from [18 September 2026](https://apple.com/newsroom/2026/09/apple-debuts-iphone-18-pro-and-iphone-18-pro-max/) |
| RISC-V: SpacemiT K3 | [RISC-V, RVA23](https://linuxgizmos.com/spacemit-k3-integrates-8-core-risc-v-cpu-cluster-and-60-tops-ai-engine/) | [8, plus 8 for AI](https://linuxgizmos.com/spacemit-k3-integrates-8-core-risc-v-cpu-cluster-and-60-tops-ai-engine/) | Not found | Not found | [Open for pre-order on a small board, May 2026](https://linuxgizmos.com/milk-v-jupiter2-brings-spacemit-k3-risc-v-platform-to-pico-itx-form-factor/) |

Guess, from the rows above: three things stand out. All four AMD and Intel parts are
built from several dies, so the package has become the unit of design. The largest core
counts belong to servers, where many independent jobs arrive at once. And the newest
processes, sold as 18A or 2 nm, appear in laptops, phones and servers alike.

## What kept growing and what levelled off

Cells that link to Intel's pages give the company's own figures.

| Chip | Introduced | Word size | Transistors | Clock at introduction | Process |
| --- | --- | --- | --- | --- | --- |
| Intel 4004 | [November 1971](https://www.intel.com/pressroom/kits/quickreffam.htm) | [4-bit](https://www.guinnessworldrecords.com/world-records/first-microprocessor) | [2,300](https://www.intel.com/pressroom/kits/quickreffam.htm) | [740 kHz](https://elektormagazine.com/articles/the-birth-of-the-microprocessor-intel-4004), [108 kHz](https://www.intel.com/pressroom/kits/quickreffam.htm) or [400 kHz](https://www.intel.com/pressroom/kits/quickrefyr.htm); sources differ | [10 µm](https://www.intel.com/pressroom/kits/quickreffam.htm) |
| Intel 8086 | [June 1978](https://www.intel.com/pressroom/kits/quickreffam.htm) | [16-bit](https://www.righto.com/2020/06/a-look-at-die-of-8086-processor.html) | [29,000](https://www.intel.com/pressroom/kits/quickreffam.htm) | [5 MHz](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-8086.html) | [3 µm](https://www.intel.com/pressroom/kits/quickreffam.htm) |
| Intel 386 DX | [October 1985](https://www.intel.com/pressroom/kits/quickreffam.htm) | [32-bit](https://www.righto.com/2023/10/intel-386-die-versions.html) | [275,000](https://www.intel.com/pressroom/kits/quickreffam.htm) | Intel's 1986 guide gives [12.5 or 16 MHz for the first versions](https://archive.org/stream/bitsavers_intel80386ontothe80386Apr86_12904120/231746-001_Introduction_to_the_80386_Apr86_djvu.txt); Heise says some early batches managed only [about 12 MHz](https://heise.de/-10778053) | [1.5 µm](https://www.intel.com/pressroom/kits/quickreffam.htm) |
| Intel Pentium | [March 1993](https://www.intel.com/pressroom/kits/quickreffam.htm) | [32-bit](https://www.righto.com/2024/08/pentium-navajo-fairchild-shiprock.html) | [3.1 million](https://www.intel.com/pressroom/kits/quickreffam.htm) | [up to 66 MHz](https://www.intel.com/pressroom/kits/quickreffam.htm) | [0.8 µm](https://www.intel.com/pressroom/kits/quickreffam.htm) |
| Intel Pentium 4 | [November 2000](https://www.intel.com/pressroom/kits/quickreffam.htm) | [32-bit](https://www.intel.com/pressroom/archive/releases/2000/dp112000.htm) at launch | [42 million](https://www.intel.com/pressroom/kits/quickreffam.htm) | [1.4 and 1.5 GHz](https://www.intel.com/pressroom/kits/quickrefyr.htm) | [0.18 µm](https://www.intel.com/pressroom/kits/quickreffam.htm) |
| AMD EPYC 9006 family | [November 2026](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/) (SP7 socket), says AMD | [64-bit](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) | [up to 203 billion, press figure](https://wccftech.com/amd-epyc-venice-cpus-256-zen-6-cores-203b-transistors-over-5-ghz-stomp-nvidia-vera/) | [up to 5.3 GHz boost](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/), fastest model | [2 nm for the core dies](https://www.servethehome.com/amd-takes-the-lid-off-of-next-gen-epyc-9006-venice-as-zen-6-comes-to-servers/) |

The 4004's clock is disputed. Intel's own two lists disagree, with
[108 kHz](https://www.intel.com/pressroom/kits/quickreffam.htm) in one and
[400 kHz](https://www.intel.com/pressroom/kits/quickrefyr.htm) in the other, while
Elektor magazine gives [740 kHz as the maximum](https://elektormagazine.com/articles/the-birth-of-the-microprocessor-intel-4004).

Guess, worked out from the figures in this section: transistor count rose at every step,
although the latest total is spread over several dies. Clock speed grew at every step too, but the pace fell off. Clock speed rose
about 300 times between the 8086 and the first Pentium 4. Desktop chips then went from
the 3.8 GHz of November 2004 to
[6.2 GHz in March 2024](https://www.pcworld.com/article/2264250/intel-launches-the-fastest-pc-processor-ever-at-6-2ghz.html),
a gain of only about 63% in 19 years. Word size
settled at 64 bits. Cores, special-purpose blocks and closer memory took over from
clock speed, and the first two ask more of software than a faster clock did.

![Two charts share a time axis from 1970 to 2030. Above, transistors per processor climb from 2,300 in 1971 to 42 million in 2000, with a separate diamond at up to 203 billion in 2026; below, clock speed climbs to 3.8 GHz in 2004 and then only to 6.2 GHz in 2024.](../visuals/01-transistors-and-clock.svg)

*Both vertical scales are logarithmic: equal steps up multiply the value by equal amounts. The diamonds stand for a server family of several dies, and 203 billion is a press figure. Sources: the links in this section.*

Looked up 23 and 24 December 2026.
