# How a processor is designed

A processor starts as a list of limits. The team chooses an instruction set, tries out designs on models and writes the best one as code. Then it tries to prove that code wrong, which can take more people than writing it.

## The order of the work

This timeline shows steps, not dates. The numbers give the order, not the time that each step takes. The work does not run strictly one way, because a late step can send it back to an early one. Steps 7 and 10 each show such a way back.

![Timeline](../interactive/04-order-of-work.json)

More sources: Step 1 ([AMD’s aim, ir.amd.com](https://ir.amd.com/news-events/press-releases/detail/709/amd-demonstrates-breakthrough-performance-of-next-generation-zen-processor-core), [power as a limit, networkworld.com](https://www.networkworld.com/article/954598/inside-amds-development-of-the-zen-cpu.html), [silicon as a limit, intel.com](https://www.intel.com/content/www/us/en/newsroom/news/turning-power-into-intelligence-12th-gen-chips.html), [the date as a limit, blogs.sw.siemens.com](https://blogs.sw.siemens.com/verificationhorizons/2025/09/03/why-first-silicon-success-is-getting-harder-for-system-companies)); Step 2, the licenses ([developer.arm.com](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors)); Step 6, the limits ([openlane2.readthedocs.io](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html)); Step 7, BOOM ([open source, boom-core.org](https://boom-core.org/), [second version, www2.eecs.berkeley.edu](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html)); Step 7, the layout ([the clock, openroad-flow-scripts.readthedocs.io](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html), [the wires, openlane2.readthedocs.io](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html), [metal layers, imec-int.com](https://www.imec-int.com/en/articles/view-logic-technology-roadmap), [wiring above the transistors, semiengineering.com](https://semiengineering.com/dealing-with-resistance-in-chips/)); Step 8, the foundry ([everycrsreport.com](https://www.everycrsreport.com/reports/R47508.html)); Step 9, the mask ([semiengineering.com](https://semiengineering.com/next-gen-mask-writer-race-begins)); Step 10 ([the survey, blogs.sw.siemens.com](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/), [respin, a Microchip patent, patents.google.com](https://patents.google.com/patent/US10735004B1/en)); Step 11 ([stepping, intel.com](https://www.intel.com/content/www/us/en/support/articles/000057218/processors.html), [wiring repairs, blogs.sw.siemens.com](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/)).

## Three ways to get a core

Step 2 is a choice with a price. Read each row from left to right: the choice, what the team gets, and what it gives up or takes on. The first two rows follow Arm’s own description from 2015, and the last row uses RISC-V, an open instruction set.

| The choice | What the team gets | What it gives up or takes on |
| --- | --- | --- |
| License a finished core | A ready design with settings to choose | The internal design stays as supplied |
| License the instruction set | A core entirely of the team’s own | More engineering cost, tests set by Arm, and instructions that stay as Arm defines them |
| Build on an open instruction set | A required base, optional extensions, and code space reserved for private instructions | A guess: the team must support its private instructions in software itself |

Sources: [Arm, on both licenses](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors), [RISC-V, on the base and extensions](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html), [RISC-V, on private instructions](https://docs.riscv.org/reference/isa/v20250508/unpriv/extending.html)

## A core and its caches

An instruction set such as RISC-V leaves the internal design open wherever it can. The map below shows one kind of core, in which a later instruction can overtake one that is waiting. Each number opens a short explanation. Follow the top row from left to right first. Then look at the lower frame, where the wait grows from cache level 1 to main memory.

![Diagram](../interactive/04-inside-core.json)

Sources: Instruction set ([docs.riscv.org](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html)); Steps of the core ([docs.boom-core.org, pipeline](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html), [branch prediction](https://docs.boom-core.org/en/latest/sections/branch-prediction/index.html), [rename](https://docs.boom-core.org/en/latest/sections/rename-stage.html), [issue](https://docs.boom-core.org/en/latest/sections/issue-units.html), [reorder buffer](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html)); BOOM ([open source, boom-core.org](https://boom-core.org/), [overtaking, www2.eecs.berkeley.edu](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html)); Zen 5 ([chipsandcheese.com](https://chipsandcheese.com/p/running-gaming-workloads-through)); Address translation ([cs.cornell.edu](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/vm.html), [Ariane, ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/1904.05442)); Caches, registers and memory ([cs.cornell.edu](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html)); Zen 4 ([lighterra.com](https://www.lighterra.com/papers/modernmicroprocessors/)); Xeon 6 ([chipsandcheese.com](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory)).

This is a simplified map, not a real layout. The core follows BOOM, an open-source RISC-V design, and other cores differ in detail. The map does not show where a real chip puts each cache. Not every link inside the core is drawn.

## One instruction, from fetch to completion

Now follow one instruction through that core. The chart describes BOOM. Watch the two places where an instruction may have to wait: once for its inputs, and once for its turn to become final. The chart leaves out what happens after a wrong branch guess, or after a load that read memory too early.

![Flow chart](../interactive/04-one-instruction.json)

Sources: [BOOM, the pipeline](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html), [branch prediction](https://docs.boom-core.org/en/latest/sections/branch-prediction/index.html), [the rename stage](https://docs.boom-core.org/en/latest/sections/rename-stage.html), [the issue units](https://docs.boom-core.org/en/latest/sections/issue-units.html), [the reorder buffer](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html), [loads and stores](https://docs.boom-core.org/en/latest/sections/load-store-unit.html), [overtaking, a 2017 Berkeley report](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html)

## What a wait costs

An instruction may be waiting for data. Reaching a register takes about one clock cycle, and fetching from main memory takes several hundred. Caches are there to hide that gap. The bars show one processor only, AMD’s Zen 4, with the figures that writer Jason Patterson lists.

![Three bars for the cache levels of AMD’s Zen 4: about 4, 14 and 49 clock cycles](../visuals/04-lesson-cache-cycles.svg)

Sources: [Cornell, on registers and memory](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html), [Jason Patterson, on Zen 4](https://www.lighterra.com/papers/modernmicroprocessors/)

## Three ways to check the design

Back to the order of the work, at step 5. Three methods share the job of checking the RTL code. Read each row to the end, because every method has a weakness beside its strength.

| Method | Strength | Weakness |
| --- | --- | --- |
| Simulation, which runs the RTL as a program | Can run a whole processor design | Cannot try every case |
| Formal proof, which uses math in place of test cases | Leaves no case out, within what it is asked to prove | Large designs can have too many states to handle |
| Emulation, which runs the RTL on special hardware | Over 7,000 times the speed of simulation in 2024 tests by the company Zero ASIC, on programmable chips (FPGAs); can run an operating system | Slow to set up: perhaps hours or days for a big chip |

Sources: Simulation ([whole design, arxiv.org](https://arxiv.org/html/2508.02236), [its limit, mdpi.com](https://www.mdpi.com/2079-9292/7/6/81)); Formal proof ([mdpi.com](https://www.mdpi.com/2079-9292/7/6/81)); Emulation ([speed, a paper by Zero ASIC’s engineers, arxiv.org](https://arxiv.org/html/2407.20537), [operating system and set-up, arxiv.org](https://arxiv.org/html/2604.15073v1))

## Test, fix and test again

This chart puts steps 4 to 9 together and adds some of the ways back. Look for the arrows that return to an earlier box. Two short loops add more checks or repair the timing, and the long ones lead back to the code. The third box uses the word coverage. One kind is worked out from the code, and the other counts cases that engineers have written down.

![Flow chart](../interactive/04-test-and-fix.json)

Sources: [a 2018 survey, on simulation and formal proof](https://www.mdpi.com/2079-9292/7/6/81), [a 2026 paper, on emulation](https://arxiv.org/html/2604.15073v1), [Semiconductor Engineering, on when to stop](https://semiengineering.com/when-is-verification-done-2), [OpenTitan, on coverage](https://opentitan.org/book/doc/contributing/dv/methodology/index.html), [Dartmouth, on RTL](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html), [OpenLane, on timing](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html), [OpenLane, on synthesis and sign-off](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html), [OpenROAD, on placing the cells](https://openroad.readthedocs.io/en/latest/main/README.html), [OpenLane, on the wires and on lost voltage](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html), [OpenLane, on heat and a low supply](https://openlane2.readthedocs.io/en/latest/usage/timing_corners.html), [Berkeley, on BOOM’s second version](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html), [Congressional Research Service, on the foundry](https://www.everycrsreport.com/reports/R47508.html), [SemiAnalysis, on tape-out](https://newsletter.semianalysis.com/p/the-eda-primer-from-rtl-to-silicon), [Semiconductor Engineering, on masks](https://semiengineering.com/next-gen-mask-writer-race-begins)

## Flash cards

The cards go over the work, the core, memory and the words of this lesson. Say your answer before you turn a card. Some subjects, such as coherence, skew and the cost of a design, appear only here.

![Flash cards](../interactive/04-flash-cards.json)

More sources: RISC-V, the rules for memory ([docs.riscv.org](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html)); The cost of a 5 nm chip, IBS’s estimates ([2018, semiengineering.com](https://semiengineering.com/what-will-that-chip-cost), [2022, semiengineering.com](https://semiengineering.com/transistors-reach-tipping-point-at-3nm/)); Three words ([die, averroes.ai](https://averroes.ai/blog/wafer-probe-test), [foundry, everycrsreport.com](https://www.everycrsreport.com/reports/R47508.html), [mask, semiengineering.com](https://semiengineering.com/next-gen-mask-writer-race-begins)).

## Check yourself

Seven questions run from the first limits to the first silicon, which means the first samples of the chip. Each has one right answer, and a short reason appears once you have chosen. If a reason surprises you, go back to the part of the lesson that it belongs to.

![Quiz](../interactive/04-quiz.json)

More sources: RISC-V, the rules for memory ([docs.riscv.org](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html)).

Facts looked up December 23 and 24, 2026. Siemens, whose surveys are used here, sells verification tools.
