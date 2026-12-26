# How chips are made

A chip is often the work of several companies. The factory builds it up from a short list of operations, repeated again and again. This lesson follows the work from sand to the tested part, then looks at what can hold microcontrollers on older processes. Here, a process means a factory’s way of making chips.

## Who does which part

Some companies do everything themselves, and others share the work. The table names five roles. They overlap: suppliers of analog chips, for example, use outside foundries as well as their own lines.

| Kind of company | Its role |
| --- | --- |
| Integrated device maker (IDM) | Takes its own chips all the way from design to sale |
| Fabless company | Designs chips and hires others to make them |
| Foundry | Makes chips that other companies designed |
| Pure-play foundry | Has no chips of its own to sell |
| Outsourced assembly and test company (OSAT) | Packages and tests chips under contract |

Source: [US Congressional Research Service, 2023, everycrsreport.com](https://www.everycrsreport.com/reports/R47508.html)

## Making a chip, step by step

Read the line in order, but do not read it as ten separate events. Steps 3, 4 and 7 have no single place in time, because they recur throughout steps 5 and 6. The names of sizes need care too: “28 nm” or “7 nm” [names a process, not a size](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).

![Timeline](../interactive/06-order-of-work.json)

More sources: Step 1 ([what a foundry is, everycrsreport.com](https://www.everycrsreport.com/reports/R47508.html), [the foundry’s files, semiengineering.com](https://semiengineering.com/a-guide-to-advanced-process-design-kits), [from layout to mask, patents.google.com](https://patents.google.com/patent/US7571421)); Step 2 ([cleaning the silicon, mks.com](https://www.mks.com/n/silicon-wafer-production), [the width, everycrsreport.com](https://www.everycrsreport.com/reports/R47508.html)); Step 3 ([implanting, mks.com](https://www.mks.com/n/ion-implantation)); Step 4 ([the water, asml.com](https://www.asml.com/en/news/stories/2023/how-immersion-lithography-saved-moores-law), [one line into two, semiengineering.com](https://semiengineering.com/self-aligned-double-patterning-part-deux/), [the 13 nm, asml.com](https://www.asml.com/en/products/euv-lithography-systems), [the 15 to 16 nm, imec-int.com](https://imec-int.com/en/imec-magazine/imec-magazine-june-2019/euv-lithography-weighing-the-options-for-future-logic-and-memory-applications)); Step 5 ([what a gate does, truenano.com](https://truenano.com/PSD20/chapter7/ch7_1.htm), [why the gate comes late, spectrum.ieee.org](https://spectrum.ieee.org/semiconductors/design/the-highk-solution)); Step 6 ([tungsten contacts, semiengineering.com](https://semiengineering.com/dealing-with-resistance-in-chips/), [copper wiring, iue.tuwien.ac.at](https://www.iue.tuwien.ac.at/phd/orio/node10.html), [1997, imec-int.com](https://www.imec-int.com/en/articles/semi-damascene-metallization-inflection-point-back-end-line-processing)); Step 7 ([yield, technav.ieee.org](https://technav.ieee.org/topic/integrated-circuit-yield/)); Step 8 ([cutting, semiengineering.com](https://semiengineering.com/plasma-dicing-101-the-basics/), [testing again, semiengineering.com](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening)); Step 9 ([flip chip, technav.ieee.org](https://technav.ieee.org/topic/semiconductor-device-packaging/), [side by side, semiengineering.com](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins), [memory stacks, semiengineering.com](https://semiengineering.com/hbm4-sticks-with-microbumps-postponing-hybrid-bonding/)); Step 10 ([final test, averroes.ai](https://averroes.ai/blog/wafer-probe-test), [the price of burn-in, semiengineering.com](https://semiengineering.com/using-analytics-to-reduce-burn-in), [qualification at Texas Instruments, ti.com](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html)).

## The loop inside steps 5 and 6

This chart opens step 3. Follow it once from top to bottom, then look at its two ways back. The short one prints a badly placed pattern again. The long one starts the next layer. The round is simplified, because transistors and wiring use the operations in different ways.

![Flow chart](../interactive/06-layer-loop.json)

Sources: [Films, mks.com](https://www.mks.com/n/thin-film-deposition-overview); Printing ([the resist and the count of layers, asml.com](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps), [projecting and developing, newport.com](https://www.newport.com/n/photolithography-overview)); [Lining up, semiengineering.com](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/); [Etching, mks.com](https://www.mks.com/n/etch-overview); Implanting ([the ions, mks.com](https://www.mks.com/n/ion-implantation), [what doping does, truenano.com](https://truenano.com/PSD20/chapter2/ch2_6.htm), [the heat, mks.com](https://www.mks.com/n/thermal-annealing)); [Polishing, technav.ieee.org](https://technav.ieee.org/topic/planarization/); [Cleaning, mks.com](https://www.mks.com/c/wafer-and-chamber-cleaning).

## Test, cut and sort

Step 8 decides which dies are worth a package. The chart follows one die through it and on to the last tests. Watch how often it can drop out before anyone pays to package it. The account of the wafer tests comes from Averroes, which sells inspection software to chip factories.

![Flow chart](../interactive/06-test-cut-sort.json)

Sources: [The wafer tests and final test, averroes.ai](https://averroes.ai/blog/wafer-probe-test); [Cutting, by KLA’s account, semiengineering.com](https://semiengineering.com/plasma-dicing-101-the-basics/); [Testing again after cutting, semiengineering.com](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening); [Amy Leong, on full tests, semiengineering.com](https://semiengineering.com/wafer-test-challenges-for-chiplets/); [Burn-in, technav.ieee.org](https://technav.ieee.org/topic/burn-in/); [System-level test, semiengineering.com](https://semiengineering.com/software-driven-and-system-level-tests-drive-chip-quality/).

## A packaged chip, cut open

Now look at the result. This is a flip chip, so everything is upside down: the silicon is on top, and the wiring that was built above the transistors hangs below them. Start with the transistors and go down to the substrate. That way you pass the parts roughly in the order in which steps 5, 6 and 9 make or join them.

![Diagram](../interactive/06-inside-package.json)

This is a simplified drawing, and nothing in it is to scale. The wires are dark here, and yellow marks the transistors, not copper as in the picture of step 6.

Sources: Silicon ([wire bonds, semiengineering.com](https://semiengineering.com/the-next-advanced-packages), [face down, technav.ieee.org](https://technav.ieee.org/topic/semiconductor-device-packaging/)); [Transistors, patents.google.com](https://patents.google.com/patent/US11862638B2/en); Contacts ([where they land, imec-int.com](https://www.imec-int.com/en/articles/view-logic-technology-roadmap), [tungsten and cobalt, semiengineering.com](https://semiengineering.com/dealing-with-resistance-in-chips/)); Wiring and vias ([the layers, imec-int.com](https://www.imec-int.com/en/articles/view-logic-technology-roadmap), [filled together, iue.tuwien.ac.at](https://www.iue.tuwien.ac.at/phd/orio/node10.html)); Bumps, underfill and substrate ([joints and stress, technav.ieee.org](https://technav.ieee.org/topic/flip-chip-solder-joints/), [the pitch, semiengineering.com](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins)).

## What can hold microcontrollers on older processes

Microcontrollers go through the same steps. But flash memory and analog circuits on the chip can hold them on older processes. Each row gives one reason and the person who stated it.

| What holds them back | The point | Who says so |
| --- | --- | --- |
| Flash needs extra masks | [8 to 13 more at 40 nm, and 9 to 18 more at 28 nm](https://semiengineering.com/embedded-flash-scaling-limits) | Sam Geha of Cypress, 2018 |
| Flash has not followed to newer processes | [Flash built into logic chips had come to a halt at 28 nm](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/) | Journalist Bryon Moyer, July 2026 |
| Analog blocks gain less | [They do not get smaller as logic does](https://semiengineering.com/wrestling-with-analog-at-3nm) | Sathishkumar Balasubramanian of the design-tool company Siemens EDA, 2021 |

A guess: a chip that is largely flash and analog would pay for the masks of a new process and get little back. Two newer memories, magnetic RAM (MRAM) and resistive RAM (RRAM), [ask less extra work of the factory](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/). Flash [keeps its data with the power off](https://ar5iv.labs.arxiv.org/html/1711.11427), and on newer processes Moyer expects these two [to take the place of flash built into logic chips](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).

## Flash cards

The cards go over the ideas and the words of this lesson. Say your answer before you turn a card. A few things, such as epitaxy, power from the back and what a factory costs, appear only here.

![Flash cards](../interactive/06-flash-cards.json)

More sources: Masks, chrome on glass ([semiengineering.com](https://semiengineering.com/next-gen-mask-writer-race-begins)); Chance in EUV printing, the gaps ([imec-int.com](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography)); Hybrid bond ([copper pads, semiengineering.com](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins), [no solder, technav.ieee.org](https://technav.ieee.org/topic/3d-integration/)); Interposer ([side by side, semiengineering.com](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins), [chiplets, technav.ieee.org](https://technav.ieee.org/topic/chiplets/)).

## Check yourself

Eight questions run from printing to packaging, with one on microcontrollers. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it comes from.

![Quiz](../interactive/06-quiz.json)

Facts looked up December 23 and 24, 2026. What companies such as ASML, Intel and KLA say about their own machines and methods is their own claim.
