# Quantum chips

**In short:** A quantum chip holds qubits. The state of a qubit is a pair of weights, one for 0
and one for 1, and a program steers those weights so that a useful answer becomes likely when
the qubits are read. This helps with a few kinds of problem, not with computing in general. The
main obstacle is error. Error correction has begun to work, but it spends many physical qubits
on each protected one. Several claims of beating ordinary computers have since been matched or
challenged by ordinary computers, most recently in December 2026. For this section, no
independently confirmed case was found of useful work that only a quantum computer could do.

## What a qubit is

A qubit is a system with [two levels](https://ar5iv.labs.arxiv.org/html/1904.06560), named 0
and 1. Three ideas describe how it behaves.

**Superposition.** Each of the two outcomes has a weight, known as
[its amplitude and written as a complex number](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
Square the size of an amplitude and you get
[the chance of reading that outcome](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
Two routes to one outcome can add up or
[cancel, because their amplitudes carry signs](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
Ordinary chances only add up. In a superposition,
[more than one outcome has some weight](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

![Two small sums of bars. On the left, two bars with a plus sign make one bar twice as tall; on the right, a bar with a plus sign and an equal bar with a minus sign make 0.](../visuals/09-lesson-cancel.svg)

*A simplified picture of the weights of a qubit. Source: [Quanta Magazine](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).*

**Measurement.** The popular phrase is that a qubit is
["both 0 and 1 at the same time"](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
It hides what a reading gives. Reading a qubit
[forces it into one state](https://www.nist.gov/quantum-information-science/quantum-computing-explained),
so you get a single 0 or 1 and never see the amplitudes. If the weights are equal,
[the result is random](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
Guess: this is why a quantum program is normally run many times, to build up statistics.

**Entanglement.** Qubits can share one state. When they are highly entangled, almost all of the
information lies [in the correlations between them](https://ar5iv.labs.arxiv.org/html/1801.00862). Read one of
them alone and [the result looks like noise](https://www.nist.gov/quantum-information-science/quantum-computing-explained).
The link appears once
[both sets of results are put side by side](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

## How it computes, and where it helps

A quantum program is a series of small operations called gates. Together they form
[a circuit](https://ar5iv.labs.arxiv.org/html/1801.00862), and a reading ends it. It does not test every answer and report the best one. If all answers
had equal weight, a reading would
[pick one blindly](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
The gates have to be arranged so that
[interference strips the wrong answers of their weight](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
Whoever designs them
[does not know the right answer yet](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).

| Problem | Gain over ordinary computers | How firm it is |
| --- | --- | --- |
| Searching N possibilities without any clue | [About √N tries instead of N](https://ar5iv.labs.arxiv.org/html/1511.04206), in the worst case | **Proven**, if only tries are counted. It is also proven that [no quantum method does fundamentally better](https://arxiv.org/abs/quant-ph/9701001) |
| Factoring large numbers, which breaks some cryptography | [Super-polynomial](https://ar5iv.labs.arxiv.org/html/1511.04206), so it keeps widening | **Expected.** The gain is over the best known ordinary method, whose own speed [is an estimate, not a proof](https://ar5iv.labs.arxiv.org/html/1511.04206) |
| Simulating quantum systems | Often expected to be large | **Expected.** Ordinary computers cannot follow highly entangled systems, [as far as anyone knows](https://ar5iv.labs.arxiv.org/html/1801.00862). For the lowest-energy states of molecules, researchers at Google call an exponential gain [open to debate](https://arxiv.org/html/2511.09124v1)† |
| Large sets of linear equations | [Exponential over the standard methods](https://ar5iv.labs.arxiv.org/html/1511.04206), if conditions hold | **Conditional.** The matrix must be [sparse and well-conditioned](https://ar5iv.labs.arxiv.org/html/1511.04206), and the output is [a quantum state](https://ar5iv.labs.arxiv.org/html/1511.04206), not a list of numbers |
| Hard cases of NP-hard problems, such as planning a salesman's route | No efficient method expected | **Doubtful**, in [physicist John Preskill's view](https://ar5iv.labs.arxiv.org/html/1801.00862) |
| Many current ways to train machine learning | [Square root only](https://ar5iv.labs.arxiv.org/html/2307.00523) | **Doubtful in practice**, by a [2023 analysis](https://ar5iv.labs.arxiv.org/html/2307.00523) |

That analysis, by Torsten Hoefler and colleagues, shows why a proven gain may still be useless.
They set an imagined machine with
[10,000 error-corrected logical qubits](https://ar5iv.labs.arxiv.org/html/2307.00523) against
[one ordinary chip of the day](https://ar5iv.labs.arxiv.org/html/2307.00523). Their verdict
was that a square-root gain will not pay off. It takes [a cubic or quartic gain at the least](https://ar5iv.labs.arxiv.org/html/2307.00523).
Data is a second limit:
[getting it in and out is slow](https://ar5iv.labs.arxiv.org/html/2307.00523). They place most hope in
problems with [an exponential gain and little data](https://ar5iv.labs.arxiv.org/html/2307.00523).

## Why qubits fail, and what correction costs

A qubit has to be [shut off from its surroundings almost completely](https://ar5iv.labs.arxiv.org/html/1801.00862),
and yet it must obey control signals. Errors come from several sides:

- **Lost energy.** Over a time called T1, a qubit
  [relaxes towards its ground state](https://ar5iv.labs.arxiv.org/html/1904.06560).
- **Lost phase.** [Dephasing](https://ar5iv.labs.arxiv.org/html/1904.06560) spoils a
  superposition. The time T2 [covers both effects](https://ar5iv.labs.arxiv.org/html/1904.06560).
- **Crosstalk.** Work on one part of the chip
  [disturbs another part by accident](https://ar5iv.labs.arxiv.org/html/1908.09855).
- **Bursts.** On one superconducting test chip, cosmic rays caused linked errors
  [about every ten minutes](https://arxiv.org/abs/2402.03208).

**Fidelity** says how close an operation is to the ideal one. The average error rate is
[one minus the average fidelity](https://ar5iv.labs.arxiv.org/html/1404.6025). A common method,
randomised benchmarking, runs [random gate sequences](https://ar5iv.labs.arxiv.org/html/1404.6025)
of [several lengths](https://ar5iv.labs.arxiv.org/html/1404.6025) and fits how fast the results
decay. Mistakes in preparing and reading the qubits
[do not distort the result](https://ar5iv.labs.arxiv.org/html/1404.6025).

These are the makers' own figures, for physical qubits. Outside
[tests of Helios](https://arxiv.org/html/2610.05928) measured other things; no repeat was found. Guess: an average, a median and a single
device should not be ranked against each other.

| Device | One-qubit gate | Two-qubit gate | Preparation and read-out |
| --- | --- | --- | --- |
| Quantinuum Helios, 98 trapped ions, averages, [*Nature* paper of 2026](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html) | [99.9975%](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html) | [99.921%](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html) | [99.967%](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html); the November 2025 preprint gave [99.952%](https://arxiv.org/abs/2511.05465) |
| Rigetti Cepheus-1-108Q, superconducting, median, [November 2026 results release](https://finance.yahoo.com/technology/ai/articles/rigetti-computing-reports-third-quarter-210500475.html) | Not given there | [99.5%](https://finance.yahoo.com/technology/ai/articles/rigetti-computing-reports-third-quarter-210500475.html) | Not given there |
| One Diraq and imec silicon device with two qubits, [October 2024 preprint](https://arxiv.org/html/2410.15590v2) of a later [*Nature* paper](https://arxiv.org/abs/2410.15590) | [99.45% and 99.55%](https://arxiv.org/html/2410.15590v2), one for each qubit | [99.37%](https://arxiv.org/html/2410.15590v2) | [99.95%](https://arxiv.org/html/2410.15590v2) |

**Error correction** cannot rely on spare copies, because quantum physics
[allows no exact copy](https://ar5iv.labs.arxiv.org/html/0905.2794) of a state that you do not
know. Instead, a group of entangled physical qubits
[jointly holds one logical qubit](https://ar5iv.labs.arxiv.org/html/2408.13687).
Extra qubits repeatedly [check parities](https://ar5iv.labs.arxiv.org/html/2408.13687), which show
that an error happened [without giving away the stored state](https://ar5iv.labs.arxiv.org/html/0905.2794).
An ordinary computer, the decoder,
[works out the errors from those checks](https://ar5iv.labs.arxiv.org/html/2408.13687).

![Twelve small circles in a frame are marked many physical qubits. An arrow marked hold together leads to one large circle, marked one logical qubit.](../visuals/09-lesson-one-from-many.svg)

*The number twelve is only an illustration. Source: [Google's paper](https://ar5iv.labs.arxiv.org/html/2408.13687).*

A code's distance, d, says how many errors it can put right:
[(d − 1)/2, rounded down](https://ar5iv.labs.arxiv.org/html/0905.2794). A larger distance costs more physical
qubits, [2d² − 1 in Google's code](https://ar5iv.labs.arxiv.org/html/2408.13687). It pays only below a
threshold. Once physical errors are rare enough, each increase of two in distance
[divides the logical error rate again](https://ar5iv.labs.arxiv.org/html/2408.13687) by a similar factor.
Two results by companies show the effect:

- **Google** reported in *Nature* in 2025 that one logical qubit, stored in
  [101 physical superconducting qubits](https://ar5iv.labs.arxiv.org/html/2408.13687) (97 for distance 7,
  plus [4 that clear leaked states](https://ar5iv.labs.arxiv.org/html/2408.13687), those above 0 and 1), failed at
  [0.143% per correction cycle](https://ar5iv.labs.arxiv.org/html/2408.13687). Each increase
  of two in distance [cut the rate by a factor of 2.14](https://arxiv.org/abs/2408.13687).
- **Quantinuum** reported in an October 2026 preprint that a trapped-ion logical qubit failed about
  [5 times in a million cycles](https://arxiv.org/html/2610.24077) at distance 7. That rests on
  [only 3 failures](https://arxiv.org/html/2610.24077). Each increase of two in distance cut the rate by
  [about 12](https://arxiv.org/html/2610.24077). One cycle takes
  [about a fifth of a second](https://postquantum.com/industry-news/quantinuum-color-code-helios/), as analyst Marin
  Ivezic reads its chart.

Both of these results are for storing a state. In the same preprint, with a
distance of 5, two-qubit operations on logical qubits failed about
[7 times in 100,000](https://arxiv.org/html/2610.24077). Google extended the trend
of its own experiment, and estimated that one error in a million cycles would take
[1,457 physical qubits for a single logical one](https://ar5iv.labs.arxiv.org/html/2408.13687).

## The main kinds of qubit

| Kind | What holds the state | Good at | Bad at |
| --- | --- | --- | --- |
| Superconducting | In the common transmon type, a circuit that behaves as [a slightly uneven oscillator](https://ar5iv.labs.arxiv.org/html/1904.06560) | Speed: two-qubit gates have taken [tens of nanoseconds](https://ar5iv.labs.arxiv.org/html/1904.04178) | Typically run at [about 20 mK](https://ar5iv.labs.arxiv.org/html/1904.06560); [millimetres in size](https://www.imec-int.com/en/articles/taking-quantum-leap-lab-fab) |
| Trapped ion | [Electronic states inside an ion](https://ar5iv.labs.arxiv.org/html/1904.04178), often held [above a chip's electrodes](https://ar5iv.labs.arxiv.org/html/1904.04178) | [Ions of one isotope are all alike](https://ar5iv.labs.arxiv.org/html/1904.04178); the state [far outlasts a gate](https://ar5iv.labs.arxiv.org/html/1904.04178) | [Slower gates than some rivals](https://ar5iv.labs.arxiv.org/html/1904.04178); growth in numbers [was slow by 2019](https://ar5iv.labs.arxiv.org/html/1904.04178); Helios now has [98 ions](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html) |
| Neutral atom | Single atoms, [each held by a focused laser spot](https://ar5iv.labs.arxiv.org/html/2006.12326) | Numbers: a Tsinghua preprint of June 2026 only trapped [about 11,000 atoms](https://arxiv.org/abs/2606.02715); a reviewed Caltech paper, [over 6,100](https://arxiv.org/abs/2403.12021) | [Cycles that take milliseconds](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/); [atoms are lost over time](https://ar5iv.labs.arxiv.org/html/2006.12326), but can now be replaced: a 2025 *Nature* paper kept [over 3,000 in place for two hours](https://arxiv.org/abs/2506.20660) |
| Silicon spin | The spin of an electron in a quantum dot [about 100 nm across](https://ar5iv.labs.arxiv.org/html/2112.08863) | Small, and [might be made in volume](https://ar5iv.labs.arxiv.org/html/2112.08863); test devices already come from [a 300 mm process](https://arxiv.org/html/2410.15590v2) | [Charge noise](https://ar5iv.labs.arxiv.org/html/2112.08863), though leftover nuclear spins [mattered more in one recent device](https://arxiv.org/html/2410.15590v2); the coupling used for gates [has a short reach](https://ar5iv.labs.arxiv.org/html/2112.08863) |
| Photonic | [Particles of light](https://arxiv.org/html/2501.02513v1)† | [Hardly any decoherence](https://arxiv.org/html/2501.02513v1)† | [Photons barely affect one another](https://arxiv.org/html/2501.02513v1)†, so common gate schemes [succeed only by chance](https://arxiv.org/html/2501.02513v1)†; [photons get lost](https://arxiv.org/html/2501.02513v1)† |
| Topological | In Microsoft's design, [Majorana states at the ends of superconducting wires](https://arxiv.org/html/2502.12252)† | Built-in [protection from noise](https://arxiv.org/abs/2502.12252)† is the aim | Whether one exists yet is [disputed](https://www.scientificamerican.com/article/top-quantum-computer-expert-claims-microsofts-topological-qubit-doesnt-hold-up/) |

**Annealing machines are a different kind of machine.** They are
[an alternative to the gate model](https://ar5iv.labs.arxiv.org/html/1803.03372). The problem is written into
the machine as settings, [one for each qubit and one for each link](https://docs.dwavequantum.com/en/latest/quantum_research/quantum_annealing_intro.html).
Every possible answer then has an energy, and the machine should finish
[at the lowest one or close to it](https://docs.dwavequantum.com/en/latest/quantum_research/quantum_annealing_intro.html).
Guess: this suits optimisation and some physics, but a qubit in such a machine does a different job,
so its count should not be set beside the others.

## How the chips are made

The ordinary steps are described in [how chips are made](06-manufacturing.md). This part covers
what is different for two kinds that are made on wafers.

**Superconducting chips.** The critical part is the Josephson junction,
[a thin insulator sandwiched by two pieces of metal](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).
To the circuit it is [a lossless inductor whose value is not fixed](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).
An ordinary resonator has [evenly spaced energy levels](https://ar5iv.labs.arxiv.org/html/1904.06560).
Guess: the junction upsets that spacing, so a microwave pulse can move the circuit between two
chosen levels without disturbing the others.

![Three layers lie one on another, like a sandwich: metal, a thin insulator, and metal again.](../visuals/09-lesson-junction.svg)

*The thickness is not to scale. Source: [imec](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).*

Laboratories commonly deposit the metal
[at two angles and then use lift-off](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).
The research centre imec says that these methods
[do not suit a chip factory](https://www.imec-int.com/en/articles/taking-quantum-leap-lab-fab). Its
alternative makes the two electrodes
[separately](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).
In 2024 imec reported in *Nature* that it had made superconducting qubits on 300 mm wafers,
[printing them with light alone and etching them with reactive ions](https://ideas.repec.org/a/nat/nature/v634y2024i8032d10.1038_s41586-024-07941-9.html).
By imec's own count, [98.25% of 400 worked](https://pmc.ncbi.nlm.nih.gov/articles/PMC11446867/).

A review whose first author works at HPE rules out
[the amorphous silicon oxide that chipmakers rely on](https://arxiv.org/html/2411.10406), because it spoils
the qubit's state, and leaves
[fewer metals to choose from than in CMOS](https://arxiv.org/html/2411.10406)†.

**Silicon-spin chips.** Guess: these look more like transistors, since gates on silicon define them. In the Diraq and imec device, the wafer first gets
[a grown layer of purified silicon](https://arxiv.org/html/2410.15590v2). The purpose is to remove
silicon-29, down to [400 parts per million](https://arxiv.org/html/2410.15590v2), because its nuclei
[carry a spin that disturbs the qubit](https://arxiv.org/html/2410.15590v2). The process
is tuned for [gate spacings below 100 nm](https://arxiv.org/html/2410.15590v2), and patterns with light and
[an electron beam](https://arxiv.org/html/2410.15590v2).

In [a 2024 *Nature* paper](https://ideas.repec.org/a/nat/nature/v629y2024i8010d10.1038_s41586-024-07275-6.html), Intel's researchers printed dot gates
[with a single exposure of extreme ultraviolet light](https://ar5iv.labs.arxiv.org/html/2307.04812).
Their prober cools
[a whole 300 mm wafer to 1.0 K](https://ar5iv.labs.arxiv.org/html/2307.04812) at the chuck. On one wafer,
[96% of the 12-dot devices](https://ar5iv.labs.arxiv.org/html/2307.04812) passed: every contact, gate and dot.
This tested the parts, not their work as qubits.

Guess: so lithography, etching, wafer size and yield arithmetic largely carry over. Some materials, the
junctions and testing in the cold do not.

## The ordinary electronics around the qubits

**Racks and cables.** The control equipment of a superconducting machine typically stands outside the
refrigerator, with [more than one coaxial cable](https://arxiv.org/html/2601.03922v1) to each physical qubit.
Racks hold [the instruments that shape the pulses and record the replies](https://arxiv.org/html/2601.03922v1).
Shiro Kawabata of Hosei University argues that adding more of the same will not work for
[100,000 to a million physical qubits](https://arxiv.org/html/2601.03922v1). His reasons include
[heat, wiring, space and cost](https://arxiv.org/html/2601.03922v1).

**FPGAs.** QICK, an open-source controller, uses
[a Xilinx chip that joins an FPGA with radio-frequency converters](https://arxiv.org/abs/2110.00557).
[Arm cores run Linux](https://ar5iv.labs.arxiv.org/html/2110.00557) on it, while
[a small custom processor issues timed instructions](https://ar5iv.labs.arxiv.org/html/2110.00557).

**Microprocessor cores** sit inside such controllers. RISC-Q is
[free software that writes the design of a control chip](https://arxiv.org/html/2505.14902v1), whose
controllers [run RISC-V code](https://arxiv.org/html/2505.14902v1).

**Microcontrollers.** Documented uses include:

- US researchers turned the
  [Raspberry Pi Pico](https://arxiv.org/html/2406.17603v1) into a timing controller for laboratory
  experiments.
- The Stabilizer control board, [made for quantum physics experiments](https://quartiq.de/stabilizer/), runs on
  [an STM32H7](https://github.com/sinara-hw/stabilizer/wiki).
- In a 2024 paper on spins in diamond, mainly for sensing, an STM32G4
  [timed the microwave pulses](https://mdpi.com/1424-8220/24/10/3138) that turn the spin.
- Intel put [a programmable microcontroller](https://www.intc.com/news-events/press-releases/detail/1429/intel-debuts-2nd-gen-horse-ridge-cryogenic-quantum-control)
  on Horse Ridge II, a control chip announced in December 2020 and
  [tested at 4 K](https://www.intc.com/news-events/press-releases/detail/1429/intel-debuts-2nd-gen-horse-ridge-cryogenic-quantum-control).

No source was found in which an off-the-shelf microcontroller drives the gates of a quantum computer.

**Custom chips in the cold** could [reduce the cabling](https://arxiv.org/html/2601.03922v1). In an early
IBM test on a Heron processor, such chips handled
[about half of the two-qubit gates](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).
Warm electronics
[kept the one-qubit gates](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).
In a March 2026 conference abstract, IBM gave two-qubit gates driven by cold chips a median error of
[about 0.23%, comparable to warm electronics](https://research.ibm.com/publications/a-cryo-cmos-control-system-for-large-scale-superconducting-qubit-quantum-computing-part-2).
In November it said that its latest cold chips do
[at least as well](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling), but not for which gates. One published controller at 4 K used
[23 mW for each active qubit](https://arxiv.org/html/2601.03922v1).

**Decoding** needs [fast ordinary hardware](https://ar5iv.labs.arxiv.org/html/2408.13687). Google's correction cycle lasts
[1.1 µs](https://ar5iv.labs.arxiv.org/html/2408.13687), and its decoder ran on
[a workstation](https://ar5iv.labs.arxiv.org/html/2408.13687) with an average delay of
[63 µs](https://ar5iv.labs.arxiv.org/html/2408.13687) for a distance-5 code. IBM's FPGA decoder averages
[under 1 µs per cycle](https://arxiv.org/html/2510.21600v1)† on one code, if physical error rates are below 0.3%.
By October 2025 it had been tried on [synthetic data](https://arxiv.org/html/2510.21600v1), not on qubits.

![On the left, outside a refrigerator, stand the control electronics and the decoder, an ordinary computer. Cables lead from the control electronics to the quantum chip inside, straight or by a dashed way through control chips in the cold; on the chip, yellow circles hold the state and pink circles run the checks.](../visuals/09-lesson-warm-to-cold.svg)

*A superconducting machine, simplified and not to scale. Six qubits are drawn only as an illustration. Sources: the links in this section.*

## Who is working on them now

As of December 2026. The list is a selection. Unless the last column says otherwise, the fact is the
company's own statement. "Reported" gives the date of a report or article, where the source has no date
for the event itself.

| Company | Kind | A recent dated fact | Note |
| --- | --- | --- | --- |
| IBM | Superconducting | 11 November 2026: announced its next processor, Nighthawk r3, with [520 programmable qubits](https://www.ibm.com/quantum/blog/qdc-2026) | A plan; [2,034 physical qubits in all](https://newsroom.ibm.com/2026-11-11-ibm-quantum-nighthawk-demonstrates-new-levels-of-speed-and-quality,-with-plans-to-scale-beyond-1,000-qubits-in-2027) |
| Google | Superconducting, neutral atom | [22 July 2026](https://research.google/blog/towards-a-quantum-computer-that-learns-from-its-errors/): reported in *Nature* that its Willow chip can [keep retuning itself while it computes](https://arxiv.org/abs/2511.08493) | [Neutral atoms](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/) were added in March 2026 |
| Rigetti | Superconducting | Reported 10 November 2026: a 108-qubit system made of [twelve 9-qubit chiplets](https://finance.yahoo.com/technology/ai/articles/rigetti-computing-reports-third-quarter-210500475.html) | Physical qubits |
| IQM | Superconducting | Reported 5 November 2026: [first order for Halocene](https://www.sec.gov/Archives/edgar/data/0002113060/000119312526448359/iqmx-ex99_1.htm), its error-correction system | An order, not a delivery |
| Origin Quantum | Superconducting | Reported 14 May 2026: launched Wukong-180, with [180 computational qubits](https://quantumcomputingreport.com/origin-quantum-unveils-origin-wukong-180-fourth-generation-quantum-computer/) | Physical qubits; trade press |
| Alice & Bob | Superconducting "cat" qubits | 10 June 2026: a system built to protect one logical qubit with [18 or more cat qubits](https://alice-bob.com/newsroom/alice-bob-accelerates-roadmap/) | A design aim |
| Quantinuum | Trapped ion | September and October 2026: [two accuracy records on Helios](https://www.quantinuum.com/press-releases/quantinuum-reports-third-quarter-2026-results-and-raises-full-year-revenue-outlook), it says | For logical qubits |
| IonQ | Trapped ion | 31 July 2026: [now owns the chipmaker SkyWater](https://www.ionq.com/news/ionq-completes-acquisition-of-skywater-technology) | |
| Infleqtion | Neutral atom | [24 September 2026](https://infleqtion.com/infleqtion-achieves-30-entangled-logical-qubits-on-its-sqale-quantum-computer/): announced [30 logical qubits](https://ir.infleqtion.com/news-events/press-releases/detail/219/infleqtion-reports-third-quarter-2026-record-revenue-results-achieves-30-logical-qubit-milestone-and-maintains-full-year-revenue-guidance) from [80 physical ones](https://ir.infleqtion.com/news-events/press-releases/detail/219/infleqtion-reports-third-quarter-2026-record-revenue-results-achieves-30-logical-qubit-milestone-and-maintains-full-year-revenue-guidance) | Runs that failed a check [were discarded](https://postquantum.com/industry-news/infleqtion-30-logical-qubits/), Ivezic writes |
| QuEra | Neutral atom | [18 November 2026](https://www.prnewswire.com/news-releases/quera-computing-and-lawrence-berkeley-national-laboratory-publish-nature-study-of-quantum-dynamics-on-up-to-180-qubits-302943182.html): a *Nature* study with [up to 180 atoms](https://arxiv.org/abs/2510.11706) | With a US national laboratory |
| Pasqal | Neutral atom | First half of 2026: an array of [1,024 atoms with no gaps](https://arxiv.org/abs/2604.07205), in [about one run in ten](https://arxiv.org/html/2604.07205) | Atoms prepared, not a computation; reviewed paper |
| Atom Computing | Neutral atom | 7 October 2026: [chosen for the final stage](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage) of a US test programme | Said by DARPA, a US agency |
| Diraq | Silicon spin | 9 November 2026: an [eight-qubit system](https://finance.yahoo.com/technology/ai/articles/diraq-deploys-worlds-first-silicon-190000107.html) in [a Sydney data centre](https://finance.yahoo.com/technology/ai/articles/diraq-deploys-worlds-first-silicon-190000107.html) | Physical qubits |
| Quantum Motion | Silicon spin | 5 December 2026: [a £14 million contract](https://quantummotion.com/quantum-motion-wins-14-million-contract-by-innovate-uk-to-deliver-worlds-most-advanced-quantum-computer-based-on-silicon-transistor-technology/) for a new system | No delivery date given |
| Intel | Silicon spin | Reported 27 July 2026: Hitachi plans [qubit chips developed jointly with Intel, on Intel's 18A process](https://www.trendforce.com/news/2026/07/27/news-intel-18a-gains-external-adopter-hitachi-for-silicon-quantum-chip-project-1000-qubit-system-targeted-for-fy2030/) | A plan; trade press |
| PsiQuantum | Photonic | 9 December 2026: [three more years with GlobalFoundries](https://www.financialcontent.com/article/bizwire-2026-12-9-psiquantum-and-globalfoundries-expand-silicon-photonics-partnership-to-advance-utility-scale-quantum-computing), its chipmaker | |
| Xanadu | Photonic | Reported 11 November 2026: an optical switch that loses [7 millidecibels](https://www.manilatimes.net/2026/11/12/tmt-newswire/globenewswire/xanadu-announces-third-quarter-2026-results/2467948) | No paper or outside test found |
| Microsoft | Topological | 2 June 2026: [unveiled Majorana 2](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/) | Disputed, see below |
| D-Wave | Annealing | 15 October 2026: announced [the delivery of an annealer to Italy](https://dwavequantum.com/company/newsroom/press-release/d-wave-reports-third-quarter-2026-results) | |

In December 2026 *Science* published work by the Chinese universities USTC
and Tsinghua, who [ran gates on logical qubits](https://pandaily.com/ustc-tsinghua-zuchongzhi-3-2-surface-code-logical-operations-science)
in a superconducting chip with 107 physical ones. Its logical two-qubit gate reached an average
fidelity of only [0.643, without discarding runs](https://arxiv.org/html/2607.01473).

## Which performance claims stand

Each claim here is the maker's own, even where a journal reviewed it. Review is not a repeat by others,
and "not found" describes this search only.

| Claim and maker | Date and place | Independent support | Later challenge |
| --- | --- | --- | --- |
| Google, Sycamore: sampled random circuits in [200 seconds for a million samples, against an estimated 10,000 years](https://arxiv.org/html/2406.18889v1) | 2019, [*Nature*](https://arxiv.org/abs/1910.11333) | Yes, for the chip's accuracy, not for the 10,000 years. In a reviewed paper of 2024, a Chinese team [computed the odds of its outputs exactly](https://ar5iv.labs.arxiv.org/html/2212.04749). It got a fidelity of 0.191%, against an estimated 0.224% | Yes. In [a reviewed paper](https://repository.sutd.edu.sg/esploro/outputs/journalArticle/Leapfrogging-Sycamore-harnessing-1432-GPUs-for/9912745509846), posted in 2024, 1,432 graphics chips made [3 million samples in 86.4 seconds](https://arxiv.org/html/2406.18889v1). Sycamore had needed [600](https://arxiv.org/html/2406.18889v1) |
| IBM: accurate results from 127 physical qubits, on [circuits too large to simulate by brute force](https://ideas.repec.org/a/nat/nature/v618y2023i7965d10.1038_s41586-023-06096-3.html) | June 2023, [*Nature*](https://ideas.repec.org/a/nat/nature/v618y2023i7965d10.1038_s41586-023-06096-3.html) | Partial, for the chip's accuracy, not for an advantage. A [June 2023 preprint](https://arxiv.org/abs/2306.16372) agreed well with the results, but its authors' [reviewed 2024 paper](https://arxiv.org/abs/2308.05077) found inaccuracies in them | Yes. An ordinary method, in [a reviewed paper of 2024](https://arxiv.org/abs/2306.14887), was [more accurate, and could run on a laptop](https://ar5iv.labs.arxiv.org/html/2306.14887) for the quantities tested |
| Google, Willow: a stored logical qubit that [improves as the code grows](https://arxiv.org/abs/2408.13687) | 2025, [*Nature*](https://arxiv.org/abs/2408.13687) | Yes, for the effect. The USTC team saw [a factor of 1.40](https://quantumcomputingreport.com/ustcs-zuchongzhi-3-2-achieves-below-threshold-qec-milestone/) on its own chip, in [a reviewed paper of December 2025](https://quantumcomputingreport.com/ustcs-zuchongzhi-3-2-achieves-below-threshold-qec-milestone/) | Not found |
| D-Wave: its annealer simulated magnetic materials called spin glasses, with [an accuracy that rival approximations could not match in a practical time](https://arxiv.org/abs/2403.00910) | 2025, [*Science*](https://arxiv.org/abs/2403.00910) | Partial, for the chip's accuracy, not for an advantage. The September preprint at right agreed with it [within about 8%](https://arxiv.org/html/2609.01719) on one hard case | Yes. A 2026 [*Science*](https://arxiv.org/abs/2503.05693) paper reached [lower errors on two lattice types and similar ones on a third](https://arxiv.org/html/2503.05693v4). In May 2026 D-Wave replied that this work [left out the hardest cases and some lattices and measurements](https://finance.yahoo.com/sectors/technology/articles/d-wave-quantum-supremacy-result-180000643.html), so its own result stands. A September 2026 preprint then [came close to the annealer](https://arxiv.org/abs/2609.01719) on a hard case of one such lattice, the biclique, but took [hundreds of graphics-chip hours against seconds](https://arxiv.org/html/2609.01719) |
| Microsoft, Majorana 1: a chip built on [a topological superconductor](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/) | February 2025. The related *Nature* paper itself [left open whether what it saw was topological](https://arxiv.org/html/2401.09549v3). By [the review file published with it](https://physicsworld.com/?p=119973), the results are no evidence of Majorana zero modes, the states that the design needs | Not found | Yes. In June 2026 *Nature* published [a critique by physicist Henry Legg](https://www.networkworld.com/article/4189610/researchers-cast-new-doubt-on-microsofts-quantum-computing-advance.html). He faults the analysis, not the raw data, and says that [other effects could explain the results](https://www.networkworld.com/article/4189610/researchers-cast-new-doubt-on-microsofts-quantum-computing-advance.html). *Nature* also published [Microsoft's reply](https://www.scientificamerican.com/article/top-quantum-computer-expert-claims-microsofts-topological-qubit-doesnt-hold-up/), that its measurements justify the claim. In September 2026 the firm Rosetta Quantum still found the question [undecided](https://rosettaquantum.com/blog/topological-qubits-and-majorana-where-does-microsoft-really-stand-en/) |
| Google, Quantum Echoes: a physics calculation [13,000 times faster](https://blog.google/innovation-and-ai/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/) than the best ordinary method on a leading supercomputer, on [65 physical qubits](https://spectrum.ieee.org/quantum-echoes) | October 2025, [*Nature*](https://blog.google/innovation-and-ai/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/) | Yes, for the chip's accuracy, not for the speed. The first preprint at right [agreed with its 65-qubit signals](https://arxiv.org/html/2612.25068), allowing for noise | Yes, in two December 2026 preprints. For each circuit, one, mostly from NVIDIA, needed [seconds on four graphics chips, against two hours](https://arxiv.org/html/2612.25068) on Willow. The other also simulated the 65-qubit case, and [doubts that such tests can prove an advantage](https://arxiv.org/abs/2612.17283) |
| Quantinuum, Helios: ran random circuits that ordinary computers [cannot come near to simulating](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html), it says | November 2025, [preprint](https://arxiv.org/abs/2511.05465); June 2026, [*Nature*](https://newsreleases.sandia.gov/in-the-mountain-west-a-quantum-computing-collaboration-announces-major-results/), with the US laboratory Sandia | Not found | Not found |
| IBM: [three cases of quantum advantage](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage), with partners | July 2026, [three papers not yet reviewed](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage) | Partial. Hangleiter of ETH Zurich called all three ["good science"](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage), but had [doubts about the advantage in two](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage), whose papers, he says, do not claim one | Yes, for two. An August 2026 preprint from Singapore and NVIDIA simulated the University of Chicago experiment [on 256 graphics chips](https://arxiv.org/html/2608.13110); its authors [later joined IBM's paper](https://arxiv.org/abs/2607.25941). A November one [sampled IBM's second version on eight](https://arxiv.org/html/2611.32757); a third [seems beyond it](https://arxiv.org/html/2611.32757). The first December preprint above, which shares [two authors](https://arxiv.org/abs/2607.25998) with the Algorithmiq paper, simulated that experiment. One value took [under two hours on 1,440 processor cores](https://arxiv.org/html/2612.25068), against [about 45 minutes for one setting](https://arxiv.org/html/2612.25068) on the chip, and [its values came out below the measured ones](https://arxiv.org/html/2612.25068) |

Majorana 2 has not settled Microsoft's case. Its paper is
[a preprint](https://arxiv.org/abs/2606.03884), and Ivezic notes that it reports
[only one of the two kinds of measurement](https://postquantum.com/industry-news/microsoft-majorana-2-analysis/)
that a working qubit would need to show. A 2025 preprint had reported
[both kinds for Majorana 1](https://arxiv.org/abs/2507.08795), and by his account was
[criticised too](https://postquantum.com/industry-news/microsoft-majorana-2-analysis/).

## What the headline numbers hide

**Qubit count** leaves out quality. Researchers led by Timothy Proctor write:
["more qubits is not enough"](https://arxiv.org/html/2407.08828v2). A count should also say whether
the qubits are physical or logical, and what "logical" means. Some experiments detect errors and then
[throw the bad runs away](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage).

**Fidelity** compounds. Guess: by simple multiplication, with nothing but two-qubit gate errors, a
circuit of 1,000 such gates runs without fault about 45% of the time at 99.921%, and less than 1% of
the time at 99.5%. Tests of one or two qubits alone also
[miss most crosstalk](https://arxiv.org/html/2407.08828v2).

**Combined scores.** Quantum volume rolls
[how many qubits there are, how well they work and how they are linked](https://quantum-journal.org/papers/q-2022-05-09-707/)
into one number. It needs
[an ordinary computer to simulate the circuits](https://arxiv.org/html/2407.08828v2), so it cannot follow
machines past that point. In a reviewed 2022 paper, Los Alamos researchers tested 24 machines and typically got
[lower values than the makers reported](https://arxiv.org/abs/2203.03816).

IonQ prefers a score called algorithmic qubits, arguing that one number should show
[how well the whole system solves problems](https://ionq.com/resources/algorithmic-qubits-a-better-single-number-metric).
Its rival Quantinuum disputes the score, and calculated in 2024 that IonQ's Forte
[scores 9 without error mitigation](https://www.quantinuum.com/blog/debunking-algorithmic-qubits). Error mitigation means
[processing the results of many runs to reduce the effect of noise](https://ar5iv.labs.arxiv.org/html/2210.00921).
IonQ's rule is that its use [has to be reported](https://ionq.com/resources/algorithmic-qubits-a-better-single-number-metric).
No direct reply to Quantinuum was found. In a different test, a 2025 preprint from
Jülich and Purdue found that Forte
[no longer beat chance at 21 qubits](https://arxiv.org/html/2502.06471), though Forte Enterprise
[passed at 28](https://arxiv.org/html/2502.06471).

## Will they replace ordinary processors?

**Today's evidence says no.** The US standards institute NIST expects
[ordinary computers to stay](https://www.nist.gov/quantum-information-science/quantum-computing-explained),
perhaps [with quantum machines as partners](https://www.nist.gov/quantum-information-science/quantum-computing-explained).
The limits on speed-up and data described above point the same way. So does the machine itself, which
[relies on ordinary computers to run](https://arxiv.org/html/2411.10406)†.

**A narrower use is open.** One example is breaking RSA encryption with 2,048-bit keys. No reviewed
version of these three estimates was found:

- May 2025, Craig Gidney of Google: [under a million physical qubits, in less than a week](https://arxiv.org/abs/2505.15917),
  if [one gate in a thousand fails](https://arxiv.org/abs/2505.15917).
- October 2026, the company Iceberg Quantum, in a web post:
  [72,000 physical qubits, in 3.7 days](https://www.iceberg-quantum.com/blog/releases/pinnacle-1-2/), at the same error rate. Five days later Ivezic
  found [no paper behind it](https://postquantum.com/security-pqc/iceberg-pinnacle-crevasse-rsa/).
- October 2026, Alice & Bob: [22,593 of its cat qubits, in 3.14 days](https://arxiv.org/html/2610.37839), if they
  [never flip between 0 and 1](https://arxiv.org/abs/2610.37839).

They assume different machines, each with 1 µs correction cycles, and all are [calculations, not demonstrations](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/). By NIST's account, today's best machines hold
[hundreds of physical qubits](https://www.nist.gov/quantum-information-science/quantum-computing-explained), whose operations
[fail about 0.1% of the time](https://www.nist.gov/quantum-information-science/quantum-computing-explained).
DARPA is still testing whether any approach can
[be worth its cost](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage)
by [2033](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage).

**These are company plans, not evidence:**

| Company | Plan, as stated in 2026 |
| --- | --- |
| Quantinuum | Its Sol machine in [the second half of 2027](https://www.quantinuum.com/press-releases/quantinuum-reports-third-quarter-2026-results-and-raises-full-year-revenue-outlook) and Apollo in [2029](https://www.quantinuum.com/press-releases/quantinuum-reports-third-quarter-2026-results-and-raises-full-year-revenue-outlook) |
| IBM | Starling in [2029](https://www.ibm.com/quantum/blog/qdc-2026), for circuits of [100 million operations](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling) |
| Microsoft | A scalable quantum computer [by 2029](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/) |
| Xanadu | [Up to 200 logical qubits by 2029](https://www.manilatimes.net/2026/11/12/tmt-newswire/globenewswire/xanadu-announces-third-quarter-2026-results/2467948) |
| Google | Commercially relevant superconducting machines [by the end of the decade](https://blog.google/innovation-and-ai/technology/research/neutral-atom-quantum-computers/) |

Plans [can change](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/). IBM's roadmap gave 2026 for
[Kookaburra, a first module of Starling](https://www.ibm.com/roadmaps/quantum/2026/), but
Ivezic found it [missing from IBM's November announcements](https://postquantum.com/engineering-news/ibm-quantum-roadmap-kookaburra/).

Guess: if these machines succeed, they will be used like an accelerator, for a few narrow jobs, beside
ordinary processors that do everything else.

† Rests on a paper whose arXiv page showed no reviewed version on 24 December 2026. The same goes for a
"preprint", unless a journal is named beside it.

Looked up 24 December 2026.
