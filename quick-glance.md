# Quick glance: microprocessors and microcontrollers

Each block sums up one detailed section.

![Overview: history, design and companies per chip kind; shared science and making; quantum chips](visuals/00-overview.svg)

## 1. How the microprocessor evolved

- **Before:** ENIAC ([1946](https://penntoday.upenn.edu/news/worlds-first-general-purpose-computer-turns-75)) used [some 18,000 vacuum tubes](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78). Later, a small computer's processor [filled a circuit board](https://www.righto.com/2015/05/the-texas-instruments-tmx-1795-first.html).
- **One chip:** Denser manufacturing allowed it. Intel's 4004 was [first on sale](https://www.guinnessworldrecords.com/world-records/first-microprocessor), in [November 1971](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors); overall, "first" [depends on definition](https://www.computerhistory.org/blog/who-invented-the-microprocessor/).
- **1970s to 1990s:** Designers tackled [price](https://spectrum.ieee.org/chip-hall-of-fame-mos-technology-6502-microprocessor), [memory limits](https://www.intel.com/pressroom/kits/quickreffam.htm), then [work per clock tick](https://www.lighterra.com/papers/modernmicroprocessors/).
- **After about 2003:** [Heat slowed clock-speed growth](https://spectrum.ieee.org/the-trouble-with-multicore), so makers added cores (processing units). Only software [rewritten for parallel work](https://spectrum.ieee.org/the-trouble-with-multicore) gained fully.
- **Next:** Large dies (pieces of silicon) [fail more often](https://technav.ieee.org/topic/chiplets/), so makers began splitting chips into several.
- **As of December 2026:** Server chips ship with [up to 288 cores](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/). All four AMD and Intel products [listed](detailed/01-microprocessor-evolution.md#what-is-on-sale-now) use several dies; Apple's M6 uses [one](https://www.cultofmac.com/buying-guides/apple-m6-vs-m5-pro).

[Full section](detailed/01-microprocessor-evolution.md)

## 2. How the microcontroller evolved

- **One chip:** A microcontroller puts processor, memory and input/output on [one chip](https://www.computerhistory.org/revolution/digital-logic/12/284), for [smaller jobs](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
- **First:** Definitions differ. Texas Instruments (TI) announced a calculator chip in [September 1971](http://www.datamath.org/Chips/TMS0100.htm) and the general-purpose TMS1000 in [1974](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/).
- **Program memory:** Early programs were [fixed in the factory](https://archive.org/stream/bitsavers_tiTMS1000TneChipMicrocomputers1975_1257483/TMS_1000_Series_MOS_LSI_One-Chip_Microcomputers_1975_djvu.txt). Erasable [EPROM](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) and quickly rewritten [flash memory](https://www.cpushack.com/Historyofthe8051.html) followed.
- **Long life:** Intel's 8051 ([1980](https://intel.com/content/www/us/en/history/virtual-vault/articles/wrinkles-and-the-mcs-51.html)) survived because many makers sold [mostly compatible versions](https://www.cpushack.com/Historyofthe8051.html), by one history's account.
- **Shared cores:** [Licensed processor designs](https://us.design-reuse.com/news/22351/arm-cortex-m3-mcu-market-convergence.html) such as Arm's Cortex-M3 ([2004](https://us.design-reuse.com/news/8927/arm-cortex-m3-processor-performance-cost-applications.html)) replaced makers' own in many families.
- **Latest:** [Security hardware](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print), [machine-learning blocks](https://www.eenewseurope.com/en/st-rolls-out-ai-microcontroller-family/) and cores for [RISC-V](https://www.gigadevice.com/about/news-and-event/news/gigadevice-unveils-the-gd32v-series-with-risc-v-core), a [royalty-free](https://riscv.org/about/) set of processor instructions.

[Full section](detailed/02-microcontroller-evolution.md)

## 3. The science inside a chip

- **Switch:** In a transistor, a [gate voltage](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/) turns the current through silicon on or off.
- **Leak:** The current [never fully stops](https://iue.tuwien.ac.at/phd/stockinger/node13.html). Cutting it tenfold takes [at least about 60 mV](https://ar5iv.labs.arxiv.org/html/1811.09146) of gate voltage at room temperature.
- **Old bargain:** Smaller transistors were [faster](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/) at [the same power per area](https://research.ibm.com/blog/bob-dennard-in-memoriam), if [voltage and current fell too](https://www.rambus.com/?p=1816). It ended between [about 2003](https://eejournal.com/article/ibm-research-fellow-robert-h-dennard-1932-2024-inventor-of-the-dram-formulated-mos-scaling-law) and [2007](https://www.rambus.com/?p=1816); sources differ.
- **New shapes:** Gates now surround the current's path on [three sides](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law) (FinFET) or [all sides](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law) (nanosheet), to limit leakage.
- **Other limits:** [Thinner wires](https://semiengineering.com/slower-metal-bogs-down-soc-performance) resist current more, and [memory cells](https://semiengineering.com/memory-wall-gets-higher/) have almost stopped shrinking.
- **Names:** Labels such as "3 nm" are [not measurements](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).

[Full section](detailed/03-science.md)

## 4. From idea to working microprocessor

- **Order:** Teams [simulate ideas](https://ar5iv.labs.arxiv.org/html/2011.04567), write the best one [as code](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html), hunt for errors, then turn it [into a layout](https://openroad.readthedocs.io/en/latest/main/README.html).
- **Contract:** An instruction set fixes [what software may expect](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html); [many different chips](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html) can share it.
- **Waiting:** Main memory takes [several hundred cycles](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html). Small, fast [caches](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html) hide that, and out-of-order cores let later instructions [overtake](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
- **Checking:** Some processor projects have [five verification engineers per designer](https://blogs.sw.siemens.com/verificationhorizons/2022/12/12/part-8-the-2022-wilson-research-group-functional-verification-study/), by a 2022 Siemens and Wilson survey.
- **First try:** In the 2026 survey, [5% of custom-chip projects](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/) reported success with first silicon. Siemens's Harry Foster advises [caution with that figure](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).
- **Cost:** Estimates differ widely. Gartner gave [$210 to 680 million](https://semiengineering.com/5nm-vs-3nm/) for a 5 nm design in 2019.

[Full section](detailed/04-microprocessor-architecture.md)

## 5. From idea to working microcontroller

- **Timing:** With ideal memory, Arm says, its Cortex-M4 starts answering an interrupt (an urgent request) in [12 cycles](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/beginner-guide-on-interrupt-latency-and-interrupt-latency-of-the-arm-cortex-m-processors).
- **Flash:** This memory can [lag behind the processor](https://www.ti.com/document-viewer/TMS570LC4357-SEP/datasheet/GUID-68060CB7-3214-4F99-B770-79505ED700BE). Remedies: [read wider](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9), [read ahead](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9) or [run from RAM](https://ti.com/document-viewer/MSPM0L1117/datasheet/GUID-AD1831BE-18C3-44F8-AD34-6219C034E9C1).
- **Peripherals:** On some chips, built-in blocks such as timers can trigger each other [without the processor](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html), saving [time and energy](https://arxiv.org/html/2311.09645v2).
- **Sleep:** Deeper sleep [takes longer to leave](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification). One TI chip's maximum standby current at 125 °C is [25 times](https://www.ti.com/document-viewer/MSPM0L1305/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000327702) its typical figure at 25 °C.
- **Wrong choice:** Needing Linux or external memory points to [a microprocessor](https://circuitcellar.com/research-design-hub/the-mpu-vs-mcu-decision/), a Microchip marketer of microprocessors advised in 2019.

[Full section](detailed/05-microcontroller-architecture.md)

## 6. How chips are made

- **Who:** One company often [designs](https://www.everycrsreport.com/reports/R47508.html), a foundry [manufactures](https://www.everycrsreport.com/reports/R47508.html), and a third may [package and test](https://www.everycrsreport.com/reports/R47508.html).
- **Loop:** Add a film, print, etch, implant, polish, clean, measure. Chips go through such steps [hundreds of times](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps).
- **Printing:** [Extreme ultraviolet (EUV) light](https://www.asml.com/en/technology/lithography-principles/light-and-lasers) spares fine layers [a long chain](https://technav.ieee.org/topic/extreme-ultraviolet-lithography/) of older printing steps.
- **Time:** An average chip order takes [over four months](https://www.everycrsreport.com/reports/R47508.html), US congressional researchers wrote in 2023.
- **Finish:** Dies are [tested](https://averroes.ai/blog/wafer-probe-test), [cut out](https://semiengineering.com/plasma-dicing-101-the-basics/), packaged and [tested again](https://averroes.ai/blog/wafer-probe-test); several can [share one package](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins).
- **Microcontrollers:** Built-in flash can hold them on older processes; it [had halted at 28 nm](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/), by a July 2026 report.

[Full section](detailed/06-manufacturing.md)

## 7. Microprocessor companies as of December 2026

- **x86 servers:** AMD says its first EPYC 9006 models became [generally available](https://ir.amd.com/news-events/press-releases/detail/1305/amd-showcases-6th-gen-amd-epyc-processors-to-lead-next-era-of-ai-and-enterprise-computing) on November 10; Intel's Xeon 6+ was [shipping on June 1](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/).
- **Arm-based:** Designers include [Apple](https://macrumors.com/2023/09/06/apple-inks-new-deal-arm-chip-designer), [Amazon](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available) and [Nvidia](https://itbrief.com.au/story/nvidia-begins-shipping-vera-cpu-for-ai-data-centres). Arm says it has orders for [its own processor](https://newsroom.arm.com/news/arm-agi-cpu-launch), but commercial deliveries were [still ahead](https://newsroom.arm.com/news/arm-q2-fye27-results) on November 4.
- **RISC-V:** SiFive says it [raised $400 million](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions); Condor Computing, set up for data-center cores, [was closed](https://www.jonpeddie.com/news/condor-flies-no-more/).
- **Factories:** [TSMC](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/) (N2) and [Intel](https://www.intc.com/news-events/press-releases/detail/1759/intel-reports-fourth-quarter-and-full-year-2025-financial-results) (18A) each report volume production. TrendForce puts TSMC at [74%](https://www.trendforce.com/presscenter/news/20261210-13349.html) of third-quarter foundry revenue.
- **Narrow points:** Only [ASML](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na) sells EUV printing machines, and only [Zeiss](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/) supplies their mirrors.

[Full section](detailed/07-microprocessor-companies.md)

## 8. Microcontroller companies as of December 2026

- **Market:** Infineon led 2025 sales with [23.2%](https://heise.de/-11247952), Omdia estimates. With NXP, Renesas, STMicroelectronics (ST) and Microchip it held [around 80%](https://heise.de/-11247952).
- **Cores:** The newest general-purpose parts found from ST and NXP [use Arm](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications). Infineon [announced RISC-V car chips](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/), with samples [planned by mid-2027](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
- **Factories:** Across all its products, TI made [most of its wafers](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) in 2025; [Nordic](https://www.nordicsemi.com/About-us/Quality-Management), [Espressif](https://csa-iot.org/member/espressif-systems) and [Silicon Labs](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm) make none.
- **Supply:** In August the distributor Avnet Silica reported waits of [26 weeks or more](https://instrumentation.co.uk/avnet-silica-trendliner-report/) for [all microcontroller classes](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes); a given chip can differ. [Price rises](https://www.trendforce.com/news/2026/06/23/news-stmicroelectronics-reportedly-set-for-second-mcu-price-hike-this-year-effective-june-28/) were reported too.
- **Deals:** TI's purchase of Silicon Labs, for [about $7.5 billion](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm), is not complete. Analog Devices [bought Alif](https://www.sec.gov/Archives/edgar/data/0000006281/000000628126000089/adi-20261031.htm) in November.

[Full section](detailed/08-microcontroller-companies.md)

## 9. Quantum chips as of December 2026

- **Qubit:** It carries [one weight for 0 and one for 1](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/). Reading it gives [a single 0 or 1](https://www.nist.gov/quantum-information-science/quantum-computing-explained).
- **Use:** Gains are expected for a few problems, such as [factoring](https://ar5iv.labs.arxiv.org/html/1511.04206), not for computing in general.
- **Errors:** These are the main obstacle. In 2025 Google reported storing one protected (logical) qubit in [101 physical ones](https://ar5iv.labs.arxiv.org/html/2408.13687).
- **Claims:** Several claims of beating ordinary computers were later [matched](https://arxiv.org/html/2406.18889v1) or [challenged](https://arxiv.org/html/2612.25068), most recently in December 2026.
- **Proof:** [No independently confirmed case](detailed/09-quantum-chips.md#which-performance-claims-stand) was found of useful work only a quantum computer could do.
- **Future:** NIST, the US standards institute, sees [ordinary computers staying](https://www.nist.gov/quantum-information-science/quantum-computing-explained), perhaps [alongside quantum ones](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

[Full section](detailed/09-quantum-chips.md)

## Fifty-five years in one table

| Year | What happened | Why it mattered |
| --- | --- | --- |
| 1971 | Intel's [4004](https://www.computerhistory.org/siliconengine/microprocessor-integrates-cpu-function-onto-a-single-chip/) goes [on general sale](https://spectrum.ieee.org/the-surprising-story-of-the-first-microprocessors) | [Software can adapt](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/the-intel-4004.html) one mass-made part, says Intel |
| 1974 | TI announces the [TMS1000](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/) microcontroller | [Toys can have one](https://www.computerhistory.org/siliconengine/general-purpose-microcontroller-family-is-announced/), at [$2 or $3](https://eejournal.com/article/a-history-of-early-microcontrollers-part-2-the-texas-instruments-tms1000) in volume |
| 1981 | IBM [shows the PC](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market) | IBM lacks [exclusive rights](https://spectrum.ieee.org/how-the-ibm-pc-won-then-lost-the-personal-computer-market), so rivals can sell compatibles |
| 1985 | Acorn's [ARM1](https://www.righto.com/2015/12/reverse-engineering-arm1-ancestor-of.html) uses some 25,000 transistors | The company [Arm](https://newsroom.arm.com/blog/arm-official-history) grows from it |
| 2004 | Intel's Pentium 4 [stops at 3.8 GHz](https://www.computerworld.com/article/1711338/intel-reaches-pentium-4-speed-limit-at-3-8-ghz.html) | [Heat](https://spectrum.ieee.org/the-trouble-with-multicore) turns makers toward more cores |
| 2010 | [RISC-V](https://riscv.org/about/) begins at Berkeley | [Anyone may build](https://riscv.org/about/) a core without a license fee |
| 2011 | Intel [announces its FinFET transistors](https://www.intc.com/news-events/press-releases/detail/655/intel-reinvents-transistors-using-new-3-d-structure) | Gates on [three sides](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law) regain control over current |
| 2017 | AMD's first Epyc joins [four dies](https://hexus.net/tech/news/cpu/107080-amd-epyc-7000-series-cpus-released-take-fight-intel-xeons/?page=2) | AMD estimates [41% lower cost](https://www.pcgameshardware.de/AMD-Zen-Architektur-261795/News/Ryzen-Threadripper-Epyc-Multi-Die-Kosten-1250731/) than one large die |
| 2018 | Researchers reveal [Meltdown and Spectre](https://meltdownattack.com/) | Discarded work [can leak secrets](https://projectzero.google/2018/01/reading-privileged-memory-with-side.html), and [fixes cost speed](https://fortune.com/2018/03/15/intel-chips-spectre-meltdown-hardware) |
| 2022 | WCH's 32-bit CH32V003 [is reported](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc) | Reported price: [under 10 cents](https://riscv.org/ecosystem-news/2022/10/10-cents-ch32v003-risc-v-mcu-offers-2kb-sram-16kb-flash-in-sop8-to-qfn20-packages-jean-luc-aufranc) in quantity |
| 2025 | TSMC says [N2](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm) enters volume production | Its [nanosheet gates](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law) surround the current's path |
| 2026 | Preprints [challenge](https://arxiv.org/html/2612.25068) Google's quantum speed claim, Quantum Echoes | Ordinary computers reportedly [simulate its 65-qubit case](https://arxiv.org/abs/2612.17283) |
