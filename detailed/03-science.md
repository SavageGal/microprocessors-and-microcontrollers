# The science inside a chip

**In short:** A chip is a very large number of switches, and each switch is a strip of
silicon whose conductivity a nearby electrode controls. Making the switches smaller
once made them faster and cheaper to run at the same time. That bargain failed in the
2000s, because a transistor cannot be turned off sharply enough for its voltage to keep
falling. Since then engineers have changed the transistor's materials, then its shape,
to win back control. The limits that matter most now are leakage, heat, the resistance
of very thin wires, and memory cells that have almost stopped shrinking. Names such as
"3 nm" describe none of this and are not measurements.

## Bands, doping and junctions

In a crystal, the energy levels open to electrons
[crowd together into bands](https://truenano.com/PSD20/chapter2/ch2_3.htm). What matters
is how full the bands are and how far apart. Electrons in a full band
[have no free level to move up to](https://truenano.com/PSD20/chapter2/ch2_3.htm), so they
carry no current. If the next band is far away, the crystal is
[an insulator](https://truenano.com/PSD20/chapter2/ch2_3.htm). In a semiconductor the gap is
[small enough for some electrons to cross](https://truenano.com/PSD20/chapter2/ch2_3.htm).
The band gap is the price of conduction: an electron held by its atom carries no current until
[it receives at least that much energy](https://www.pveducation.org/pvcdrom/pn-junctions/band-gap).

Three consequences matter to a designer.

- **Doping sets the number of carriers.** Phosphorus atoms
  [turn silicon n-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/),
  because they [release mobile electrons](https://truenano.com/PSD20/chapter2/ch2_6.htm).
  Boron [turns it p-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/),
  because it [releases holes](https://truenano.com/PSD20/chapter2/ch2_6.htm), which are
  gaps that [act like positive charges](https://truenano.com/PSD20/chapter2/ch2_3.htm). For the usual shallow dopants,
  [each impurity atom supplies one carrier](https://truenano.com/PSD20/chapter2/ch2_6.htm).
  The price is speed: in heavily doped silicon, the same field
  [moves carriers more slowly](https://truenano.com/PSD20/chapter2/ch2_7.htm).
- **Heat can override doping.** Make silicon hot enough and carriers from the crystal itself
  [swamp those from the dopant](https://truenano.com/PSD20/chapter2/ch2_6.htm). Guess: this
  is one reason why a chip has a maximum junction temperature.
- **Junctions insulate.** Where p-type meets n-type silicon, carriers near the boundary
  [spread across it and leave a zone with almost none](https://truenano.com/PSD20/chapter4/ch4_2.htm).
  Transistors use this. Biased in the blocking direction, such junctions
  [stop the source and drain from shorting to the silicon around them](https://truenano.com/PSD20/chapter7/ch7_1.htm).
  The insulation is not perfect, because
  [new carriers keep appearing](https://truenano.com/PSD20/chapter4/ch4_4.htm) and produce
  some current.

## How a MOSFET switches

The gate of a metal-oxide-semiconductor field-effect transistor (MOSFET) never touches the
silicon: [a layer of oxide lies between them](https://truenano.com/PSD20/chapter7/ch7_1.htm).
In an n-channel device, a positive gate voltage draws in electrons until
[the p-type surface behaves as n-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
This inversion layer, [about 10 nm thick](https://truenano.com/PSD20/chapter7/ch7_1.htm),
joins source to drain. In this simple picture, keeping the switch on costs
[no steady current through the gate](https://truenano.com/PSD20/chapter7/ch7_1.htm). Very
thin insulators do leak, as described below.

![A flat n-channel transistor seen from the side and switched on. The gate is at the top, with the oxide below it, and a thin pink channel at the surface of the silicon joins the source on the left to the drain on the right.](../visuals/03-lesson-transistor-cut.svg)

*Nothing is to scale. Sources: [truenano.com](https://truenano.com/PSD20/chapter7/ch7_1.htm), [a 2017 MIT course](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).*

**Threshold voltage** is the gate voltage at which this happens.
[Three terms add up to it](https://truenano.com/PSD20/chapter7/ch7_4.htm): one set by the
silicon, one dropped across the oxide, and the flatband voltage, which
[charge in the oxide shifts](https://truenano.com/PSD20/chapter7/ch7_4.htm). Designers can
move it. In an n-channel device, heavier doping
[makes the switch harder to turn on](https://truenano.com/PSD20/chapter7/ch7_4.htm), and
[biasing the silicon underneath](https://truenano.com/PSD20/chapter7/ch7_4.htm) has an
effect too.

**Drive current** is highest when the channel is
[wide and short](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
The gain has a ceiling, because carriers have
[a top speed, however strong the field](https://truenano.com/PSD20/chapter2/ch2_7.htm).

**Turn-off** is the difficult part. Below threshold the current does not stop. Each equal
step down in gate voltage
[divides it by the same amount](https://iue.tuwien.ac.at/phd/stockinger/node13.html).
The measure of this is the subthreshold swing:
[the gate voltage needed to change the current tenfold](https://iue.tuwien.ac.at/phd/stockinger/node13.html).
Physics sets a floor of
[about 60 mV at room temperature](https://ar5iv.labs.arxiv.org/html/1811.09146), and
[no conventional bulk transistor reaches it](https://iue.tuwien.ac.at/phd/stockinger/node13.html).
Kin Cheung of the US standards institute NIST wrote in 2010 that
[most people take the floor to be absolute](https://www.nist.gov/publications/60-mvdec-300-k-limit-mosfet-subthreshold-swing).
He proposed a way under it, which is
[a source with a specially shaped set of electron states](https://www.nist.gov/publications/60-mvdec-300-k-limit-mosfet-subthreshold-swing).

Guess, worked out from that floor: lowering the threshold by 120 mV multiplies the
off-state current by up to 100. With a more ordinary swing of 90 mV, it is about 20 times.
Leakage of this kind
[helped to hold the threshold up](https://iue.tuwien.ac.at/phd/stockinger/node13.html).

Short channels make it worse. When the drain sits close to the source, its voltage
[helps carriers over the energy barrier](https://iue.tuwien.ac.at/phd/gehring/node14.html)
that only the gate should control. Because of this effect, called drain-induced barrier
lowering, [a shorter transistor turns on at a lower gate voltage](https://iue.tuwien.ac.at/phd/gehring/node14.html).

## Why complementary logic won

Complementary MOS (CMOS) joins an n-channel network and a p-channel network to each output.
In a settled gate, [only one of the two is on](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
In this simple picture, once the output reaches its final voltage,
[the current dies away](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
C. T. Sah and Frank Wanlass showed in 1963 that such a circuit, left idle,
[hardly drew on its supply](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/).
The outputs also swing across
[almost the full supply range](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/),
which leaves more room for noise.

At first CMOS [could not match its rivals' performance](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/).
Digital watches and other goods that ran on batteries
[gave it its first big sales](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/).
The gap had closed by 1978,
[helped by silicon gates and smaller features](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/).
Heat then decided the matter, because
[no rival coped better with crowded chips](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/):
a frugal circuit could be
[packed densely without running too hot](https://www.computerhistory.org/revolution/digital-logic/12/279).

Guess: the cost is area, since each input has to drive a transistor in both networks.

## From gates to a clocked machine

Any logic function that can be listed in a table can be
[built as a set of ANDs feeding an OR](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/),
with inverters where needed. In fact
[two-input NAND gates alone are enough](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c4/c4s1/).
The interesting question is how fast.

**Arithmetic** shows the trade. In a ripple-carry adder the carry passes through every
bit, so [delay climbs in step with the width](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
A carry-select adder spends more circuitry, and its delay
[grows only with the logarithm of the width](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
At 32 bits, by the count in one MIT course, doubling the circuitry
[buys roughly a 2.5-fold gain in speed](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).

**Storage** comes from feedback. Two inverters in a loop settle one way or the other and
stay there, so [the loop remembers one bit](https://computationstructures.org/notes/sequential_logic/notes.html).
An edge-triggered register
[pairs two such storage loops](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/),
called latches, and
[copies its input at the instant the clock rises](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/).

**The clock** then obeys two rules. Data must be steady for the setup time
[before the edge](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/)
and for the hold time
[after it](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/).
So the clock period has to fit in the setup time as well as
[the delays of the register and of the slowest logic path](https://computationstructures.org/notes/sequential_logic/notes.html),
while the fastest path must
[not disturb the next register before its hold time is over](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/).
Guess: this is why a setup failure can be cured by a slower clock and a hold failure
cannot, since the period does not appear in the second rule.

**Metastability** is what happens when an outside signal ignores those rules. The loop can
balance [between its two states](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c6/c6s1/),
and it may then take
[any length of time to fall one way](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c6/c6s1/).
A perfect synchroniser
[cannot be built](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c6/c6s1/).
But each extra moment of waiting
[shrinks the risk by a constant factor](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c6/c6s1/),
so designers buy time by
[passing the signal through one more register](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c6/c6s1/).

## Three ways to hold a bit

Static RAM (SRAM), dynamic RAM (DRAM) and flash store a bit as a circuit state, as charge
that leaks, and as charge that is trapped.

| | SRAM | DRAM | Flash |
| --- | --- | --- | --- |
| Where the bit is | [Two inverters in a loop](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [Charge on a capacitor](https://ar5iv.labs.arxiv.org/html/1807.05102) | [Charge that shifts a transistor's threshold](https://ar5iv.labs.arxiv.org/html/1711.11427) |
| Size | [Six transistors](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [About a twentieth of the SRAM area](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | Not compared here |
| Read time | [No more than a few nanoseconds](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [Tens of nanoseconds](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | [NOR type: like DRAM](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/); [NAND type: about 10 µs](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) |
| Main weakness | Area | [Charge leaks away](https://ar5iv.labs.arxiv.org/html/1807.05102) | [Slow writes](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) and [wear](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) |

The times are typical values from a 2017 MIT course, not limits.

**DRAM** pays for its small cell twice. Opening a row
[empties its cells](https://ar5iv.labs.arxiv.org/html/1807.05102), so the chip must
[refill them](https://ar5iv.labs.arxiv.org/html/1807.05102) every time. Leakage also forces
a refresh, and
[64 ms is the usual gap between two refreshes of a row](https://ar5iv.labs.arxiv.org/html/1807.05102)
in DDR3 memory.

**Flash** keeps its data
[with the power off](https://ar5iv.labs.arxiv.org/html/1711.11427). In the classic design the
charge is marooned on
[a floating gate](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/),
an electrode with insulator on all sides. Getting it there takes
[a high voltage](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/).
In NAND flash the electrons
[tunnel through the oxide](https://ar5iv.labs.arxiv.org/html/1711.11427), a quantum effect.
Charge slips through that oxide more easily
[once repeated cycles have worn it](https://ar5iv.labs.arxiv.org/html/1711.11427).

How long flash lasts depends heavily on its type. The MIT course gives
[100,000 to 1,000,000 guaranteed writes](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/).
A 2017 review of errors in flash drives gives far less for NAND flash made at 15 to 19 nm: about
[3,000 cycles with two bits in each cell, and 1,000 with three](https://ar5iv.labs.arxiv.org/html/1711.11427).
NAND flash also cannot be overwritten in place. Old data
[has to be cleared first](https://ar5iv.labs.arxiv.org/html/1711.11427), and that is done
[a whole block at a time](https://ar5iv.labs.arxiv.org/html/1711.11427). Floating gates are
themselves giving way. By 2023, cells that hold the electrons
[in an insulator instead](https://www.techtarget.com/searchstorage/tip/Charge-trap-technology-advantages-for-3D-NAND-flash-drives),
called charge-trap cells, made up
[most of the flash from Samsung, Micron, SK Hynix and Kioxia](https://www.techtarget.com/searchstorage/tip/Charge-trap-technology-advantages-for-3D-NAND-flash-drives).

None of the three is large, fast and cheap at once, so by the MIT course's account
[a computer has to mix several kinds](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/).
Guess: the reason is physical. A bit that is easy to change is hard to keep, and a bit
that restores itself needs more transistors.

Two newer types,
[magnetic RAM (MRAM) and resistive RAM (RRAM)](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/),
hold a bit as a high or low resistance: in MRAM
[the magnetic direction of one layer decides which](https://ar5iv.labs.arxiv.org/html/2001.05463),
and in the filament type of RRAM it depends on
[a tiny conducting path that can be joined or broken](https://arxiv.org/html/2505.06809v1).

## What sets speed: gates, then wires

A logic output changes along
[a resistance-capacitance (RC) curve](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
The wire [adds to both parts](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
Smaller transistors
[switch faster](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
Wires do the opposite, because
[a thinner line resists current more](https://semiengineering.com/slower-metal-bogs-down-soc-performance).

By 2020 a new process no longer delivered its transistors' full gain in speed, because
[its wires were slower](https://semiengineering.com/slower-metal-bogs-down-soc-performance).
Rado Danilak, head of the chip company Tachyum, said in 2020 that a millimetre of wire had
gone from [about 100 ps of delay to 1,200 ps](https://semiengineering.com/slower-metal-bogs-down-soc-performance)
in roughly 20 years. Guess: at 4 GHz, where a cycle lasts 250 ps, his figure means nearly
five cycles to cross one millimetre, unless the wire is made wider or is broken up by
amplifying gates. Arm Research reported in 2021 that in very small processes a wire could
resist current
[to a similar degree as the transistor driving it](https://developer.arm.com/community/arm-research/b/articles/posts/buried-interconnects-for-signal-routing).
For the wires that run through SRAM arrays, it put the rise in resistance from 16 nm to 3 nm at
[2 to 3.5 times](https://developer.arm.com/community/arm-research/b/articles/posts/buried-interconnects-for-signal-routing).

Geometry is only half of it. Copper itself becomes much more resistive once a wire is
narrower than
[the 40 nm or so that an electron travels between collisions](https://semiengineering.com/the-end-of-copper-interconnects/).
Samsung's Jun Hwan Moon and colleagues reported
[roughly ten times the resistance that bulk copper would give](https://semiengineering.com/the-end-of-copper-interconnects/)
in lines under 10 nm wide. In a 10 nm line,
[just 2 to 4 nm is left for the copper itself](https://semiengineering.com/the-end-of-copper-interconnects/).
The rest goes to a barrier film around the metal, which
[does not work if it is thinner than 3 to 4 nm](https://semiengineering.com/the-end-of-copper-interconnects/).
At widths of 17 nm and less,
[ruthenium becomes the better conductor](https://semiengineering.com/the-end-of-copper-interconnects/).
The research centre imec places the growing trouble with RC delay at wires that repeat
[every 20 nm or less](https://www.imec-int.com/en/articles/imec-demonstrates-semi-damascene-interconnects-fully-self-aligned-vias-18nm-metal-pitch).

![The cut end of a wire 10 nm wide. A pale barrier film fills most of it, and a small yellow core of copper, 2 to 4 nm wide, is left in the middle.](../visuals/03-lesson-wire.svg)

*The width is drawn to scale, with 3.5 nm of film on each side. The height and the square shape are only an illustration. Source: [Semiconductor Engineering](https://semiengineering.com/the-end-of-copper-interconnects/).*

## Where the power goes

**Switching power** is
[frequency times capacitance times voltage squared](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/)
for each node that charges and discharges. The square makes voltage the strongest lever. At
1 V a circuit uses
[less than a tenth of the power](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/)
that it would at 3.3 V, if its frequency and capacitance stay the same. Nothing switches inside
[a block whose inputs are held still](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/),
which saves the switching power of idle logic.

**Leakage power** is
[the cost of simply being switched on](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
One part is the subthreshold current described above,
[the price of each cut in threshold](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
Another is
[tunnelling through the gate insulator](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
In 2007 Dian Yang of Apache Design Systems, which sold a power-integrity tool, claimed that
leakage took
[over half of total power](https://www.electronicdesign.com/technologies/power/article/21777570/stanch-the-bleeding-of-leakage-power-at-65-nm)
at what he called deep-submicron nodes. No independent measurement was found for this section.

**Heat** ties the two together. Leakage warms the chip, and
[a warmer chip leaks more](https://spectrum.ieee.org/hot-chips). A chip
kept too hot for long can
[lose some performance for good](https://spectrum.ieee.org/hot-chips), and its most
time-sensitive signals [may lag](https://spectrum.ieee.org/hot-chips).

Guess: total watts are often less of a problem than watts in one place, because heat must
spread before a cooler can remove it. James Myers of imec simulated two future processes,
which imec calls A10 and A5, and found
[12 to 15% more power per unit area](https://spectrum.ieee.org/hot-chips) in the later one.
Unless the voltage is cut, he projects that this
[adds 9 °C](https://spectrum.ieee.org/hot-chips). Moving the power wiring to the back of the
chip [delivers the supply voltage more faithfully](https://spectrum.ieee.org/hot-chips),
but it leaves the silicon
[only about 1 µm thick](https://spectrum.ieee.org/hot-chips). That is too thin to
[carry heat away from a hot spot well](https://spectrum.ieee.org/hot-chips). In a simulated
80-core server chip, hot spots became
[up to 14 °C hotter](https://spectrum.ieee.org/hot-chips). Myers expects
[cooling hardware by itself to fall behind](https://spectrum.ieee.org/hot-chips), whether it
uses air or liquid.

## Moore, Dennard and what ended

Two laws are involved, and they say different things.

**Gordon Moore's** was about economics. In 1965 he plotted the number of components at which
[each one was cheapest to make](https://www.computerhistory.org/siliconengine/moores-law-predicts-the-future-of-integrated-circuits/),
and predicted
[roughly yearly doublings until about 1975](https://www.intel.com/content/www/us/en/history/virtual-vault/articles/moores-law.html).
In 1975 he
[halved the pace, to one doubling in two years](https://www.computerhistory.org/siliconengine/moores-law-predicts-the-future-of-integrated-circuits/).

**Robert Dennard's** was about physics. He and colleagues at IBM, and separately Bruce
Hoeneisen and Carver Mead at Caltech,
[published scaling rules in 1972](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/).
Halve a transistor's dimensions, for example, and it
[runs twice as fast](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/).
If [each shrink also cuts the voltage and the current to match](https://www.rambus.com/?p=1816), a
square millimetre of chip
[needs no more power than before](https://research.ibm.com/blog/bob-dennard-in-memoriam),
even with more transistors in it.

Dennard's rule failed when the supply voltage came down to
[about as low as transistors could work with](https://spectrum.ieee.org/hot-chips).
IBM's own history blames
[current leaking through ever smaller transistors](https://www.ibm.com/history/bob-dennard),
which turned into heat. Sources disagree about when.

| Source | When Dennard scaling ended |
| --- | --- |
| David Patterson, writing in 2010 | [Around 2003](https://spectrum.ieee.org/the-trouble-with-multicore) voltage cuts slowed; he does not name Dennard there |
| EE Journal, 2024 | [Around 2003, at the 90 nm process](https://eejournal.com/article/ibm-research-fellow-robert-h-dennard-1932-2024-inventor-of-the-dram-formulated-mos-scaling-law) |
| Chris Mack, 2015 | [Early 2000s](https://spectrum.ieee.org/the-multiple-lives-of-moores-law), as sizes fell [below 100 nm](https://spectrum.ieee.org/the-multiple-lives-of-moores-law) |
| IBM's company history | [By 2005](https://www.ibm.com/history/bob-dennard) |
| James Myers of imec, 2025 | [The mid-2000s](https://spectrum.ieee.org/hot-chips) |
| Rambus, 2016 | [Between 2005 and 2007](https://www.rambus.com/?p=1816); it says that the industry broadly agrees |

Guess: the dates differ because the change was gradual, and the sources look at different
signs of it, such as voltage, clock speed and leakage.

Moore's Law is a harder case, because people measure different things.

- **Ended.** David Patterson reckoned in 2018 that chips had fallen short of the law
  [by 15 times](https://spectrum.ieee.org/david-patterson-says-its-time-for-new-computer-architectures-and-software-languages).
  Jensen Huang of Nvidia said in September 2022 that it
  [no longer brought more performance for the same money](https://www.cnbc.com/2022/09/27/intel-says-moores-law-is-still-alive-nvidia-says-its-ended.html).
- **Alive.** Within days Pat Gelsinger, then head of Intel, called it
  ["alive and well"](https://www.cnbc.com/2022/09/27/intel-says-moores-law-is-still-alive-nvidia-says-its-ended.html).
  Our World in Data, a statistics publisher, wrote in 2023 that for transistor counts
  [Moore's two-year pace had held](https://ourworldindata.org/moores-law).
- **Changing.** Mack wondered in 2015 whether
  [the long fall in the cost of a transistor was ending](https://spectrum.ieee.org/the-multiple-lives-of-moores-law),
  but he expected the law
  [to change its meaning once more](https://spectrum.ieee.org/the-multiple-lives-of-moores-law)
  and live on. Imec allows that
  [the law as first understood could be losing pace](https://www.imec-int.com/en/semiconductor-education-and-workforce-development/microchips/moores-law/moores-law-dead).

Guess: both company heads had something to sell. Huang spoke after unveiling products, and
Gelsinger at a launch event.

## New gate materials, then new shapes

**The gate insulator failed first.** On leading chips it had been cut
[from about 100 nm to 1.2 nm](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Two generations before Intel's 45 nm chips, it was already down to
[five atoms](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). Through a
film like that electrons tunnel, and
[every cut in thickness makes it worse](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).
The answer was a material with a higher dielectric constant, written k. A film of it can be
[made thicker](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm)
and still [give the gate the control of a much thinner oxide](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Hafnium dioxide is
[one example](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).

![Two stacks side by side, each with a gate on top, an insulator in the middle and silicon below. On the left the insulator is very thin and two thick lines of leakage cross it; on the right a thicker high-k film is crossed by one thin line.](../visuals/03-lesson-film.svg)

*Not to scale, and the lines do not count electrons. Sources: [IEEE Spectrum](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), [Intel](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).*

It worked badly under polysilicon gates. Vibrations in the new insulator
[slowed the electrons](https://spectrum.ieee.org/semiconductors/design/the-highk-solution),
and a metal gate
[cured that by shielding the channel](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Polysilicon had a second fault. Being a semiconductor, it forms a carrier-free layer of its
own, [in effect adding to the insulator's thickness](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).
Metal [has no such layer](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).

Intel's engineers reported two gains for the 45 nm process. At equal drive current,
source-to-drain leakage was
[less than a fifth of the 65 nm figure](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Leakage through the gate itself fell to
[less than a tenth](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
A later Intel page gives larger gate-leakage cuts:
[over 25 times for n-channel and 1,000 times for p-channel devices](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).

**Then the flat channel failed.** In a short planar transistor, the drain voltage can
[pull current through deeper silicon](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)
that the gate barely reaches, so the device
[leaks even when it is off](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
Guess: both later shapes follow one rule, which is to leave no silicon far from the gate.

- **FinFET.** The channel stands up as a fin with the gate on
  [three sides](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
  Intel [announced in May 2011](https://www.intc.com/news-events/press-releases/detail/655/intel-reinvents-transistors-using-new-3-d-structure)
  that its coming 22 nm process would use it, and computers with the first such processors
  [went on sale from April 2012](https://www.intc.com/news-events/press-releases/detail/577/3rd-generation-intel-core-processors-bring-exciting).
  At low voltage, Intel claimed, it performed
  [up to 37% better](https://www.intc.com/news-events/press-releases/detail/655/intel-reinvents-transistors-using-new-3-d-structure)
  than the flat transistors of the 32 nm process.
- **Gate-all-around, or nanosheet.** A fin's gate cannot reach
  [its underside](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law),
  where [some current still escapes](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
  Stacked horizontal sheets fix that, because
  [no side is left without a gate](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).

![Three flat sheets of silicon, one above the other. Each has an insulator around it, and a gate surrounds all three.](../visuals/03-lesson-sheets.svg)

*The current flows towards the viewer. Not to scale, and the number of sheets is only an illustration. Source: [IEEE Spectrum](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).*

Nanosheets also give designers back a choice. Fins
[all come out at about the same height](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law),
so a stronger FinFET
[needs more of them](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
A sheet's width can be
[set to favour either drive current or power saving](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).

## What stops further shrinking

**Gate length.** Denis Mamaluy and Xujiao Gao calculated in 2015 that the
thermal energy present even at room temperature would make transistors
[err too often at gate lengths of about 5 nm](https://sandia.gov/ccr/publications/details/the-fundamental-downscaling-limit-of-field-effect-transistors-2015-05-11).
A different channel material would not help. A 2020 analysis of tunnelling concluded that
silicon transistors have
[little room left to shrink](https://arxiv.org/abs/2012.11203).

**Variation.** Two transistors drawn alike are not alike. Asen Asenov's simulations of 1998
showed that the threshold shifts with
[how many dopant atoms a channel has and how they are scattered](https://ntrs.nasa.gov/citations/20010007252).
Guess: the fewer atoms a channel holds, the more each one counts.

**SRAM.** Guess: memory suffers most, because its cells use the smallest transistors and
need them to match. Daryl Seitzer of the company Synopsys traces the trouble to
[the six-transistor cell itself](https://semiengineering.com/memory-wall-gets-higher/). Physics
sets a limit there, he says, and differences between devices
[weigh more as the cell shrinks](https://semiengineering.com/memory-wall-gets-higher/). In March 2026 Gopi Ranganathan of Cadence put the
density gain of the cell at
[under 15% on the newest processes](https://semiengineering.com/memory-wall-gets-higher/),
those of 2 nm and below. The cells of the chipmaker TSMC show the pattern:

| TSMC process | Smallest SRAM cell |
| --- | --- |
| N5 | [0.021 µm²](https://newsletter.semianalysis.com/p/tsmcs-3nm-conundrum-does-it-even) |
| N3B | [0.0199 µm²](https://newsletter.semianalysis.com/p/tsmcs-3nm-conundrum-does-it-even) |
| N3E | [0.021 µm²](https://newsletter.semianalysis.com/p/tsmcs-3nm-conundrum-does-it-even) |
| N2 | [0.021 µm²](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs), also [reported by IEEE Spectrum](https://spectrum.ieee.org/sram-intel-tsmc) |

N2 still fits more SRAM into the same area. Reports of TSMC's February 2025 conference paper
put the gain at [10%](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs)
over the previous process, or at [12%](https://spectrum.ieee.org/sram-intel-tsmc). TSMC's engineers raised the
limit on cells for each bit line, the wire that
[brings a column's signals out](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/),
[from 256 to 512](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs).
By TSMC's account, that alone was worth
[nearly 10%](https://spectrum.ieee.org/sram-intel-tsmc), and the new transistor made it
possible, because a nanosheet cell has
[a better ratio of on-current to off-current](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs).
Guess: so most of the gain came from longer bit lines, which the nanosheets allowed, and not
from a smaller cell.

**Wires.** Thin wires slow memory as well as logic. Andre Bonnardot of the company Arteris
says that SRAM has stopped getting faster. He blames
[bit lines that take more charge to swing, and wires that conduct less well](https://semiengineering.com/memory-wall-gets-higher/).

## What a node name means

A process name used to be a measurement. Until the mid-1990s it
[gave the transistor's gate length](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).
Paolo Gargini, described in 2020 as chairman of the IEEE's device roadmap, says that by the
time FinFETs arrived the number had
["absolutely no meaning"](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors),
since it matched nothing on the chip. In a "5 nm" chip, by that roadmap, gates repeat
every [48 nm and metal lines every 36 nm](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).
Imec puts the gate pitch of today's 2 nm class at
[about 48 nm](https://www.tomshardware.com/tech-industry/semiconductors/imecs-2026-roadmap-details-0-3nm-nodes-by-2038-cfet-transistors-become-viable-at-0-7nm-company-redefines-moores-law-as-cell-sizes-gain-importance-for-density),
by a June 2026 report.

Two better measures have been proposed. One gives
[gate pitch, metal pitch and the number of device layers](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).
The other gives
[three densities: logic, main memory and the links between them](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).

## What comes next, and how real it is

As of December 2026. The table gives examples and is not a full list of makers.

| State | Technology | Evidence |
| --- | --- | --- |
| In production | Nanosheet transistors, TSMC N2 | TSMC says volume production began in [the fourth quarter of 2025](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm) |
| In production | [Nanosheets](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1) with [power wiring on the back](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1), Intel 18A | Intel says it is in [high-volume production](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1) |
| Announced | [Nanosheets with backside power](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_A16), TSMC A16 | SemiEngineering noted in April 2026 that TSMC's roadmap [had moved it from late 2026 to 2027](https://semiengineering.com/tsmc-tech-symposium-2026-by-the-numbers/), though a May report still gave [the fourth quarter of 2026](https://wccftech.com/tsmc-a16-node-promises-speed-boost-power-cut-over-2nm-backside-power-production-q4-2026/); no confirmation of a start was found |
| Announced | TSMC A14 | In October 2026 TSMC gave [2027 for trial ("risk") production and 2028 for volume](https://finance.yahoo.com/markets/stocks/articles/tsmc-tsm-q3-2026-earnings-155842357.html) |
| Research only | Stacked transistors (CFET) | A June 2026 report expects them on sale in [about 2032](https://spectrum.ieee.org/cfet-ibm-plan) |
| Research only | Channels a few atoms thick | In work reported in June 2026, the films were moved onto the wafer, a step [not yet both clean and fast enough for a factory](https://www.tomshardware.com/tech-industry/semiconductors/imec-asml-and-tsmc-build-complementary-2d-material-transistors-at-50nm-pitch-on-a-300mm-wafer) |

**Backside power** frees space for signals. Imec estimates that power wiring takes
[a fifth or more of the wiring space](https://www.imec-int.com/en/articles/how-power-chips-backside)
when it shares the front.

**The complementary FET (CFET)** puts
[one type of transistor on top of the other](https://spectrum.ieee.org/cfet-intel-samsung-tsmc).
Intel's Marko Radosavljevic said in 2023 that this could make an inverter
[up to 50% smaller](https://spectrum.ieee.org/cfet-intel-samsung-tsmc). As of June 2026,
Intel, Samsung and TSMC had all taken
[the "monolithic" route](https://spectrum.ieee.org/cfet-ibm-plan), which forms both layers
together. Imec's tentative date for the changeover is
[its A7 generation or later](https://www.imec-int.com/en/articles/advancing-cfet-based-device-roadmap-novel-integration-modules-and-standard-cell),
and its 2026 roadmap places A7 in
[2033](https://www.tomshardware.com/tech-industry/semiconductors/imecs-2026-roadmap-details-0-3nm-nodes-by-2038-cfet-transistors-become-viable-at-0-7nm-company-redefines-moores-law-as-cell-sizes-gain-importance-for-density).
In work published in 2026, imec got
[85% of the lower p-channel transistors through the process](https://www.imec-int.com/en/articles/advancing-cfet-based-device-roadmap-novel-integration-modules-and-standard-cell),
against 45% in earlier results.

**Two-dimensional materials** address a flaw in silicon. In a channel less than about 10 nm
thick, [carriers slow down and the current drops away](https://www.imec-int.com/en/articles/introducing-2d-material-based-devices-logic-scaling-roadmap).
Compounds such as [molybdenum disulphide](https://www.blog.baldengineering.com/2026/12/iedm-2026-imec-advances-300-mm.html)
form layers
[about 0.7 nm thick](https://www.imec-int.com/en/articles/introducing-2d-material-based-devices-logic-scaling-roadmap),
and imec expects
[thinness to cost them little speed](https://www.imec-int.com/en/articles/introducing-2d-material-based-devices-logic-scaling-roadmap).
In June 2026 imec, ASML and TSMC reported
[making both halves of CMOS from such films](https://www.tomshardware.com/tech-industry/semiconductors/imec-asml-and-tsmc-build-complementary-2d-material-transistors-at-50nm-pitch-on-a-300mm-wafer)
on one 300 mm wafer.
A preview of the partners' December 2026 paper on one p-channel type cautions that
[factory production is still unproven](https://www.blog.baldengineering.com/2026/12/iedm-2026-imec-advances-300-mm.html).
Imec is reported to expect the switch
[in about 2041](https://www.tomshardware.com/tech-industry/semiconductors/imec-asml-and-tsmc-build-complementary-2d-material-transistors-at-50nm-pitch-on-a-300mm-wafer).

Guess: none of these brings back the old bargain. They pack in more transistors, but the
60 mV floor remains, so voltage and heat will still decide how many can work at once.

Looked up 23 and 24 December 2026.
