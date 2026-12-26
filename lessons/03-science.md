# The science inside a chip

A chip is a very large number of switches. Smaller switches were once both faster and cheaper to run. That ended in the 2000s: a transistor does not turn off sharply enough for its voltage to go on falling. This lesson opens one switch, then follows what engineers did about it.

## One switch, cut open

The switch is a transistor. Its full name is metal-oxide-semiconductor field-effect transistor, or MOSFET. The drawing shows one from the side while it is on, and each number opens a short explanation. Start with the gate and go down through the oxide to the channel. Then look at the deeper silicon, where later trouble begins.

![Diagram](../interactive/03-inside-transistor.json)

This is a simplified drawing, and nothing in it is to scale. The letters n and p name two kinds of silicon: one has mobile electrons to carry current, the other has holes, which are gaps that act like positive charges.

Sources: How it switches ([ocw.mit.edu](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/), [truenano.com](https://truenano.com/PSD20/chapter7/ch7_1.htm)); n and p ([doping, truenano.com](https://truenano.com/PSD20/chapter2/ch2_6.htm), [holes, truenano.com](https://truenano.com/PSD20/chapter2/ch2_3.htm)); Oxide, the thickness ([spectrum.ieee.org](https://spectrum.ieee.org/semiconductors/design/the-highk-solution)); Drain ([iue.tuwien.ac.at](https://iue.tuwien.ac.at/phd/gehring/node14.html)); Junction ([the zone, truenano.com](https://truenano.com/PSD20/chapter4/ch4_2.htm), [the current, truenano.com](https://truenano.com/PSD20/chapter4/ch4_4.htm)); Deeper silicon ([spectrum.ieee.org](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)).

## Sixty years in fourteen steps

Now the history. Two laws run through it: Moore’s, about cost, and Dennard’s, about physics. Watch what happens to the second one in the 2000s. After that, look at how the gate reaches around more and more of the silicon.

![Timeline](../interactive/03-history.json)

More sources: CMOS, one network on ([ocw.mit.edu](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/)); Moore’s Law, the cheapest number ([computerhistory.org](https://www.computerhistory.org/siliconengine/moores-law-predicts-the-future-of-integrated-circuits/)); Rules for shrinking, the power ([rambus.com](https://www.rambus.com/?p=1816), [research.ibm.com](https://research.ibm.com/blog/bob-dennard-in-memoriam)); Moore slows the pace, 2023 ([ourworldindata.org](https://ourworldindata.org/moores-law)); Names stop being measurements, the steps of a process ([asml.com](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps)); The old bargain ends, the dates ([eejournal.com](https://eejournal.com/article/ibm-research-fellow-robert-h-dennard-1932-2024-inventor-of-the-dram-formulated-mos-scaling-law), [ibm.com](https://www.ibm.com/history/bob-dennard), [rambus.com](https://www.rambus.com/?p=1816)); The fin ([on sale in 2012, intc.com](https://www.intc.com/news-events/press-releases/detail/577/3rd-generation-intel-core-processors-bring-exciting), [its sides, spectrum.ieee.org](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)); Nanosheets in production ([the sheets, spectrum.ieee.org](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law), [18A, intel.com](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1)).

## Why the old bargain failed

The timeline showed when Dennard’s rule ended, and that sources disagree about it. This chart gives the reason. Follow “Yes” first: it leads back to the start, and the transistor can shrink again. Then follow “No”, where the steps show how a switch that does not turn off sharply ends in heat.

![Flow chart](../interactive/03-old-bargain.json)

Sources: The rule ([computerhistory.org](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/), [rambus.com](https://www.rambus.com/?p=1816), [research.ibm.com](https://research.ibm.com/blog/bob-dennard-in-memoriam)); The floor ([ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1811.09146), [iue.tuwien.ac.at](https://iue.tuwien.ac.at/phd/stockinger/node13.html)); A lower threshold ([ocw.mit.edu](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/)); The end, and heat ([spectrum.ieee.org](https://spectrum.ieee.org/hot-chips), [ibm.com](https://www.ibm.com/history/bob-dennard)).

## New materials, then new shapes

The last step of that chart is where this one starts. Each fix eased one problem, and then the next one had to be faced. In the pictures of this chart, yellow is the gate, purple is silicon, the pale layer is the insulator, and pink marks where current escapes. In the first drawing, yellow is the source and drain, and pink is the channel.

![Flow chart](../interactive/03-new-shapes.json)

Sources: The insulator and its film ([spectrum.ieee.org](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), [intel.com](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm)); Polysilicon ([computerhistory.org](https://www.computerhistory.org/siliconengine/silicon-gate-technology-developed-for-ics/)); The shapes ([spectrum.ieee.org](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)).

## Three ways to hold a bit

A chip must also remember. Static RAM (SRAM), dynamic RAM (DRAM) and flash each store a bit in their own way, and each pays for it somewhere else. Read a column from top to bottom to see the trade. By one MIT course’s account, no single kind is enough, so a computer has to mix several.

| | SRAM | DRAM | Flash |
| --- | --- | --- | --- |
| Where the bit is | [Two inverters in a loop](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [Charge on a capacitor](https://ar5iv.labs.arxiv.org/html/1807.05102) | [Charge that shifts a transistor’s threshold](https://ar5iv.labs.arxiv.org/html/1711.11427) |
| Size of a cell | [Six transistors](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [About a twentieth of the SRAM area](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | Not compared here |
| Time to read | [A few nanoseconds at most](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [Tens of nanoseconds](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [NOR type: like DRAM. NAND type: about 10 µs](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) |
| Main weakness | Area | [The charge leaks away](https://ar5iv.labs.arxiv.org/html/1807.05102) | [Slow writes, and wear](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) |

The times are typical values from that course, taught in 2017, and not limits.

## Flash cards

The cards go over the ideas, the limits and the words of this lesson. Say your answer before you turn a card. A few, such as metastability and band gap, appear only here.

![Flash cards](../interactive/03-flash-cards.json)

More sources: Doping, the two atoms ([ocw.mit.edu](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/)); The gate, the oxide ([truenano.com](https://truenano.com/PSD20/chapter7/ch7_1.htm)); Moore and Dennard, the shrinking ([computerhistory.org](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/), [research.ibm.com](https://research.ibm.com/blog/bob-dennard-in-memoriam)); SRAM cell, N2 ([marklapedus.substack.com](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs), [spectrum.ieee.org](https://spectrum.ieee.org/sram-intel-tsmc)); Subthreshold swing, the floor ([ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1811.09146)); CFET, the date ([spectrum.ieee.org](https://spectrum.ieee.org/cfet-ibm-plan)).

## Check yourself

Eight questions go from one switch to the newest processes. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part it belongs to.

![Quiz](../interactive/03-quiz.json)

More sources: Dennard’s rule, why it failed ([spectrum.ieee.org](https://spectrum.ieee.org/hot-chips)); High-k film, the control ([spectrum.ieee.org](https://spectrum.ieee.org/semiconductors/design/the-highk-solution)); Memory, the other two ([DRAM, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1807.05102), [flash, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1711.11427)); Smaller transistors ([ocw.mit.edu](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/)).

Facts looked up 23 December 2026. What TSMC and Intel say about their own processes is their own claim.
