# Companies working on microprocessors now

**In short:** As of December 2026, a processor is rarely the work of one company. AMD
and Intel both have new x86 server processors out. Arm-based processors come from phone-chip
makers, cloud companies and Nvidia, and Arm has taken orders for a processor of its own.
RISC-V has money and new designs, but it also lost a data-centre project this year. TSMC and
Intel each say that a leading process of theirs is in high-volume production, while
Rapidus is still working towards it. The chain narrows sharply in places: only ASML sells
the most advanced printing machines, and one firm supplies their mirrors. Plans and company claims are marked as such throughout.

## Which companies are here

This section covers two groups. The first designs general-purpose processors, the chips
that run operating systems and ordinary programs in phones, PCs and servers. The second
supplies what those designers need: design software, ready-made cores, factories, machines,
materials, packaging and test.

Four kinds of company are left out. Makers of microcontrollers and of quantum chips have
sections of their own. Firms that make only graphics chips or AI accelerators appear only
where a deal touches processors. Smaller suppliers are missing too, so this is a map of the
main names and not a directory.

The words for progress are kept apart. As used here, "announced" means shown or promised.
"Sampling" means that trial parts are with customers. "Shipping" means that deliveries have
begun. "Generally available" is the seller's own phrase and is repeated only where the seller
used it. "Volume production" describes a factory, and this section always says who made that
statement. Each table also has a column that says whose word a fact rests on. A company's
word is not wrong for being its own, but it may not have been confirmed by anyone else.

## x86: Intel, AMD and two Chinese designers

An instruction set fixes
[which instructions a processor supports and what kinds of data it can work on](https://www.arm.com/glossary/isa).
All four companies in this table design [x86 processors](https://magica.com/news/intel-desktop-cpu-shipment-share-jumps-gaming-verdict-waits).

| Company | What it does here | Latest dated fact | Whose word |
| --- | --- | --- | --- |
| AMD | Designs [server](https://datacenterknowledge.com/data-center-chips/amd-launches-epyc-sp7-helion-as-ai-rack-demand-rises) and [PC](https://wccftech.com/amd-confirms-zen-6-ryzen-desktop-mobile-cpus-olympic-ridge-medusa-am5-fp10/) processors | [EPYC 9006](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/) for the SP7 socket [became generally available on 10 November 2026](https://ir.amd.com/news-events/press-releases/detail/1305/amd-showcases-6th-gen-amd-epyc-processors-to-lead-next-era-of-ai-and-enterprise-computing) | AMD's, which also says that [servers using it are being delivered](https://ir.amd.com/news-events/press-releases/detail/1305/amd-showcases-6th-gen-amd-epyc-processors-to-lead-next-era-of-ai-and-enterprise-computing) |
| Intel | Designs processors and [also makes them](https://www.intc.com/news-events/press-releases/detail/1759/intel-reports-fourth-quarter-and-full-year-2025-financial-results) | Xeon 6+ [was shipping on 1 June 2026](https://www.servethehome.com/intel-xeon-6-clearwater-forest-is-out/) | The review site ServeTheHome; Intel itself [reports the launch](https://www.intc.com/news-events/press-releases/detail/1776/intel-reports-second-quarter-2026-financial-results) |
| Hygon | A Chinese maker of [x86-compatible processors](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/09/25/chinas-hygon-moves-beyond-data-centres-with-embedded-processors-for-robotics-edge-ai) | [A new range for embedded uses](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/09/25/chinas-hygon-moves-beyond-data-centres-with-embedded-processors-for-robotics-edge-ai), reported on 25 September 2026 | South China Morning Post |
| Zhaoxin | Designs [x86 processors for PCs](https://wccftech.com/chinese-chipmaker-zhaoxin-confirms-next-gen-kx-8000-cpus-with-4-ghz-speeds-ddr5-pcie-5-0-competing-against-amd-zen-4/) | KX-8000 confirmed but [without a release date](https://wccftech.com/chinese-chipmaker-zhaoxin-confirms-next-gen-kx-8000-cpus-with-4-ghz-speeds-ddr5-pcie-5-0-competing-against-amd-zen-4/), as of 1 January 2026 | Zhaoxin's, through the trade press |

**What AMD plans.** [TSMC makes](https://ir.amd.com/news-events/press-releases/detail/1287) these server chips for AMD. By AMD's account in May
2026, output [was being raised in Taiwan](https://ir.amd.com/news-events/press-releases/detail/1287), and AMD
intends to use [TSMC's Arizona site later](https://ir.amd.com/news-events/press-releases/detail/1287).
Models for the smaller SP8 socket are
[due by mid-2027](https://hwbusters.com/news/amd-epyc-venice-ships-on-sp7-but-most-of-the-zen-6-server-lineup-waits-until-2027/).
Two further versions, Venice-X and Verano, are planned for
[the second half of that year](https://www.storagereview.com/news/amd-6th-gen-epyc-venice-256-cores-1-6tb-s-and-the-first-pcie-gen-6-server-cpu).
AMD has also [confirmed Ryzen PC chips built on the same Zen 6 generation](https://wccftech.com/amd-confirms-zen-6-ryzen-desktop-mobile-cpus-olympic-ridge-medusa-am5-fp10/).

**What Intel plans.** On its October 2026 results call, chief executive Lip-Bu Tan said that
Nova Lake, a PC chip, was
[running early against its timetable](https://stockanalysis.com/stocks/intc/transcripts/714242-q3-2026/).
For servers he gave
[2027 for Diamond Rapids](https://stockanalysis.com/stocks/intc/transcripts/714242-q3-2026/)
and [2028 for Coral Rapids](https://stockanalysis.com/stocks/intc/transcripts/714242-q3-2026/).
Intel's nearer problem is quantity. The company says that demand for Xeon is so strong that
[finding more supply comes first](https://www.intc.com/news-events/press-releases/detail/1786/intel-reports-third-quarter-2026-financial-results).

## Arm-based processors: phones, PCs and servers

Arm is [a company](https://newsroom.arm.com/news/arm-agi-cpu-launch) as well as
[an instruction set](https://www.arm.com/glossary/isa). The tables show two ways of using it. Some
firms, such as Qualcomm, design their own cores for the Arm instruction set. Others, such as
MediaTek, take cores that Arm has designed and build a chip around them.

![A bar marked Arm instruction set leads down to two chips. Qualcomm's holds a core of its own, and MediaTek's holds a core marked Arm's core.](../visuals/07-lesson-two-ways.svg)

*Each chip is drawn with one core to keep the picture simple. Sources: [ServeTheHome, on Qualcomm](https://www.servethehome.com/qualcomm-unveils-snapdragon-8-elite-gen-6-and-elite-extreme-gen-6-next-gen-flagship-mobile-chips/), [9to5Google, on MediaTek](https://9to5google.com/2026/09/15/mediatek-dimensity-9600-pro-chip/).*

### Phones and PCs

| Company | Arm link | Latest dated fact | Whose word |
| --- | --- | --- | --- |
| Apple | [Licenses the instruction set](https://macrumors.com/2023/09/06/apple-inks-new-deal-arm-chip-designer) for its own chips | The [14-inch MacBook Pro](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/) and the [iMac](https://www.apple.com/newsroom/2026/10/apple-unveils-new-imac-with-m6/), with M6, on sale from 6 November 2026 | Apple's |
| Qualcomm | [Custom Oryon cores on the Arm architecture](https://www.servethehome.com/qualcomm-unveils-snapdragon-8-elite-gen-6-and-elite-extreme-gen-6-next-gen-flagship-mobile-chips/) | [Two top-end Snapdragon phone chips](https://www.qualcomm.com/news/releases/2026/09/snapdragon-leads-the-agentic-ai-age-with-two-of-the-world-s-fast) announced on 22 September 2026 | Qualcomm's |
| MediaTek | [Uses cores designed by Arm](https://9to5google.com/2026/09/15/mediatek-dimensity-9600-pro-chip/) | [Dimensity 9600 Pro](https://www.mediatek.com/press-room/mediatek-dimensity-9600-pro-sets-new-standard-for-flagship-smartphone-chips?hsLang=zh-tw) announced on 15 September 2026 | MediaTek's |
| Samsung | Exynos phone chips; the 2700 [uses cores designed by Arm](https://semiconductor.samsung.com/processor/mobile-processor/exynos-2700/) | Exynos 2700 [announced, and listed as in mass production](https://wccftech.com/samsung-announces-2nm-exynos-2700-and-4nm-exynos-modem-2700/), reported on 22 December 2026 | Samsung's, through the trade press |
| Huawei | Kirin phone chips; the 9030 [runs the Armv8 instruction set](https://www.notebookcheck.net/HiSilicon-Kirin-9030-Processor-Benchmarks-and-Specs.1355627.0.html) | [Kirin 9050 Pro in the higher Mate 90 phones](https://technode.com/2026/10/01/huawei-launches-mate-90-series-with-new-kirin-chips-across-the-lineup/), reported on 1 October 2026 | TechNode's report |
| Nvidia | [An Arm-based PC processor](https://aa.com.tr/en/economy/nvidia-pushes-into-pc-market-with-arm-based-chip-for-microsoft-dell-hp-laptops/3953049) | RTX Spark laptops [on sale worldwide from six brands](https://www.neoteo.com/en/nvidia-announced-global-availability-of-rtx-spark-laptops), announced on 16 October 2026 | Nvidia's, in a news report |

Accounts differ on who designed Nvidia's PC processor. Nvidia says that
[MediaTek worked on it jointly](https://nvidianews.nvidia.com/news/nvidia-microsoft-windows-pcs-agents-rtx-spark),
while the Anadolu news agency calls it
[MediaTek's design](https://aa.com.tr/en/economy/nvidia-pushes-into-pc-market-with-arm-based-chip-for-microsoft-dell-hp-laptops/3953049).

### Servers

Amazon, Google and Microsoft offer their processors inside rented computers. For them,
"generally available" therefore means that a customer can rent a machine, not buy a chip.

| Company | Arm link | Latest dated fact | Whose word |
| --- | --- | --- | --- |
| Amazon | Graviton, whose first version [used Arm Neoverse cores](https://aws.amazon.com/about-aws/whats-new/2018/11/introducing-amazon-ec2-a1-instances) | Rented machines with Graviton5 [generally available from 10 June 2026](https://aws.amazon.com/about-aws/whats-new/2026/06/ec2-m9g-m9gd-instances-graviton5-processors-available) | Amazon's |
| Google | Axion, [built on Arm's Neoverse N3 core](https://cloud.google.com/blog/products/compute/axion-based-n4a-vms-now-in-preview?hl=en) in this version | N4A machines [generally available from 27 January 2026](https://cloud.google.com/blog/products/compute/axion-based-n4a-vms-now-in-preview?hl=en) | Google's |
| Microsoft | Cobalt 200: [Arm's Neoverse V3 design plus Microsoft's own custom parts](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/) | Rented machines [generally available from 17 November 2026](https://azure.microsoft.com/en-us/blog/azure-cobalt-200-vms-now-available-proven-on-real-workloads-and-built-for-the-agentic-era/) | Microsoft's |
| Nvidia | Vera, [a custom Arm-based server processor](https://itbrief.com.au/story/nvidia-begins-shipping-vera-cpu-for-ai-data-centres) | [Deliveries have begun](https://itbrief.com.au/story/nvidia-begins-shipping-vera-cpu-for-ai-data-centres), reported on 2 September 2026 | Nvidia's; it [names early recipients](https://blogs.nvidia.com/blog/vera-cpu-delivery/), OpenAI and Amazon among them, but [gave no volumes](https://itbrief.com.au/story/nvidia-begins-shipping-vera-cpu-for-ai-data-centres) |
| Arm | [Its own data-centre processor](https://newsroom.arm.com/news/arm-agi-cpu-launch), the AGI CPU | Orders taken, but commercial deliveries [still ahead](https://newsroom.arm.com/news/arm-q2-fye27-results), as of 4 November 2026 | Arm's |
| Ampere, [owned by the SoftBank Group](https://amperecomputing.com/) | SoftBank Corp. [calls its processors Arm-powered](https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260217_01) | [A joint trial with SoftBank Corp.](https://www.softbank.jp/en/corp/news/press/sbkk/2026/20260217_01) on running AI models, 17 February 2026; no new processor found | SoftBank's |
| Fujitsu | Monaka, [built on the Arm architecture](https://newsroom.arm.com/blog/arm-powered-fujitsu-monaka) | Worldwide sales [announced](https://itwire.com/business-it-news/enterprise-solutions/fujitsu-launches-made-in-japan-next-generation-cpu-fujitsu-monaka-and-fujitsu-monaka-server-for-sovereign-ai-infrastructure) in September 2026, to start in November; servers to ship [from April 2027, in Japan and Europe](https://itwire.com/business-it-news/enterprise-solutions/fujitsu-launches-made-in-japan-next-generation-cpu-fujitsu-monaka-and-fujitsu-monaka-server-for-sovereign-ai-infrastructure) | Fujitsu's plan |

Two of these entries show a change of business. Nvidia said in May 2026 that Dell, HPE, Lenovo
and Supermicro would sell
[servers built around Vera alone](https://nvidianews.nvidia.com/news/nvidia-unveils-vera-the-cpu-for-agents).
Arm had supplied designs, and in March 2026 it
[added finished chips to its range](https://newsroom.arm.com/news/arm-agi-cpu-launch), with
[Meta as its main partner](https://newsroom.arm.com/news/arm-agi-cpu-launch). Guess: this
puts Arm in competition with companies that build on its instruction set, because Nvidia
sells Arm-based server processors too.

Arm expects its first commercial deliveries in
[the fourth quarter of its 2027 financial year](https://newsroom.arm.com/news/arm-q2-fye27-results).
Guess: that means January to March 2027, counting on from the second quarter, whose results
came out in November 2026.

Qualcomm is aiming at servers too. In June 2026 it announced a processor for them with
[its own Oryon cores](https://www.qualcomm.com/news/releases/2026/06/qualcomm-unveils-comprehensive-data-center-roadmap-for-the-agent.md),
which it expects to sell from
[2028](https://www.qualcomm.com/news/releases/2026/06/qualcomm-unveils-comprehensive-data-center-roadmap-for-the-agent.md).

## RISC-V, Power, z and LoongArch

RISC-V is the open instruction set described in section 1. Power is IBM's line for
[vital business computing](https://newsroom.ibm.com/2026-07-15-ibm-launches-new-power-systems-and-software-built-for-enterprises-to-address-risk,-productivity,-and-flexibility),
z is its [mainframe line](https://www.ibm.com/products/z), and LoongArch is used by Loongson in China.

| Company | Instruction set or line | Latest dated fact | Whose word |
| --- | --- | --- | --- |
| SiFive | RISC-V; it [supplies core designs](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions) | [Raised $400 million](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions), 9 April 2026 | SiFive's |
| Alibaba | [RISC-V](https://www.trendforce.com/news/2026/03/25/news-alibaba-unveils-risc-v-xuantie-c950-cpu-for-ai-agents-5nm-chip-reportedly-made-by-tsmc/) | [XuanTie C950 announced](https://www.trendforce.com/news/2026/03/25/news-alibaba-unveils-risc-v-xuantie-c950-cpu-for-ai-agents-5nm-chip-reportedly-made-by-tsmc/), [a core design for others' chips](https://www.cnx-software.com/2026/03/25/alibaba-xuantie-c950-a-powerful-rva23-complaint-64-bit-risc-v-core-for-edge-ai-computing/), reported on 25 March 2026 | Alibaba's, through TrendForce |
| Tenstorrent | [RISC-V](https://kyodonewsprwire.jp/release/202607021886) | [TT-Ascalon S announced](https://pc.watch.impress.co.jp/docs/news/2121286.html) on 30 June 2026 | Tenstorrent's; date from PC Watch |
| SpacemiT | [RISC-V](https://linuxgizmos.com/milk-v-jupiter2-brings-spacemit-k3-risc-v-platform-to-pico-itx-form-factor/) | A small board with its K3 chip [open for pre-order](https://linuxgizmos.com/milk-v-jupiter2-brings-spacemit-k3-risc-v-platform-to-pico-itx-form-factor/), 11 May 2026 | The trade site LinuxGizmos |
| AheadComputing | [RISC-V](https://siliconangle.com/2026/01/21/aheadcomputing-lands-30m-build-risc-v-cpus-ai-datacenters/) | [Raised $30 million](https://siliconangle.com/2026/01/21/aheadcomputing-lands-30m-build-risc-v-cpus-ai-datacenters/), 21 January 2026; its first chip is [still a plan](https://siliconangle.com/2026/01/21/aheadcomputing-lands-30m-build-risc-v-cpus-ai-datacenters/) | The company's, through the press |
| IBM (Power) | Power | A small [Power11 server](https://newsroom.ibm.com/2026-07-15-ibm-launches-new-power-systems-and-software-built-for-enterprises-to-address-risk,-productivity,-and-flexibility), [due on 24 July 2026](https://newsroom.ibm.com/2026-07-15-ibm-launches-new-power-systems-and-software-built-for-enterprises-to-address-risk,-productivity,-and-flexibility) | IBM's, on 15 July 2026 |
| IBM (z) | z | Smaller z17 mainframes [with the Telum II processor](https://newsroom.ibm.com/z17-linuxone-single-frame-and-rack-mount), [due on 12 August 2026](https://newsroom.ibm.com/z17-linuxone-single-frame-and-rack-mount) | IBM's, on 7 July 2026 |
| Loongson | [LoongArch](https://loongson.cn/EN/product/show?id=44) | 3B6600 processor [announced for 2027](https://www.pcgameshardware.de/CPU-CPU-154106/News/Loongson-3B6600-9A1000-China-GPU-2027-1534302/), reported on 13 May 2026 | Loongson's, through the trade press |

In November 2026 Loongson said that its chip's design
[had gone to the factory in the second quarter](https://m.cls.cn/detail/2529879), and that it
expected [the first chips back by the end of the year](https://m.cls.cn/detail/2529879).

In this table, money and announcements outnumber deliveries for RISC-V. Investors in SiFive's round
[include Nvidia](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions),
which sells Arm-based processors. Qualcomm, another Arm user, announced in December 2025
[the purchase of Ventana](https://www.qualcomm.com/news/releases/2025/12/qualcomm-acquires-ventana-micro-systems--deepening-risc-v-cpu-ex),
a RISC-V specialist. Guess: both companies may want an alternative to Arm, although neither
source gives that as the reason.

## Design tools and ready-made cores

Electronic design automation (EDA) means the software
[engineers use to work out a chip's design in a form that a foundry can make](https://newsletter.semianalysis.com/p/eda-market-primer?open=false).
The research firm SemiAnalysis argues that
[from 65 nm processes on, only automated tools could do the job](https://newsletter.semianalysis.com/p/eda-market-primer?open=false).
In May 2026 it put the three largest suppliers at
[over 85% of the market together](https://newsletter.semianalysis.com/p/eda-market-primer?open=false). TrendForce's 2024 figures
[add up to 74%](https://www.trendforce.com/news/2025/06/02/news-china-revenue-at-risk-as-u-s-curbs-slam-eda-giants-impact-on-synopsys-cadence-and-more/).
Neither says exactly what it counts. The three follow.

- **Synopsys** reported [$9.774 billion of revenue](https://investingnews.com/synopsys-posts-financial-results-for-fourth-quarter-and-fiscal-year-2026/)
  for its 2026 financial year, on 8 December 2026. Of that,
  [$3.030 billion came from Ansys](https://investingnews.com/synopsys-posts-financial-results-for-fourth-quarter-and-fiscal-year-2026/),
  which is [now part of the company](https://newsletter.semianalysis.com/p/eda-market-primer?open=false).
- **Cadence** said on 26 October 2026 that its main EDA revenue in the third quarter was
  [a fifth higher than a year before](https://investingnews.com/cadence-reports-third-quarter-2026-financial-results/).
- **Siemens EDA** said on 22 April 2026 that TSMC had
  [certified its Calibre software](https://news.siemens.com/zh-tw/siemens-eda-tsmc-technology-symposium-2026/)
  for processes that include 2 nm.

A company can also buy parts of the design. A block that one firm designs and others
[build into their own chips](https://newsletter.semianalysis.com/p/eda-market-primer?open=false)
is called an IP block, short for intellectual property.
[SiFive's processor cores](https://www.sifive.com/press/sifive-raises-400-million-to-accelerate-high-performance-risc-v-data-center-solutions)
are sold this way, and Tenstorrent's new core
[can also be used inside a customer's own chip](https://kyodonewsprwire.jp/release/202607021886).

Arm shows how it pays. In the quarter reported on 4 November 2026 it took
[$773 million from licences and other sources](https://newsroom.arm.com/news/arm-q2-fye27-results)
and [$670 million from royalties](https://newsroom.arm.com/news/arm-q2-fye27-results).

GlobalFoundries, itself
[a chip manufacturer](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm),
has become an owner of processor cores. It bought
[MIPS in August 2025](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm)
and then [the ARC processor business of Synopsys on 1 June 2026](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm).
Synopsys [kept its interface and foundation blocks](https://dqindia.com/esdm/globalfoundries-completes-acquisition-of-synopsys-processor-ip-solutions-business-12004448).

## Factories, and what is really in volume production

A foundry makes chips for other companies. TSMC
[does only that](https://www.tsmc.com/english/dedicatedFoundry). A chip factory is called a fab, short for
[fabrication](https://www.techtarget.com/searchstorage/definition/semiconductor-fab). Names such as
[N2](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/)
and [18A](https://gcn.com/intel-18a-chip-high-volume-manufacturing/24170/) are the makers' own, and this
section does not rank one against another.

| Company | In volume production, and who says so | Announced only |
| --- | --- | --- |
| TSMC | N2 [since the last quarter of 2025](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/), says TSMC | [A16](https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_A16), reported for [late 2026 or 2027](https://trendforce.com/news/2026/11/30/news-tsmcs-latest-roadmap-signals-most-customers-may-stay-on-2nm-until-a14-with-a16-mainly-for-ai-chips); A14 [in 2028](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/) |
| Samsung | Its second 2 nm process: the Exynos 2700 is [listed as in mass production](https://wccftech.com/samsung-announces-2nm-exynos-2700-and-4nm-exynos-modem-2700/), by a trade report of 22 December 2026 that cites Samsung | Mass production in Taylor, Texas, [in 2027](https://www.trendforce.com/news/2026/09/09/news-samsung-taylor-fab-reportedly-fully-booked-for-2nm-before-operations-begin-fab-2-preparations-accelerate/), by Korean press reports; Samsung itself speaks of [starting operations](https://news.samsungsemiconductor.com/global/samsung-electronics-announces-third-quarter-2026-results/) there that year |
| Intel | 18A in the United States [since late 2025](https://gcn.com/intel-18a-chip-high-volume-manufacturing/24170/), [says Intel](https://www.intc.com/news-events/press-releases/detail/1759/intel-reports-fourth-quarter-and-full-year-2025-financial-results) | 14A, planned for [a 2028 server chip](https://stockanalysis.com/stocks/intc/transcripts/714242-q3-2026/) |
| SMIC | N+3 [used for Huawei's Kirin 9030](https://www.techinsights.com/blog/analysis-can-china-even-build-data-center-ai-chips), says the analysis firm TechInsights, which finds N+3 [good enough for a phone chip](https://www.techinsights.com/blog/analysis-can-china-even-build-data-center-ai-chips) but gives no volume; no statement by SMIC was found | None found |
| Rapidus | None found | 2 nm [in the year to March 2028 for some chips, later for others](https://www.thestar.com.my/tech/tech-news/2026/12/03/japan039s-rapidus-delays-production-start-for-some-cutting-edge-chips), Rapidus told Reuters |

**TSMC** gives sales evidence as well as a statement. In its results for the third quarter of
2026, [8% of wafer revenue came from 2 nm](https://pr.tsmc.com/english/news/3346). TechInsights, in an analysis it calls preliminary, also
[identifies N2 in Apple's A20 Pro](https://www.techinsights.com/blog/apple-a20-pro-tsmc-2nm-processor-analysis).
In Arizona, TSMC says that its second fab
[is being equipped, now that the building is complete](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/),
with volume production planned for
[the third quarter of 2027](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/).
Its second fab in Japan is planned to make 3 nm chips in volume
[in 2028](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/).

**Samsung** said on 29 October 2026 that its foundry
[kept winning 2 nm orders](https://news.samsungsemiconductor.com/global/samsung-electronics-announces-third-quarter-2026-results/).
Winning orders is not the same as shipping chips, and the release gives no 2 nm volume.

**Intel** [signed its first outside customer for 18A](https://thenextweb.com/news/intel-ceo-lip-bu-tan-says-intel-has-signed-its-first-outside-18a-customer),
its chief executive said on 18 November 2026. "First" rests on Intel's word: Hitachi's
18A quantum-chip plan [was reported in July](https://www.trendforce.com/news/2026/07/27/news-intel-18a-gains-external-adopter-hitachi-for-silicon-quantum-chip-project-1000-qubit-system-targeted-for-fy2030/),
Socionext's 18A-P plan [in August](https://thenextweb.com/news/intel-ceo-lip-bu-tan-says-intel-has-signed-its-first-outside-18a-customer).
The variant 18A-P is [what the new customer chose](https://gcn.com/18a-chip-process-intel-signs-first/23486/),
says Intel's technology chief. It entered
[risk production, a stage before volume production, in June](https://gcn.com/18a-chip-process-intel-signs-first/23486/).
The order's size and value [are not public, nor is the customer's name](https://gcn.com/18a-chip-process-intel-signs-first/23486/).

On 15 July 2026 the machine maker ASML said that some Core Ultra Series 3 chips were
[in high-volume manufacturing at Intel](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips)
with its High NA machine, [a newer tool that prints with extreme ultraviolet (EUV) light](https://www.asml.com/en/products/euv-lithography-systems)
(see step 4 of [section 6](06-manufacturing.md)).
The limits matter. By ASML's account, the machine prints [only certain layers of 18A](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips).
Intel [confirmed this in September](https://www.intel.com/content/www/us/en/newsroom/news/intel-foundry/intel-foundry-asml-accelerate-industry-readiness-for-high-na-euv.html).
ASML says the older EUV machines are [approved for the same layers](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips).
Guess: this supports Intel's statement on volume production, but it is no independent proof,
since ASML supplies the machine and Intel the chips.

![Six flat bars, one above the other, stand for the layers of one chip. Two are yellow, for layers printed with the High NA machine, and four are purple, for the other layers.](../visuals/07-lesson-high-na.svg)

*The number of layers, and which ones are yellow, are only an illustration. Source: ASML's account, in [The Next Web](https://thenextweb.com/news/intel-asml-high-na-euv-panther-lake-laptop-chips).*

**SMIC** is a Chinese foundry. TechInsights says that China can make dense logic chips
with [deep ultraviolet](https://www.asml.com/en/technology/lithography-principles/light-and-lasers)
[(DUV) printing](https://www.techinsights.com/blog/analysis-can-china-even-build-data-center-ai-chips),
which is [older than the EUV kind](https://www.asml.com/en/technology).
For large data-centre AI chips, however, its analysis of March 2026 expects
[few good ones per wafer](https://www.techinsights.com/blog/analysis-can-china-even-build-data-center-ai-chips).
SMIC reported that in the third quarter of 2026
[97.3% of its capacity was in use](https://technode.global/2026/11/13/smic-q3-profit-ai-demand-revenue/).
That is one figure for the whole company, so it says nothing about N+3 alone.

**Rapidus**, which the Japanese state is funding, had
[a packaging prototype line at work](https://www.trendforce.com/news/2026/04/13/news-rapidus-reportedly-launches-back-end-prototype-line-japan-adds-%C2%A5631-5B-to-support-2nm-push/)
in April 2026, by its chief executive's account.
On 3 December 2026 Nikkei Asia reported that Rapidus would put back large-scale output of its
high-end AI chips [until financial year 2028](https://asia.nikkei.com/business/tech/semiconductors/japan-s-rapidus-to-postpone-mass-production-of-high-end-ai-chips),
and make simpler chips first.

## Machines and materials, and where only one source exists

Circuits are [printed on silicon with light](https://www.asml.com/en/technology/lithography-principles). For the smallest features, ASML's machines use
[EUV light](https://www.asml.com/en/technology), with
[a wavelength of 13.5 nm](https://www.asml.com/en/products/euv-lithography-systems).

**ASML** is the
[only company selling EUV machines](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na),
according to Reuters, and a Financial Times article in the Irish Times also calls its position
[a monopoly](https://www.irishtimes.com/technology/2026/10/01/cornering-the-market-for-machines-that-make-nvidias-ai-chips/).
In October 2026 the company said that its planned supply would
[not fully meet demand in 2027 or 2028](https://www.storagenewsletter.com/2026/10/27/asml-fiscal-3q26-financial-results/).
On the newer High NA type, Reuters reported in September 2026 that Samsung planned to
[make memory chips with it from 2028](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na) and that
TSMC had agreed to [use it from 2030](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na).

**Zeiss** stands behind ASML, whose 2023 annual report calls it the
[sole supplier of lenses and mirrors](https://www.sec.gov/Archives/edgar/data/937966/000093796624000010/a2023annualreportbasedon.htm).
Fortune reported on 18 December 2026 that it is
[the only source of the mirrors in those machines](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/).
**Trumpf** [supplies the lasers](https://www.irishtimes.com/technology/2026/10/01/cornering-the-market-for-machines-that-make-nvidias-ai-chips/).
Heise, a German news site, wrote in April 2026 that raising ASML's output
[depends heavily on both](https://heise.de/-11259594).

![A box marked Zeiss, mirrors, leads to a box marked ASML, EUV machines, and from there three arrows lead to three factories.](../visuals/07-lesson-narrow.svg)

*The three factories are only an illustration. Sources: [Fortune, on Zeiss](https://fortune.com/2026/12/18/inside-europes-fight-to-protect-technology-behind-chipmaking-edge-zeiss/), [Reuters, on ASML](https://www.thestar.com.my/tech/tech-news/2026/09/14/analysis-asml-extends-chipmaking-dominance-as-customers-embrace-high-na).*

The table adds four other equipment makers.

| Company | What it supplies | Latest dated fact, by the company's own account |
| --- | --- | --- |
| Applied Materials | [Materials engineering for chips](https://www.sec.gov/Archives/edgar/data/0000006951/000162828026073360/exhibit991q42026earningsre.htm) | Revenue of [$34.45 billion](https://www.sec.gov/Archives/edgar/data/0000006951/000162828026073360/exhibit991q42026earningsre.htm) in financial year 2026, reported on 12 November 2026 |
| Lam Research | [Wafer-processing equipment](https://finviz.com/news/405807/lam-research-corporation-reports-financial-results-for-the-quarter-ended-september-27-2026) | Revenue of [$8.22 billion](https://finviz.com/news/405807/lam-research-corporation-reports-financial-results-for-the-quarter-ended-september-27-2026) in the quarter to 27 September 2026 |
| KLA | [Process control](https://finviz.com/news/410498/kla-corporation-reports-fiscal-2027-first-quarter-results) for wafers and masks | Revenue of [$4.14 billion](https://finviz.com/news/410498/kla-corporation-reports-fiscal-2027-first-quarter-results) in the quarter reported on 28 October 2026 |
| Tokyo Electron | [Machines that apply and develop photoresist](https://sharedresearch.jp/en/companies/8035/report/694cef3d05f04596c2a90b52) | [91% of that market](https://sharedresearch.jp/en/companies/8035/report/694cef3d05f04596c2a90b52), by the company's estimate on 2025 data, in a report updated on 8 December 2026; the research firm The Information Network gives [86.6% for 2025](https://247wallst.com/investing/2026/10/22/tokyo-electron-ltd-controls-87-of-this-semiconductor-equipment-market-can-smaller-rivals-break-in/) |

Three materials also come from few suppliers.

- **Photoresist** is [a material that reacts to light](https://www.tok.co.jp/eng/products/semiconductor),
  for printing the pattern. For the EUV type, the research firm QYResearch gives three Japanese companies, Tokyo Ohka Kogyo,
  JSR and Shin-Etsu Chemical,
  [about 90% between them](https://www.digitaltoday.co.kr/en/view/34628/japans-materials-grip-strengthens-in-2-nanometre-era) in 2025, basis not stated.
  In May 2026 Tom's Hardware cited unnamed industry estimates of
  [nearly 85% by production volume](https://www.tomshardware.com/tech-industry/jsr-builds-first-taiwan-photoresist-plant-as-japanese-materials-makers-race-to-embed-next-to-tsmc).
- **Silicon wafers.** The Japanese news site Mynavi put the joint share of Shin-Etsu, SUMCO and
  GlobalWafers at
  [75% or more](https://news.mynavi.jp/techplus/article/20260403-4291178/) in April 2026, without naming a source. SUMCO will
  [spend on the lines it already has](https://news.mynavi.jp/techplus/article/20260403-4291178/). Reports differ on
  whether its planned new factories are dropped or [only delayed](https://www.trendforce.com/news/2026/04/06/news-sumco-delays-construction-of-two-silicon-wafer-fabs-amid-market-shift/). GlobalWafers reported
  [revenue of about NT$14.87 billion](https://quartr.com/events/globalwafers-co-ltd-6488-q3-2026_F91WHqaG)
  for the third quarter of 2026.
- **Build-up film** is [an insulating layer for the base under a chip](https://en.edaily.co.kr/news/eda202608265585/).
  Ajinomoto, [which also makes the seasoning MSG](https://wccftech.com/the-seasoning-company-behind-your-food-flavors-could-control-the-future-of-ai-chips/), holds
  [a near-monopoly in the film used for high-performance chips](https://en.edaily.co.kr/news/eda202608265585/),
  by a Korean report of 26 August 2026. Its share of the whole film market is
  [about 96%](https://www.giiresearch.com/report/qyr1917652-abf-ajinomoto-build-up-film-global-market-share.html)
  by QYResearch's estimate of January 2026, basis not stated, and
  [over 95%](https://www.trendforce.com/news/2026/05/08/news-ajinomoto-ramps-chip-packaging-push-with-%C2%A51-2b-land-buy-for-new-plant-in-2032-abf-margins-top-50-on-ai-boom/)
  by a TV Asahi report that TrendForce cited in May.

Guess: these narrow points can limit the whole industry, because a fab with money and orders
still has nowhere else to buy an EUV machine.

## Packaging, test and stacked memory

Section 1 describes chiplets, dies that
[share one package](https://technav.ieee.org/topic/chiplets/). Joining them needs
[very dense wiring from die to die](https://technav.ieee.org/topic/chiplets/). This section calls that work advanced packaging.

**Packaging.** Some chip makers do it themselves. Intel was awarded public money to
[convert two of its New Mexico fabs for this work](https://www.nist.gov/chips/chips-program-office-awards?page=2).
In November 2026 Intel called Microsoft
[the first announced user of its EMIB packaging](https://www.trendforce.com/news/2026/11/19/news-intel-scores-dual-foundry-wins-microsoft-named-first-emib-customer-tan-says-18a-secures-first-external-deal/),
for Azure chips.
TSMC's method is called CoWoS, and its chief executive says that it is still
[what customers choose most](https://singjupost.com/transcript-taiwan-semiconductor-manufacturing-tsm-q3-2026-earnings-call/).
The research firm IDC wrote in March 2026 that TSMC is short of this capacity and that
[more of the work goes to outside firms](https://www.idc.com/?p=112329). ASE, one of those firms, raised its 2026 forecast for
leading-edge packaging and test sales to
[$4 billion](https://focustaiwan.tw/business/202610300006) in October. Amkor lifted its
planned spending in Arizona to
[about $12 billion](https://finviz.com/news/389913/amkor-technology-announces-phase-2-of-arizona-advanced-packaging-and-test-campus-expands-investment-to-12-billion)
in September, but the second phase should be finished only
[by the end of 2029](https://finviz.com/news/389913/amkor-technology-announces-phase-2-of-arizona-advanced-packaging-and-test-campus-expands-investment-to-12-billion).

**Test.** Chips are checked on [automatic test equipment](https://www.sec.gov/Archives/edgar/data/0000097210/000119312526434981/ter-ex99_1.htm). Advantest had
[66% of the market for SoC testers in 2025](https://wing.vc/content/the-chip-testing-bottleneck),
according to a May 2026 article by the venture firm Wing, which names no source. On 28 October 2026 the company reported
[record half-year sales of ¥845.2 billion](https://www.advantest.com/en/investors/financial-highlights/review).
Teradyne, which also [makes test equipment](https://www.sec.gov/Archives/edgar/data/0000097210/000119312526434981/ter-ex99_1.htm), reported
[$1.072 billion of semiconductor test revenue](https://www.sec.gov/Archives/edgar/data/0000097210/000119312526434981/ter-ex99_1.htm)
for the third quarter of 2026.

![Eight boxes joined by arrows. Processor designers pass a design to chip factories, which pass chips to packaging and test; around them stand the suppliers of design software, ready-made cores, machines with their mirrors and lasers, and materials.](../visuals/07-lesson-who-does-what.svg)

*Simplified: not every link is drawn, and one company can belong to several groups. Sources: the links in this section.*

**Stacked memory.** High-bandwidth memory (HBM) is
[memory dies piled up to move data faster](https://semiengineering.com/knowledge_centers/memory/volatile-memory/dynamic-random-access-memory/high-bandwidth-memory/).

- **SK hynix** said on 28 October 2026 that deliveries of HBM4, one version of it,
  [were properly under way](https://news.skhynix.com/en/q3-2026-business-results/).
- **Samsung** said a day later that its HBM4 sales had
  [risen sharply](https://news.samsungsemiconductor.com/global/samsung-electronics-announces-third-quarter-2026-results/).
- **Micron** is
  [sampling a later version, HBM4E](https://www.storagenewsletter.com/2026/12/18/micron-technology-fiscal-1q27-financial-results/),
  according to a report of 18 December 2026.

## Export rules and public money

This is the position as read on 24 December 2026. It summarises the rules and is not legal
advice.

### Rules

- **Advanced chips to China and Macau.** Since
  [15 January 2026](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm),
  the United States has judged some licence requests
  [one by one, where refusal used to be the starting point](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm).
  This covers only exports sent from the United States itself; for goods sent on from other
  countries, [refusal is still the starting point](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm).
  It also covers only chips below
  [set limits on processing performance](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm)
  and [on memory bandwidth](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm).
  Other conditions apply, including
  [a cap tied to how much is sold in the United States](https://www.govinfo.gov/content/pkg/FR-2026-01-15/html/2026-00789.htm).
- **Remote use and new destinations.** A further rule, issued as
  [an interim final rule](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm), took effect on
  [19 November 2026](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm).
  Sending advanced chips to a foreign data centre now needs a United States licence if it
  [rents out a lot of computing power to firms whose headquarters, or parent company's headquarters, are in Macau or in a listed group of countries, D:5](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm).
  Computing used only for commercial recommendation systems [is exempt if details are filed](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm).
  The rule also requires a licence to send advanced chips to
  [Indonesia, Malaysia, Singapore, Thailand or Brazil](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm),
  with [an exception for users with a United States headquarters or parent company](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm)
  if the exporter files the required reports. It
  [cancels the AI Diffusion Rule](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm)
  of the previous government.
- **Affiliates of listed companies.** A rule that would extend controls to them is
  [on hold until 10 January 2027](https://www.govinfo.gov/content/pkg/FR-2026-11-09/html/2026-22793.htm).
- **A bill, not yet law.** The Export Controls Modernization Act would tighten these rules.
  The Senate passed it on [the weekend of 19 and 20 December 2026](https://www.techtarget.com/news/senate-passes-sweeping-expansion-of-ai-chip-export-controls/886481/), and the House followed
  [on 21 December, by 331 votes to 0](https://abcnews.com/Politics/house-vote-senate-passed-chip-export-control-package/story?id=139093252).
  It has [been sent to the President](https://www.globalpolicywatch.com/2026/12/congress-passes-tighter-chip-export-controls-in-final-hours-of-119th-congress/).
  On 24 December he
  [said he would sign it](https://www.yahoo.com/news/politics/articles/trump-sign-sweeping-export-controls-173830485.html),
  though he had warned of [a trade war](https://stockanalysis.com/news/trump-chip-export-bill-trade-war-veto/).
  As of 26 December 2026, no report of a signature was found.
- **Tariff.** Since [15 January 2026](https://www.govinfo.gov/content/pkg/DCPD-202600026/html/DCPD-202600026.htm)
  the United States has charged
  [25% on imports of a defined group of chips](https://www.govinfo.gov/content/pkg/DCPD-202600026/html/DCPD-202600026.htm).
  Some uses are exempt, among them
  [data centres inside the country](https://www.govinfo.gov/content/pkg/DCPD-202600026/html/DCPD-202600026.htm).

### Public money

- **United States.** The Government Accountability Office, in a report of 6 August 2026,
  counts [about $31.7 billion awarded to 24 companies](https://files.gao.gov/reports/GAO-26-109121/index.html)
  by 15 July 2026.
  By April 2026, [$13.1 billion had been paid out](https://files.gao.gov/reports/GAO-26-109121/index.html).
  The programme's own list shows
  [$6.6 billion for TSMC in Arizona](https://www.nist.gov/chips/chips-program-office-awards?page=3) and
  [$4.745 billion for Samsung in Texas](https://www.nist.gov/chips/chips-program-office-awards?page=1).
  Intel's deal was changed in August 2025 so that the government received
  [9.9% of its shares](https://files.gao.gov/reports/GAO-26-109121/index.html).
- **Japan.** The trade ministry announced
  [another ¥631.5 billion for Rapidus](https://www.nationthailand.com/news/world/40064957)
  on 11 April 2026. That month reports of its total support ranged from
  [¥2.35 trillion](https://www.digitaltoday.co.kr/en/view/47821/japan-to-inject-about-6-trillion-won-into-rapidus-in-bid-to-revive-chip-industry)
  to [at most ¥2.454 trillion](https://www.nationthailand.com/news/world/40064957), by Jiji Press.
  In June 2026 Nikkei reported
  [¥2.9 trillion](https://www.nikkei.com/article/DGXZQOUA050WG0V00C26A6000000/), but that is the
  total planned by the end of financial year 2027.
- **European Union.** On 3 June 2026 the Commission published
  [a proposal for a second Chips Act](https://digital-strategy.ec.europa.eu/en/library/proposal-chips-act-20).
  It is not yet law. The European Parliament's record shows it
  [waiting for a committee decision](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2026/0139%28COD%29).

## Who joined, merged or left

These are changes from 24 December 2025 onwards that touch processors directly or nearly so.

**Joined.** Arm and Nvidia, described above, moved into new kinds of processor sales.

**Bought or sold.** GlobalFoundries puts the total price of the ARC business at
[$455 million, of which $440 million was cash](https://www.sec.gov/Archives/edgar/data/0001709048/000170904826000261/gfs-20260930_d2.htm).
Nvidia [completed a $5 billion investment in Intel](https://finance.yahoo.com/news/nvidia-makes-good-key-2025-222517139.html),
disclosed on 29 December 2025. AMD said that it had
[completed its purchase of Taalas](https://www.unite.ai/amd-closes-taalas-deal-to-add-model-specific-ai-inference-chips/),
a designer of AI chips, on 17 November 2026.

**Left or in trouble.** Andes Technology
[closed Condor Computing](https://www.jonpeddie.com/news/condor-flies-no-more/), Jon Peddie Research
reported on 13 August 2026. Condor had been set up to design
[data-centre RISC-V cores in the United States](https://www.jonpeddie.com/news/condor-flies-no-more/).
Andes says that it
[will carry on work on the designs itself](https://www.jonpeddie.com/news/condor-flies-no-more/).
The Slovak arm of Tachyum
[filed for bankruptcy in October 2026](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/),
say press reports citing court documents. By then the court [had not yet formally declared it bankrupt](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/).
Its Prodigy processor was
[never shown working in public](https://hwbusters.com/news/tachyum-bankruptcy-filing-leaves-the-never-shipped-prodigy-cpu-in-limbo/).

Guess: the two cases suggest that a new high-end processor is hard to bring to market even
while others, such as SiFive, raise money for the attempt. Two cases are weak evidence.

## What the market-share figures count

Except in the Arm row, these are estimates for the third quarter of 2026. Each row counts something different, so
rows should not be compared. For desktop, Arm-based and phone chips, no second independent estimate was found.

| What is counted | Share | Whose estimate |
| --- | --- | --- |
| x86 desktop processors, by units | Intel [70.1%](https://hwbusters.com/news/intel-takes-back-five-points-of-desktop-cpu-share-in-q3-as-amd-slips-below-30/) | Mercury Research, through the trade press |
| x86 server processors without connected-device chips, by units | AMD [35.5%](https://magica.com/news/intel-desktop-cpu-shipment-share-jumps-gaming-verdict-waits) | Mercury Research, through the trade press. Jon Peddie Research gives [34.1%](https://www.jonpeddie.com/news/third-quarter-client-cpu-shipments-declined-3-4-sequentially-and-6-5-year-over-year/) of server units, without defining them |
| PC processors, x86 and Arm together, in the second quarter; units or revenue not stated | Arm-based chips [15.3%](https://techradar.com/pro/cpu-shipments-fall-as-consumers-pay-the-cost-for-price-rises-but-amd-grows-its-share) | Mercury Research, through the press, which [repeated it](https://techstrongsemi.com/article/intel-regains-pc-cpu-market-share-as-amd-maintains-server-growth-in-third-quarter-2) for the third quarter |
| Phone SoCs, by units | MediaTek [28%](https://counterpointresearch.com/insights/global-smartphone-apsoc-market-share-quarterly), Qualcomm [23%](https://counterpointresearch.com/insights/global-smartphone-apsoc-market-share-quarterly), Apple [21%](https://counterpointresearch.com/insights/global-smartphone-apsoc-market-share-quarterly) | Counterpoint Research |
| Foundry work, by revenue | TSMC [74%](https://www.trendforce.com/presscenter/news/20261210-13349.html), Samsung [5.4%](https://www.trendforce.com/presscenter/news/20261210-13349.html), SMIC [5.1%](https://www.trendforce.com/presscenter/news/20261210-13349.html) | TrendForce. Counterpoint gives [75%, 6% and 5%](https://www.counterpointresearch.com/en/insights/global-semiconductor-foundry-market-share), basis not stated |

Four cautions follow. Definitions matter: IDC, which also counts packaging and test firms, mask
makers and makers of their own non-memory chips, forecast in March
[44% for TSMC in 2026](https://www.idc.com/?p=112329). Mercury itself calls its Arm figure less certain, because
[nobody collects the revenue of Arm-based chips centrally](https://techradar.com/pro/cpu-shipments-fall-as-consumers-pay-the-cost-for-price-rises-but-amd-grows-its-share).
The text of TrendForce's ranking
[does not mention Intel](https://www.trendforce.com/presscenter/news/20261210-13349.html), so it
cannot show how much Intel makes for itself. And a share of units is not a share of money.

Looked up 24 December 2026.
