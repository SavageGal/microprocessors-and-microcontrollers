# The name on the chip: who is building now, and who stands behind them

Ajinomoto [makes the seasoning MSG](https://wccftech.com/the-seasoning-company-behind-your-food-flavors-could-control-the-future-of-ai-chips/).
It also makes build-up film, which serves as
[insulation in the base under a chip](https://en.edaily.co.kr/news/eda202608265585/). For the kind
used with high-performance chips, a Korean report of August 2026 calls its position
[close to a monopoly](https://en.edaily.co.kr/news/eda202608265585/). It is hardly the first name
that comes to mind when somebody buys a server.

A chip usually goes by one name: AMD's, say, or Apple's, or Infineon's. This read asks who else
has to deliver for that name. For the processors in phones, PCs and servers, the trail followed
here leads backward, to designs, factories, machines and materials that come from other companies.
For microcontrollers, the small chips inside cars and household machines, it also leads forward,
to software and to years of supply.

Everything below is as known in December 2026, and it will age quickly. Some of the products are only
announced, and some of the company deals are agreed but not finished. Where a company speaks
about itself, the text says so. Nothing here is investment advice. Most companies, the export
rules and nearly all revenue figures are left out. The full sections on
[microprocessor companies](../detailed/07-microprocessor-companies.md) and
[microcontroller companies](../detailed/08-microcontroller-companies.md) have more.

A word on words. In this read, "announced" means shown or promised, "sampling" means that
customers have trial parts, and "shipping" means that deliveries have begun. "Volume production",
or mass production, is something a factory does, and the text says who claims it. "Generally available" is the
seller's own phrase.

## Two rivals, two ways to get a chip made

Start with two old rivals. AMD and Intel both design
[x86 processors](https://magica.com/news/intel-desktop-cpu-shipment-share-jumps-gaming-verdict-waits).
The label x86 names an instruction set, which settles
[what commands a processor obeys and what sort of data it can handle](https://www.arm.com/glossary/isa).
That much they share. How the silicon gets made is another matter.

In November 2026 AMD's EPYC 9006, a processor for servers, became
[generally available](https://ir.amd.com/news-events/press-releases/detail/1305/amd-showcases-6th-gen-amd-epyc-processors-to-lead-next-era-of-ai-and-enterprise-computing)
in one of its versions, by AMD's own account. The design is AMD's. The chips are
[made by another company, TSMC](https://ir.amd.com/news-events/press-releases/detail/1287). In May
2026 AMD said that this output was
[being stepped up in Taiwan](https://ir.amd.com/news-events/press-releases/detail/1287), and that
[TSMC's site in Arizona would be used later](https://ir.amd.com/news-events/press-releases/detail/1287).

Intel does both jobs. It designs processors and
[runs factories that make them](https://www.intc.com/news-events/press-releases/detail/1759/intel-reports-fourth-quarter-and-full-year-2025-financial-results).
Its Xeon 6+ server chip
[was shipping on June 1, 2026](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/),
according to the review site ServeTheHome. Yet owning factories has not ended the worry about
supply. In its results for the third quarter of 2026 Intel said that demand for Xeon was so
strong that
[finding more supply came first](https://www.intc.com/news-events/press-releases/detail/1786/intel-reports-third-quarter-2026-financial-results).

One name leans on a factory that belongs to somebody else. The other has its own factories and
still, as a later part shows, prints with machines that it does not make. The drawing below is a
map of both routes.

![Eight boxes joined by arrows. Processor designers pass a design to chip factories, which pass chips to packaging and test. Design software and ready-made cores go to the designers. Mirrors and lasers go into machines, and machines to the factories. Materials go to the factories and to packaging.](../visuals/07-lesson-who-does-what.svg)

*Follow the yellow boxes first, then count the white ones that feed them. The map is simplified.
Sources:
[designers](https://magica.com/news/intel-desktop-cpu-shipment-share-jumps-gaming-verdict-waits),
[design software](https://newsletter.semianalysis.com/p/eda-market-primer?open=false),
[ready-made cores](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions),
[factories](https://www.tsmc.com/english/dedicatedFoundry),
[machines](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na),
[mirrors](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/),
[lasers](https://www.irishtimes.com/technology/2026/10/01/cornering-the-market-for-machines-that-make-nvidias-ai-chips/),
[wafers](https://news.mynavi.jp/techplus/article/20260403-4291178/),
[photoresist](https://www.tok.co.jp/eng/products/semiconductor),
[build-up film](https://en.edaily.co.kr/news/eda202608265585/),
[packaging](https://www.idc.com/?p=112329).*

## Borrowing the idea

Many other processors start from Arm. Arm is
[a company](https://newsroom.arm.com/news/arm-agi-cpu-launch), and it is also
[an instruction set](https://www.arm.com/glossary/isa) that others can license. Apple, for one,
[holds such a license](https://macrumors.com/2023/09/06/apple-inks-new-deal-arm-chip-designer)
for its own chips.

How much gets borrowed varies. A company can take the instruction set alone and design its own
cores, the processors inside the chip. Qualcomm
[does this for its top Snapdragon phone chips](https://www.servethehome.com/qualcomm-unveils-snapdragon-8-elite-gen-6-and-elite-extreme-gen-6-next-gen-flagship-mobile-chips/).
Or it can take
[cores that Arm has already designed](https://9to5google.com/2026/09/15/mediatek-dimensity-9600-pro-chip/)
and put a chip around them, as MediaTek does. Microsoft mixes the two: its Cobalt 200 server
processor joins
[an Arm core design to parts of Microsoft's own](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/).
Customers do not buy that chip. Since November 2026, by Microsoft's account, they can
[rent a machine that has one inside](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/),
and that is what "generally available" means here.

Sometimes the accounts do not even agree on whose design it is. In October 2026, by a news
report, Nvidia announced that laptops with its Arm-based PC processor were
[on sale worldwide from six brands](https://www.neoteo.com/en/nvidia-announced-global-availability-of-rtx-spark-laptops).
Nvidia says that MediaTek
[was a partner in the work](https://nvidianews.nvidia.com/news/nvidia-microsoft-windows-pcs-agents-rtx-spark).
The Anadolu news agency calls the processor
[MediaTek's design](https://aa.com.tr/en/economy/nvidia-pushes-into-pc-market-with-arm-based-chip-for-microsoft-dell-hp-laptops/3953049).

Lending ideas can pay. For the quarter it reported in November 2026, Arm counted
[$773 million from licenses and other sources](https://newsroom.arm.com/news/arm-q2-fye27-results)
and
[$670 million from royalties](https://newsroom.arm.com/news/arm-q2-fye27-results). Then there is
its newer plan. In March 2026 the supplier of designs
[announced a finished data-center chip of its own](https://newsroom.arm.com/news/arm-agi-cpu-launch),
with [Meta as its main partner](https://newsroom.arm.com/news/arm-agi-cpu-launch). By its own
account it had taken orders by November 4, but the commercial deliveries
[were still to come](https://newsroom.arm.com/news/arm-q2-fye27-results). A guess: this makes Arm
a competitor of companies that build on its own instruction set.

There is another place to borrow. RISC-V is
[an open architecture](https://www.renesas.com/en/products/microcontrollers-microprocessors) for
processors. SiFive, which
[supplies core designs](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions)
for it, says that it
[raised $400 million](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions)
in April 2026, with
[Nvidia among the investors](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions).
Qualcomm announced in December 2025 its purchase of
[Ventana, a RISC-V specialist](https://www.qualcomm.com/news/releases/2025/12/qualcomm-acquires-ventana-micro-systems--deepening-risc-v-cpu-ex).
Both of these backers also sell Arm-based processors. A guess: they may be looking for a second
option beside Arm. Neither source says so.

Then there are the tools that every design needs. Electronic design automation, or
EDA, is the software with which engineers
[turn a design into something a factory can make](https://newsletter.semianalysis.com/p/eda-market-primer?open=false).
Three suppliers stand out: Synopsys, Cadence and Siemens EDA. In May 2026 the research firm
SemiAnalysis gave them
[over 85% of the market together](https://newsletter.semianalysis.com/p/eda-market-primer?open=false),
but did not spell out what it counts. TrendForce's shares for 2024, basis not stated, add up to
[74%](https://www.trendforce.com/news/2025/06/02/news-china-revenue-at-risk-as-u-s-curbs-slam-eda-giants-impact-on-synopsys-cadence-and-more/).

And the roles are not fixed. GlobalFoundries is
[a manufacturer of chips](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm).
In August 2025 it bought
[MIPS](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm),
and in June 2026
[the ARC processor business of Synopsys](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm),
so it now owns processor cores as well. MIPS will turn up again, inside a chip for cars.

All this comes before the factory. By then, a chip with one name on it may already rest on an
instruction set or a core design from one company and on design software from another.

## The factory, and who vouches for it

A foundry makes chips for other companies. TSMC says that it
[does nothing else](https://www.tsmc.com/english/dedicatedFoundry). For the third quarter of
2026, the research firm TrendForce estimates TSMC's share of foundry revenue at
[74%](https://www.trendforce.com/presscenter/news/20261210-13349.html), against
[5.4%](https://www.trendforce.com/presscenter/news/20261210-13349.html) for Samsung and
[5.1%](https://www.trendforce.com/presscenter/news/20261210-13349.html) for the Chinese foundry
SMIC. For the same quarter Counterpoint Research gives
[75%, 6% and 5%](https://www.counterpointresearch.com/en/insights/global-semiconductor-foundry-market-share),
basis not stated. Ask a wider question and the answer shrinks. IDC also counts packaging and test
firms, for example, and companies that make their own non-memory chips. In March 2026 it forecast
[44% for TSMC](https://www.idc.com/?p=112329) for the year.

A share says how much of the paid work goes to one name. It does not say how far along a factory
is with its newest process, meaning its way of making chips. For that, it helps to ask who is
speaking. Five makers follow, each with a different kind of support.

TSMC says that N2, its 2 nm process, has been in volume production
[since the last quarter of 2025](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/).
(Names like these are labels that each maker chooses for itself. The letters nm stand for
nanometer, a billionth of a meter.) Here the statement does not stand
alone. In TSMC's results for the third quarter of 2026,
[8% of wafer revenue](https://pr.tsmc.com/english/news/3346) came from 2 nm. A wafer is the slice
of silicon that chips are made on. An outsider adds to this: the analysis firm TechInsights, in work it calls preliminary,
[identified N2 in Apple's A20 Pro](https://www.techinsights.com/blog/apple-a20-pro-tsmc-2nm-processor-analysis).

Intel [says](https://www.intc.com/news-events/press-releases/detail/1759/intel-reports-fourth-quarter-and-full-year-2025-financial-results)
that its 18A process has been in volume production in the United States
[since late 2025](https://gcn.com/intel-18a-chip-high-volume-manufacturing/24170/). Its witness
is a supplier, ASML, which makes machines that print circuits. In July 2026 ASML said that Intel
was [making some Core Ultra Series 3 chips in high volume](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips)
with its newer type of machine, called High NA. The limits deserve as much attention as the news.
By ASML's account, the machine prints
[only some of the layers of 18A](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips),
and the older machines are
[approved for those layers too](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips).
A guess: this adds weight to Intel's statement. It is not independent proof, because the two
companies are supplier and customer.

In November 2026 Intel's chief executive said that the company had
[signed its first outside customer for 18A](https://thenextweb.com/news/intel-ceo-lip-bu-tan-says-intel-has-signed-its-first-outside-18a-customer).
That it is the first rests on Intel's word. The customer chose
[a variant, 18A-P](https://gcn.com/18a-chip-process-intel-signs-first/23486/), says Intel's
technology chief, and in June that variant
[entered a stage before volume production](https://gcn.com/18a-chip-process-intel-signs-first/23486/). Who the customer is, and how big the order is,
[has not been made public](https://gcn.com/18a-chip-process-intel-signs-first/23486/).

Samsung plays several parts at once. It designs phone chips, and a trade report of December 2026
that cites Samsung lists its Exynos 2700
[as in mass production](https://wccftech.com/samsung-announces-2nm-exynos-2700-and-4nm-exynos-modem-2700/)
on the company's own second 2 nm process. Even that chip
[has cores designed by Arm](https://semiconductor.samsung.com/processor/mobile-processor/exynos-2700/).
About its work for others Samsung said in October 2026 that it
[kept winning 2 nm orders](https://news.samsungsemiconductor.com/global/samsung-electronics-announces-third-quarter-2026-results/).
An order won is not a chip shipped, and the statement gives no 2 nm volume.

With SMIC the roles are reversed: the outsider speaks, and no statement by the company was found.
TechInsights says that SMIC's N+3 process was
[used for Huawei's Kirin 9030](https://www.techinsights.com/blog/analysis-can-china-even-build-data-center-ai-chips),
a phone chip, but gives no volume. And for Rapidus, which
[has Japanese state funding](https://www.nationthailand.com/news/world/40064957), only a plan was
found. It told Reuters that it would make 2 nm chips
[in the year to March 2028 for some chips, and later for others](https://www.thestar.com.my/tech/tech-news/2026/12/03/japan039s-rapidus-delays-production-start-for-some-cutting-edge-chips).

Five makers, then, and five different kinds of support: sales figures with an outside look, a
supplier's word, a trade report, an outside finding, and a plan. They should not be read as if
they were the same.

## Where there is nobody else to ask

Behind the factory, the number of names drops sharply in places. Circuits are
[printed onto silicon with light](https://www.asml.com/en/technology/lithography-principles). For
the smallest features, ASML's machines use
[extreme ultraviolet light, or EUV](https://www.asml.com/en/technology), with
[a wavelength of 13.5 nm](https://www.asml.com/en/products/euv-lithography-systems). According to Reuters, ASML is
[the only company that sells such machines](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na).
A Financial Times article calls its position a
[monopoly](https://www.irishtimes.com/technology/2026/10/01/cornering-the-market-for-machines-that-make-nvidias-ai-chips/).

ASML leans on others in turn. Its annual report for 2023 names Zeiss as its
[one and only supplier of lenses and mirrors](https://www.sec.gov/Archives/edgar/data/937966/000093796624000010/a2023annualreportbasedon.htm),
and in December 2026 Fortune described Zeiss as
[the single source of the mirrors in the EUV machines](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/).
The lasers come
[from Trumpf](https://www.irishtimes.com/technology/2026/10/01/cornering-the-market-for-machines-that-make-nvidias-ai-chips/).
If ASML is to build more machines, wrote the German news site Heise in April 2026, much
[depends on these two](https://heise.de/-11259594).

![A box marked Zeiss, mirrors, leads to a box marked ASML, EUV machines, and from there three arrows lead to three factories.](../visuals/07-lesson-narrow.svg)

*Two narrow points in a row: one source of mirrors, then one seller of machines. The three
factories are only an illustration. Sources:
[Zeiss](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/),
[ASML](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na).*

ASML itself expects a shortfall. In October 2026 it said that
its planned supply would
[fall short of full demand in 2027 and in 2028](https://www.storagenewsletter.com/2026/10/27/asml-fiscal-3q26-financial-results/).
A guess: narrow points like these can hold back the whole industry, because a factory with money
and orders still has no second shop for an EUV machine.

Materials have narrow points of their own. Photoresist is
[a material that reacts to light](https://www.tok.co.jp/eng/products/semiconductor), and it is
used to print the pattern. Of the type for EUV, three Japanese companies together held
[about 90%](https://www.digitaltoday.co.kr/en/view/34628/japans-materials-grip-strengthens-in-2-nanometre-era)
in 2025, by an estimate of the research firm QYResearch, basis not stated. Tom's Hardware, in May
2026, passed on unnamed industry estimates of
[nearly 85% by production volume](https://www.tomshardware.com/tech-industry/jsr-builds-first-taiwan-photoresist-plant-as-japanese-materials-makers-race-to-embed-next-to-tsmc).

Then there is the film from the start of this story. QYResearch put Ajinomoto's share of the
whole market for it at
[about 96%](https://www.giiresearch.com/report/qyr1917652-abf-ajinomoto-build-up-film-global-market-share.html)
in January 2026, again with no basis stated. A TV Asahi report, cited by TrendForce in May, said
[over 95%](https://www.trendforce.com/news/2026/05/08/news-ajinomoto-ramps-chip-packaging-push-with-%C2%A51-2b-land-buy-for-new-plant-in-2032-abf-margins-top-50-on-ai-boom/).

The film belongs to the last yellow box on the map, packaging and test. A modern processor may consist of several dies,
pieces of silicon that
[share one package](https://technav.ieee.org/topic/chiplets/), the housing around a chip, and need
[very dense wiring between them](https://technav.ieee.org/topic/chiplets/). Here the squeeze is room, not a single supplier. IDC wrote in March
2026 that TSMC did not have enough capacity for packages of this kind, and that
[outside firms were getting more of the work](https://www.idc.com/?p=112329). Adding room is
slow. Amkor, which is building in Arizona, raised its planned spending there to
[about $12 billion](https://finviz.com/news/389913/amkor-technology-announces-phase-2-of-arizona-advanced-packaging-and-test-campus-expands-investment-to-12-billion)
in September 2026, and expects to finish the second phase only
[by the end of 2029](https://finviz.com/news/389913/amkor-technology-announces-phase-2-of-arizona-advanced-packaging-and-test-campus-expands-investment-to-12-billion).

## Small chips, the same question

Now take a humbler chip. Texas Instruments (TI) describes microcontrollers, or MCUs, as
["self-contained systems with a processor core, memory and peripherals"](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm).
Peripherals are the helper circuits around the core. Such chips sit in
[car brakes and engine controls](https://heise.de/-10306616), and new ones are aimed at
[refrigerators and air conditioners](https://www.renesas.com/en/about/newsroom/renesas-expands-rl78-family-ultra-low-power-16-bit-rl78g21-mcu-optimized-smart-appliance-system).

A few names dominate here as well. The research firm Omdia, reported in spring 2026, estimated
MCU sales in 2025 at
[about $22.1 billion](https://heise.de/-11247952). Five companies took
[around 80%](https://heise.de/-11247952) of that. Infineon led with
[23.2%](https://heise.de/-11247952), and
[the next four](https://heise.de/-11247952) were NXP, Renesas, STMicroelectronics (ST) and
Microchip. Who is "number one" depends on the count, though. ST also claims first place by
revenue, and also cites Omdia, but for general-purpose MCUs,
[without the automotive and secure ones](https://community.st.com/t5/developer-news/stm32-ranked-number-one-in-general-purpose-microcontrollers-for/ba-p/889115).

Does the name say who made the chip? Not reliably. In 2025 TI made
[most of its wafers itself](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm).
In the same year ST bought in
[about 25% of its silicon, by value](https://www.sec.gov/Archives/edgar/data/932787/000093278726000009/stm-20251231.htm).
At Microchip, products made at outside foundries stood for
[about 65% of sales](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm)
in the year to March 2026. And
[Nordic](https://www.nordicsemi.com/About-us/Quality-Management),
[Silicon Labs](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm),
[Espressif](https://csa-iot.org/member/espressif-systems) and
[GigaDevice](https://www.gigadevice.com/about/news-and-event/news/gigadevice-listed-on-hkex) are
fabless, which means that outside factories make all their wafers. These figures cover each whole
company. No supplier was found that gives the split for MCUs alone.

Nor does the name say who designed the core. Most of the MCU makers in the full section use at
least one core from Arm. As of November 2026 Arm counted
[319 active members](https://newsroom.arm.com/news/arm-cortex-m42-accelerate-edge-ai-innovation)
in a scheme called Flexible Access, which opens many of its designs
[for free or at low cost](https://newsroom.arm.com/news/arm-cortex-m42-accelerate-edge-ai-innovation)
while a product is still in development.

Follow the trail further back, and more names from the first half return. One of Infineon's car
MCUs, the Aurix TC4Dx, was reported in 2024 to come
[from TSMC](https://www.eenewseurope.com/en/infineon-launches-first-aurix-tc4x-chip/). Nordic
announced in 2023 that one chip family would come
[from TSMC](https://www.nordicsemi.com/Nordic-news/2023/10/Nordic-announces-nRF54L-Series-expanding-industrys-most-efficient-Bluetooth-LE-portfolio?lang=en)
and another
[from GlobalFoundries](https://www.nordicsemi.com/Nordic-news/2023/10/Nordic-announces-nRF54L-Series-expanding-industrys-most-efficient-Bluetooth-LE-portfolio?lang=en).
A guess: few of these firms can afford to run newer processes alone, which is why foundries
make many of their latest MCUs.

Place can matter too. Since March 2026 ST has supplied customers in China with some of its STM32
chips on
[wafers from Huahong](https://finviz.com/news/339089/stmicroelectronics-china-manufactured-stm32-microcontrollers-begin-volume-production),
a Chinese foundry. ST says that buyers there now have
[two sources of supply](https://www.trendforce.com/news/2026/03/23/news-stmicroelectronics-launches-locally-made-stm32-mcus-in-china-via-huahong-partnership/).
The name on both is still ST's.

## What comes with the chip

So far the trail has led backward from the name. With a microcontroller it also leads forward,
because a customer writes programs for the chip and builds it into a product.

![The chip in the middle holds a processor core, memory and peripherals, and extra blocks. Programming tools, ready-written software and an operating system stand on the left. Factory, sellers and delivery time, and supply promise stand on the right.](../visuals/08-lesson-more-than-a-chip.svg)

*Yellow is on the chip, and white goes with it. This part of the read is about the left side, the
next one about the right. The map is simplified. Sources:
[the chip](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm),
[tools](https://www.iar.com/about/corporate-governance/qt-information),
[ready-written software](https://arm-software.github.io/CMSIS_6/latest/General/index.html),
[operating system](https://www.linuxfoundation.org/press/zephyr-project-expands-semiconductor-support-as-ti-and-infineon-upgrade-to-platinum-membership?hs_amp=true),
[factory](https://www.sec.gov/Archives/edgar/data/932787/000093278726000009/stm-20251231.htm),
[delivery time](https://instrumentation.co.uk/avnet-silica-trendliner-report/),
[supply promise](https://www.nxp.com/productlongevity).*

Infineon shows what is at stake. Its Aurix chips for cars have so far been built
[on TriCore](https://heise.de/-10306616), a core of its own. In November 2026 it announced the
Aurix RC1, by its own account
[its first MCU platform on RISC-V](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
This is where MIPS returns: an Infineon manager says that
[the core comes from there](https://www.jonpeddie.com/news/infineons-risc-v-aurix-platform-is-a-major-win-for-mips-and-globalfoundries/).
The chip is not sampling yet. Infineon aims for that in
[the first half of 2027](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).

The name Aurix stays, but the programs do not simply move across. According to Automotive World,
TriCore code
[has to be changed before it runs on the RC1](https://www.automotiveworld.com/news/infineon-unveils-its-first-risc-v-microcontroller-family/).
Infineon offers
[help from AI for the move](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
As of November 6, 2026, it had
[not announced an end for TriCore](https://www.jonpeddie.com/news/infineons-risc-v-aurix-platform-is-a-major-win-for-mips-and-globalfoundries/),
notes the analyst firm Jon Peddie Research.

Is a core of one's own worth the trouble? A guess: it saves license fees and makes customers less
likely to leave, at the price of supplying the tools too. Renesas keeps several doors open, with
[cores of its own](https://www.renesas.com/en/products/microcontrollers-microprocessors) beside
[Arm and RISC-V](https://www.renesas.com/en/products/microcontrollers-microprocessors) ones. A
guess: its own cores keep customers' old programs useful, while the other two bring in engineers
who have used those tools before. Raspberry Pi hands over the choice. Its RP2350 chip has
[two Arm cores and two RISC-V cores](https://www.raspberrypi.com/products/rp2350/), and the user
decides.

Software written in advance can also tie a product to a name. An ST license, in a public copy of
its 2018 revision, let the code run
[only on or with a device from ST](https://scancode-licensedb.aboutcode.org/st-mcd-2.0.html).
Newer revisions could not be read, so the text may be different today. A guess: the more
of such code a product uses, the more expensive a change of vendor becomes.

Other software is shared. Arm gives away CMSIS, its common layer of software,
[under an open license](https://arm-software.github.io/CMSIS_6/latest/General/index.html). The
Linux Foundation hosts Zephyr, an open-source
[real-time operating system](https://www.linuxfoundation.org/press/zephyr-project-expands-semiconductor-support-as-ti-and-infineon-upgrade-to-platinum-membership?hs_amp=true),
which is one made to respond on time. Two of the large MCU makers are among its members:
[TI and Infineon](https://www.linuxfoundation.org/press/zephyr-project-expands-semiconductor-support-as-ti-and-infineon-upgrade-to-platinum-membership?hs_amp=true).

A guess, then: whoever picks a microcontroller is also picking the tools around it and a promise
that it will stay on sale.

## A promise measured in years

For a customer, the clock keeps running after the choice of a chip. In October 2026 Volkswagen
[chose NXP as a partner](https://www.volkswagen-group.com/en/press-releases/volkswagen-group-strengthens-its-strategic-semiconductor-ecosystem-through-partnership-with-nxp-20761)
for its next vehicle design. NXP's S32K5, a microcontroller for vehicles, is to be a common part
in it. The first car is
[due in 2027](https://www.nxp.com/company/about-nxp/newsroom/NW-VOLKSWAGEN-STRENGTHENS-PARTNERSHIP-NXP).
If a car is to be built for years, its chips have to be on sale for years too. Several makers
publish promises about that.

What does such a promise look like? For products in its longevity program, NXP states
[at least 10 or 15 years](https://www.nxp.com/productlongevity) from launch. It adds a condition:
the plan may change if
[no substantial orders arrive for 12 months](https://www.nxp.com/productlongevity). Espressif says
[at least 12 years for most of its chips](https://www.espressif.com/en/products/longevity-commitment),
counted from a listed date. ST gives
[10 years for STM32 parts in its program](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108),
and
[starts the count again each year](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108)
while the part stays in it. All three are the makers' own promises, and each one counts its years
in its own way.

A part can have years ahead of it and still be hard to get. Nordic said in November 2026 that two
of its new chips
[were in mass production](https://www.nordicsemi.com/Nordic-news/2026/11/nRF54LS05A-and-nRF54LS05B-now-in-mass-production?lang=en),
but that distributors would have them only
["soon"](https://www.nordicsemi.com/Nordic-news/2026/11/nRF54LS05A-and-nRF54LS05B-now-in-mass-production?lang=en).
In a report of August 2026 the distributor Avnet Silica put
[every class of MCU](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes)
at
[26 weeks or more](https://instrumentation.co.uk/avnet-silica-trendliner-report/) from order to
delivery. Sourceability, another distributor, wrote in November that
waits for some ST families had
[stretched to 52 weeks](https://sourceability.com/post/2027-semiconductor-market-outlook-costs-supply-procurement-risks)
in the third quarter, but also that the shortage did not reach MCUs everywhere. Figures like
these cover
[whole groups of parts at one seller](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes),
and a single chip can be quicker or slower.

Prices moved as well. TrendForce, citing Asian trade
press, counted
[three price rises by ST in 2026](https://www.trendforce.com/news/2026/11/12/news-stmicroelectronics-reportedly-to-hike-prices-on-jan-1-2027-after-three-rounds-in-2026-citing-supply-chain-costs/),
and reported that
[the one of June 28 was for MCUs](https://www.trendforce.com/news/2026/06/23/news-stmicroelectronics-reportedly-set-for-second-mcu-price-hike-this-year-effective-june-28/).

A promise also needs a place where the part is made. NXP has a site in Chandler, Arizona. In
August 2026 Nokia
[agreed to buy all of it](https://www.semiconductor-today.com/news_items/2026/aug/nokia-nxp-070826.shtml).
The deal is not done, and is expected to take until
[early 2029](https://compoundsemiconductor.net/article/125105/Nokia_expands_compound_semi_footprint).
But a notice to customers followed from it. Some older products made there
[will end instead of moving elsewhere](https://www.nxp.com/pcn/202608007DN), and the list includes
[MC908 and MC9S08 microcontrollers, by part number](https://www.nxp.com/pcn/202608007DN). Customers have until
[August 6, 2027](https://www.nxp.com/pcn/202608007DN), to place their last orders. Whether these
parts were under the promise above is a question that the full section does not answer.

![A line of time with three marks: the notice in August 2026, last orders on August 6, 2027, and the expected close of the sale in early 2029. The stretch in which orders are taken is yellow.](../visuals/08-lesson-last-orders.svg)

*The yellow stretch is the time in which orders are taken. It ends well before the sale is
expected to close. Sources: [NXP's notice](https://www.nxp.com/pcn/202608007DN),
[the sale](https://www.semiconductor-today.com/news_items/2026/aug/nokia-nxp-070826.shtml),
[its expected close](https://compoundsemiconductor.net/article/125105/Nokia_expands_compound_semi_footprint).*

A factory can also simply stop. In July 2026 Renesas announced an end to production at its
Takasaki factory
[within two to three years](https://www.renesas.com/en/about/newsroom/renesas-takasaki-factory-073126),
and named
[equipment that is getting old](https://www.renesas.com/en/about/newsroom/renesas-takasaki-factory-073126).
It does not say whether MCUs are made there. A guess: old parts are safer when their maker owns the
factory, until the day it sells or closes it.

## When the name itself changes hands

The name can change too. Some purchases of 2026 are finished. Analog Devices
[completed its purchase of Alif](https://www.sec.gov/Archives/edgar/data/0000006281/000000628126000089/adi-20261031.htm),
which designs
[MCUs built around machine learning](https://www.eenewseurope.com/en/analog-devices-completes-alif-semiconductor-acquisition-to-boost-edge-ai/),
in November. Microchip
[completed two](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027):
Hailo, a maker of AI processors, in September, and Vorago, whose MCUs withstand radiation, in
October.

Others are only agreed. TI plans to buy Silicon Labs, a maker of wireless chips, for
[about $7.5 billion](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm).
The stockholders of Silicon Labs
[approved in April 2026](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm),
and the close is expected in
[the first half of 2027](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm).
Synaptics, which has introduced
[three MCUs](https://www.mwrf.com/technologies/embedded/article/55273367/microwaves-rf-synaptics-adaptive-mcus-enable-multimodal-context-aware-computing)
of its own, is to go to onsemi, and that deal is expected to close
[in mid-2027](https://www.edge-ai-vision.com/2026/11/synaptics-stockholders-approve-merger-with-onsemi/).
Neither was complete on the latest dates found. A guess: skills in radio and machine learning are
something that the larger makers now buy in, beside what they develop themselves.

Other names stand behind a name without replacing it. Nvidia
[completed a $5 billion investment in Intel](https://finance.yahoo.com/news/nvidia-makes-good-key-2025-222517139.html),
as was disclosed in December 2025. Governments do the same with public money. In the United
States, the Government Accountability Office counted
[about $31.7 billion awarded to 24 companies](https://files.gao.gov/reports/GAO-26-109121/index.html)
by July 15, 2026. The list of awards of the country's chip program includes
[$6.6 billion for TSMC in Arizona](https://www.nist.gov/chips/chips-program-office-awards?page=3).
An award is not yet a payment, though: by April,
[$13.1 billion had been paid out](https://files.gao.gov/reports/GAO-26-109121/index.html). Intel's
deal was changed in August 2025, and the government received
[9.9% of the company's shares](https://files.gao.gov/reports/GAO-26-109121/index.html).

And some names run into trouble or disappear. Tachyum's Prodigy processor was
[never shown working in public](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/).
In October 2026 the company's Slovak arm
[filed for bankruptcy](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/),
according to press reports that cite court documents. The court had
[not formally declared it bankrupt](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/)
by the time of the report. Andes Technology, Jon Peddie Research reported in August, has closed
[Condor Computing](https://www.jonpeddie.com/news/condor-flies-no-more/), which was to design
RISC-V cores for data centers. Andes says that it
[will continue the work itself](https://www.jonpeddie.com/news/condor-flies-no-more/). A guess:
bringing out a new high-end processor is hard, even at a time when others find money to try. Two
cases do not prove it.

## Where things stand

As of December 2026, take one name from each half of this read and pull on it. AMD's name on a
server chip leads to
[TSMC](https://ir.amd.com/news-events/press-releases/detail/1287). Any factory that wants an EUV
machine is led to
[ASML](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na),
and ASML to
[Zeiss](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/).
Infineon's name on the coming Aurix RC1 leads back to
[a core from MIPS](https://www.jonpeddie.com/news/infineons-risc-v-aurix-platform-is-a-major-win-for-mips-and-globalfoundries/),
and forward to customers whose
[old programs will need work](https://www.automotiveworld.com/news/infineon-unveils-its-first-risc-v-microcontroller-family/).
The name tells who sells the chip. It does not tell how many others have to keep their word.

Parts of this will soon be out of date. Arm expects the first commercial deliveries of its own chip in
[the last quarter of its 2027 financial year](https://newsroom.arm.com/news/arm-q2-fye27-results),
which is, at a guess, January to March 2027. TSMC plans volume production in its second Arizona
factory for
[the third quarter of 2027](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/).
The samples of the RC1 and the close of the Silicon Labs deal are both expected in the first half
of that year. Plans slip, so each of these is worth checking again before it is repeated.

So here is something to think about. Suppose a product has to be built, and repaired, for the next
fifteen years. Of all the names behind its one chip, which would be the hardest to replace?

Looked up on December 24, 2026.
