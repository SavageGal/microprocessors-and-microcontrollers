# How chips are made

**In short:** A chip is often the work of several companies. One designs it, another turns
the design into patterned wafers, and a third may package and test it. The factory works
through a short list of operations again and again: add a film, print a pattern, etch,
implant, polish, clean and measure. Transistors come first, then contacts and wiring.
Good dies are cut out, packaged and tested again. An advanced chip can need more than
1,000 steps, and queues account for much of the time. Microcontrollers follow the same
route, but flash memory and analogue circuits can hold them on older processes.

## Who does which part

| Kind of company | Its role |
| --- | --- |
| Integrated device maker (IDM) | [Takes its own chips all the way from design to sale](https://www.everycrsreport.com/reports/R47508.html) |
| Fabless company | [Designs chips and hires others to make them](https://www.everycrsreport.com/reports/R47508.html) |
| Foundry | [Makes chips that other companies designed](https://www.everycrsreport.com/reports/R47508.html) |
| Pure-play foundry | [Has no chips of its own to sell](https://www.everycrsreport.com/reports/R47508.html) |
| Outsourced assembly and test company (OSAT) | [Packages and tests chips under contract](https://www.everycrsreport.com/reports/R47508.html) |

The roles overlap. Suppliers of analogue chips, for example, use
[outside foundries as well as their own lines](https://www.everycrsreport.com/reports/R47508.html).
Some designers are not chip companies at all: a 2020 report for the US Congress gives
[Apple as an example](https://www.everycrsreport.com/reports/R46581.html).

**Newcomers needed another way in.** Some chip companies started
[buying in their fabrication in the 1980s](https://www.everycrsreport.com/reports/R46581.html).
IEEE Spectrum described in 2011 how badly small design firms had been placed before there
were foundries. They depended on big chipmakers, and their orders
[waited for idle capacity](https://spectrum.ieee.org/morris-chang-foundry-father). The price
[often included the design itself](https://spectrum.ieee.org/morris-chang-foundry-father), so a
success could bring [a rival made by the supplier](https://spectrum.ieee.org/morris-chang-foundry-father).
The alternative was to build. Even later that was dear: for the chip company Marvell, which
started in 1995, factories would have cost
[$100 million](https://spectrum.ieee.org/morris-chang-foundry-father), said its head
of manufacturing, Roawen Chen.

Taiwan Semiconductor Manufacturing Company (TSMC), founded in 1987, says that it chose to
[make its customers' products and nothing else](https://www.tsmc.com/english/aboutTSMC).

The ten steps below run from design hand-over to final test. Steps 3, 4 and 7 are not
single events. They recur throughout steps 5 and 6.

## Step 1: Hand over the design and make the masks

**The foundry speaks first.** Its process design kit (PDK) is a set of files that tells
designers [what the process can build](https://semiengineering.com/a-guide-to-advanced-process-design-kits).
It includes [layout rules and circuit models of the transistors](https://semiengineering.com/a-guide-to-advanced-process-design-kits).
Kits are generally not interchangeable, as each is [written for one foundry's technology](https://semiengineering.com/a-guide-to-advanced-process-design-kits).
Anyone can read the kit that Google and the foundry SkyWater publish for
[SkyWater's SKY130 process](https://www.github.com/google/skywater-pdk). As of December 2026
its owners still call it
[an alpha release that is not meant for production](https://www.github.com/google/skywater-pdk).

**The designer answers with a layout.** In a TSMC patent, mask preparation can start
when
[a design house supplies a file in the GDSII format](https://patents.google.com/patent/US7571421).
The shapes in it are then altered on purpose, which is called optical proximity correction.
Lines may [change in width or at their ends, and extra "scattering bars" may be added](https://patents.google.com/patent/US7571421).
Guess: the aim is that the shape on the wafer, and not the one on the mask, matches the
drawing. Software next
[breaks the result into polygons or similar pieces](https://patents.google.com/patent/US7571421)
and passes it to [the mask writer](https://patents.google.com/patent/US7571421).

**A mask** works rather like the negative of a photograph:
[chips are copied from it](https://semiengineering.com/next-gen-mask-writer-race-begins). Each
finished mask is
[checked for flaws](https://semiengineering.com/next-gen-mask-writer-race-begins). The pattern is
[drawn by an electron beam](https://semiengineering.com/next-gen-mask-writer-race-begins). In masks
for ordinary light it lies in
[a chrome film on glass](https://semiengineering.com/next-gen-mask-writer-race-begins).
Writing is slow. An industry survey reported in 2017 found
[6.8 hours for the average mask](https://semiengineering.com/next-gen-mask-writer-race-begins)
and [14 to 60 hours for the slowest of the complex ones](https://semiengineering.com/next-gen-mask-writer-race-begins).

Masks for extreme ultraviolet (EUV) light are different. They reflect,
using a stack of thin molybdenum and silicon films,
[40 pairs in one patent's example](https://patents.google.com/patent/US7935460).
Bryan Kasprowicz of the mask maker Photronics said in 2019 that a bump or pit in that stack
[escapes any inspection that uses another wavelength](https://semiengineering.com/inspecting-patterning-euv-masks).

## Step 2: Turn sand into a wafer

Quartz sand is [stripped of its oxygen by carbon in an arc furnace](https://www.mks.com/n/silicon-wafer-production).
What comes out is [about 98% silicon](https://www.mks.com/n/silicon-wafer-production), which is
[too dirty for electronics](https://www.mks.com/n/silicon-wafer-production). It is
therefore turned into trichlorosilane, a compound that can be cleaned until its main
impurities are [a few parts per billion](https://www.mks.com/n/silicon-wafer-production).
A reactor fed with this and hydrogen
[gives solid polysilicon](https://www.mks.com/n/silicon-wafer-production).

In the Czochralski method, polysilicon is melted, which takes
[a little over 1,400 °C](https://www.ioffe.ru/SVA/NSM/Semicond/Si/thermal.html). A seed crystal,
[typically about 5 mm across](https://www.mks.com/n/crystal-silicon-wafer-manufacturing), is
raised out of the melt by
[a few centimetres an hour](https://www.mks.com/n/crystal-silicon-wafer-manufacturing), and
new crystal grows on it. The [diameter](https://www.mks.com/n/crystal-silicon-wafer-manufacturing)
is controlled by the speed of the pull. The quartz pot that holds the melt adds oxygen to the
crystal, [as a rule about 20 parts per million](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).

![A quartz pot holds molten silicon. A small seed is being raised out of the melt, and a much wider crystal has grown below it.](../visuals/06-lesson-crystal.svg)

*Not to scale, and what holds the seed is not drawn. Source: [MKS](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).*

The crystal is then
[sliced with steel wire or a diamond blade](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).
Each slice usually has its [edge rounded](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).
Lapping typically makes the faces
[flat to better than 2.5 µm](https://www.mks.com/n/crystal-silicon-wafer-manufacturing), and
[acid takes off the damaged skin](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).
Polishing brings [one side to a mirror finish](https://www.mks.com/n/crystal-silicon-wafer-manufacturing).
The result is typically
[about 8 or 12 inches wide](https://www.everycrsreport.com/reports/R47508.html), or roughly
200 or 300 mm.

Some wafers get one more layer of silicon, grown so that it
[continues the crystal below it](https://patents.google.com/patent/US8372298). This is
epitaxy. A patent of the wafer maker Siltronic lists
[fewer defects and better protection against latch-up](https://patents.google.com/patent/US8372298)
among its benefits.

## Step 3: Repeat a short list of operations

A chip has [dozens of layers](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps),
and goes through steps like these
[hundreds of times](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps).

- **Deposit.** In chemical vapour deposition, the film
  [forms by a reaction on the wafer's surface](https://www.mks.com/n/thin-film-deposition-overview).
  Physical vapour deposition [evaporates or sputters the material](https://www.mks.com/n/thin-film-deposition-overview)
  instead. Atomic layer deposition
  [splits the reaction into steps](https://www.mks.com/n/thin-film-deposition-overview), so that
  the film [thickens by single atomic layers](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
- **Print.** The wafer is coated with
  [a light-sensitive resist](https://www.asml.com/en/news/stories/2021/semiconductor-manufacturing-process-steps).
  In the general recipe that the equipment maker Newport gives, a mask pattern
  [four to five times larger](https://www.newport.com/n/photolithography-overview) than the
  final one is projected onto it, and
  [a developer brings the pattern out](https://www.newport.com/n/photolithography-overview).
- **Etch.** Wet chemicals [eat sideways as well as down](https://www.mks.com/n/etch-overview).
  Dry methods can gain direction from
  [ions that an electric field drives at the wafer](https://www.mks.com/n/etch-overview).
- **Implant and anneal.** Firing ions into silicon is
  [the main way to dope it](https://www.mks.com/n/ion-implantation). The depth
  [depends on their energy and angle](https://www.mks.com/n/ion-implantation). Heat must then
  [make the dopants active and heal the crystal](https://www.mks.com/n/thermal-annealing), but
  too long at heat [makes them drift](https://www.mks.com/n/thermal-annealing). That is why
  [20 seconds or less at 1,050 °C](https://www.mks.com/n/thermal-annealing) can be better than
  [30 minutes at 900 °C](https://www.mks.com/n/thermal-annealing).
- **Polish.** Printing tools stay sharp over
  [only a limited range of heights](https://technav.ieee.org/topic/planarization/), so a wafer left
  uneven by earlier steps must be levelled by chemical-mechanical polishing (CMP), with a slurry that holds
  [an abrasive, typically silica or ceria](https://technav.ieee.org/topic/planarization/).
- **Clean.** Dirt left on a wafer can [upset the finished circuits](https://www.mks.com/c/wafer-and-chamber-cleaning).
  In the RCA process, [published in 1970](https://technav.ieee.org/topic/surface-cleaning/),
  one bath deals with [organic films and particles](https://technav.ieee.org/topic/surface-cleaning/)
  and another with [metals](https://technav.ieee.org/topic/surface-cleaning/).
- **Measure.** Overlay is
  [how well one layer lines up with the layer beneath](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/).
  Factories check it
  [as soon as the resist pattern exists](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/),
  when a bad wafer
  [can still be printed again](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/).
  On leading processes, a 2022 report put the tolerance at
  [no more than a few nanometres](https://semiengineering.com/how-overlay-keeps-pace-with-euv-patterning/).

## Step 4: Print features finer than the wavelength

Resolution follows [a short formula: k1 × wavelength ÷ numerical aperture](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion).
The numerical aperture (NA) says
[how much light the optics gather](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion).
The factor k1 stands for the rest of the process and
[cannot fall below 0.25](https://www.asml.com/en/technology/lithography-principles/rayleigh-criterion).
All resolutions and limits in this step are widths of a line. "7 nm" and the like
[name processes, not sizes](https://spectrum.ieee.org/a-better-way-to-measure-progress-in-semiconductors). The pitch,
from one line to the next, is
[twice as large](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography)
when lines and gaps are equal.

**More aperture.** Argon-fluoride lasers give
[193 nm light, deep ultraviolet (DUV)](https://www.asml.com/en/technology/lithography-principles/light-and-lasers).
Immersion tools put
[water between the lens and the wafer](https://www.asml.com/en/news/stories/2023/how-immersion-lithography-saved-moores-law),
and ASML, which makes them, reaches an NA of
[1.35](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors).
Guess: by the formula, the limit is then about 36 nm. ASML quotes
[38 nm](https://www.asml.com/en/technology/lithography-principles/light-and-lasers), a fifth of
the wavelength.

**More steps.** Beyond that, one exposure is not enough. In self-aligned double patterning,
a film is deposited over a printed line and etched, so that it survives as
[a spacer on each side](https://semiengineering.com/self-aligned-double-patterning-part-deux/).
One line [has become two](https://semiengineering.com/self-aligned-double-patterning-part-deux/).
By a 2016 account, immersion printing at 7 nm splits a pattern in four,
[twice as many parts as at 16 and 14 nm](https://semiengineering.com/multi-patterning-problems-grow/).

![Three stages from left to right: a printed line stands on a base, a film covers the line and the base, and after etching only two spacers are left of the film, one on each side of the line.](../visuals/06-lesson-spacers.svg)

*Not to scale. The drawing does not show what happens to the printed line later. Source: [Semiconductor Engineering](https://semiengineering.com/self-aligned-double-patterning-part-deux/).*

**A shorter wavelength.** EUV light has a wavelength of
[13.5 nm](https://www.asml.com/en/technology/lithography-principles/light-and-lasers). ASML says
that its source makes it from
[tin droplets some 25 µm wide](https://www.asml.com/en/technology/lithography-principles/light-and-lasers).
One laser pulse [flattens a droplet](https://www.asml.com/en/technology/lithography-principles/light-and-lasers), and a stronger one
[turns it into glowing plasma](https://www.asml.com/en/technology/lithography-principles/light-and-lasers),
[50,000 times a second](https://www.asml.com/en/technology/lithography-principles/light-and-lasers).
Lenses [would swallow this light](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors),
so the optics are [mirrors in a vacuum](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors).
The gain is that fine layers no longer need
[a long chain of immersion steps](https://technav.ieee.org/topic/extreme-ultraviolet-lithography/).

**What EUV did not cure.** ASML gives its machines with an NA of 0.33 a resolution of
[13 nm](https://www.asml.com/en/products/euv-lithography-systems).
In 2019 the research centre imec put the practical limit of a single exposure higher, at
[15 to 16 nm](https://imec-int.com/en/imec-magazine/imec-magazine-june-2019/euv-lithography-weighing-the-options-for-future-logic-and-memory-applications),
and named [random failures as a cause](https://imec-int.com/en/imec-magazine/imec-magazine-june-2019/euv-lithography-weighing-the-options-for-future-logic-and-memory-applications).
An equal dose of EUV holds
[a fourteenth as many photons as 193 nm light](https://semiengineering.com/finding-predicting-euv-stochastic-defects),
so chance matters more. Some lines come out with gaps, and
[some contacts do not open](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography).
A stronger dose helps, but
[slows the machine](https://semiengineering.com/finding-predicting-euv-stochastic-defects).
[Better resists and processes](https://semiengineering.com/finding-predicting-euv-stochastic-defects)
have eased the problem too.

**High NA EUV** machines, by ASML's figures, have an NA of
[0.55](https://www.asml.com/en/technology/lithography-principles/lenses-and-mirrors) and a
resolution of [8 nm](https://www.asml.com/en/products/euv-lithography-systems).
Their optics shrink the mask
[four times in one direction and eight in the other](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography).
With a standard mask, that
[halves the area printed at once](https://www.imec-int.com/en/articles/high-na-euvl-next-major-step-lithography),
so a large die must be
[stitched together from two exposures](https://semiengineering.com/high-na-euv-up-in-stitches/).
TSMC and ASML announced a move to larger masks, which avoid this, in
[September 2026](https://semiengineering.com/high-na-euv-up-in-stitches/).

In July 2026 ASML said Intel was using High NA in volume production, for
[certain layers of some Core Ultra Series 3 chips](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips?type=News).
Intel [confirmed this in September](https://www.intel.com/content/www/us/en/newsroom/news/intel-foundry/intel-foundry-asml-accelerate-industry-readiness-for-high-na-euv.html).
ASML says the older EUV machines are
[qualified for the same layers](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips?type=News).

## Step 5: Build the transistors

This part is called the front end of line. The order follows
[one TSMC patent on a FinFET](https://patents.google.com/patent/US11862638B2/en).

- Trenches are cut so that [fins of silicon stand between them](https://patents.google.com/patent/US11862638B2/en),
  and [insulation goes in between the fins](https://patents.google.com/patent/US11862638B2/en).
- A [stand-in gate](https://patents.google.com/patent/US11862638B2/en) is laid across the
  future channels, with [insulating spacers on its walls](https://patents.google.com/patent/US11862638B2/en).
- The source and drain are [grown as crystal in the fins](https://patents.google.com/patent/US11862638B2/en)
  and [covered with insulator](https://patents.google.com/patent/US11862638B2/en).
- The stand-in is [etched away](https://patents.google.com/patent/US11862638B2/en). A
  [gate insulator and then the real electrode](https://patents.google.com/patent/US11862638B2/en)
  take its place.

Why build a gate only to remove it? In the order that used to be normal, the gate is
[already there when source and drain are doped](https://spectrum.ieee.org/semiconductors/design/the-highk-solution),
so it must survive the anneal. Polysilicon can, but
[some metals may not](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).
Intel's engineers therefore chose to
[deposit the gate metal after the heat](https://spectrum.ieee.org/semiconductors/design/the-highk-solution).

**A gate-all-around transistor adds three things.** In the nanosheet form described here,
its channels are [stacked silicon sheets](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
[Why that shape helps](03-science.md) is covered in the section on the science.

1. The wafer starts with
   [layers of silicon and silicon-germanium](https://semiengineering.com/whats-different-about-next-gen-transistors)
   in turn. Tall stacks bring
   [stress and extra capacitance](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law),
   so the authors of a 2019 IEEE Spectrum article advise against going as far as
   [the 19 layers shown in research](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).
2. After the stand-in gate, the silicon-germanium is
   [cut back](https://semiengineering.com/whats-different-about-next-gen-transistors)
   to make room for an inner spacer. This cut
   [decides the gate length](https://semiengineering.com/whats-different-about-next-gen-transistors).
3. The source and drain
   [come next](https://semiengineering.com/whats-different-about-next-gen-transistors), and hold
   the sheets at both ends. The stand-in gate is then removed,
   [as in one IBM patent](https://patents.google.com/patent/US10714392). Now
   [the filling between the sheets](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law)
   can be dissolved. The chemical has to be choosy, or narrow transistors
   [lose part of their silicon](https://semiengineering.com/whats-different-about-next-gen-transistors).
   Atomic layer deposition then wraps each one in
   [insulator, followed by metal](https://spectrum.ieee.org/the-nanosheet-transistor-is-the-next-and-maybe-last-step-in-moores-law).

## Step 6: Add contacts and wiring

**Contacts.** The middle of line
[links the transistors to the wiring above](https://semiengineering.com/dealing-with-resistance-in-chips/).
Its contacts land on
[source, drain and gate](https://www.imec-int.com/en/articles/view-logic-technology-roadmap).
In a common form, each is a small hole
[filled with tungsten](https://semiengineering.com/dealing-with-resistance-in-chips/) and
[lined with titanium and titanium nitride](https://semiengineering.com/dealing-with-resistance-in-chips/).
To lower the resistance of the joint, metal and silicon are usually
[made to form a compound, a silicide](https://semiengineering.com/the-hidden-cost-of-contact-resistance/).
Intel [turned to cobalt here](https://semiengineering.com/dealing-with-resistance-in-chips/) for its
10 nm process.

**Wiring.** The back end of line follows. Imec counted in 2020
[up to 15 metal layers](https://www.imec-int.com/en/articles/view-logic-technology-roadmap), of
which [3 to 6 are typically the fine local ones](https://www.imec-int.com/en/articles/view-logic-technology-roadmap).
Copper wiring uses the dual-damascene method, which by imec's account
[was introduced in chips in 1997](https://www.imec-int.com/en/articles/semi-damascene-metallization-inflection-point-back-end-line-processing).
It works backwards. The insulator comes first and is
[cut into the shape of the wires](https://www.iue.tuwien.ac.at/phd/orio/node10.html). A barrier,
[typically based on tantalum](https://www.iue.tuwien.ac.at/phd/orio/node10.html), goes in to
[keep copper out of the insulator](https://www.iue.tuwien.ac.at/phd/orio/node10.html). A
[thin copper seed](https://www.iue.tuwien.ac.at/phd/orio/node10.html) follows, and electroplating
then [fills wires and vias together](https://www.iue.tuwien.ac.at/phd/orio/node10.html). Vias are
[the vertical links between layers](https://www.imec-int.com/en/articles/view-logic-technology-roadmap). Finally
[CMP takes off the surplus](https://www.iue.tuwien.ac.at/phd/orio/node10.html).

![Four stages from left to right. The insulator is cut to the shape of a wire and a via, a barrier and a thin copper seed coat the cut, copper fills it, and polishing takes off the surplus.](../visuals/06-lesson-copper-wire.svg)

*Not to scale. Source: [TU Wien](https://www.iue.tuwien.ac.at/phd/orio/node10.html).*

For the finest layers imec proposes semi-damascene, which
[patterns the metal itself](https://www.imec-int.com/en/articles/semi-damascene-metallization-inflection-point-back-end-line-processing).
It needs a metal that can be etched,
[such as tungsten, molybdenum or ruthenium](https://www.imec-int.com/en/articles/semi-damascene-metallization-inflection-point-back-end-line-processing).

**Power from the back** adds a second side to the job. In a flow that imec described in 2022,
power rails are
[buried early, once the isolation trenches are done](https://www.imec-int.com/en/articles/how-power-chips-backside).
The finished front is
[bonded to a carrier wafer](https://www.imec-int.com/en/articles/how-power-chips-backside), and
the back is [ground and polished thin](https://www.imec-int.com/en/articles/how-power-chips-backside).
Tiny vias are then
[opened from the back](https://www.imec-int.com/en/articles/how-power-chips-backside) to
[meet the rails](https://www.imec-int.com/en/articles/how-power-chips-backside), and
[metal is added there](https://www.imec-int.com/en/articles/how-power-chips-backside).
Alignment is hard, because
[bonding pulls the wafer out of shape](https://www.imec-int.com/en/articles/how-power-chips-backside).
With corrections, imec says, the error can be brought
[below 10 nm](https://www.imec-int.com/en/articles/how-power-chips-backside).

Intel's version
[starts with the transistors and signal wiring](https://www.intel.com/content/www/us/en/newsroom/news/powervia-intel-achieves-chipmaking-breakthrough.html),
then turns the wafer over. Ben Sell of Intel claimed in 2023 that relaxed front wiring
[saves more than the extra steps cost](https://www.intel.com/content/www/us/en/newsroom/news/powervia-intel-achieves-chipmaking-breakthrough.html).

## Step 7: Watch defects, yield and time

**Yield** is the share of dies on a wafer that
[meet their specification](https://technav.ieee.org/topic/integrated-circuit-yield/). The simplest
model is [exp(−D₀A)](https://technav.ieee.org/topic/integrated-circuit-yield/), where D₀ is
[defects per square centimetre](https://technav.ieee.org/topic/integrated-circuit-yield/) and A is
[the die's area](https://technav.ieee.org/topic/integrated-circuit-yield/). Guess: with an
invented D₀ of 0.1, the model gives a 1 cm² die about 90% and an 8 cm² die about 45%.
Real defects [gather in clusters](https://technav.ieee.org/topic/integrated-circuit-yield/), so
the model [paints too dark a picture](https://technav.ieee.org/topic/integrated-circuit-yield/).

**Causes have changed.** By a 2022 report, systematic faults, such as those tied to
[a particular layout pattern](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes),
are becoming a bigger worry than
[random ones at the most advanced nodes](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes).
On one GlobalFoundries 14 nm process, a contact short in a single cell layout
[caused a die loss of more than 5% at the wafer edge](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes).
The cure was [a change to the mask correction](https://semiengineering.com/systematic-yield-issues-now-top-priority-at-advanced-nodes).
Memory has another defence: a DRAM chip can carry
[extra rows and columns that replace faulty ones](https://technav.ieee.org/topic/chip-repair/).

**Time.** Wafers typically travel in
[lots of 25](https://semiengineering.com/battling-fab-cycle-times). A 2017 article gave
[1 to 1.5 days per mask layer](https://semiengineering.com/battling-fab-cycle-times) as the
average, and these rough totals for
[the printing methods of that time](https://semiengineering.com/battling-fab-cycle-times):

| Process | Mask layers | Days in the factory |
| --- | --- | --- |
| 28 nm | [40 to 50](https://semiengineering.com/battling-fab-cycle-times) | [About 40](https://semiengineering.com/battling-fab-cycle-times) |
| 14 and 10 nm | [60](https://semiengineering.com/battling-fab-cycle-times) | [60](https://semiengineering.com/battling-fab-cycle-times) |
| 7 nm | [80 to 85, expected](https://semiengineering.com/battling-fab-cycle-times) | [80 to 85, expected](https://semiengineering.com/battling-fab-cycle-times) |

At the average pace, 40 to 50 layers would take 40 to 75 days, so "about 40" fits only the low
end. Robert Leachman of UC Berkeley put the best factories at
[0.8 days per layer](https://semiengineering.com/battling-fab-cycle-times).
[Waiting](https://semiengineering.com/battling-fab-cycle-times) was the largest single part of the
time. More than
[1,000 steps](https://www.everycrsreport.com/reports/R47508.html) may go into advanced logic, the US
Congressional Research Service wrote in 2023, and an average chip order takes
[over four months](https://www.everycrsreport.com/reports/R47508.html).

## Step 8: Test the wafer, cut it and sort the dies

**Two electrical tests come before cutting.** This account follows Averroes, which sells
[inspection software to chip factories](https://averroes.ai/blog/wafer-probe-test). Wafer
acceptance test does not touch the products. It measures
[test structures placed in the lanes that will be cut](https://averroes.ai/blog/wafer-probe-test). Wafer
probe, or wafer sort, tests
[the dies themselves](https://averroes.ai/blog/wafer-probe-test). Finding a bad die here saves money,
because [nobody then pays to package it](https://averroes.ai/blog/wafer-probe-test). Probing has a
risk: needle marks can [weaken the wire bonds made later](https://averroes.ai/blog/wafer-probe-test).

**Cutting**, or dicing, follows the lanes. This comparison comes from KLA, whose 2022 article
promotes the plasma method:

| Method | How it cuts | Drawback or gain, by KLA's account |
| --- | --- | --- |
| Blade | [A spinning abrasive disc](https://semiengineering.com/plasma-dicing-101-the-basics/) | [The force of cutting may damage dies](https://semiengineering.com/plasma-dicing-101-the-basics/) |
| Laser | [Vaporises the lane](https://semiengineering.com/plasma-dicing-101-the-basics/), or [weakens it inside so that it tears](https://semiengineering.com/plasma-dicing-101-the-basics/) | [Costs far more than a blade](https://semiengineering.com/plasma-dicing-101-the-basics/) |
| Plasma | [Etches the lanes with fluorine](https://semiengineering.com/plasma-dicing-101-the-basics/) | [Leaves the dies unhurt](https://semiengineering.com/plasma-dicing-101-the-basics/) |

**Sorting** comes next. A die that passed on the wafer
[may have been cracked by the cutting](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening),
so some companies
[test again after cutting](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening).
The aim is that only a
["known good die"](https://semiengineering.com/quest-for-kgd-drives-singulated-die-screening) is
packaged. Full proof can be too dear: Amy Leong of the probe-card maker
FormFactor wrote in 2020 that testing every memory die completely before stacking
[often does not pay](https://semiengineering.com/wafer-test-challenges-for-chiplets/).

## Step 9: Package the dies

| Connection | How it joins | Pitch, early 2022 |
| --- | --- | --- |
| Wire bond | [Fine metal wires, such as gold or copper](https://technav.ieee.org/topic/semiconductor-device-packaging/) | Not compared here |
| Flip chip | [Bumps on the chip, which is then turned face down](https://technav.ieee.org/topic/semiconductor-device-packaging/) | [50 to 300 µm](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins) |
| Microbump | [A smaller copper bump](https://semiengineering.com/scaling-bump-pitches-in-advanced-packaging/) | [40 µm at its finest](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins) |
| Hybrid bond | [Copper pads joined directly](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins) | [9 µm at TSMC](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins) |

Pitch counts one joint and the gap beside it. At a pitch of 40 µm,
[the gap is about 15 µm](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins).

Wire bonding [dates from the 1950s](https://semiengineering.com/the-next-advanced-packages), yet a
2020 article, citing TechSearch, still found it in
[75 to 80% of packages](https://semiengineering.com/the-next-advanced-packages).

**In a flip chip,** the joints form when
[the solder is melted](https://technav.ieee.org/topic/flip-chip-solder-joints/). Silicon and
substrate expand by different amounts, and
[each change of temperature strains the outer joints](https://technav.ieee.org/topic/flip-chip-solder-joints/).
A polymer underfill, drawn in below the die, shares out the stress and extends fatigue life
[about tenfold](https://technav.ieee.org/topic/flip-chip-solder-joints/).

![A chip lies face down on its substrate, seen from the side. From top to bottom come silicon, transistors, contacts, wiring and vias, bumps with underfill between them, and the substrate.](../visuals/06-lesson-flip-chip.svg)

*Nothing is to scale. A real chip has far more transistors and bumps, and can have more wiring layers. Sources: the links in steps 5, 6 and 9.*

**Chiplets** can sit side by side on an interposer, for example a silicon base with
[vertical connections running through it](https://technav.ieee.org/topic/through-silicon-vias/).
This is called [2.5D](https://semiengineering.com/next-gen-3d-chip-packaging-race-begins). Fan-out packages
[do without the interposer](https://semiengineering.com/the-next-advanced-packages).

**Stacks** go upwards. High-bandwidth memory is
[a tower of memory dies](https://semiengineering.com/hbm4-sticks-with-microbumps-postponing-hybrid-bonding/).
As of January 2026 stacks of
[12 dies](https://semiengineering.com/hbm4-sticks-with-microbumps-postponing-hybrid-bonding/) were
available, according to Hamed Gholami Derami of Brewer Science. Pax Wang of the foundry UMC
points to a practical merit of microbumps:
[bad memory dies can be found before the stack is soldered](https://semiengineering.com/hbm4-sticks-with-microbumps-postponing-hybrid-bonding/).
With hybrid bonding he expects testing to be
[much harder](https://semiengineering.com/hbm4-sticks-with-microbumps-postponing-hybrid-bonding/).

**Hybrid bonding** uses [no solder](https://technav.ieee.org/topic/3d-integration/). The oxide
surfaces [grip each other on contact](https://spectrum.ieee.org/hybrid-bonding). The copper pads sit
slightly lower, and join only when
[heat makes them expand](https://spectrum.ieee.org/hybrid-bonding). When whole wafers
are joined with a target of 100 nm, there is
[almost no room for bow or warp](https://spectrum.ieee.org/hybrid-bonding).
Chips can also be bonded one at a time. In principle
[each can then be tested first, and sizes can be mixed](https://spectrum.ieee.org/hybrid-bonding).

## Step 10: Test the finished part

| Check | What is done | What it catches |
| --- | --- | --- |
| Burn-in | [Stress with raised voltage, heat or both](https://technav.ieee.org/topic/burn-in/). In 2021 the packaging company Amkor gave typical values of [30% over the working voltage](https://semiengineering.com/the-importance-of-product-burn-in-test/) and [95 to 105 °C](https://semiengineering.com/the-importance-of-product-burn-in-test/) | [Parts that would fail early in use](https://technav.ieee.org/topic/burn-in/) |
| Final test | [Measures the packaged part](https://averroes.ai/blog/wafer-probe-test) | Guess: damage from cutting and packaging, which wafer probe came too early to see |
| System-level test, [for some chips where quality is critical](https://semiengineering.com/software-driven-and-system-level-tests-drive-chip-quality/) | Teradyne, which sells test equipment, says that [the part does its normal job in a set-up like the final product](https://semiengineering.com/ai-chiplet-architectures-redefining-test-insertions/) | By Teradyne's account: [failures that the separate tests before it cannot provoke](https://semiengineering.com/ai-chiplet-architectures-redefining-test-insertions/) |
| Qualification | At Texas Instruments: asks whether a chip, its package and the way it is made [will last as long as the industry demands](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html) | Guess: weaknesses of the type, not of one part |

Some companies would gladly do without burn-in,
[because of its price](https://semiengineering.com/using-analytics-to-reduce-burn-in). Complex
chips have needed it all the same, since
[their users expect few failures](https://semiengineering.com/using-analytics-to-reduce-burn-in).

**Qualification asks a different question.** Burn-in screens parts on their way to customers.
Qualification judges
a type of product. Texas Instruments applies the standard JESD47, from the
industry body JEDEC, to
[whole families, new devices and major changes](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html),
and sometimes [relies on similarity](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html)
instead of a new test. NXP starts from
[the ways in which parts can fail](https://www.nxp.com/company/about-nxp/quality/product-qualification:QUALITY__QUALIF)
and chooses tests to match. Its list includes these, each with a standard and a
[doubled, "robust"](https://www.nxp.com/company/about-nxp/quality/product-qualification:QUALITY__QUALIF) level:

- [1,000 or 2,000 hours of operation](https://www.nxp.com/company/about-nxp/quality/product-qualification:QUALITY__QUALIF)
  with the silicon at 150 °C
- [500 or 1,000 swings between −65 and 150 °C](https://www.nxp.com/company/about-nxp/quality/product-qualification:QUALITY__QUALIF)
- [96 or 192 hours at 130 °C and 85% relative humidity](https://www.nxp.com/company/about-nxp/quality/product-qualification:QUALITY__QUALIF)

Guess: a pass shows that the samples survived. It does not promise that every part will.

## Where microcontrollers differ

**Older processes.** In 2018 Sam Geha of Cypress said that car microcontrollers for body,
instrument and powertrain jobs, with their flash on the chip, were made at
[28 nm, 40 nm or larger](https://semiengineering.com/embedded-flash-scaling-limits).
Renesas argued in 2024 that its 110 nm process
[weighs cost well against speed and power](https://www.renesas.com/us/en/blogs/unlocking-unprecedented-power-efficiency-renesas-advanced-110nm-process-technology)
and [copes with many supply voltages](https://www.renesas.com/us/en/blogs/unlocking-unprecedented-power-efficiency-renesas-advanced-110nm-process-technology).

**Flash is an extra process inside the process.** Writing and erasing it takes
[more than 5 V](https://www.synopsys.com/articles/future-nvm-memories.html), says the design-tool
company Synopsys. Geha put the added masks at
[8 to 13 for 40 nm](https://semiengineering.com/embedded-flash-scaling-limits) and
[9 to 18 for 28 nm](https://semiengineering.com/embedded-flash-scaling-limits). Synopsys gives
[5 to 13](https://www.synopsys.com/articles/future-nvm-memories.html) without naming a process. Nor, Geha said,
[can it be combined with FinFETs](https://semiengineering.com/embedded-flash-scaling-limits),
although Renesas had
[described such a version in 2016](https://semiengineering.com/embedded-flash-scaling-limits). That
was research, with no product expected before 2023.
Journalist Bryon Moyer wrote in July 2026 that flash built into logic chips had
[come to a halt at 28 nm](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).

Two newer memories, magnetic RAM (MRAM) and resistive RAM (RRAM), ask
[less extra work of the factory](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/).
Suhail Zain of UMC gives a reason: they can be made
[mainly in the back end](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/), after
the transistors.

**Analogue blocks gain less from shrinking.** They
[do not get smaller as logic does](https://semiengineering.com/wrestling-with-analog-at-3nm),
says Sathishkumar Balasubramanian of the design-tool company Siemens EDA. Shrinking also
[often costs them quality](https://semiengineering.com/analogs-unfair-disadvantage).
Guess: a chip that is largely flash and analogue would pay for the masks of a new process and
get little back.

**Cars demand more proof.** The automotive standard AEC-Q100
[sets grades by temperature](https://semiengineering.com/challenges-in-using-sub-7nm-ics-in-automotive). Grade 1
covers [−40 to 125 °C](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html),
and grade 3 [−40 to 85 °C](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html).
Grade 0, the strictest, [reaches 150 °C](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html).
At Texas Instruments, automotive parts are measured
[hot as well as at room temperature](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html)
around the stress tests, whereas commercial ones are measured afterwards
[at room temperature only](https://www.ti.com/support-quality/faqs/qualification-summary-faqs.html).
Flash brings a further question, how long it keeps its data. For the ATmega8A, Microchip projects
[far less than one failure per million over 20 years at 85 °C](https://onlinedocs.microchip.com/g/GUID-80B1922D-872B-40C8-A8A5-0CBE009FD908-en-US-3/GUID-BFD2EFA5-BA6A-4B0F-ADE1-62ABF09D525D.html).

## What it costs in money, energy and water

These figures come from different studies, so each has its own date and limits.

| Item | Estimate | Whose, and what it covers |
| --- | --- | --- |
| A new factory | [$35 to 43 billion over ten years](https://bcg.com/publications/2023/navigating-the-semiconductor-manufacturing-costs) | Boston Consulting Group, 2023. An imagined plant for 2 nm and below, finished in 2026, with building and running costs |
| One finished wafer | [About $18,000 at 3 nm and $5,000 at 28 nm](https://www.notebookcheck.net/TSMC-3nm-wafer-costs-surge-to-18-000.943017.0.html) | Analyst Ben Bajarin, reported in January 2025, for TSMC. The report calls it both a price and a cost |
| One large 5 nm chip | [$238 paid to the foundry](https://www.eenewseurope.com/en/ai-report-compares-5nm-and-earlier-node-wafer-costs/), and [$80 to package and test](https://www.eenewseurope.com/en/ai-report-compares-5nm-and-earlier-node-wafer-costs/) | Georgetown University's CSET, for 2020. An imagined 610 mm² graphics chip, with design counted separately. The news report does not say if faulty dies are counted |
| Electricity | [0.743 kWh per cm² of wafer](https://ideas.repec.org/a/eee/energy/v35y2010i9p3788-3792.html) | Hu and colleagues, published in 2010. Four Taiwanese factories making DRAM, a type of memory, on 300 mm wafers |
| Very pure water | [7 litres per cm² of wafer](https://www.mks.com/n/semiconductor-ultrapure-water) | The 2011 industry roadmap, as quoted by MKS |
| Emissions | [About 1,600 kg CO₂ equivalent per wafer](https://www.imec-int.com/en/articles/how-can-we-reduce-environmental-impact-chip-manufacturing) | Imec's model of a 2 nm-class process, 2025. It varies with the source of electricity |

Guess: a 300 mm wafer has about 707 cm², so by the two older rows it would take roughly 525 kWh
and 5,000 litres. In imec's 2020 model newer processes need more, with electricity per
wafer rising [3.46 times from 28 nm to 2 nm](https://www.imec-int.com/en/articles/environmental-footprint-logic-cmos-technologies),
and very pure water [2.3 times](https://www.imec-int.com/en/articles/environmental-footprint-logic-cmos-technologies).

Taking in water is [not the same as losing it](https://semiengineering.com/how-semiconductor-fabs-use-water/).
By an article of August 2025, the foundry UMC reports recycling
[84.3% of its process water](https://semiengineering.com/how-semiconductor-fabs-use-water/)
across the company.

Looked up 24 December 2026.
