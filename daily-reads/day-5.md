# Quantum chips: checking without looking

A qubit is the quantum counterpart of a bit, and it is easily spoiled. In a result that Google published in *Nature* in
2025, a chip used [101 of them](https://ar5iv.labs.arxiv.org/html/2408.13687) to hold a single protected one. Every
[1.1 millionths of a second](https://ar5iv.labs.arxiv.org/html/2408.13687), some of the 101 were read. Those readings
could show that something had gone wrong
[without revealing what was being held](https://ar5iv.labs.arxiv.org/html/0905.2794). That was the point. A direct look
would have
[forced the protected state into a plain 0 or 1](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

How can something be checked when a look would ruin it? This read follows that question through three places. The first is
the qubit itself. The second is error correction, which asks about mistakes in a roundabout way. The third is the headline.
A claim that a quantum chip has done what ordinary computers cannot do is hard to check too, for a reason of its own.
Ordinary chips turn up in all three.

Everything below is as known in December 2026, and it will age quickly. Many results are the makers' own, and the text says
so. "Reviewed" means that other scientists have judged a paper for a journal or a conference. A "preprint" has not been
through that, or not yet. The full section on [quantum chips](../detailed/09-quantum-chips.md) has the tables, the companies
and the cases left out here. The earlier reads, on [history](day-1.md), [science and making](day-2.md),
[design](day-3.md) and [companies](day-4.md), are called back where they help.

## A weight behind each answer

A qubit has [two levels](https://ar5iv.labs.arxiv.org/html/1904.06560), named 0 and 1. That much it shares with a bit. The
difference lies behind the scenes. Each outcome has a weight, called
[its amplitude](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/). The weight is a
complex number, which has a size and a direction. Its size, multiplied by itself, gives
[the chance that a reading will show that outcome](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).

Chances can only add up. Weights
[carry signs](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/), so two routes to the
same outcome may also wipe each other out.

![Two small sums of bars. On the left, two bars with a plus sign make one bar twice as tall. On the right, a bar with a plus sign and an equal bar with a minus sign make 0.](../visuals/09-lesson-cancel.svg)

*Look at the right side: a plus and an equal minus leave nothing. The bars are a simplified picture of the weights. Source:
[Quanta Magazine](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).*

A qubit is in a superposition when
[more than one outcome has weight](https://www.nist.gov/quantum-information-science/quantum-computing-explained). People
often say that it is then
["both 0 and 1 at the same time"](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).
The phrase leaves out what a look does. A reading
[settles the qubit in one state](https://www.nist.gov/quantum-information-science/quantum-computing-explained) and returns
one ordinary bit. The weights themselves never show. When they are equal,
[chance alone decides](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/) which bit it is.
A guess: one run therefore says little, and a program is normally repeated many times so that the results can be counted.

The third read followed doors that close while a chip is designed. Some can be forced open again. Raspberry Pi says that it
[put right a fault in its RP2350 chip](https://www.raspberrypi.com/news/rp2350-a4/) in a later version. By way of comparison,
a reading is a door too, and a stricter one. The weights that were there before it cannot be called back.

## A program that ends with a look

Between the start and that final look come the gates, the small operations of a quantum program. A program made of them is
called [a circuit](https://ar5iv.labs.arxiv.org/html/1801.00862).

It is tempting to picture a machine that tries every answer at once and hands over the best. It does not work that way. With
the same weight on every answer, the final look would
[draw one at random](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/). The skill lies in
arranging the gates so that
[the routes to wrong answers cancel out](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/),
and it has to be done
[before anyone knows which answer is right](https://www.quantamagazine.org/why-is-quantum-computing-so-hard-to-explain-20210608/).

Several qubits can share one state, which is called entanglement. One member of an entangled group, read alone,
[looks like noise](https://www.nist.gov/quantum-information-science/quantum-computing-explained). When the group is highly
entangled, nearly everything there is to know lies
[in how the members relate to each other](https://ar5iv.labs.arxiv.org/html/1801.00862), and it shows only when
[their results are compared](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

This pays for some problems and not for others. Searching N possibilities with no clue takes
[about √N tries where an ordinary computer needs N](https://ar5iv.labs.arxiv.org/html/1511.04206), in the worst case. That
is proven, if only the tries are counted. For factoring large numbers, which would break some cryptography, the gain is
[expected to keep growing with the numbers](https://ar5iv.labs.arxiv.org/html/1511.04206). It is not proven, because the
yardstick is the best ordinary method known, and
[the speed of that one has only been estimated](https://ar5iv.labs.arxiv.org/html/1511.04206). A third hope is to simulate
quantum systems, since ordinary computers cannot follow highly entangled ones,
[as far as anyone knows](https://ar5iv.labs.arxiv.org/html/1801.00862).

A proven gain can still be too small to use. In a [2023 analysis](https://ar5iv.labs.arxiv.org/html/2307.00523), Torsten
Hoefler and colleagues compared an imagined machine with
[10,000 error-corrected qubits](https://ar5iv.labs.arxiv.org/html/2307.00523) to
[a single ordinary chip of that time](https://ar5iv.labs.arxiv.org/html/2307.00523). A gain like √N did not pay off. In their
view it takes [at least a cubic or quartic one](https://ar5iv.labs.arxiv.org/html/2307.00523), which shrinks the number of
steps to its cube root or fourth root.

## What is on the chip

There is more than one way to build a qubit. It can be an ion, which is a charged atom, often
[held above the electrodes of a chip](https://ar5iv.labs.arxiv.org/html/1904.04178). It can be a neutral atom
[in the focus of a laser](https://ar5iv.labs.arxiv.org/html/2006.12326). It can be the spin of an electron, a magnetic
property with two settings, in a spot of silicon
[about 100 nm wide](https://ar5iv.labs.arxiv.org/html/2112.08863), or a ten-thousandth of a millimeter. The kind followed
most closely here is superconducting: an electrical circuit that carries current without resistance once it is cold enough.
[IBM](https://www.ibm.com/quantum/blog/qdc-2026) and
[Google](https://research.google/blog/towards-a-quantum-computer-that-learns-from-its-errors/) both build such chips.

The key part of that circuit is the Josephson junction,
[two pieces of metal with a thin insulator between them](https://www.imec-int.com/en/articles/imec-demonstrates-high-quality-superconducting-qubits-fabricated-cmos-compatible).
In an ordinary oscillating circuit the energy levels are
[evenly spaced](https://ar5iv.labs.arxiv.org/html/1904.06560), like the rungs of a ladder. A guess: the junction makes the
spacing uneven. Each step then answers to a microwave pulse of its own, and one step can be driven without touching the rest.
Such chips typically work at [about 20 mK](https://ar5iv.labs.arxiv.org/html/1904.06560), or 0.02 kelvin. That is a fiftieth of a degree
above absolute zero, the lowest temperature there is.

They are also large. Superconducting qubits measure
[millimeters](https://www.imec-int.com/en/articles/taking-quantum-leap-lab-fab). For comparison, in the second read the gates of 2 nm class
transistors repeat
[about every 48 nm](https://www.tomshardware.com/tech-industry/semiconductors/imecs-2026-roadmap-details-0-3nm-nodes-by-2038-cfet-transistors-become-viable-at-0-7nm-company-redefines-moores-law-as-cell-sizes-gain-importance-for-density),
by a figure of the research center imec reported in June 2026. (Here a gate is the electrode that turns a transistor on and off,
not an operation, and "2 nm" is a label, not a size.)

A guess: much of the making carries over from ordinary chips, though not some materials, the junctions or the testing in the cold. Take yield,
which in the second read was the share of the pieces on a wafer that
[work as specified](https://technav.ieee.org/topic/integrated-circuit-yield/). Imec has made
superconducting qubits on
[wafers 300 mm across](https://ideas.repec.org/a/nat/nature/v634y2024i8032d10.1038_s41586-024-07941-9.html), as it reported
in *Nature* in 2024, and counted
[98.25% of 400 as working](https://pmc.ncbi.nlm.nih.gov/articles/PMC11446867/). Intel's researchers tested silicon devices
with 12 of the spots described above, on wafers cooled to
[1.0 K at the holder](https://ar5iv.labs.arxiv.org/html/2307.04812). On one wafer
[96% passed](https://ar5iv.labs.arxiv.org/html/2307.04812).

But look at what was asked in Intel's test.
[Every contact, gate and spot](https://ar5iv.labs.arxiv.org/html/2307.04812) had to work. Whether they would serve as qubits
was not part of it. A check answers the question it is given, and no other. That will matter again below.

## Left alone, yet under orders

A qubit must be [nearly sealed off from everything around it](https://ar5iv.labs.arxiv.org/html/1801.00862). It must also
take orders, and a way in for an order can be a way in for trouble. Errors come from several sides. The qubit gives up energy
and [sinks to its lowest level](https://ar5iv.labs.arxiv.org/html/1904.06560). Its superposition is spoiled by
[dephasing](https://ar5iv.labs.arxiv.org/html/1904.06560), in which the weights lose their fixed relation to each other. An
operation on one part of the chip [spills over into another](https://ar5iv.labs.arxiv.org/html/1908.09855), which is called
crosstalk. And on one superconducting test chip, cosmic rays, which are particles from space, set off linked errors
[about every ten minutes](https://arxiv.org/abs/2402.03208).

The second read was about control too. In a transistor the gate should rule the current, and nothing
else should. Under it lies a thin film. On leading chips it was cut down
[from about 100 nm to 1.2 nm](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), and
[each further cut lets more electrons slip through](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).
Put side by side, as a comparison and not a measurement, the qubit is the stricter case. A transistor that leaks is still a
switch. A qubit that the outside world gets hold of can lose the state it was meant to keep.

Makers describe their control by its fidelity, which says how close an operation comes to the ideal one. What is missing from
100% is, on average, [the error rate](https://ar5iv.labs.arxiv.org/html/1404.6025). For gates on two qubits, Quantinuum gives
its Helios machine, with 98 trapped ions, an average of
[99.921%](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html) in a *Nature* paper of 2026.
Rigetti gives one of its superconducting systems a median of
[99.5%](https://finance.yahoo.com/technology/ai/articles/rigetti-computing-reports-third-quarter-210500475.html) in a release
of November 2026. Both figures are the makers' own, and no repeat by outsiders was found. A guess: the two should not be ranked,
since one is an average and the other a median.

Such numbers sound close to perfect, but a long program wears them down. A guess: multiply 99.921% by itself 1,000 times, and
about 45% is left. With 99.5% it is less than 1%. That would be the chance that 1,000 two-qubit gates all succeed, if nothing
else went wrong.

Computing with parts that fail is not new. ENIAC, in the first read, depended on
[about 18,000 vacuum tubes](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78), and every day or two
[one of them failed and had to be swapped](https://www.computerhistory.org/revolution/birth-of-the-computer/4/78). On today's
best quantum machines, by the account of the US standards institute NIST,
[about one operation in a thousand](https://www.nist.gov/quantum-information-science/quantum-computing-explained) goes wrong.
Tubes are parts and operations are events, so the two figures can only stand side by side. The repair is different as well. A
dead tube could be replaced. A look at a spoiled state would only spoil it further, and there is no spare.

## Asking without looking

There is no spare because quantum physics
[rules out an exact copy](https://ar5iv.labs.arxiv.org/html/0905.2794) of a state that nobody knows. Help comes from
entanglement. A group of entangled physical qubits, the ones that are really on the chip,
[carries a single logical qubit between them](https://ar5iv.labs.arxiv.org/html/2408.13687). The logical one is the protected
one.

![Twelve small circles in a frame, marked many physical qubits. An arrow marked hold together leads to one large circle, marked one logical qubit.](../visuals/09-lesson-one-from-many.svg)

*Follow the arrow: many physical qubits together hold one logical qubit. The number twelve is only an illustration. Source:
[Google's paper](https://ar5iv.labs.arxiv.org/html/2408.13687).*

Extra qubits in the group ask the questions. Again and again they
[check a parity](https://ar5iv.labs.arxiv.org/html/2408.13687), which in the simplest kind tells whether the number of
ones in a small set is even or odd. For two qubits the question is only whether they match. It is like asking two people whether their cards have the
same color, without asking for the color. The answer can betray an error and still
[keep the stored state hidden](https://ar5iv.labs.arxiv.org/html/0905.2794). An ordinary computer, called the decoder, then
[infers from the answers what went wrong](https://ar5iv.labs.arxiv.org/html/2408.13687).

Such a scheme is called a code. How many errors it can put right depends on its distance, a number that grows with the
group. Distance 7 is enough for [three](https://ar5iv.labs.arxiv.org/html/0905.2794). In Google's code that takes
[97 physical qubits](https://ar5iv.labs.arxiv.org/html/2408.13687). The other 4 of its 101
[deal with states that have leaked above 0 and 1](https://ar5iv.labs.arxiv.org/html/2408.13687).

A larger group also has more places where something can fail. Size therefore helps only
[below a threshold](https://ar5iv.labs.arxiv.org/html/2408.13687), when physical errors are rare enough. From there on, each
step of two in distance cuts the failures
[by about the same factor again](https://ar5iv.labs.arxiv.org/html/2408.13687). By Google's account its factor was
[2.14](https://arxiv.org/abs/2408.13687), and the group of 101 failed at a rate of
[0.143% per cycle](https://ar5iv.labs.arxiv.org/html/2408.13687), a cycle being one round of checks. The effect has been seen
elsewhere too. The Chinese university USTC reported
[a factor of 1.40](https://quantumcomputingreport.com/ustcs-zuchongzhi-3-2-achieves-below-threshold-qec-milestone/) on a chip
of its own, in a reviewed paper of December 2025.

In October 2026 Quantinuum, with trapped ions, reported a larger factor,
[about 12](https://arxiv.org/html/2610.24077), and about
[5 failures in a million cycles](https://arxiv.org/html/2610.24077) at distance 7. The limits belong beside the number. This
is a preprint, and the rate rests on [only 3 failures](https://arxiv.org/html/2610.24077). One cycle takes
[about a fifth of a second](https://postquantum.com/industry-news/quantinuum-color-code-helios/), by the analyst Marin
Ivezic's reading of a chart in it.

All of this is storage. Computing is another matter. For operations on two logical qubits, the same preprint gives about
[7 failures in 100,000](https://arxiv.org/html/2610.24077), at the smaller distance of 5. USTC and Tsinghua, another Chinese
university,
[ran gates on logical qubits](https://pandaily.com/ustc-tsinghua-zuchongzhi-3-2-surface-code-logical-operations-science) of a
superconducting chip, in work that *Science* published in December 2026. Their logical two-qubit gate had an average fidelity
of [0.643](https://arxiv.org/html/2607.01473), where 1 would be ideal. No runs were thrown out to get it. The two results
measure different things, so they are no ranking.

The first read followed a bill that moves on as limits are removed. When processors turned from faster clocks to more
cores, for example, the full gain went
[only to software rewritten to work in parallel](https://spectrum.ieee.org/the-trouble-with-multicore). By comparison, error
correction moves a bill as well: fewer errors are paid for in qubits. For one error in a million cycles, each logical qubit in Google's code would
need [1,457 physical ones](https://ar5iv.labs.arxiv.org/html/2408.13687), by an estimate that the company drew from the trend
of its own experiment. Another part of the bill goes to ordinary electronics.

## The ordinary chips around it

Something has to send the pulses and record the replies. In a superconducting machine that is typically done by
[racks of ordinary instruments](https://arxiv.org/html/2601.03922v1) outside the refrigerator, with
[more than one cable](https://arxiv.org/html/2601.03922v1) to every physical qubit.

![On the left, outside a refrigerator, stand two boxes: control electronics, and the decoder, an ordinary computer. Cables lead from the control electronics into the refrigerator, straight to the quantum chip or, by a dashed way, through control chips in the cold. On the quantum chip, yellow circles hold the state and pink circles run the checks.](../visuals/09-lesson-warm-to-cold.svg)

*White boxes are ordinary electronics, and the circles are qubits. The dashed way is used only in some designs. The picture is
simplified. Sources: [racks and cables](https://arxiv.org/html/2601.03922v1),
[20 mK](https://ar5iv.labs.arxiv.org/html/1904.06560), [checks and decoder](https://ar5iv.labs.arxiv.org/html/2408.13687),
[a test at 4 K](https://www.intc.com/news-events/press-releases/detail/1429/intel-debuts-2nd-gen-horse-ridge-cryogenic-quantum-control).*

Names from the earlier reads return here. QICK, an open-source controller for qubits, uses a chip that
[combines an FPGA with radio-frequency converters](https://arxiv.org/abs/2110.00557), which turn numbers into signals and
back. An FPGA has
[circuits that can be changed after manufacture](https://www.wevolver.com/article/fpga-vs-microcontroller). In the third read,
designers used such chips to try out a design before it was made. On QICK's chip,
[Arm cores run Linux](https://ar5iv.labs.arxiv.org/html/2110.00557), while a small processor
[sends out instructions at set times](https://ar5iv.labs.arxiv.org/html/2110.00557). Another project, RISC-Q, is software that
writes designs for controllers. They [run code for RISC-V](https://arxiv.org/html/2505.14902v1), an open list of processor
commands that the earlier reads met. Microcontrollers help in laboratories: US researchers built a timing controller for
experiments from [a Raspberry Pi Pico](https://arxiv.org/html/2406.17603v1). Driving the gates of a quantum computer is
another job, and the search behind this read found no off-the-shelf microcontroller that does it.

The decoder has to keep up with the checks. Google's ran on
[a workstation](https://ar5iv.labs.arxiv.org/html/2408.13687), and for a distance-5 code its answers came
[63 µs](https://ar5iv.labs.arxiv.org/html/2408.13687) late on average, while a cycle lasts 1.1 µs. (1 µs is a millionth of a
second.) A steady delay is one thing. A backlog is another: if checks came in faster than they were worked through, they
would pile up. Decoding needs [fast ordinary hardware](https://ar5iv.labs.arxiv.org/html/2408.13687). In a preprint of October
2025, IBM described a decoder on an FPGA that takes
[less than 1 µs per cycle on average](https://arxiv.org/html/2510.21600v1), for one code and with physical error rates below
0.3%. By then it had been tested with [artificial data](https://arxiv.org/html/2510.21600v1) only.

The cables are a limit as well. Shiro Kawabata of Hosei University argues that more of the same will not do for
[100,000 to a million physical qubits](https://arxiv.org/html/2601.03922v1). He names
[heat, wiring, space and cost](https://arxiv.org/html/2601.03922v1) among the reasons. Control chips inside the refrigerator
could [save some of the cables](https://arxiv.org/html/2601.03922v1). In an early test, IBM says, such chips drove
[about half of the two-qubit gates](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling) on one processor, and warm
electronics [did the one-qubit gates](https://www.ibm.com/quantum/blog/path-to-ibm-quantum-starling).

The fourth read asked who else has to deliver for the name on a chip. The question fits here too. PsiQuantum, which builds
qubits from light, has its chips made by
[GlobalFoundries](https://www.financialcontent.com/article/bizwire-2026-12-9-psiquantum-and-globalfoundries-expand-silicon-photonics-partnership-to-advance-utility-scale-quantum-computing).
Hitachi, by a trade report of July 2026, is planning qubit chips
[together with Intel, for Intel's 18A process](https://www.trendforce.com/news/2026/07/27/news-intel-18a-gains-external-adopter-hitachi-for-silicon-quantum-chip-project-1000-qubit-system-targeted-for-fy2030/).
A plan is not yet a chip.

## Who checked the claim?

Now to the headline. Here is the puzzle, as plain logic, for tasks like those told below. If an ordinary computer can quickly repeat what a quantum chip did,
it can check the answer, but then the task was not beyond ordinary computers. If it cannot, that check is missing.

Designers of ordinary chips have it easier. They can try a processor on a simulator before it exists. In one set of tests a
simulator called gem5 took [about 29,000 times as long](https://ar5iv.labs.arxiv.org/html/2011.04567) as the real machine.
That is slow, but it can be done. Highly entangled systems, as said above, are something that ordinary
computers cannot follow, as far as anyone knows.

Even so, a single experiment can still lie within their reach. Ordinary computers have caught up with several claims.

In 2019 Google reported in *Nature* that its Sycamore chip had sampled random circuits. It ran circuits of randomly chosen
gates and collected the results. By Google's account, a million samples took
[200 seconds, against an estimated 10,000 years](https://arxiv.org/html/2406.18889v1) for ordinary computers. Another team, in
[a reviewed paper](https://repository.sutd.edu.sg/esploro/outputs/journalArticle/Leapfrogging-Sycamore-harnessing-1432-GPUs-for/9912745509846)
posted in 2024, used 1,432 graphics chips, ordinary processors that do many sums at once. These produced
[3 million samples in 86.4 seconds](https://arxiv.org/html/2406.18889v1). For as many, Sycamore had needed
[600](https://arxiv.org/html/2406.18889v1).

In June 2023 IBM reported in *Nature* accurate results from 127 physical qubits, on circuits
[too large for brute force](https://ideas.repec.org/a/nat/nature/v618y2023i7965d10.1038_s41586-023-06096-3.html), that is,
for a simulation without shortcuts. [A reviewed paper of 2024](https://arxiv.org/abs/2306.14887) describes an ordinary method.
For the quantities tested, it could run on a laptop, and its results were
[more accurate than the chip's](https://ar5iv.labs.arxiv.org/html/2306.14887).

In October 2025 Google reported, again in *Nature*, a physics calculation called Quantum Echoes on
[65 qubits](https://spectrum.ieee.org/quantum-echoes) of its Willow chip. It ran, the company said,
[13,000 times faster](https://blog.google/innovation-and-ai/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/)
than a leading supercomputer could with the best ordinary method. Two preprints answered in December 2026. One, written
mostly at NVIDIA, gives two hours for each circuit on Willow and
[only seconds on four graphics chips](https://arxiv.org/html/2612.25068). The other simulated the 65-qubit case as well, and
[questions whether tests of this kind can prove an advantage](https://arxiv.org/abs/2612.17283).

Losing the race does not make a chip wrong. For Sycamore, a Chinese team
[computed the exact odds of the outputs](https://ar5iv.labs.arxiv.org/html/2212.04749), in a reviewed paper of 2024, and found a fidelity of 0.191%, where
0.224% had been estimated. Both are far below the figures for single gates, since a whole circuit wears fidelity down. But they lie
close together, which supports the estimate of the chip's accuracy. The NVIDIA preprint
[agrees with Google's 65-qubit signals](https://arxiv.org/html/2612.25068), allowing for noise. For IBM the support is
partial: one preprint [agreed well](https://arxiv.org/abs/2306.16372) with the results, and a later reviewed paper by its
authors [found inaccuracies](https://arxiv.org/abs/2308.05077) in them. None of this supports a lead over ordinary computers.

The third read had a warning about such mix-ups. Intel's Pentium could test its own table of ready-made values, and the test
missed the fault in it. By Ken Shirriff's analysis, the error lay in
[what the table was supposed to contain](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html). A test of the
table was not a test of the intention behind it. In the same way, a test of accuracy is not a test of speed.

## Claims that remain open

D-Wave's machine [does not work with gates](https://ar5iv.labs.arxiv.org/html/1803.03372). The user turns a problem into
settings, and the machine should then come to rest
[at the lowest-energy answer or near it](https://docs.dwavequantum.com/en/latest/quantum_research/quantum_annealing_intro.html).
In *Science* in 2025 the company said that it had simulated spin glasses, a kind of magnetic material, more accurately than
[rival approximations could in a practical time](https://arxiv.org/abs/2403.00910). In 2026 another *Science* paper, using ordinary computers,
[made smaller errors on two patterns of links between the magnets, and similar ones on a third](https://arxiv.org/html/2503.05693v4).
D-Wave answered that its result stands, because the other team had
[skipped the hardest cases](https://finance.yahoo.com/sectors/technology/articles/d-wave-quantum-supremacy-result-180000643.html)
and some of the patterns and measurements. A preprint of September 2026 then
[came close to the machine](https://arxiv.org/abs/2609.01719) on one hard case, but it needed
[hundreds of graphics-chip hours, against seconds](https://arxiv.org/html/2609.01719). (One such hour is one graphics chip at work
for an hour.)

With Microsoft the open question is more basic: has its kind of qubit been shown to exist? By a company preprint, the design
relies on [Majorana states, at the ends of superconducting wires](https://arxiv.org/html/2502.12252), and built-in protection
from noise [is the aim](https://arxiv.org/abs/2502.12252). In February 2025 the company presented Majorana 1, a chip built, it
says, on
[a topological superconductor](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/),
the material meant to carry those states. A related paper in *Nature*
[left open](https://arxiv.org/html/2401.09549v3) whether the states it had seen were of the right kind.
[The review file](https://physicsworld.com/?p=119973) published beside it says that the results are no evidence for Majorana
states.

In June 2026 *Nature* published
[a critique by the physicist Henry Legg](https://www.networkworld.com/article/4189610/researchers-cast-new-doubt-on-microsofts-quantum-computing-advance.html),
who sees other effects that could explain the results, and faults the analysis rather than the raw data. In the same journal
[Microsoft replied](https://www.scientificamerican.com/article/top-quantum-computer-expert-claims-microsofts-topological-qubit-doesnt-hold-up/)
that its measurements justify the claim. A newer chip, Majorana 2, has not settled the matter. Its paper is
[a preprint](https://arxiv.org/abs/2606.03884). A working qubit would have to show two kinds of measurement, and by Ivezic's
reading the paper has [only one](https://postquantum.com/industry-news/microsoft-majorana-2-analysis/). A preprint of 2025
had reported [both for Majorana 1](https://arxiv.org/abs/2507.08795), and by his account that was
[criticized as well](https://postquantum.com/industry-news/microsoft-majorana-2-analysis/).

One claim seems to have met no answer yet. Quantinuum says that Helios ran random circuits that ordinary computers are
[nowhere near able to simulate](https://ideas.repec.org/a/nat/nature/v655y2026i8121d10.1038_s41586-026-10676-4.html). The paper,
with the US laboratory Sandia, appeared in
[*Nature* in June 2026](https://newsreleases.sandia.gov/in-the-mountain-west-a-quantum-computing-collaboration-announces-major-results/).
Neither outside support nor a challenge was found, which describes the search and not the result. IBM's three claims of July
2026, in [papers not yet reviewed](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage), are left to the full section.
Two of them have been challenged.

Who, then, vouches for a claim? The fourth read put that question to chip factories. TSMC says that its 2 nm process is
[in volume production](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/). An
outside firm, in work that it calls preliminary,
[identified the process in an Apple chip](https://www.techinsights.com/blog/apple-a20-pro-tsmc-2nm-processor-analysis). For
Intel's 18A process the witness was a supplier. ASML said that Intel was
[making some of its chips in high volume](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips) with
ASML's newer machines. The first is a look from outside, and the second is not. In this read, error correction has an outside witness of
another kind: USTC saw Google's effect on a chip of its own. A journal's review
judges the paper. It does not repeat the work.

## What a number leaves out

Three things are easily lost on the way to a headline.

The first is what was counted. Researchers led by Timothy Proctor put it in five words:
["more qubits is not enough"](https://arxiv.org/html/2407.08828v2). A count says nothing about how well the qubits work. It
can also be made in more than one way. IBM's next processor, a plan announced in November 2026, is to have
[520 programmable qubits](https://www.ibm.com/quantum/blog/qdc-2026) and
[2,034 physical ones in all](https://newsroom.ibm.com/2026-11-11-ibm-quantum-nighthawk-demonstrates-new-levels-of-speed-and-quality,-with-plans-to-scale-beyond-1,000-qubits-in-2027).

The second is what was thrown away. In
[September 2026](https://infleqtion.com/infleqtion-achieves-30-entangled-logical-qubits-on-its-sqale-quantum-computer/)
Infleqtion said that it had made
[30 logical qubits out of 80 physical ones](https://ir.infleqtion.com/news-events/press-releases/detail/219/infleqtion-reports-third-quarter-2026-record-revenue-results-achieves-30-logical-qubit-milestone-and-maintains-full-year-revenue-guidance).
Ivezic writes that runs which failed a check
[were left out](https://postquantum.com/industry-news/infleqtion-30-logical-qubits/).
[Other experiments](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage) do this too. Noticing an error is not the same
as putting it right.

![Ten squares stand for ten runs of one experiment. Three are yellow, for runs that passed a check and were kept. Seven are crossed out, for runs that were thrown away.](../visuals/09-lesson-discard.svg)

*Count the yellow squares: only those runs were kept. The numbers are invented. Source:
[IEEE Spectrum, on discarding failed runs](https://spectrum.ieee.org/ibm-verifiable-quantum-advantage).*

The third is whether anything was run at all. In May 2025 Craig Gidney of Google estimated what it would take to
break RSA, a kind of encryption, at a key length of 2,048 bits:
[less than a week, on fewer than a million physical qubits](https://arxiv.org/abs/2505.15917), if
[gates fail once in a thousand times](https://arxiv.org/abs/2505.15917). In October 2026 two companies named lower numbers of qubits,
for other machines: [Iceberg Quantum](https://www.iceberg-quantum.com/blog/releases/pinnacle-1-2/) in a web post, and
[Alice & Bob](https://arxiv.org/html/2610.37839) in a preprint. All three are
[calculations, not demonstrations](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/), and no
reviewed version of them was found. The best machines of today, says NIST, have
[hundreds of physical qubits](https://www.nist.gov/quantum-information-science/quantum-computing-explained).

Could one agreed test help? In the first read, low-power microcontrollers got one in
[March 2014](https://eembc.org/press/pressrelease/140304.htm). The president of the group behind it called it a tool for
getting ["to the truth of the manufacturer's claims"](https://design-reuse.com/news/34078/eembc-benchmark-ultra-low-power-microcontroller.html).
Quantum machines have a score called quantum volume, a single number for
[how many qubits there are, their quality and their links](https://quantum-journal.org/papers/q-2022-05-09-707/). Researchers
at Los Alamos tested 24 machines, and in their reviewed paper of 2022 the scores were typically
[below those that the makers had reported](https://arxiv.org/abs/2203.03816). But the score depends on
[an ordinary computer that simulates the circuits](https://arxiv.org/html/2407.08828v2). Where that stops working, the score
stops too. The puzzle from above is back.

## Where things stand

Will quantum machines take over? As of December 2026, NIST says no. In its view
[ordinary computers will stay](https://www.nist.gov/quantum-information-science/quantum-computing-explained), and the two
kinds [could work together](https://www.nist.gov/quantum-information-science/quantum-computing-explained). The search behind
this read found no independently confirmed case of useful work that only a quantum computer could do. A search can miss things,
so this is weak evidence. Could any approach
[be worth its cost](https://www.darpa.mil/news/2026/four-more-teams-enter-quantum-benchmarking-initiative-final-stage) by
2033? DARPA, a US agency, is still running tests to find out.

The companies have plans of their own. IBM plans a machine called Starling for
[2029](https://www.ibm.com/quantum/blog/qdc-2026), and Microsoft a scalable quantum computer
[by the same year](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/). Plans
are not evidence, and they
[can change](https://news.microsoft.com/source/features/innovation/majorana-2-microsoft-discovery-agentic-ai/). A first module
of Starling, [Kookaburra](https://www.ibm.com/roadmaps/quantum/2026/), stood on IBM's roadmap for 2026. Ivezic
[did not find it](https://postquantum.com/engineering-news/ibm-quantum-roadmap-kookaburra/) in the company's announcements of
November.

A guess: success would give these machines a place like that of the accelerators in the first read, blocks built for one kind
of work. A few narrow jobs would go to them, and everything else would stay with ordinary processors.

Each of the earlier reads had a thread: a bill that moves, a small thing that must be controlled, doors that close, others who
have to deliver. All four run through a quantum chip as well, and a fifth is added. What it holds has to be checked without
a look.

So here is something to think about. Suppose a quantum computer gives an answer that matters, and no ordinary computer can
repeat it. What would have to be shown before anyone relied on it?

Looked up on December 23 and 24, 2026.
