# Companies working on microcontrollers now

**In short:** a few large firms sell most of the world's microcontrollers (MCUs). Infineon
leads by revenue in one analyst's count for 2025, and four others take most of the rest.
Smaller firms stress radio chips or very low power. Most of the suppliers checked
here buy at least some of their silicon from other companies' factories. RISC-V is
appearing in new product lines, but no reliable count of its share was found. Price rises and
slow deliveries were reported during 2026. Several MCU makers were bought, or agreed to be. This section
describes the industry as of December 2026. It gives no investment advice.

## How big the market is, and who counts it

Texas Instruments (TI) calls microcontrollers
["self-contained systems with a processor core, memory and peripherals"](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm).
Each market figure below names the firm that counted it. "Basis" means what was counted: sales or units.

The main figure used here is from the research firm Omdia, as reported in spring 2026. It
estimates that MCU sales in 2025 came to
[about $22.1 billion](https://heise.de/-11247952), which is
[0.3% less than in 2024](https://heise.de/-11247952). Frost & Sullivan expected
[$21 billion for 2025](https://longbridge.com/en/news/281025203), Wallstreetcn reported in March 2026. Three
firms find the market concentrated:

- **Omdia, sales in 2025.** Infineon came first, with [23.2%](https://heise.de/-11247952). A year
  earlier it had
  [21.4%](https://silicon-saxony.de/en/infineon-infineon-extends-its-leading-position-in-the-global-microcontroller-market/).
  NXP, Renesas, STMicroelectronics (ST) and Microchip filled
  [the next four places](https://heise.de/-11247952). Together the five held
  [around 80%](https://heise.de/-11247952).
- **Yole Group, 2024, basis not stated.** Infineon, NXP, Renesas and ST together held
  [almost 70%](https://www.edge-ai-vision.com/2025/12/microcontrollers-enter-a-new-growth-cycle-as-the-market-targets-us34-billion-in-2030/).
- **Frost & Sullivan, sales in 2024.** The top five, not named, held
  [81.2%](https://hao.cnyes.com/post/226986), says Xindongxi, drawing on its report.

No reliable second figure for Infineon alone was found, and no reliable separate shares for the
other four. As a rough check, Microchip's own filing, described below,
gives MCU sales of $2.36 billion for the year to March 2026. Guess: that is about 11% of Omdia's
total, so the estimate and the filing are at least in line, although the two years do not match
exactly.

Yole also looks ahead. In December 2025 it forecast a market of
[more than $34 billion by 2030](https://www.edge-ai-vision.com/2025/12/microcontrollers-enter-a-new-growth-cycle-as-the-market-targets-us34-billion-in-2030/),
growing at [6% a year from 2024](https://www.edge-ai-vision.com/2025/12/microcontrollers-enter-a-new-growth-cycle-as-the-market-targets-us34-billion-in-2030/),
with cars as
[the largest source of revenue](https://www.edge-ai-vision.com/2025/12/microcontrollers-enter-a-new-growth-cycle-as-the-market-targets-us34-billion-in-2030/).
Guess: working backwards, that implies about $24 billion for 2024, above Omdia's
figure. Guess: the firms count different products.

Definitions also decide who is "number one". ST said in March 2026 that it leads in
[general-purpose MCUs](https://community.st.com/t5/developer-news/stm32-ranked-number-one-in-general-purpose-microcontrollers-for/ba-p/889115) by revenue,
citing Omdia too, but its definition
[leaves out automotive and secure parts](https://community.st.com/t5/developer-news/stm32-ranked-number-one-in-general-purpose-microcontrollers-for/ba-p/889115).
Renesas claims first place in
[16-bit MCUs](https://www.renesas.com/en/about/newsroom/renesas-expands-rl78-family-ultra-low-power-16-bit-rl78g21-mcu-optimized-smart-appliance-system),
naming a Gartner report on 2025, basis not stated.
In cars alone, Infineon reports a share of
[36.0% for 2025](https://chargedevs.com/newswire/infineon-holds-top-spot-in-automotive-semiconductors-for-sixth-consecutive-year-as-microcontroller-share-rises-to-36/),
from a TechInsights report, basis not stated. Global Market Insights says
[32%](https://www.gminsights.com/industry-analysis/automotive-microcontrollers-market) of sales for that year;
whether independently is unclear. No second count was found for ST and Renesas.
Guess: all three can come first, because each counts something different.

![Two bars of equal length, with Infineon's share in yellow: 23.2% of all microcontrollers in 2025 in the upper bar, and 36.0% of microcontrollers for cars in 2025 in the lower one.](../visuals/08-lesson-two-counts.svg)

*The bars compare shares only: the two markets are not equally large. Sources: Omdia's estimate, in [Heise](https://heise.de/-11247952); TechInsights' figure as Infineon reports it, at [chargedevs.com](https://chargedevs.com/newswire/infineon-holds-top-spot-in-automotive-semiconductors-for-sixth-consecutive-year-as-microcontroller-share-rises-to-36/).*

## The six large general suppliers

The core is the processor inside the chip. The table shows the main cores named in the
sources read here, not every one that a company has used.

| Company | Cores | Main uses named | Newest dated status found |
| --- | --- | --- | --- |
| Infineon | [Its own TriCore in Aurix](https://heise.de/-10306616); [Arm Cortex-M in PSOC Edge](https://www.infineon.com/psocedge) | [Braking, stability and engine control in cars (Aurix)](https://heise.de/-10306616) | RISC-V Aurix RC1 [announced November 2026](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/), not yet sampling |
| NXP | [Arm Cortex-M in S32K](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm) and [in MCX](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm) | [Industry, cars, consumer goods, smartcards](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm) | MCX A5 [marked as preproduction](https://www.nxp.com/products/MCX-A5), seen 24 December 2026 |
| Renesas | [Its own in RX](https://www.renesas.com/en/products/microcontrollers-microprocessors) and [RH850](https://www.renesas.com/en/products/microcontrollers-microprocessors); [Arm in RA](https://www.renesas.com/en/products/microcontrollers-microprocessors); [RISC-V](https://www.renesas.com/en/products/microcontrollers-microprocessors) | [Industry, home electronics and office machines (RX)](https://www.renesas.com/en/products/microcontrollers-microprocessors); [cars (RH850)](https://www.renesas.com/en/products/microcontrollers-microprocessors) | RX74M and RX74N [on sale, October 2026](https://www.renesas.com/en/about/newsroom/renesas-launches-rx74m-and-rx74n-flagship-32-bit-mcus-first-rx-family-built-22nm-process-and) |
| ST | [Arm Cortex-M in STM32](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications) | [Drones, robots, industrial drives, data centres, solar and wind power (STM32G5)](https://finviz.com/news/415085/stmicroelectronics-reveals-advanced-microcontrollers-for-real-time-power-control-in-ai-datacenters-and-robotics) | STM32G5 [in production, November 2026](https://finviz.com/news/415085/stmicroelectronics-reveals-advanced-microcontrollers-for-real-time-power-control-in-ai-datacenters-and-robotics) |
| TI | [Arm Cortex-M33 in AM13](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device) | Whole embedded segment: [industry and cars above all](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) | AM13E23019 [listed as active](https://www.ti.com/product/AM13E23019), seen 24 December 2026 |
| Microchip | [Its 8-bit PIC and AVR](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic-and-avr); [Arm Cortex-M23 in SAM L10 and L11](https://www.elektormagazine.com/news/microchip-releases-first-32-bit-mcus-to-feature-robust-chip-level-security-and-arm-trustzone-technology?view=print) | [Specialised parts for cars, industry, computing, communications and others](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm) | PIC16F13276 [listed in stock, December 2026](https://www.digikey.com/en/product-highlight/m/microchip-technology/pic16f13256-8-bit-microcontroller) |

**Infineon** has so far built its Aurix chips
[on TriCore](https://heise.de/-10306616), its own design. The new Aurix RC1 is, by the company's account,
[its first MCU platform on RISC-V](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
RISC-V is an
[open architecture](https://www.renesas.com/en/products/microcontrollers-microprocessors)
for processors. The RC1 also brings
[two car families, Aurix and Traveo T2G, together](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
Infineon aims to have samples in
[the first half of 2027](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/).
TriCore programs will
[not run on the RC1 unchanged](https://www.automotiveworld.com/news/infineon-unveils-its-first-risc-v-microcontroller-family/),
Automotive World reports.
Infineon offers [AI help with moving them](https://www.eejournal.com/industry_news/infineon-redefines-real-time-compute-and-control-for-software-defined-vehicles-and-physical-ai-with-new-aurix-rc1/). As of 6 November 2026, says the
analyst firm Jon Peddie Research, Infineon had
[not said that TriCore would be replaced](https://www.jonpeddie.com/news/infineons-risc-v-aurix-platform-is-a-major-win-for-mips-and-globalfoundries/).
The TriCore-based Aurix TC4Dx, with
[a new 500 MHz version of the core](https://www.signalintegrityjournal.com/articles/3745-new-high-performance-microcontroller-infineon-launches-aurix-tc4dx),
was [at the sampling stage in November 2024](https://www.signalintegrityjournal.com/articles/3745-new-high-performance-microcontroller-infineon-launches-aurix-tc4dx),
with mass production then
[planned for 2025](https://www.signalintegrityjournal.com/articles/3745-new-high-performance-microcontroller-infineon-launches-aurix-tc4dx).
Infineon's statement is two years old, and no later one was found on a readable page. Infineon also sells
MCUs on Arm cores: its PSOC Edge line carries
[a Cortex-M55 and a Cortex-M33](https://www.infineon.com/psocedge).

**NXP** sells the S32K parts
[for vehicles](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm).
In October 2026 Volkswagen
[picked NXP as a partner](https://www.volkswagen-group.com/en/press-releases/volkswagen-group-strengthens-its-strategic-semiconductor-ecosystem-through-partnership-with-nxp-20761)
for its next vehicle design, with the S32K5 as a common part. The first car is
[due in 2027](https://www.nxp.com/company/about-nxp/newsroom/NW-VOLKSWAGEN-STRENGTHENS-PARTNERSHIP-NXP).
NXP presents its newer MCX family as
[general-purpose](https://nxp.com/company/about-nxp/smarter-world-blog/BL-MEET-MCX). The family
[follows on from Kinetis and LPC](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm).
NXP says it added
[eight MCX families in 2025](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-MCX-MOMENTUM-REFLECTING-2025-AND-CHARGING-2026),
which made the range
[nearly 90% bigger](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-MCX-MOMENTUM-REFLECTING-2025-AND-CHARGING-2026),
and in January 2026 planned
[12 more](https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-MCX-MOMENTUM-REFLECTING-2025-AND-CHARGING-2026).
One of the 2026 arrivals, the MCX A5, was
[sampling in August](https://www.nxp.com/company/about-nxp/newsroom/NW-NXP-SIMPLIFIES-INDUSTRIAL-MCX-A5-MCU).
The analyst firm ABI Research expected it to become available
[in the last quarter of the year](https://www.abiresearch.com/market-research/insight/7788485-mcx-a5-shows-nxp-building-for-an-edge-wher).
On 24 December NXP's own page still marked it
[as preproduction](https://www.nxp.com/products/MCX-A5).

**Renesas** offers the widest choice of cores in the table. Beside the 32-bit lines it keeps
the small RL78, with
[8-bit and 16-bit parts](https://www.renesas.com/en/products/microcontrollers-microprocessors).
New RL78 parts were
[on sale in October 2026](https://www.renesas.com/en/about/newsroom/renesas-expands-rl78-family-ultra-low-power-16-bit-rl78g21-mcu-optimized-smart-appliance-system).
The G21 is aimed at household machines
[such as refrigerators and air conditioners](https://www.renesas.com/en/about/newsroom/renesas-expands-rl78-family-ultra-low-power-16-bit-rl78g21-mcu-optimized-smart-appliance-system).
In the same month, by the company's account, the RX line reached
[a 22 nm process](https://www.renesas.com/en/about/newsroom/renesas-launches-rx74m-and-rx74n-flagship-32-bit-mcus-first-rx-family-built-22nm-process-and)
for the first time, and took in
[magnetic memory](https://semiengineering.com/new-nonvolatile-memory-winners-emerge/)
[(MRAM)](https://www.renesas.com/en/about/newsroom/renesas-launches-rx74m-and-rx74n-flagship-32-bit-mcus-first-rx-family-built-22nm-process-and).
Guess: keeping its own cores protects customers' old code, while the Arm
and RISC-V lines attract engineers who already know those tools.

**ST** announced new members of its STM32 family in November 2026,
[for vehicles, and for jobs where safety depends on them](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications).
General supply is
[not due until 2027](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications).
In November only samples of three parts, the STM32A4, A5 and A9,
[had gone out](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications).
Revenue in the division that includes MCUs grew
[24.1% on the year in the third quarter of 2026](https://www.sec.gov/Archives/edgar/data/0000932787/000093278726000086/c3419c-q326earningspressre.htm),
and ST credits
[general-purpose MCUs for most of it](https://www.sec.gov/Archives/edgar/data/0000932787/000093278726000086/c3419c-q326earningspressre.htm).
In November 2026 ST gave analysts a target: by 2028, STM32 revenue
[twice that of 2025](https://live.euronext.com/en/financial-news/stmicroelectronics-aims-double-stm32-revenue-data-centres-fuel-growth).

**TI** gives no separate MCU figure in the filings read here. Its Embedded Processing segment took
[$858 million in the third quarter of 2026](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm),
against
[$709 million a year before](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm).
The segment also covers
[processors, radar and wireless chips](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm).
In 2025 the segment brought in
[about 15% of TI's revenue](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm),
so MCUs are a smaller share than that.
In March 2026 TI said that TinyEngine, its machine-learning accelerator block, would go into
[every MCU line it has](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device).
That is a plan. The low-cost MSPM0G5187 was
[already in production](https://www.ti.com/en-us/about-ti/newsroom/news-releases/2026/2026-03-10-ti-expands-microcontroller-portfolio-and-software-ecosystem-to-enable-edge-ai-in-every-device)
at that date.

**Microchip** does report MCU sales separately. They were
[$2.36 billion](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm)
in the year to March 2026,
[half of the company's total](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm).
Its range runs mainly
[from 8-bit to 32-bit](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm),
and the company as a whole counts
[about 101,000 customers](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm).
Company-wide sales in the quarter reported in November 2026 were
[42.2% higher than a year before](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027).

The newest general-purpose parts found here from ST and NXP, in the STM32
and MCX families,
[use Arm](https://finviz.com/news/415084/stm32-summit-2026-stmicroelectronics-announces-its-unified-mcu-platform-addressing-technology-convergence-across-industrial-automotive-and-physical-ai-applications).
Guess: the six overlap in industry and cars, and differ mostly in emphasis. Guess: Infineon leans
on cars, Renesas on users of its own cores, TI on machine learning in cheap parts, and Microchip
on 8-bit lines and many customers. Guess: a buyer is choosing a tool chain and a supply promise as
much as a chip.

## Wireless specialists

No independent and current ranking of wireless MCU makers was found. Espressif and
Nordic have each claimed first place, and Silicon Labs calls itself a leader, but the claims cover
different things.

**Espressif** is based in [Shanghai](https://csa-iot.org/member/espressif-systems).
In September 2023 it said that its Wi-Fi MCUs had held
[the largest world share for six years running](https://www.espressif.com/en/news/1_Billion_Chip_Sales).
An analyst of TSR, the research firm it named, also ranked it
[first, by chips shipped in 2022](https://iotbusinessnews.com/?p=40235). No newer count that
states its year was found. An undated company page puts its total at
[more than 1.5 billion chips shipped](https://espressif.com/en/company/about-us/who-we-are).
Since July 2026 customers have been able to
[buy its ESP32-S31, which is in mass production](https://www.espressif.com/en/news/ESP32_S31_Mass_Production). The chip has
[two RISC-V cores](https://www.espressif.com/en/news/ESP32_S31_Mass_Production) and three
kinds of radio link:
[Wi-Fi 6, Bluetooth, and the 802.15.4 standard behind Zigbee and Thread](https://www.espressif.com/en/news/ESP32_S31_Mass_Production).
Smart speakers and home hubs are
[among the suggested products](https://www.espressif.com/en/news/ESP32_S31_Mass_Production).

**Nordic Semiconductor** has its head office in
[Trondheim, Norway](https://www.nordicsemi.com/About-us). It claims
[first place worldwide](https://www.nordicsemi.com/About-us) on the strength of its Bluetooth Low
Energy products. One of its Bluetooth pages quotes
[a 40% share](https://www.nordicsemi.com/Products/Wireless/Bluetooth-Low-Energy/Bluetooth-HDT?lang=en)
without saying of which market, for which year or by whose count. Its third-quarter revenue in 2026 was
[$235 million](https://www.inderes.dk/releases/nod-third-quarter-results-2026), up
[32% on the year](https://www.inderes.dk/releases/nod-third-quarter-results-2026). Nearly all of it,
[$216 million](https://www.inderes.dk/releases/nod-third-quarter-results-2026), was short-range radio.
Two Nordic products show why status words matter:

- The nRF54LS05A and nRF54LS05B
  [were in mass production by 10 November 2026](https://www.nordicsemi.com/Nordic-news/2026/11/nRF54LS05A-and-nRF54LS05B-now-in-mass-production?lang=en),
  but distributors would have them only
  ["soon"](https://www.nordicsemi.com/Nordic-news/2026/11/nRF54LS05A-and-nRF54LS05B-now-in-mass-production?lang=en).
  Nordic aims them at
  [mass-market devices that must be cheap to build](https://www.nordicsemi.com/Nordic-news/2026/11/nRF54LS05A-and-nRF54LS05B-now-in-mass-production?lang=en),
  computer mice for example.
- The nRF54LM20B, which has a machine-learning block, was due to start volume production
  [in the second quarter of 2026](https://www.nordicsemi.com/Nordic-news/2026/03/Nordic-Semiconductor-strengthens-nRF54L-Series-leadership-in-ultra-low-power-edge-AI).
  By 24 December Nordic's product page listed two of its three packages
  [as in mass production](https://www.nordicsemi.com/Products/nRF54LM20B) and the third as in
  early sampling.

![Three squares stand for the three packages of Nordic's nRF54LM20B on 24 December 2026. Two are solid and marked mass production, and the third is a dashed outline marked early sampling.](../visuals/08-lesson-packages.svg)

*The squares are not drawn to the size of the real packages. Source: [Nordic's product page](https://www.nordicsemi.com/Products/nRF54LM20B).*

**Silicon Labs** describes itself as
["a leader in secure, intelligent wireless technology"](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm).
In the quarter to 3 October 2026 it had revenue of
[$250.9 million](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm),
about 7% more than Nordic. A new Bluetooth part, the BG2B, was announced
[in August 2026](https://news.silabs.com/2026-08-04-Silicon-Labs-Unveils-BG2B,-Its-Lowest-Power-Bluetooth-LE-SoC-with-Industry-Leading-Power-Efficiency,-Security,-and-Integration)
for uses that include
[tracking goods and measuring distance securely](https://news.silabs.com/2026-08-04-Silicon-Labs-Unveils-BG2B,-Its-Lowest-Power-Bluetooth-LE-SoC-with-Industry-Leading-Power-Efficiency,-Security,-and-Integration).
It was then offered through a programme for early customers, with production hardware
[planned for 2027](https://news.silabs.com/2026-08-04-Silicon-Labs-Unveils-BG2B,-Its-Lowest-Power-Bluetooth-LE-SoC-with-Industry-Leading-Power-Efficiency,-Security,-and-Integration). The company has
agreed to be bought by TI, as the last heading explains.

## Suppliers in China and Taiwan

**GigaDevice** is a Chinese MCU maker reaching beyond its home market. Its shares began trading in
[Hong Kong in January 2026](https://www.trendforce.com/news/2026/01/14/news-gigadevice-goes-public-in-hong-kong-founder-bets-on-chinas-memory-future/).
A summary of its prospectus gives it a
[1.2% world share of MCU sales in 2024](https://www.etnet.com.hk/www/eng/stocks/ci_ipo_detail.php?code=3986).
By the same account no other mainland Chinese supplier was larger, and
[only seven firms in the world were](https://www.etnet.com.hk/www/eng/stocks/ci_ipo_detail.php?code=3986).
The world rank is [an estimate by Frost & Sullivan](https://m.163.com/dy/article/K2GALC6E0552IBJ1.html),
and no second one was found.
Memory is its main business: MCUs brought in
[23% of 2024 revenue](https://www.trendforce.com/news/2026/01/14/news-gigadevice-goes-public-in-hong-kong-founder-bets-on-chinas-memory-future/),
TrendForce reports, citing 36Kr.
In August 2026 it announced a distribution partnership for
[Europe, the Middle East, Africa, Southeast Asia and India](https://www.gigadevice.com/about/news-and-event/news/gigadevice-rutronik-strategic-partnership).
Its GD32 parts use
[both Arm and RISC-V cores](https://www.gigadevice.com/about/news-and-event/news/gigadevice-rutronik-strategic-partnership).
A new high-performance range, the latest GD32H7, was announced in November 2026. Full availability of samples is planned for
[January 2027, and mass production for April](https://www.sttinfo.fi/tiedote/72491632/gigadevice-launches-new-generation-gd32h7-high-performance-mcu-portfolio-for-full-scenario-industrial-applications?publisherId=58763726).

**WCH**, or
[Nanjing Qinheng Microelectronics](https://lcsc.com/brand-detail/271.html),
makes mainly
[interface chips, and MCUs with connections built in](https://eu.36kr.com/en/p/3440449308432776).
It has
[a RISC-V core of its own, called QingKe](https://www.cnx-software.com/2026/08/13/wch-ch32v407-467-risc-v-mcu-integrates-fast-ethernet-mac-phy-480-mbps-usb-2-0-phy-up-to-8-mb-on-chip-psram/).
Its CH32V407, [reported in August 2026](https://www.cnx-software.com/2026/08/13/wch-ch32v407-467-risc-v-mcu-integrates-fast-ethernet-mac-phy-480-mbps-usb-2-0-phy-up-to-8-mb-on-chip-psram/),
adds vector instructions, which work on several numbers at once and are
[meant to speed up signal processing and machine learning](https://www.electronicsforu.com/news/new-microcontroller-brings-vector-processing-to-embedded-systems).

**Nuvoton**, of Taiwan, has a foothold in Japan. It says its Japanese arm does well in
[automotive parts, MCUs among them](https://esg.nuvoton.com/en/green-product/innovative-researveloch-depment).
Its M3331 series, reported in April 2026, uses
[an Arm Cortex-M33](https://circuitdigest.com/news/nuvoton-launches-numicro-m3331-series-mcu) and is
meant for jobs that range from
[energy systems to factory and building control](https://circuitdigest.com/news/nuvoton-launches-numicro-m3331-series-mcu).

**Four other names** have recent news in English. Artery announced its AT32F406 and F408 from Taipei
in September 2026, and said it could
[supply both samples and volume orders](https://en.prnasia.com/story/546143-0.shtml). Holtek, another
[MCU supplier](https://www.taiwannews.com.tw/en/news/6411471),
had June 2026 revenue
[30.93% above the year before](https://news.cnyes.com/news/id/6527142),
cnyes.com reports.

Geehy's G32F463, with
[an Arm Cortex-M4F core](https://www.electronicspecifier.com/?p=210058), was
[shortlisted for an industry award](https://www.electronicspecifier.com/?p=210058) in October 2026.
In December it was [open for sample requests](https://tech.ifeng.com/c/8yfIifsNP31). Puya is above all
[a memory maker](https://chinabizinsider.com/puya-semiconductor-profit-surges-1-930-as-ai-memory-squeeze-reshapes-niche-storage/).
The part of its business that holds its MCUs brought in
[329 million yuan in the first half of 2026](https://cj.sina.com.cn/articles/view/5953190046/162d6789e06703pqcs),
41% more than a year before. That figure also covers
[driver chips](https://chinabizinsider.com/puya-semiconductor-profit-surges-1-930-as-ai-memory-squeeze-reshapes-niche-storage/).

Guess: distributors in other regions help to carry these firms abroad. Guess: the Arm core helps
as well, because customers can keep their tools.
The sources read here do not measure how much these firms sell outside their home markets.

## Newer and more specialised firms

- **Raspberry Pi** sells computer boards as well as chips. It says that chips
  [first overtook boards and modules in 2025](https://www.electronicspecifier.com/?p=188714), with
  [8.4 million sold](https://www.electronicspecifier.com/?p=188714).
  Its RP2350 has
  [two Arm and two RISC-V cores](https://www.raspberrypi.com/products/rp2350/),
  and the user picks.
- **Ambiq** works on energy. Its method, called sub-threshold operation, is to run
  circuits at very low voltage. TechInsights reports that its Atomiq110 usually runs
  [near 400 mV and is meant to go as low as 300 mV](https://techinsights.com/blog/atomiq-spotlights-ambiqs-sub-threshold-pivot-ambient-ai).
  As of March 2026 samples were still to come, and Ambiq aimed production
  [at 2027](https://ambiq.com/news/ambiq-reveals-12nm-spot-platform-enabling-operation-down-to-300mv-for-atomiq/).
  Ambiq's sales in the third quarter of 2026 were
  [roughly 110% higher than a year earlier](https://ambiq.com/news/ambiq-reports-third-quarter-2026-financial-results/).
- **Alif Semiconductor** designs
  [MCUs built around machine learning](https://www.eenewseurope.com/en/analog-devices-completes-alif-semiconductor-acquisition-to-boost-edge-ai/).
  It is no longer independent: Analog Devices (ADI) completed its purchase in
  [November 2026](https://www.sec.gov/Archives/edgar/data/0000006281/000000628126000089/adi-20261031.htm).
- **Synaptics** introduced its SR-Series, a set of
  [three MCUs](https://www.mwrf.com/technologies/embedded/article/55273367/microwaves-rf-synaptics-adaptive-mcus-enable-multimodal-context-aware-computing),
  in March 2025. Its takeover by onsemi was
  [still open in November 2026](https://www.edge-ai-vision.com/2026/11/synaptics-stockholders-approve-merger-with-onsemi/),
  after its stockholders had agreed.
- **Vorago** makes MCUs that
  [withstand radiation](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027).
  Microchip has owned it since
  [8 October 2026](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027).

Guess: three of these five have been sold or have agreed a sale, so a good specialist idea
seems to end up inside a larger firm quite often. Five firms are too few to prove it.

## Who designs the cores

Most suppliers above use at least one Arm core. As of November 2026, Arm counted
[319 active members](https://newsroom.arm.com/news/arm-cortex-m42-accelerate-edge-ai-innovation)
in Flexible Access. The scheme gives
[free or low-cost access](https://newsroom.arm.com/news/arm-cortex-m42-accelerate-edge-ai-innovation)
to many of its designs while a product is being developed.
That month it also announced
[a new core, the Cortex-M42](https://newsroom.arm.com/news/arm-cortex-m42-accelerate-edge-ai-innovation).

RISC-V designs can be bought as well. Infineon's RC1 uses
[a core from MIPS](https://www.jonpeddie.com/news/infineons-risc-v-aurix-platform-is-a-major-win-for-mips-and-globalfoundries/),
according to an Infineon manager. The foundry GlobalFoundries (GF) said in June 2026 that it had bought
[the ARC processor business of Synopsys](https://mips.com/press-releases/gfmipsarcclose/),
which it offers together with the MIPS designs. SiFive, whose designs
[include some for low-power MCUs](https://semiengineering.com/startup-funding-q2-2026/),
raised [$400 million](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions) in April 2026.

Some makers design their own. TriCore at Infineon, the RX and RH850 cores at Renesas and QingKe at
WCH, all described above, are examples. Guess: an own core saves licence fees and ties customers
in, but the maker must then pay for the tools as well.

How much has moved to RISC-V? No reliable figure for MCUs was found. A 2026 forecast by the consultancy SHD Group,
[35.9 billion units by 2031](https://riscv.org/blog/shd-forecast-2026/), counts all chips with
RISC-V inside, whatever their job. Omdia forecast in May 2024 that RISC-V would have
[almost a quarter of the processor market by 2030](https://www.eenewseurope.com/en/edge-ai-to-help-risc-v-to-take-25-of-processor-market),
not MCUs alone, basis not stated. Guess: among the companies here, RISC-V is the main route for Espressif's
newest part and for WCH, an extra line for Renesas and GigaDevice, and a coming addition for
Infineon.

## Who owns factories, and who buys capacity

A foundry is [an outside supplier](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm)
that makes chips for others. A
[fabless](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm)
company relies on such suppliers. The figures below cover each whole
company. No supplier was found to give the split for MCUs alone.

| Company | Makes itself | Buys |
| --- | --- | --- |
| TI | [Most of its wafers, 2025](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) | [Some foundry capacity](https://www.sec.gov/Archives/edgar/data/97476/000009747626000059/txn-20251231.htm) |
| ST | The rest, about 75% by value; its front-end (wafer) sites are in [France, Italy, Singapore and Sweden](https://www.sec.gov/Archives/edgar/data/932787/000093278726000009/stm-20251231.htm) | [About 25% of silicon by value, 2025](https://www.sec.gov/Archives/edgar/data/932787/000093278726000009/stm-20251231.htm) |
| Microchip | Products worth [about 35% of sales, same year](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm) | Products worth [about 65% of sales, year to March 2026](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm) |
| NXP | [Chips with features of 90 nm and larger](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm) | [Generally, processes that foundries offer](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm), when that is economical |
| Renesas | Has [its own fabs in Japan](https://www.renesas.com/en/about/newsroom/globalfoundries-and-renesas-expand-partnership-accelerate-us-semiconductor-manufacturing); split not found | Agreed in February 2026 to wider use of GF processes, [for MCUs among other chips](https://www.renesas.com/en/about/newsroom/globalfoundries-and-renesas-expand-partnership-accelerate-us-semiconductor-manufacturing); first designs were [due in mid-2026](https://www.renesas.com/en/about/newsroom/globalfoundries-and-renesas-expand-partnership-accelerate-us-semiconductor-manufacturing) |
| Infineon | Split not found | The Aurix TC4Dx, [from TSMC](https://www.eenewseurope.com/en/infineon-launches-first-aurix-tc4x-chip/), as eeNews Europe reported in 2024; Infineon had [named TSMC for the TC4x family](https://evertiq.com/design/52893) in 2022 |
| Nuvoton | [Says it has its own wafer production](https://esg.nuvoton.com/en/green-product/innovative-researveloch-depment) | Not found |
| Nordic | No wafers: [fabless](https://www.nordicsemi.com/About-us/Quality-Management) | As announced in 2023: nRF54L from [TSMC](https://www.nordicsemi.com/Nordic-news/2023/10/Nordic-announces-nRF54L-Series-expanding-industrys-most-efficient-Bluetooth-LE-portfolio?lang=en), nRF54H from [GF](https://www.nordicsemi.com/Nordic-news/2023/10/Nordic-announces-nRF54L-Series-expanding-industrys-most-efficient-Bluetooth-LE-portfolio?lang=en) |
| Silicon Labs, Espressif, GigaDevice | No wafers: [fabless](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm), [fabless](https://csa-iot.org/member/espressif-systems), [fabless](https://www.gigadevice.com/about/news-and-event/news/gigadevice-listed-on-hkex) | All wafers |

Two shifts stand out. The first is location. Since March 2026 ST has supplied Chinese customers with
some STM32 chips
[whose wafers come from Huahong](https://finviz.com/news/339089/stmicroelectronics-china-manufactured-stm32-microcontrollers-begin-volume-production),
a foundry in China. At that date only
[the first models of the STM32H7 series](https://finviz.com/news/339089/stmicroelectronics-china-manufactured-stm32-microcontrollers-begin-volume-production)
were being mass-produced there. The STM32H5 and C5 were
[planned to follow by the end of 2026](https://finviz.com/news/339089/stmicroelectronics-china-manufactured-stm32-microcontrollers-begin-volume-production),
and no confirmation was found. ST says that buyers in China now have
[two sources of supply](https://www.trendforce.com/news/2026/03/23/news-stmicroelectronics-launches-locally-made-stm32-mcus-in-china-via-huahong-partnership/).
NXP owns
[40% of a Singapore venture](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm)
whose factory
[opened in September 2026](https://www.nxp.com/company/about-nxp/newsroom/NW-VSMC-V4). It was then in
risk production, the stage before volume production, which was planned for
[the first quarter of 2027](https://www.nxp.com/company/about-nxp/newsroom/NW-VSMC-V4). NXP also owns
[10% of a venture in Dresden, Germany, that TSMC leads](https://www.sec.gov/Archives/edgar/data/1413447/000141344726000008/nxpi-20251231.htm),
where production is aimed at 2028. The second is the closing of old lines. Renesas said in July 2026 that production at
its Takasaki factory would stop
[within two to three years](https://www.renesas.com/en/about/newsroom/renesas-takasaki-factory-073126).
The site works with 6-inch wafers, and
[its equipment is ageing](https://www.renesas.com/en/about/newsroom/renesas-takasaki-factory-073126).
The release does not say whether MCUs are made there. Microchip shut
[its Fab 2 in May 2025](https://ir.microchip.com/sec-filings/all-sec-filings/content/0000827054-26-000016/mchp-20260331.htm).

Guess: owning a factory helps to protect the supply of old parts, but only while the owner keeps it,
as NXP's Chandler site shows under the last heading. Guess: newer processes cost too much for most of
these firms to run alone, so many of their newest MCUs come from foundries.

## Tools, libraries and operating systems

The examples in this list come from outside the MCU suppliers above.

- **Shared base.** Arm gives away CMSIS, its common software layer,
  [under an open licence](https://arm-software.github.io/CMSIS_6/latest/General/index.html).
- **Compilers and debuggers.** IAR, whose tools serve embedded developers,
  [belongs to Qt Group](https://www.iar.com/about/corporate-governance/qt-information).
- **Arduino.** It has [belonged to Qualcomm](https://www.themakersworkbench.com/arduino/qualcomm-completes-its-acquisition-arduino)
  [since October 2025](https://blog.arduino.cc/2025/10/31/arduino-x-qualcomm-technologies-joining-forces-to-empower-developers-worldwide/).
- **Operating systems.** Zephyr is an open-source
  [real-time operating system](https://www.linuxfoundation.org/press/zephyr-project-expands-semiconductor-support-as-ti-and-infineon-upgrade-to-platinum-membership?hs_amp=true)
  hosted by the Linux Foundation. TI and Infineon
  [moved up to its Platinum membership](https://www.linuxfoundation.org/press/zephyr-project-expands-semiconductor-support-as-ti-and-infineon-upgrade-to-platinum-membership?hs_amp=true)
  in October 2026. FreeRTOS, also open source, had a long-term release from Amazon Web Services in May 2026, with
  [two years of critical fixes](https://aws.amazon.com/about-aws/whats-new/2026/04/freertos-lts/).

A licence can tie a library to its vendor. One from ST, in a public copy of its 2018 revision, allowed the
software to run
[only on or with an ST device](https://scancode-licensedb.aboutcode.org/st-mcd-2.0.html).
Newer revisions could not be read, so check the current text. Guess: moving to another
vendor therefore costs most where a product leans on such code.

## Supply life, delivery times and prices

The table compares what makers publish about how long a part will stay available.

| Maker | What it promises |
| --- | --- |
| NXP | [At least 10 or 15 years](https://www.nxp.com/productlongevity) from launch, for products in the programme; it may change if there are [no material orders for 12 months](https://www.nxp.com/productlongevity) |
| ST | [10 years for STM32 parts in its programme](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108), [renewed each year](https://community.st.com/t5/stm32-mcus/how-to-check-stm32-part-numbers-longevity/ta-p/863108) while the part stays in it |
| Espressif | [At least 12 years for most chips](https://www.espressif.com/en/products/longevity-commitment), from a listed start date |
| TI | For all its products, no fixed number of years found; a life of [10 to 15 years is usual, and a longer one is common](https://ti.com/support-quality/quality-policies-procedures/product-life-cycle.html); its guidelines keep a standard product that [sold within the last five years](https://ti.com/support-quality/quality-policies-procedures/product-life-cycle.html) |
| Microchip | Its page could not be read |

The distributor Avnet Silica, in a report of
August 2026, put [every class of MCU](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes) at
[26 weeks or more](https://instrumentation.co.uk/avnet-silica-trendliner-report/).
The same report gives ranges that are not for MCUs alone:
[10 to 40 weeks across everything Microchip sells](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes),
[18 to 36 for Renesas's embedded processing parts](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes)
and
[20 to 30 for Nordic](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes).
Such figures describe
[whole groups of parts at one seller](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes),
so a given chip can differ. Sourceability, another
[parts distributor](https://sourceability.com/), wrote in November 2026 that some ST families had
[reached 52 weeks](https://sourceability.com/post/2027-semiconductor-market-outlook-costs-supply-procurement-risks)
in the third quarter, although MCUs as a whole were not short everywhere. Fusion Worldwide's
market report of October 2026 has ST quoting
[52 weeks or more for MCUs](https://info.fusionww.com/blog/the-greensheet-october-2026). Microchip said in
November that waiting times across its whole supply chain were
[getting longer](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027).

![The chip in the middle holds a processor core, memory and peripherals, and extra blocks. Programming tools, ready-written software and an operating system stand on the left, and factory, sellers and delivery time, and supply promise on the right.](../visuals/08-lesson-more-than-a-chip.svg)

*A line means only that the two go together. Simplified: not every chip has every block. Sources: the links in this section.*

Price rises were reported too. TrendForce, citing Asian trade press, counts
[three ST price rises in 2026](https://www.trendforce.com/news/2026/11/12/news-stmicroelectronics-reportedly-to-hike-prices-on-jan-1-2027-after-three-rounds-in-2026-citing-supply-chain-costs/),
the latest from 23 August. It reports another planned for selected products from
[1 January 2027](https://www.trendforce.com/news/2026/11/12/news-stmicroelectronics-reportedly-to-hike-prices-on-jan-1-2027-after-three-rounds-in-2026-citing-supply-chain-costs/),
and does not say whether MCUs are among them. It reported the rise of 28 June
[as one for MCUs](https://www.trendforce.com/news/2026/06/23/news-stmicroelectronics-reportedly-set-for-second-mcu-price-hike-this-year-effective-june-28/).
SemiMedia reported rises planned by NXP [for June](https://www.semimedia.cc/21018.html) and by
Infineon, for selected products, [for July](https://www.semimedia.cc/21084.html).
By TrendForce's account Nuvoton, announcing its own change, pointed to
[higher bills from its suppliers, memory included](https://www.trendforce.com/news/2026/06/23/news-stmicroelectronics-reportedly-set-for-second-mcu-price-hike-this-year-effective-june-28/).
TrendForce, citing STAR Market Daily, reports that Renesas prices will rise again
[on 1 January 2027](https://www.trendforce.com/news/2026/09/11/news-renesas-to-raise-prices-again-from-jan-2027-citing-rising-material-energy-and-manufacturing-costs/).
It names no products or MCUs and treats the rise as part of a wave in power chips. In October it reported that MCU suppliers were
[weighing another round](https://www.trendforce.com/news/2026/10/05/news-ic-designers-reportedly-eye-5-to-double-digit-price-hikes-in-late-2026-early-2027-as-foundry-costs-rise/)
for late 2026 or early 2027, citing a Taiwanese newspaper.

## Deals, exits and new entrants in the last 12 months

| Deal | Status on the latest date found |
| --- | --- |
| TI buys Silicon Labs, for [about $7.5 billion](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm) | Not completed. [Announced 4 February 2026](https://www.sec.gov/Archives/edgar/data/0000097476/000009747626000169/txn-20260930.htm); [approved by stockholders 30 April](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm); [cleared in Singapore, August](https://www.ccs.gov.sg/media-and-events/newsroom/announcements-and-media-releases/ccs-clears-proposed-acquisition-of-shares-by-texas-instruments-incorporated/); [filing accepted for review in China in August](https://ionanalytics.com/insights/mergermarket/parr/samr-formally-accepts-slab-ti-for-review/), ION Analytics reports from unnamed sources; close expected [first half of 2027](https://www.sec.gov/Archives/edgar/data/0001038074/000103807426000035/slab-20261003.htm) |
| ADI buys Alif, for [$1.35 billion plus up to $200 million](https://www.sec.gov/Archives/edgar/data/0000006281/000119312526385938/d924057dex991.htm) | [Completed 3 November 2026](https://www.sec.gov/Archives/edgar/data/0000006281/000000628126000089/adi-20261031.htm) |
| Microchip buys Hailo, a maker of [AI processors](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027) | [Completed 17 September 2026](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027) |
| Microchip buys Vorago | [Completed 8 October 2026](https://finviz.com/news/417835/microchip-technology-announces-financial-results-for-second-quarter-of-fiscal-year-2027) |
| onsemi buys Synaptics, at [$123 a share](https://www.onsemi.com/company/newsroom/news-and-insights/onsemi-and-synaptics-announce-revised-merger-agreement) | Not completed. [Approved by the US regulator](https://www.onsemi.com/company/newsroom/news-and-insights/onsemi-and-synaptics-announce-revised-merger-agreement); [other countries still reviewing](https://www.onsemi.com/company/newsroom/news-and-insights/onsemi-and-synaptics-announce-revised-merger-agreement), October 2026; [approved by Synaptics stockholders, 17 November](https://www.sec.gov/Archives/edgar/data/0000817720/000081772026000111/syna-20261117.htm); close expected [in mid-2027](https://www.edge-ai-vision.com/2026/11/synaptics-stockholders-approve-merger-with-onsemi/) |
| Winbond buys Infineon's NOR flash and F-RAM memory lines, for [$1.12 billion](https://evertiq.com/design/2026-09-17-infineon-to-sell-nor-flash-and-f-ram-business-to-winbond) | Announced September 2026; needs [approval by regulators](https://evertiq.com/design/2026-09-17-infineon-to-sell-nor-flash-and-f-ram-business-to-winbond); close aimed at [second half of 2027](https://www.taipeitimes.com/News/biz/archives/2026/09/18/2003864445) |

Guess: larger chip makers are buying radio and machine-learning skills as well as building their own,
as the deals for Silicon Labs, Alif and Hailo suggest.

**Exits.** No large supplier was found to be leaving MCUs, but old parts are going. Two decisions about
NXP's Chandler site in Arizona need keeping apart.

- In December 2025 Light Reading and
  [Bits&Chips](https://bits-chips.com/article/nxp-exits-5g-radio-power-market-shutters-arizona-gan-fab/)
  reported that NXP would close one factory there, called ECHO. It makes
  gallium nitride (GaN) radio chips for 5G networks. Its last GaN wafer was expected in
  [the first quarter of 2027](https://www.lightreading.com/semiconductors/nxp-to-exit-5g-with-closure-of-radio-power-fab-in-arizona).
  NXP said that this
  [did not affect the rest of the site](https://www.lightreading.com/semiconductors/nxp-to-exit-5g-with-closure-of-radio-power-fab-in-arizona).
- In August 2026 Nokia
  [agreed to buy the whole site](https://www.semiconductor-today.com/news_items/2026/aug/nokia-nxp-070826.shtml).
  The sale is not expected to be complete until
  [early 2029](https://compoundsemiconductor.net/article/125105/Nokia_expands_compound_semi_footprint).

NXP's notice to customers about old parts follows from the sale. Some older products made there
[are to be dropped rather than moved](https://www.nxp.com/pcn/202608007DN). The part numbers include [MC908 and MC9S08 MCUs](https://www.nxp.com/pcn/202608007DN). Customers can place last
orders until
[6 August 2027](https://www.nxp.com/pcn/202608007DN).

On 29 November 2026 Microchip announced a plan to make its data centre
unit [a separate business](https://finviz.com/news/427669/microchip-announces-intention-to-separate-its-data-center-solutions-business-unit-dcs-into-a-standalone-business-and-raises-revenue-guidance-for-december-2026-quarter)
from April 2027, and named MCUs
[among the areas it will focus on](https://finviz.com/news/427669/microchip-announces-intention-to-separate-its-data-center-solutions-business-unit-dcs-into-a-standalone-business-and-raises-revenue-guidance-for-december-2026-quarter).

**New entrants found.** In March 2026 SCI Semiconductor showed
[first chips of ICENI](https://www.eenewseurope.com/en/the-shifting-sands-of-mcus/), an MCU, and SiliconAuto launched what it calls
[its first product](https://siliconautotech.com/newsroom/siliconauto-debuts-xmotiv-m3-at-embedded-world-2026),
the car MCU XMotiv M3,
[previewed in November 2025](https://siliconautotech.com/newsroom/siliconauto-unveils-automotive-mcu-at-hon-hai-tech-day).
Neither was confirmed on general sale. LX Semicon, already in
[home appliance MCUs](https://www.digitaltoday.co.kr/en/view/91129/lx-semicon-starts-mass-production-of-automotive-mcu-to-supply-hyundai-kia), was reported to have
[its first for cars](https://evertiq.com/news/2026-11-09-lx-semicon-mass-produces-lx61101-for-hyundai-motor-kia)
[in mass production](https://www.just-auto.com/news/lx-semicon-supply-microcontroller-hyundai-kia/)
by August 2026. Guess: high prices and long waits could draw in more, but newcomers must match years
of tools.

Looked up 24 December 2026.
