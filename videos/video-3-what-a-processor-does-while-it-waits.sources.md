# Sources of the video "What does a processor do while it waits?"

Each fact comes from the checked daily read with the same number, and there from the source named here.

| Part | Starts at | Fact | Source |
| --- | --- | --- | --- |
| 1 | 0:00 | Main memory is several hundred cycles away, a register about one | [Cornell course, 2026](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html) |
| 2 | 0:17 | What a cache is, and why it works | [Cornell course, 2026](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html) |
| 2 | 0:17 | About 4, 14 and 49 cycles on Zen 4, as Jason Patterson lists them | [Lighterra](https://www.lighterra.com/papers/modernmicroprocessors/) |
| 2 | 0:17 | Main memory would be far off the picture | Worked out: 49 cycles fill more than half of the drawing's width, so several hundred run far past its edge. |
| 3, 8 | 0:38 | A waiting instruction does not hold up later ones whose data is there | [Berkeley report, 2017](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html) |
| 3, 4 | 0:38 | Results become final in program order, kept by the reorder buffer | [BOOM documentation](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html) |
| 4 | 0:56 | The open design is BOOM, and other cores differ | [BOOM](https://boom-core.org/) |
| 4 | 0:56 | 448 entries in Zen 5, often full in the three games that Chester Lam tested | [Chips and Cheese](https://chipsandcheese.com/p/running-gaming-workloads-through) |
| 5 | 1:14 | Microcontrollers often keep their program in flash | Explanation in the read, without a link |
| 5 | 1:14 | Flash can be slower than the core, which then waits | [TI](https://www.ti.com/document-viewer/TMS570LC4357-SEP/datasheet/GUID-68060CB7-3214-4F99-B770-79505ED700BE) |
| 5 | 1:14 | No wait up to 24 MHz, one up to 48 MHz, two up to 80 MHz, on TI's MSPM0G3507-Q1 | [TI's data sheet](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-XXXXXXXX-SF0T-XXXX-XXXX-000000372734) |
| 5 | 1:14 | Such chips can also hide part of the wait: TI's three chips and ST's STM32F205 | [ST's data sheet](https://www.manualslib.com/manual/1586275/St-Stm32f205.html?page=9), [TI's data sheet](https://ti.com/document-viewer/MSPM0G3505-Q1/datasheet/GUID-B6E3AFA2-7D26-4F4C-87BD-8288C2E3392C) |
| 6 | 1:37 | Waking the core for each small event takes time and energy. Families from at least four makers have a direct link | [arXiv 2311.09645](https://arxiv.org/html/2311.09645v2) |
| 6 | 1:37 | The processor takes no part, shown for Nordic's nRF52840 | [Nordic](https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/ppi.html) |
| 7, 8 | 1:58 | A deeper sleep takes longer to leave | [DigiKey](https://www.digikey.com/en/articles/wakeup-time-as-a-low-power-specification) |
| 7 | 1:58 | The order of the steps, from sleep to shutdown | The modes of TI's MSPM0: [TI](https://ti.com/document-viewer/lit/html/SLAAEO9/GUID-8CC1F699-5749-442D-9F12-DEA01D09CD52) |
| 8 | 2:10 | A cache makes timing uneven | [Linux kernel documentation](https://docs.kernel.org/arch/arm/tcm.html) |

Looked up on December 23 and 24, 2026, and one detail about three TI chips on December 26.

Drawings: made for this topic, the same as in the lessons. Written with AI help. The facts come from notes that AI agents checked against quotations
from their sources. The voice is a computer voice: Kokoro v1.0, voice af_heart, [Apache 2.0](https://huggingface.co/hexgrad/Kokoro-82M).
