# How the microprocessor evolved

From 18,000 glass valves to a reported 203 billion transistors. Most steps removed one limit and sent the bill somewhere else, often to software.

## Eighty years in twenty-two steps

Read the line in order. Each step says what changed, and most end with the bill, the cost that came with the change. Two stories run side by side. One is x86, the family inside the IBM PC, which was widened to 32 bits and then to 64; the other is RISC, a bet on a few simple instructions, which Acorn’s ARM1 shared.

![Timeline](../interactive/01-history.json)

More sources: ENIAC, the date ([penntoday.upenn.edu](https://penntoday.upenn.edu/news/worlds-first-general-purpose-computer-turns-75)); Integrated circuits ([righto.com](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html)); Intel 4004 ([first on sale, guinnessworldrecords.com](https://www.guinnessworldrecords.com/world-records/first-microprocessor), [and righto.com](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html), [the date, spectrum.ieee.org](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors), [the calculator order, intel.com](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html)); Intel 8080 ([intel.com](https://www.intel.com/content/www/us/en/newsroom/news/50-years-ago-the-influential-intel-8080.html)); MOS 6502, the 64 KB ([its maker’s manual of 1976, archeobits.com](https://mirrors.archeobits.com/commodore/www.zimmers.net/cbmpics/cbm/kim1/Hardware%20Manual.txt)); Intel 8086 ([the 1 MB, intel.com](https://www.intel.com/pressroom/kits/quickreffam.htm), [the windows, hackaday.com](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/)); RISC ([a few simple instructions, eecs.berkeley.edu](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1982/5449.html), [the compiler, cs.stanford.edu](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/)); IBM PC ([ardent-tool.com](https://ardent-tool.com/5150/PC_origins.html)); Intel 386 ([intel.com](https://www.intel.com/pressroom/kits/quickreffam.htm)); Acorn ARM1, on phones ([technav.ieee.org](https://technav.ieee.org/topic/system-on-a-chip/)); RISC families ([RISC System/6000, ibm.com](https://www.ibm.com/history/risc), [shorter programs, cs.stanford.edu](https://cs.stanford.edu/people/eroberts/courses/soco/projects/risc/risccisc/)); Intel 486, the date and transistors ([intel.com](https://www.intel.com/pressroom/kits/quickreffam.htm)); Pentium Pro ([the 16-bit code, halfhill.com](https://halfhill.com/byte/1995-9_p6-weakness.html), [the risk, meltdownattack.com](https://meltdownattack.com/)); AMD64, on old programs ([computerworld.com](https://www.computerworld.com/article/1727179/amd-s-opteron-debuts.html)); The heat wall ([the 10 GHz, internetnews.com](https://www.internetnews.com/it-management/intel-demos-3-5ghz-pentium-4/), [the heat, spectrum.ieee.org](https://spectrum.ieee.org/the-trouble-with-multicore)); Two cores ([ibm.com](https://www.ibm.com/history/power), [spectrum.ieee.org](https://spectrum.ieee.org/the-trouble-with-multicore)); RISC-V ([riscv.org, on RVA23](https://riscv.org/blog/risc-v-announces-ratification-of-the-rva23-profile-standard/)); Phones mix their cores ([system on a chip, technav.ieee.org](https://technav.ieee.org/topic/system-on-a-chip/), [the shared instruction set, arm.com](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/combining-large-and-small-compute-engines---arm-cortex-a7), [the operating system, docs.kernel.org](https://docs.kernel.org/7.3/scheduler/sched-capacity.html)); Chiplets ([the date, amd.com](https://ir.amd.com/news-events/press-releases/detail/773/amd-epyc-datacenter-processor-launches-with-record-setting-performance-optimized-platforms-and-global-server-ecosystem-support), [AMD’s estimate, pcgameshardware.de](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/)); Meltdown and Spectre ([the discarded work, projectzero.google](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html), [the cost in speed, fortune.com](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware)); Servers and PCs follow phones ([Graviton, aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2018/11/introducing-amazon-ec2-a1-instances), [Alder Lake, intc.com](https://www.intc.com/news-events/press-releases/detail/1506/intel-unveils-12th-gen-intel-core-launches-worlds-best), [the vectors, agner.org](https://www.agner.org/forum/viewtopic.php?f=1&t=79)); AMD EPYC 9006 ([256 cores, storagereview.com](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu), [203 billion, wccftech.com](https://wccftech.com/amd-epyc-venice-cpus-256-zen-6-cores-203b-transistors-over-5-ghz-stomp-nvidia-vera/), [shipping, hwbusters.com](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/), [parallel programs, spectrum.ieee.org](https://spectrum.ieee.org/the-trouble-with-multicore)).

## Each fix came with a bill

The table picks seven limits out of that history. Read each row from left to right: a limit, the fix for it, and the bill that came with the fix. Some bills became a later limit. The 64 KB that the 8080 reached in 1974, for example, is the limit in the row below it. Some rows rest on what a maker says about its own chip: the custom chips, the 40 pins, the memory sizes and the transistor count on Intel, the extra silicon on AMD.

| The limit | The fix | The bill |
| --- | --- | --- |
| Every product needs its own custom chips | One general chip, run by a program (1971) | Work moves into software (our reading) |
| Too few pins to reach memory easily | A 40-pin package and 64 KB of reach (1974) | 64 KB is soon too small |
| 64 KB is too small | 1 MB seen through 64 KB windows (1978) | Programs must manage the windows (our guess) |
| Signals lose time crossing between chips (our reading) | Cache and floating point move on chip (1989) | Over four times the transistors |
| The processor waits at branches and behind slow instructions | Guess branches (1993), then run out of order (1995) | A security hole made public in 2018 |
| Faster clocks make too much heat | More cores instead (2005) | Software must be rewritten to run in parallel |
| Large dies fail more often | Several small dies in one package (2017) | Extra silicon for links and repeated logic |

Sources, row by row: Custom chips ([Intel, on the 4004](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html)); Too few pins ([the 8008’s pins, righto.com](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html), [Intel, on the 40 pins](https://www.intel.com/content/www/us/en/newsroom/news/50-years-ago-the-influential-intel-8080.html), [Intel, on the 64 KB](https://www.intel.com/pressroom/kits/quickreffam.htm)); 64 KB ([Intel, on the 1 MB](https://www.intel.com/pressroom/kits/quickreffam.htm), [the windows, hackaday.com](https://hackaday.com/2026/07/06/he-comes-to-bury-segmented-memory-not-to-praise-it/)); Crossing between chips ([the 486, custompc.com](https://www.custompc.com/retro-tech-the-intel-486), [Intel, on the transistors](https://www.intel.com/pressroom/kits/quickreffam.htm)); Branches and waiting ([lighterra.com](https://www.lighterra.com/papers/modernmicroprocessors/), [the Pentium’s guesses, clemson.edu](https://mark.people.clemson.edu/330/colwell/case_p5.html), [Intel, on the Pentium’s date](https://www.intel.com/pressroom/kits/quickreffam.htm), [out of order in 1995, raspberrypi.com](https://www.raspberrypi.com/news/90s-retro-tech-intel-pentium-pro-custom-pc-230/), [the hole, projectzero.google](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html)); Heat ([spectrum.ieee.org](https://spectrum.ieee.org/the-trouble-with-multicore), [Intel, on two cores in 2005](https://www.intel.com/pressroom/archive/releases/2005/20050526comp.htm)); Large dies ([technav.ieee.org](https://technav.ieee.org/topic/chiplets/), [four dies in 2017, hexus.net](https://hexus.net/tech/news/cpu/107080-amd-epyc-7000-series-cpus-released-take-fight-intel-xeons/?page=2), [AMD’s estimate, pcgameshardware.de](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/)).

## What moved onto the chip

The fix of 1989 moved two parts onto the processor’s own chip. The map below names six parts, and each number opens a short explanation. Look first at the cache and the floating-point unit, the two that the 486 took on board. Then look at the bus and pins, which held the 8008 back.

![Diagram](../interactive/01-inside-chip.json)

This is a simplified map, not a real layout.

Sources: Control logic ([its job, chemeketa.edu](https://computerscience.chemeketa.edu/cs160Reader/ComputerArchitecture/Processor.html), [the AL1 in 1969, computerhistory.org](https://www.computerhistory.org/blog/who-invented-the-microprocessor/), [its missing control logic, spectrum.ieee.org](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors), [Leibson’s view, eejournal.com](https://eejournal.com/article/ray-holt-and-the-cadc-the-worlds-first-military-digital-flight-computer)); Registers ([their job, coastal.edu](https://ww2.coastal.edu/mmurphy2/oer/architecture/cpu/components/), [from 8 to 16, learn.microsoft.com](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/x64-architecture), [AMD64 in 2003, computerworld.com](https://www.computerworld.com/article/1704794/64-bit-cpus.html)); Arithmetic logic unit ([its job, coastal.edu](https://ww2.coastal.edu/mmurphy2/oer/architecture/cpu/components/), [the AL1, spectrum.ieee.org](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors)); Cache ([its job, lighterra.com](https://www.lighterra.com/papers/modernmicroprocessors/), [the 386, righto.com](https://www.righto.com/2023/10/intel-386-die-versions.html), [the 486, custompc.com](https://www.custompc.com/retro-tech-the-intel-486), [its date, intel.com](https://www.intel.com/pressroom/kits/quickreffam.htm)); Floating-point unit ([decimals, chemeketa.edu](https://computerscience.chemeketa.edu/cs160Reader/ComputerArchitecture/Processor.html), [the example 0.1, oracle.com](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html), [the 486, custompc.com](https://www.custompc.com/retro-tech-the-intel-486)); Bus and pins ([what a bus does, chemeketa.edu](https://computerscience.chemeketa.edu/cs160Reader/ComputerArchitecture/Processor.html), [the 8008, righto.com](https://www.righto.com/2016/12/die-photos-and-analysis-of_24.html)).

## Why IBM’s PC used the Intel 8088

IBM showed its PC in August 1981, with a relative of the 8086 inside. The chart follows the reasons given by David Bradley, an IBM engineer, and the writer Steven Leibson. Watch how each answer rules something out, until one family of chips is left. Leibson adds that, in his view, price counted for more than anything else.

![Flow chart](../interactive/01-ibm-choice.json)

Sources: [David Bradley, IBM engineer](https://ardent-tool.com/5150/PC_origins.html), [EEJournal](https://eejournal.com/article/how-the-intel-8088-got-its-bus), [IEEE Spectrum, on the date](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market)

## How guessing ahead became a security hole

The table named a security hole as the bill for guessing branches and running out of order. This chart shows how the guessing led to one. A branch is a point where a program can go one of two ways. Follow the “No” path after the question, and look for what stays behind when the work is thrown away.

![Flow chart](../interactive/01-guessing-ahead.json)

Sources: [Jason Patterson, on branches and guessing](https://www.lighterra.com/papers/modernmicroprocessors/), [Google Project Zero](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html), [meltdownattack.com](https://meltdownattack.com/), [Fortune, on the cost in speed](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware)

## Flash cards

The cards go over the history, the ideas and the words of this lesson. Say your answer before you turn a card. A few words, such as superscalar and SIMD, appear only here.

![Flash cards](../interactive/01-flash-cards.json)

More sources: First on sale, the date ([spectrum.ieee.org](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors)); Pentium 4, the 10 GHz ([internetnews.com](https://www.internetnews.com/it-management/intel-demos-3-5ghz-pentium-4/)); 64 bits, Intel in 2004 ([infoworld.com](https://www.infoworld.com/article/2295244/intel-unwraps-nocona.html)); First microprocessor, the AL1 and Leibson’s view ([spectrum.ieee.org](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors), [eejournal.com](https://eejournal.com/article/ray-holt-and-the-cadc-the-worlds-first-military-digital-flight-computer)); Segment, the 1 MB ([intel.com](https://www.intel.com/pressroom/kits/quickreffam.htm)).

## Check yourself

Six questions cover chips from the 8080 to the chiplets of 2017. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the timeline or the table and find the step it belongs to.

![Quiz](../interactive/01-quiz.json)

Facts looked up 23 and 24 December 2026. Intel’s dates, capacities and transistor counts are Intel’s own claims.
