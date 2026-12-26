# The science and the making: keeping control of a switch

Under the gate of a transistor, the electrode that turns it on and off, lies a film that is meant to stop electrons from
crossing. On leading chips this film was thinned from
[about 100 nm to 1.2 nm](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). A nanometer, or nm, is a
millionth of a millimeter. Two generations before Intel's 45 nm chips, the film was down to
[five atoms](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). (Here "45 nm" is
[the name of a manufacturing process, not a size](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).)
A film that thin leaks. Electrons slip straight through it, and
[each further cut lets more of them pass](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).

The film is a good place to start, because it can be seen from two sides. For the physics, it is about control: the gate
should rule the current, and nothing else should. For the factory it is about control as well. The film has to come out
right, at that size, all over a wafer, the round slice of silicon on which many chips are made at once.

This read follows both kinds of control, from a single switch to a finished chip. Three things are worth watching at each
stage: what has to be controlled, at what size, and what goes wrong when control slips. This read leaves out far more than it tells. The rest is in the full sections on [the science](../detailed/03-science.md) and
[how chips are made](../detailed/06-manufacturing.md).

## A switch that works at a distance

A transistor starts with silicon, which is a semiconductor. In an insulator, electrons would have to cross a wide gap in
energy before they could carry current. In a semiconductor
[the gap is small enough for some of them to make it](https://truenano.com/PSD20/chapter2/ch2_3.htm).

Designers can also choose how many carriers, charges that are free to move, the silicon holds. This is called doping, and
it means adding atoms of another element. Phosphorus
[gives off electrons that can move](https://truenano.com/PSD20/chapter2/ch2_6.htm), and the silicon becomes
[n-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/). Boron
[gives off holes](https://truenano.com/PSD20/chapter2/ch2_6.htm), gaps that
[behave as if they were positive charges](https://truenano.com/PSD20/chapter2/ch2_3.htm), and the silicon becomes
[p-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/). With the usual dopants,
which are called shallow, [every added atom brings one carrier](https://truenano.com/PSD20/chapter2/ch2_6.htm). A count of atoms, in
other words, sets how many carriers the silicon has.

The place where the two types meet is a junction. Carriers near the border
[wander across, and an almost empty zone is left behind](https://truenano.com/PSD20/chapter4/ch4_2.htm). When the voltage
is in the blocking direction, a junction works as insulation, although
[some current still appears](https://truenano.com/PSD20/chapter4/ch4_4.htm).

Now the switch. The type described here is the MOSFET, short for metal-oxide-semiconductor field-effect transistor. In its
n-channel version two n-type regions, the source and the drain, sit in p-type silicon, and junctions
[keep them from shorting to the silicon around them](https://truenano.com/PSD20/chapter7/ch7_1.htm). Over the space between
the two sits the gate. It is separated from the silicon by
[a layer of oxide](https://truenano.com/PSD20/chapter7/ch7_1.htm), which is an insulator.

Put a positive voltage on the gate, and electrons collect under the oxide until
[the top of the p-type silicon acts like n-type](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).
Source and drain are now joined by a channel [about 10 nm deep](https://truenano.com/PSD20/chapter7/ch7_1.htm), and current
can flow. In this simple picture the gate keeps the switch on
[without drawing any steady current itself](https://truenano.com/PSD20/chapter7/ch7_1.htm).

The gate voltage at which the channel forms is called the threshold voltage. Much of this story turns on that number. It
can be moved: in an n-channel transistor, for example,
[heavier doping raises it](https://truenano.com/PSD20/chapter7/ch7_4.htm).

There are good reasons to make the switch small. The current is strongest when the channel is
[short as well as wide](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/), and smaller
transistors [switch faster](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).

![A flat n-channel transistor seen from the side and switched on. The gate is at the top, with the oxide below it. A thin pink channel at the surface of the silicon joins the source on the left to the drain on the right.](../visuals/03-lesson-transistor-cut.svg)

*Look at the pink channel: the voltage on the gate creates it, and it joins source to drain. Nothing is to scale. Sources: [truenano.com](https://truenano.com/PSD20/chapter7/ch7_1.htm) and [a 2017 MIT course](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/).*

## Off is never quite off

In principle, a chip's logic should cost almost nothing while it rests. In [the kind of circuit that won out](https://www.computerhistory.org/revolution/digital-logic/12/279), complementary
MOS (CMOS), each output is joined to one network of n-channel transistors and another of p-channel transistors, the mirror
image, in which holes carry the current. Once the
output has settled,
[only one of the two networks conducts](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/),
and in the simple picture
[the current fades to nothing](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c3/c3s1/). In 1963
C. T. Sah and Frank Wanlass showed that a circuit of this kind
[needs very little power while it waits](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/).

Real switches spoil the picture. Below the threshold the current shrinks, but it does not stop. Every equal step down in
gate voltage [cuts it by the same factor](https://iue.tuwien.ac.at/phd/stockinger/node13.html). How sharp a switch is can be
given as the gate voltage that it takes to
[change the current tenfold](https://iue.tuwien.ac.at/phd/stockinger/node13.html). Less is better. Physics sets a floor of
[about 60 millivolts (mV) at room temperature](https://ar5iv.labs.arxiv.org/html/1811.09146), and
[no conventional transistor built in the body of the wafer gets there](https://iue.tuwien.ac.at/phd/stockinger/node13.html).
Most people
[treat that floor as absolute](https://www.nist.gov/publications/60-mvdec-300-k-limit-mosfet-subthreshold-swing), Kin Cheung
of the US standards institute NIST wrote in 2010, although he proposed
[a way under it](https://www.nist.gov/publications/60-mvdec-300-k-limit-mosfet-subthreshold-swing).

A guess, worked out from that floor: lowering the threshold by 120 mV would let up to 100 times as much current through a
switch that is off. With a more ordinary figure of 90 mV for each tenfold change, it would be about 20 times. Leakage of this
kind [helped to stop the threshold from coming down](https://iue.tuwien.ac.at/phd/stockinger/node13.html).

This matters because a switch that cannot be turned off sharply enough also keeps the supply voltage, the voltage that the
whole circuit runs on, from falling. That voltage is the strongest lever on the power that switching takes. Each point in a circuit that charges
and discharges uses power equal to
[frequency times capacitance times voltage squared](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/).
Capacitance is the amount of charge that a point takes up for each volt. Take the voltage from 3.3 V down to
1 V, and the power falls to
[less than a tenth](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c8/c8s1/), as
long as nothing changes in frequency or capacitance.

## The bargain that failed

For a while shrinking went hand in hand with lower voltage. Robert Dennard and colleagues at IBM, and separately Bruce
Hoeneisen and Carver Mead at Caltech,
[published rules for it in 1972](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/).
A transistor with half the dimensions, for example,
[works at twice the speed](https://www.computerhistory.org/siliconengine/scaling-of-ic-process-design-rules-quantified/). If
[voltage and current come down to match](https://www.rambus.com/?p=1816), each square millimeter of chip
[needs no extra power](https://research.ibm.com/blog/bob-dennard-in-memoriam), although it holds more transistors.

In the 2000s the bargain failed. The supply voltage had come down to
[about the lowest that transistors could work with](https://spectrum.ieee.org/hot-chips), and IBM's own history blames
[current that escaped through transistors as they shrank](https://www.ibm.com/history/bob-dennard) and turned into heat.
Sources disagree on the date. One says
[around 2003](https://eejournal.com/article/ibm-research-fellow-robert-h-dennard-1932-2024-inventor-of-the-dram-formulated-mos-scaling-law),
another [between 2005 and 2007](https://www.rambus.com/?p=1816).

Size itself adds to the trouble. In a short channel the drain is close to the source, and its voltage
[helps carriers over the barrier](https://iue.tuwien.ac.at/phd/gehring/node14.html) that only the gate should control. A
shorter transistor therefore
[starts to conduct at a lower gate voltage](https://iue.tuwien.ac.at/phd/gehring/node14.html). The gate has gained a rival.
Heat then closes a loop: a chip that leaks gets warmer, and
[warmth makes it leak more](https://spectrum.ieee.org/hot-chips).

So current can escape under the gate, or straight through the film below it. Before either leak can be dealt with, someone
has to make the silicon.

## Clean silicon and a short burst of heat

A wafer begins as quartz sand. In an arc furnace, carbon
[pulls the oxygen out of it](https://www.mks.com/n/silicon-wafer-production), and what is left is
[about 98% silicon](https://www.mks.com/n/silicon-wafer-production). For electronics that is
[not nearly clean enough](https://www.mks.com/n/silicon-wafer-production). The silicon is therefore turned into a compound,
trichlorosilane, that can be purified until its main impurities are down to
[a few parts per billion](https://www.mks.com/n/silicon-wafer-production). Then it is turned
[back into solid silicon](https://www.mks.com/n/silicon-wafer-production).

In the Czochralski method this silicon is melted, and a small seed crystal is lifted out of the melt at
[a few centimeters an hour](https://www.mks.com/n/crystal-silicon-wafer-manufacturing). New crystal grows on the seed, and
the speed of the pull [sets its diameter](https://www.mks.com/n/crystal-silicon-wafer-manufacturing). Cut into slices and
polished, it becomes wafers that are typically
[about 200 or 300 mm across](https://www.everycrsreport.com/reports/R47508.html).

The factory now repeats a short list of jobs. It lays down a film, prints a pattern, etches material away, implants atoms,
polishes, cleans and measures. A chip has
[dozens of layers](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps), and it goes through
steps of this kind
[hundreds of times](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps).

Implanting is [the usual way to dope silicon](https://www.mks.com/n/ion-implantation). Ions, which are charged atoms, are
fired into the wafer, and how deep they go
[depends on their energy and their angle](https://www.mks.com/n/ion-implantation). Heat must then
[repair the crystal and make the new atoms active](https://www.mks.com/n/thermal-annealing). But heat that lasts too long
[sets those atoms wandering](https://www.mks.com/n/thermal-annealing). This is why a short, hotter treatment can be the
better one: [20 seconds or less at 1,050 °C](https://www.mks.com/n/thermal-annealing) instead of
[30 minutes at 900 °C](https://www.mks.com/n/thermal-annealing).

What has to be controlled here is where the added atoms end up. The energy and angle of the ions set how deep they go, and a
short burst of heat keeps them from wandering far. Even so, two
transistors that are drawn alike do not come out alike. Simulations that Asen Asenov made in 1998 showed the threshold
moving with
[the number of dopant atoms in a channel and the way they are scattered](https://ntrs.nasa.gov/citations/20010007252). A
guess: each atom matters more when a channel holds fewer of them.

Chance has a say in the switch, then. It will come back when the factory turns to light.

## The film that had to grow thicker

Now back to the film from the start. Electrons get through it by tunneling, a quantum effect in which they turn up on the
far side of a barrier that should have stopped them.

The way out was another material. How well a gate can act through an insulator depends on its thickness, and also on its
dielectric constant, written k, which belongs to the material itself. With a higher k, the film can be
[made thicker](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm), and the gate still
[has the grip that a much thinner oxide would give](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Hafnium dioxide is
[one such material](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm). To win back control, the
film had to grow.

The new film did not suit gates made of polysilicon, a form of silicon. Vibrations in the film
[slowed the electrons down](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), and a gate of metal
[solved this by shielding the channel](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). Polysilicon had
another weakness. A layer without carriers forms inside it and
[acts like extra thickness in the insulator](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).
In metal [no such layer forms](https://www.intel.com/pressroom/kits/advancedtech/doodle/ref_HiK-MG/high-k.htm).

By the account of Intel's engineers, their 45 nm process gained in two ways. The gate leaked
[less than a tenth as much](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). Leakage from source to drain was
[less than a fifth of the 65 nm figure](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), at the same
drive current, which is the current of a switch that is on.

That is the physics. The factory still has to make a film of this kind, and one method for it is atomic layer deposition. The
chemical reaction that builds the film is
[split into separate steps](https://www.mks.com/n/thin-film-deposition-overview), so that the film
[grows one layer of atoms at a time](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).

The metal gate brought a puzzle of its own, and again it was heat. In the order of work that used to be normal, the gate was
[in place before source and drain were doped](https://spectrum.ieee.org/semiconductors/design/the-highk-solution), so it had
to live through the heating that follows. Polysilicon can do that, but
[some metals may not](https://spectrum.ieee.org/semiconductors/design/the-highk-solution). Intel's engineers chose to
[put the metal in afterward](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).

A patent of the chipmaker TSMC shows how such an order can work. First comes
[a stand-in gate](https://patents.google.com/patent/US11862638B2/en), laid across the future channels. The source and drain
are [grown as crystal](https://patents.google.com/patent/US11862638B2/en). Then the stand-in is
[etched away](https://patents.google.com/patent/US11862638B2/en), and
[the insulator and the real electrode](https://patents.google.com/patent/US11862638B2/en) go in where it stood. The factory
builds a gate, works around it and takes it out again. That detour will be needed once more below.

## Printing finer than the light

A film is grown to its thickness, but a width has to be printed. The wafer is coated with a resist,
[a layer that reacts to light](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps). A mask
carries the pattern, rather as a negative carries a photograph, and
[chips are copied from it](https://semiengineering.com/next-gen-mask-writer-race-begins). In a general recipe from the
equipment maker Newport, the pattern on the mask is
[four to five times larger](https://www.newport.com/n/photolithography-overview) than the final one. Once the light has done
its work, [a developer makes the pattern appear](https://www.newport.com/n/photolithography-overview).

The light sets the limit. The finest line that can be printed equals
[a factor called k1, times the wavelength, divided by the numerical aperture](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion).
The numerical aperture says
[how much light the optics collect](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion). The factor
k1 covers the rest of the process, and
[its lowest possible value is 0.25](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion). Once k1 is
as low as it can go, two ways are left: a larger aperture, or a shorter wavelength.

Argon-fluoride lasers give deep ultraviolet light with
[a wavelength of 193 nm](https://www.asml.com/en/technology/lithography-principles/light-and-lasers). Machines that put
[water between the lens and the wafer](https://www.asml.com/en/news/stories/2023/how-immersion-lithography-saved-moores-law)
have a larger aperture, and ASML, which makes them, gives their limit as
[38 nm](https://www.asml.com/en/technology/lithography-principles/light-and-lasers). That is the
real width of a line, unlike "7 nm" and similar names, which are
[labels for processes](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors).

With this light, finer lines need a detour. In self-aligned double patterning, a film is laid over a printed line and etched
back, until all that remains of it is
[a spacer on each side](https://semiengineering.com/self-aligned-double-patterning-part-deux/). Where there was one line,
[there are now two](https://semiengineering.com/self-aligned-double-patterning-part-deux/). By a 2016 account, printing the
7 nm generation with water under the lens divides a pattern into four parts,
[double the number at 16 and 14 nm](https://semiengineering.com/multi-patterning-problems-grow/).

![Three stages from left to right. A yellow printed line stands on a purple base. A pink film covers the line and the base. After etching, only two pink spacers are left of the film, one on each side of the line.](../visuals/06-lesson-spacers.svg)

*Look at stage 3: the two spacers were never printed. They are what the etching leaves of the film. The drawing does not show what happens to the yellow line later. It is not to scale. Source: [Semiconductor Engineering](https://semiengineering.com/self-aligned-double-patterning-part-deux/).*

## When light comes in grains

The other way is a shorter wavelength. Extreme ultraviolet light, or EUV, has one of
[13.5 nm](https://www.asml.com/en/technology/lithography-principles/light-and-lasers). By ASML's account, its source makes
this light from
[tin droplets about 25 µm wide](https://www.asml.com/en/technology/lithography-principles/light-and-lasers), where 1 µm is a
thousandth of a millimeter. A first laser pulse
[squashes the droplet flat](https://www.asml.com/en/technology/lithography-principles/light-and-lasers), a stronger one
[turns it into a glowing plasma](https://www.asml.com/en/technology/lithography-principles/light-and-lasers), a gas of charged
particles, and this
happens [50,000 times a second](https://www.asml.com/en/technology/lithography-principles/light-and-lasers).

Lenses [would soak up this light](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors), so the
machine works with
[mirrors in a vacuum](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors). The mask reflects too. It
reflects with a stack of thin films of molybdenum and silicon,
[40 pairs of them in one patent's example](https://patents.google.com/patent/US7935460). In return, fine layers can do without
[a long series of steps with the older light](https://technav.ieee.org/topic/extreme-ultraviolet-lithography/).

Then chance comes back. Light arrives in packets called photons. At the same dose, which is the light energy that lands on
each patch of resist, EUV brings
[only a fourteenth as many as 193 nm light](https://semiengineering.com/finding-predicting-euv-stochastic-defects). Luck
therefore counts for more. Some lines come out broken, and
[some holes meant for contacts stay closed](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography).

ASML gives its EUV machines with a numerical aperture of 0.33 a resolution of
[13 nm](https://www.asml.com/en/products/euv-lithography-systems), again the width of a line. In 2019 the
research center imec put the practical limit of a single exposure at
[15 to 16 nm](https://imec-int.com/en/imec-magazine/imec-magazine-june-2019/euv-lithography-weighing-the-options-for-future-logic-and-memory-applications),
and it gave
[random failures as one cause](https://imec-int.com/en/imec-magazine/imec-magazine-june-2019/euv-lithography-weighing-the-options-for-future-logic-and-memory-applications).
A stronger dose helps, but
[the machine then works more slowly](https://semiengineering.com/finding-predicting-euv-stochastic-defects).
[Better resists and processes](https://semiengineering.com/finding-predicting-euv-stochastic-defects) have helped as well. It
seems to be the same kind of problem as with the dopant atoms: when there are few of something, chance has more to say.

Position has to be controlled too. Each new pattern must land on the one below it, and how well it does so is called overlay.
On leading processes the error may be
[no more than a few nanometers](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/), by a 2022 report.
Factories measure it
[once the pattern stands in the resist](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/), when a bad
wafer [can still be printed again](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/).

## Keep every bit of silicon near the gate

The film was one leak. The other runs under the gate. In a short, flat transistor the drain can
[draw current through silicon farther down](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law),
where the gate has little hold. The device then
[leaks although it is switched off](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
A guess: the two shapes that came later share one rule, to keep every bit of silicon close to the gate.

The first is the FinFET. Its channel stands up like a fin, and the gate covers
[three sides of it](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law). In May
2011 Intel
[announced the shape for its coming 22 nm process](https://www.intc.com/news-events/press-releases/detail/655/intel-reinvents-transistors-using-new-3-d-structure),
and computers with the first of these processors
[were on sale from April 2012](https://www.intc.com/news-events/press-releases/detail/577/3rd-generation-intel-core-processors-bring-exciting).
For the factory, a fin is what remains after cutting. In the TSMC patent named above, trenches are made,
[the fins are left standing between them](https://patents.google.com/patent/US11862638B2/en), and
[insulation goes into the gaps](https://patents.google.com/patent/US11862638B2/en).

The gate cannot get at
[the underside of a fin](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law),
though, and
[some current gets away there](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
The second shape, called gate-all-around, deals with that. The channel is now a stack of flat sheets, or nanosheets, and
[the gate goes all the way around each one](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).

How does a factory wrap a gate around something that hangs in empty space? It first fills the space with a material that can
be taken out later. The first layers on the wafer
[alternate between silicon and silicon-germanium](https://semiengineering.com/whats-different-about-next-gen-transistors). A
stand-in gate goes on, as before. The silicon-germanium is then
[trimmed back](https://semiengineering.com/whats-different-about-next-gen-transistors) to make room for an
insulating spacer, and this cut
[settles how long the gate will be](https://semiengineering.com/whats-different-about-next-gen-transistors). The source and
drain [follow](https://semiengineering.com/whats-different-about-next-gen-transistors), and they hold the sheets at both ends.

Now the stand-in gate is removed, [as in one IBM patent](https://patents.google.com/patent/US10714392), and
[the filling between the sheets](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)
can be dissolved. The chemical that does this has to spare the silicon, or narrow transistors
[lose some of theirs](https://semiengineering.com/whats-different-about-next-gen-transistors). At the end, atomic layer
deposition coats each sheet with
[insulator and then metal](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
The stand-in gate and the film grown by atomic layers are both back at work.

![Three flat purple sheets of silicon, one above the other. Each has a pale insulator around it, and a yellow gate surrounds all three.](../visuals/03-lesson-sheets.svg)

*Look for a side of a sheet that has no gate: there is none. The current flows toward the viewer. The drawing is not to scale, and the number of sheets is only an example. Source: [IEEE Spectrum](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).*

## The wires push back

A switch is of no use until it is wired up. Contacts, in a common form, are small holes
[filled with tungsten](https://semiengineering.com/dealing-with-resistance-in-chips/) that land on
[source, drain and gate](https://www.imec-int.com/en/articles/view-logic-technology-roadmap). Above them comes the wiring,
[up to 15 layers of metal](https://www.imec-int.com/en/articles/view-logic-technology-roadmap) by imec's count in 2020.

Copper wiring is made in reverse. The insulator comes first, and
[the shape of the wires is cut into it](https://www.iue.tuwien.ac.at/phd/orio/node10.html). A barrier film,
[typically based on tantalum](https://www.iue.tuwien.ac.at/phd/orio/node10.html), is added so that
[no copper gets into the insulator](https://www.iue.tuwien.ac.at/phd/orio/node10.html). After
[a thin first coat of copper](https://www.iue.tuwien.ac.at/phd/orio/node10.html), electroplating
[fills the wires together with the vias](https://www.iue.tuwien.ac.at/phd/orio/node10.html), which are
[the upright links between layers](https://www.imec-int.com/en/articles/view-logic-technology-roadmap). Polishing then
[removes the excess](https://www.iue.tuwien.ac.at/phd/orio/node10.html).

Here the physics works against shrinking. Smaller transistors get faster, but
[a thinner wire has more resistance](https://semiengineering.com/slower-metal-bogs-down-soc-performance). Copper itself gets
much worse below a width of
[about 40 nm, the distance that an electron covers between two collisions](https://semiengineering.com/the-end-of-copper-interconnects/).
The barrier film cannot shrink along with the wire, since it
[needs at least 3 to 4 nm to do its work](https://semiengineering.com/the-end-of-copper-interconnects/). In a line 10 nm wide,
[only 2 to 4 nm remain for copper](https://semiengineering.com/the-end-of-copper-interconnects/).

![The cut end of a wire 10 nm wide. A pale barrier film fills most of it, and a small yellow core of copper, 2 to 4 nm wide, is left in the middle.](../visuals/03-lesson-wire.svg)

*Look at how little of the wire is copper. The width is drawn to scale, with 3.5 nm of film on each side. The height and the square shape are only an illustration. Source: [Semiconductor Engineering](https://semiengineering.com/the-end-of-copper-interconnects/).*

Samsung's Jun Hwan Moon and colleagues reported
[about ten times the resistance that the bulk metal would give](https://semiengineering.com/the-end-of-copper-interconnects/) in lines
narrower than 10 nm. By 2020 slower wires meant that a new process
[no longer passed on all the speed its transistors had gained](https://semiengineering.com/slower-metal-bogs-down-soc-performance).
One answer is a different metal: in lines of 17 nm or less,
[ruthenium conducts better](https://semiengineering.com/the-end-of-copper-interconnects/).

Another answer is to free some space by moving the power wiring to the back of the chip. When it shares the front, imec
estimates, it takes up
[at least a fifth of the wiring space](https://www.imec-int.com/en/articles/how-power-chips-backside). In a flow that imec
described in 2022, the factory
[bonds the finished front to a second wafer](https://www.imec-int.com/en/articles/how-power-chips-backside) and
[grinds and polishes the back until it is thin](https://www.imec-int.com/en/articles/how-power-chips-backside). Bonding
[distorts the wafer](https://www.imec-int.com/en/articles/how-power-chips-backside), but with corrections, imec says, the
alignment error can be held [under 10 nm](https://www.imec-int.com/en/articles/how-power-chips-backside).

This has its own price in heat. The silicon that is left is
[only about 1 µm thick](https://spectrum.ieee.org/hot-chips), too thin to
[spread the heat of a hot spot well](https://spectrum.ieee.org/hot-chips). In a simulated server chip with 80 processor
cores, hot spots became [up to 14 °C hotter](https://spectrum.ieee.org/hot-chips). And a warmer chip, as seen above, leaks
more.

## When control slips

A wafer carries many dies, the separate pieces that become chips. The yield is the share of them that
[work as specified](https://technav.ieee.org/topic/integrated-circuit-yield/). The simplest model puts it at
[exp(−D₀A)](https://technav.ieee.org/topic/integrated-circuit-yield/), where D₀ counts
[defects per square centimeter](https://technav.ieee.org/topic/integrated-circuit-yield/) and A is
[the area of the die](https://technav.ieee.org/topic/integrated-circuit-yield/). A guess, with an invented D₀ of 0.1: a die of
1 cm² would reach about 90%, and a die of 8 cm² about 45%. Real defects
[come in clusters](https://technav.ieee.org/topic/integrated-circuit-yield/), so the model
[is too gloomy](https://technav.ieee.org/topic/integrated-circuit-yield/).

Not every fault is chance. By a 2022 report, systematic faults, for example those
[tied to a particular layout](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes), are
starting to worry the most advanced processes
[more than random ones](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes). On one
14 nm process of the chipmaker GlobalFoundries, a short circuit at a contact, in the layout of a single small block called a cell, led to
[a die loss of over 5% at the edge of the wafer](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes).
The cure was
[a new mask correction](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes). Such
corrections are deliberate changes to the shapes on a mask. In one TSMC patent, for example, lines may
[get a different width or different ends](https://patents.google.com/patent/US7571421).

All this takes time. A 2017 article gave an average of
[1 to 1.5 days for each mask layer](https://semiengineering.com/battling-fab-cycle-times), and with the
printing methods of that time it expected
[80 to 85 layers](https://semiengineering.com/battling-fab-cycle-times) at 7 nm. The largest single share of the time was
[waiting](https://semiengineering.com/battling-fab-cycle-times). The US Congressional Research Service wrote in 2023 that
advanced logic may take [more than 1,000 steps](https://www.everycrsreport.com/reports/R47508.html), and that an average chip
order takes [over four months](https://www.everycrsreport.com/reports/R47508.html).

Then the dies are tested. By the account of Averroes, which sells inspection software to chip factories,
[each die is probed on the wafer](https://averroes.ai/blog/wafer-probe-test), before cutting. This saves money, because
[a die known to be bad is not packaged](https://averroes.ai/blog/wafer-probe-test), so no protective housing is
spent on it. Cutting
[can crack a die that had passed](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening), so some
companies [test once more afterward](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening).

After packaging, parts may go through burn-in,
[a spell of raised voltage, heat or both](https://technav.ieee.org/topic/burn-in/). It brings out
[the parts that would fail early](https://technav.ieee.org/topic/burn-in/). Voltage and heat, which the design worked so hard
to hold down, are here turned up on purpose.

## Where things stand

As of December 2026, at least two makers say that they produce transistors with the gate all around. TSMC says that volume
production of its N2 process, which uses nanosheets, began in
[the fourth quarter of 2025](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm). Intel says that its 18A
process, with [nanosheets](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1) and
[power wiring on the back](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1), is in
[high-volume production](https://www.intel.com/content/www/us/en/foundry/process/18a.html?1).

Printing has moved on too. ASML's High NA machines, named for their larger numerical aperture, reach a
resolution of [8 nm](https://www.asml.com/en/products/euv-lithography-systems) by the company's figures. In July 2026 ASML said that Intel
was using them in volume production, for
[certain layers of some Core Ultra Series 3 chips](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips?type=News).
Intel
[confirmed it in September](https://www.intel.com/content/www/us/en/newsroom/news/intel-foundry/intel-foundry-asml-accelerate-industry-readiness-for-high-na-euv.html).
ASML says that its older EUV machines are
[qualified for those layers as well](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips?type=News).

The name of a process no longer says how small anything is. Until the mid-1990s it
[stood for the length of the gate](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors). In the 2 nm
class, by an imec figure reported in June 2026, gates repeat
[about every 48 nm](https://www.tomshardware.com/tech-industry/semiconductors/imecs-2026-roadmap-details-0-3nm-nodes-by-2038-cfet-transistors-become-viable-at-0-7nm-company-redefines-moores-law-as-cell-sizes-gain-importance-for-density).

One part has almost stopped shrinking. Static RAM, or SRAM, is fast memory that holds each bit in
[six transistors](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/). TSMC's smallest cell
of this kind measures
[0.021 µm² in its N5 process](https://newsletter.semianalysis.com/p/tsmcs-3nm-conundrum-does-it-even) and
[the same in N2](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs). Reports of a TSMC
conference paper from February 2025 say that N2 still fits more SRAM into an area, by
[10%](https://marklapedus.substack.com/p/intel-tsmc-tout-sram-breakthroughs) compared with the
process just before N2, which is not N5, or by [12%](https://spectrum.ieee.org/sram-intel-tsmc). A guess at why the cell suffers: it uses the
smallest transistors, and they have to match.

Two further ideas are still research only. One is to stack transistors, with
[one type on top of the other](https://spectrum.ieee.org/cfet-intel-samsung-tsmc). A June 2026 report expects these on sale in
[about 2032](https://spectrum.ieee.org/cfet-ibm-plan). The other is a channel a few atoms thick. Compounds such as
[molybdenum disulfide](https://www.blog.baldengineering.com/2026/12/iedm-2026-imec-advances-300-mm.html) form layers
[about 0.7 nm thick](https://www.imec-int.com/en/articles/introducing-2d-material-based-devices-logic-scaling-roadmap). In
work reported in June 2026, such films were moved onto the wafer, and that step is
[not yet clean and fast enough at once for a factory](https://www.tomshardware.com/tech-industry/semiconductors/imec-asml-and-tsmc-build-complementary-2d-material-transistors-at-50nm-pitch-on-a-300mm-wafer).
Imec is reported to expect the change to such channels in
[about 2041](https://www.tomshardware.com/tech-industry/semiconductors/imec-asml-and-tsmc-build-complementary-2d-material-transistors-at-50nm-pitch-on-a-300mm-wafer).

A guess: none of this restores the bargain that failed in the 2000s. More transistors will fit on a chip, but the floor of 60
mV will still be there, and so voltage and heat will go on limiting how many can run together.

Here is a question to end on. The film under the gate was once five atoms thick, and layers even thinner than that film are
now being tried as channels. When a part is only a few atoms thick, which is harder: knowing what it should be, or making it
the same way every time?

Looked up on December 23 and 24, 2026.
