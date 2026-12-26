# Microprocessor architecture, from idea to working chip

**In short:** a processor starts as a list of limits: which programs matter, how much
power and silicon they may use, and when the chip must sell. The team then chooses an
instruction set, tries out internal designs on models, writes the best one as code, and
tries to prove that code wrong, which can take more people than writing it. Software
tools turn it into a layout, and the first samples show what was missed. The order is
not strictly one way, because a late step can send the work back to an early one. Here 1
MB means 1,024 × 1,024 bytes.

## From a need to a specification

A specification turns "faster" into numbers. The usual starting point is a program's
running time, which has
[three factors: instruction count, clock cycles per instruction and the length of a cycle](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html).
Most of the first is settled by
[the choice of compiler and instruction set](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html),
which leaves the hardware team the other two. These are in tension, since a cycle can be
[only as short as the work packed into it allows](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html).
Pipelining, which works on several instructions at once,
[eases that conflict](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/pipelining.html).

AMD's first Zen core shows how a target is set. AMD's stated aim was
[40% more instructions in each clock cycle](https://ir.amd.com/news-events/press-releases/detail/709/amd-demonstrates-breakthrough-performance-of-next-generation-zen-processor-core)
than the generation before,
[Excavator](https://www.top500.org/news/optimism-abounds-at-amd-as-zen-flexes-its-performance-muscles/).
By the account of AMD's Mike Clark, power had usually come up late in the company's
projects, and Zen was to
[give it the same rank as speed](https://www.networkworld.com/article/954598/inside-amds-development-of-the-zen-cpu.html).
Work on the design had begun
[about four years before that account, published in August 2016](https://www.networkworld.com/article/954598/inside-amds-development-of-the-zen-cpu.html).
Guess: a team therefore has to aim at the programs and rivals of several years ahead,
not at those of the day it starts.

Area is the next limit, because it affects the price. A large die is more likely to
contain a flaw than a small one, so
[a smaller share of large dies work](https://arxiv.org/html/2503.15753v1).
["Area is money"](https://www.intel.com/content/www/us/en/newsroom/news/turning-power-into-intelligence-12th-gen-chips.html),
says Arik Gihon, who led power management for Intel's 12th-generation Core chips. He gives
this as one reason why that family mixes large and small cores: the die
[would have been too big if all the speed had come from large ones](https://www.intel.com/content/www/us/en/newsroom/news/turning-power-into-intelligence-12th-gen-chips.html).

The date matters as much. On the newest processes, a product generation can be
[lost to one respin](https://blogs.sw.siemens.com/verificationhorizons/2025/09/03/why-first-silicon-success-is-getting-harder-for-system-companies),
warns Harry Foster of Siemens, which sells verification tools. A respin means making the
chip again with
[at least some new masks](https://patents.google.com/patent/US10735004B1/en).

## The instruction set: what is fixed and what is free

The instruction set (ISA) is the contract with software.
[Many different chips can sit behind one such contract](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html),
as the RISC-V manual says of its own. It fixes
[the operations every chip must offer](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html)
and [the rules for memory](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html).
The internal design, or microarchitecture, is
[left open wherever it can be](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html).
A core may
[run its instructions in order or out of order](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html).
Guess: this split is why one program can run on both a small core and a large one, with
only its speed changing.

![A box marked software stands on a wide bar marked instruction set, with three chips of different widths below the bar.](../visuals/04-lesson-contract.svg)

*The number and the sizes of the chips are only an illustration. Source: [the RISC-V manual](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html).*

A team has three broad choices.

| Choice | What the team gets | What it gives up or takes on |
| --- | --- | --- |
| License a finished core | [A ready design, for example from Arm, with settings to choose](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors) | [The internal design stays as supplied](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors) |
| License the instruction set | [A core entirely of the team's own](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors) | [A larger engineering bill](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors), [tests set by Arm](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors) and [instructions that stay as Arm defines them](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/innovation-on-arm-cortex-processors) |
| Build on an open one | [A required base, with optional extensions](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html) and [code space reserved for private instructions](https://docs.riscv.org/reference/isa/v20250508/unpriv/extending.html) | Guess: the team must support its private instructions in software itself |

The first two rows follow Arm's own description from 2015. Analyst firm
Futurum describes Qualcomm as holding both kinds of Arm licence. Qualcomm's architecture licence
[lets it build Oryon, a core of its own](https://futurumgroup.com/insights/qualcomm-wins-liability-verdict-against-arm-with-royalty-suspension-ruling-to-follow/),
while Arm's ready-made designs
[come under separate agreements](https://futurumgroup.com/insights/qualcomm-wins-liability-verdict-against-arm-with-royalty-suspension-ruling-to-follow/).

Private instructions need not break everything else. In a passage about research
prototypes, the RISC-V manual expects that programs which keep to the standard part
[can still be built with the ordinary tools](https://docs.riscv.org/reference/isa/v20250508/unpriv/extending.html).
An open instruction set is also not the same as an open core. A commercial product may need
[better quality and easier checking than a free design offers](https://semiengineering.com/differentiation-and-architecture-licenses-in-risc%e2%80%91v),
warns Rupert Baines of Codasip, which sells RISC-V cores.

## Comparing ideas before hardware exists

Architects first test ideas on a simulator: a program that imitates the planned
machine and counts its clock cycles. The price is speed. In one set of tests, the gem5
simulator ran
[about 29,000 times slower than the real machine](https://ar5iv.labs.arxiv.org/html/2011.04567).
Guess: at that rate, one second of real work takes about eight hours, so architects have
to work from samples of a program.

Exactness is the other limit. Christopher Celio argued in his 2018 thesis at Berkeley
that improvements had become so small that
[software models may misjudge them](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).
His answer was
[to run the design code itself](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).
FireSim, an open tool, does this on programmable chips (FPGAs). Its makers give
[speeds of tens to hundreds of megahertz](https://docs.fires.im/en/latest/firesim-basics/).

A model needs programs to run. One set
comes from the Standard Performance Evaluation Corporation (SPEC). Its newest version
found, as of December 2026, is SPEC CPU 2026. It
[was released on 5 May 2026](https://ftp.spec.org/cpu2026/)
and holds
[52 benchmarks in four suites](https://ftp.spec.org/cpu2026/docs/overview.html).
[Memory and compiler shape a score too](https://ftp.spec.org/cpu2026/docs/overview.html),
so it does not rate the processor alone. SPEC also tells buyers that their own machines
and users
[will differ in some way from any standard test](https://ftp.spec.org/cpu2026/docs/overview.html).

## One instruction, from fetch to completion

In an out-of-order core, an instruction that is still waiting for data
[does not hold up later ones that have theirs](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
The Berkeley Out-of-Order Machine (BOOM), an
[open-source RISC-V core](https://boom-core.org/), documents each step in public. The
steps below describe BOOM, and other cores differ in detail.

1. **Predict and fetch.** The core must choose the next address before it knows where a
   branch will go. BOOM guesses twice,
   [the second time with a more complex predictor that needs longer](https://docs.boom-core.org/en/latest/sections/branch-prediction/index.html).
   Fetched instructions
   [then join a queue](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html).
2. **Decode.** Each instruction becomes
   [one or more internal operations](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html),
   called micro-operations.
3. **Rename.** Programs reuse a small set of register names, which creates conflicts
   where no data is passed. The core therefore
   [maps each name to one of its physical registers](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html),
   and
   [these false conflicts disappear](https://docs.boom-core.org/en/latest/sections/rename-stage.html).
4. **Dispatch and issue.** An operation that still lacks an input
   [stays in an issue queue](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html),
   and a later one
   [can overtake it](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
   If several are ready together, BOOM's age-ordered queue
   [goes by their order in the program](https://docs.boom-core.org/en/latest/sections/issue-units.html).
5. **Execute.** A result can
   [skip the register file](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html)
   and reach the next operation directly, over a bypass network. For a load or a store,
   this step
   [produces the memory address](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html).
6. **Commit.** Results become final in program order, a sequence that
   [the reorder buffer keeps](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html)
   for every unfinished instruction. Instructions leave from its oldest end, and
   [one with a fault or unfinished work cannot](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).

![Three columns of numbered instructions. The program order is 1, 2, 3, the running order is 1, 3, 2, and the order of commit is 1, 2, 3 again.](../visuals/04-lesson-overtake.svg)

Commit hides the shuffling, so a programmer
[can reason as if each instruction had waited its turn](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).
A fault makes BOOM
[throw away the contents of its pipeline](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html),
though not until
[every earlier instruction has committed](https://docs.boom-core.org/en/latest/sections/reorder-buffer.html).
After a wrong branch guess, BOOM needs
[one cycle to restore its register map](https://docs.boom-core.org/en/latest/sections/rename-stage.html),
because it saved a copy at the branch.

Size sets how much waiting can be hidden. AMD's Zen 5 has
[a reorder buffer of 448 entries](https://chipsandcheese.com/p/running-gaming-workloads-through).
In the three games he tested, analyst Chester Lam
[saw it run full on many occasions](https://chipsandcheese.com/p/running-gaming-workloads-through).
Often, though, the first thing to run short was
[the integer registers](https://chipsandcheese.com/p/running-gaming-workloads-through).
Writer Jason Patterson puts the gain over a similar in-order core at
[roughly 20 to 40%](https://www.lighterra.com/papers/modernmicroprocessors/), and names
[a harder design job](https://www.lighterra.com/papers/modernmicroprocessors/) as part of
the price.

## Keeping the core fed and correct

**Caches.** Fetching from main memory takes
[several hundred cycles, against about one for a register](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html).
Caches hide the gap because of
[locality](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html): programs
tend to come back to the same data, and to data stored beside it. The average access time
is
[the hit time plus the miss rate multiplied by the miss penalty](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/caches.html).
Guess: chips have several cache levels because no single one can keep all three terms
low, as a small cache is quick to answer and a large one misses less often. For AMD's
Zen 4, Patterson lists about
[4 cycles for the first level, 14 for the second and 49 for the third](https://www.lighterra.com/papers/modernmicroprocessors/).

**Address translation.** Programs use virtual addresses, and
[hardware converts them to physical ones](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/vm.html)
using a page table that
[the operating system prepares](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/vm.html).
Without help, a single load would need
[extra trips to memory just to read that table](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/vm.html).
Translations therefore have
[a cache of their own](https://www.cs.cornell.edu/courses/cs3410/2026sp/notes/vm.html),
the translation lookaside buffer (TLB). Ariane, a RISC-V chip described at the end of this
section, has two, with
[16 entries each](https://ar5iv.labs.arxiv.org/html/1904.05442). Even so, lookups in them took
[up to 27% of the energy of an instruction](https://ar5iv.labs.arxiv.org/html/1904.05442).

![Two frames. The upper one, a core, holds predict and fetch, decode, rename, issue queue and execute in a row, with the reorder buffer and the physical registers below; the lower one, the way to memory, holds address translation, three cache levels and main memory, with a longer wait towards the right.](../visuals/04-lesson-core.svg)

*A simplified map that follows BOOM; other cores differ in detail. Sizes are not to scale, and not every link is drawn. Sources: the links in this section.*

**Coherence.** When cores have private caches, two of them can hold the same line, so a
write must not leave an old copy in use. In a common scheme, the writing core announces
its intention and
[the others mark their copies invalid](https://archive.nptel.ac.in/content/storage2/courses/106104024/lecture17/17_4.htm).
The MESI protocol adds an "exclusive" state for a line that no other cache holds, so the
core
[need not announce a write to it](https://archive.nptel.ac.in/content/storage2/courses/106104024/lecture17/17_4.htm).

**Memory ordering.** Coherence looks at
[one location at a time, and consistency at the order between different ones](https://cs.rochester.edu/courses/258/spring2026/notes/02-coherence_etc.txt).
A
[memory consistency model](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html)
decides what a core is allowed to see when it reads. RISC-V's own
model is weak. Two hardware threads
([one core may run several](https://docs.riscv.org/reference/isa/v20260120/unpriv/intro.html))
[can disagree about the order in which one of them used memory](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html).
The thread that made the accesses notices nothing odd. This looseness is
[meant to buy speed and scale in hardware](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html).
Guess: software pays for it, because people who write locks and drivers must ask for order
where they need it, for example with
[a FENCE instruction](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html).

Order matters inside one core too. BOOM
[does not make a load wait before going to memory](https://docs.boom-core.org/en/latest/sections/load-store-unit.html).
Meanwhile it looks for
[an older store to the same address](https://docs.boom-core.org/en/latest/sections/load-store-unit.html).
If there is one, the load
[takes that store's data, or tries again later](https://docs.boom-core.org/en/latest/sections/load-store-unit.html).
Wrong values are possible all the same, when
[a load beats the store to memory](https://docs.boom-core.org/en/latest/sections/load-store-unit.html).
The store's commit
[brings the mistake to light](https://docs.boom-core.org/en/latest/sections/load-store-unit.html),
and BOOM then has to
[flush the pipeline](https://docs.boom-core.org/en/latest/sections/load-store-unit.html).

## Around the cores, on one die or several

Intel's Xeon 6 shows what surrounds the cores in one server processor. A network called
[a mesh](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory) joins them. The
third-level cache has no single home:
[each core's stop on the mesh holds a slice](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory),
next to a filter that tracks copies.

The team then decides where to cut. In the largest Xeon 6 models there are
[three compute dies and two I/O dies](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory).
The compute dies, made on the process Intel calls Intel 3, carry
[the cores and the memory controllers](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory),
along with third-level cache:
[160 MB on each die](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory) in the
96-core model that Chips and Cheese tested. Three questions help to place the
cut.

- **What gains from a new process?** AMD's Sam Naffziger said in 2023 that analogue
  circuits
  [had stopped shrinking and cache memory was getting hard to shrink, while logic still could be](https://spectrum.ieee.org/chiplet).
  AMD moved the analogue parts
  [to a central I/O die](https://spectrum.ieee.org/chiplet).
- **What can bear the delay?** Chips and Cheese measured
  [about 24 ns more](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory) on
  Xeon 6 when the data lay in the third-level cache of the next die. The circuits that carry
  signals between dies also
  [take up silicon](https://arxiv.org/html/2203.12268v4).
- **What can be bought or reused?** The UCIe specification for links between dies
  [lets a team keep software written for PCI Express or CXL](https://www.synopsys.com/designware-ip/technical-bulletin/ucie-multi-die-socs.html),
  because it carries both, says Synopsys, which sells circuits for such links.

## Writing the design, and trying to break it

The chosen design is written as register-transfer level (RTL) code. It describes the chip
as
[a set of transfers: what each register will hold next, and the logic that works it out from other registers](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html).
BOOM is written in
[Chisel](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html), in which
one description can generate many versions of a core.

![Two registers marked now feed a block of logic, which feeds one register marked next.](../visuals/04-lesson-rtl.svg)

*The number of registers is only an example. Source: [Dartmouth, on RTL](https://ewhansen.host.dartmouth.edu/engs31book/section-datapath-RTL.html).*

Checking the RTL can take more people than writing it. A survey by Siemens and Wilson
Research Group found in 2022 that some processor projects have
[five verification engineers for each designer](https://blogs.sw.siemens.com/verificationhorizons/2022/12/12/part-8-the-2022-wilson-research-group-functional-verification-study/).
Three methods share the work.

| Method | Strength | Weakness |
| --- | --- | --- |
| Simulation, which runs the RTL as a program | [Can run a whole processor design](https://arxiv.org/html/2508.02236) | [Cannot try every case](https://www.mdpi.com/2079-9292/7/6/81) |
| Formal proof, which uses mathematics in place of test cases | [Leaves no case out, within what it is asked to prove](https://www.mdpi.com/2079-9292/7/6/81) | [Large designs can have too many states to handle](https://www.mdpi.com/2079-9292/7/6/81) |
| Emulation, which runs the RTL on special hardware | [Over 7,000 times the speed of simulation](https://arxiv.org/html/2407.20537) in Zero ASIC's 2024 tests on FPGAs; can [run an operating system](https://arxiv.org/html/2604.15073v1) | [Slow to set up: perhaps hours or days for a big chip](https://arxiv.org/html/2604.15073v1) |

**Formal proof in use.** Intel
[relied chiefly on proof](https://archive.cps-vo.org/node/1371) to check the execution
cluster of its Core i7, its engineers report. Arm's
engineers turned
[the official instruction-set text into code](https://alastairreid.github.io/papers/CAV_16)
and compared processors with it. They report that this
[goes where simulation struggles](https://alastairreid.github.io/papers/CAV_16): it turned
up bugs in all
[eight Arm processors tried](https://alastairreid.github.io/papers/CAV_16).
The method has gaps. One of its authors, Alastair Reid, lists
[the memory system](https://alastairreid.github.io/isa-formal-limitations),
[instruction fetch](https://alastairreid.github.io/isa-formal-limitations) and
[most floating-point results](https://alastairreid.github.io/isa-formal-limitations).
A clean result is no proof either, because a bug may lie
[beyond the fixed number of cycles that the usual run explores](https://alastairreid.github.io/finding-bugs).

**When is it enough?** Never entirely. Sean Safarpour of Synopsys calls complete
verification
["a myth"](https://semiengineering.com/when-is-verification-done-2). Teams set a bar
instead. For Pete Hardee of Cadence it is
[a coverage target that has been met, with no check still failing](https://semiengineering.com/when-is-verification-done-2).
Coverage comes in two kinds. Code coverage is
[worked out from the code, while functional coverage counts cases that engineers have written down](https://opentitan.org/book/doc/contributing/dv/methodology/index.html).
OpenTitan,
[an open-source project for secure chips](https://opentitan.org/book/doc/introduction.html),
publishes its bar. The final verification stage asks for
[100% code coverage](https://opentitan.org/book/doc/project_governance/checklist/index.html)
and
[100% functional coverage](https://opentitan.org/book/doc/project_governance/checklist/index.html),
[apart from agreed exceptions](https://opentitan.org/book/doc/project_governance/development_stages.html),
and for
[at least a week without a failure in the nightly tests](https://opentitan.org/book/doc/project_governance/checklist/index.html).

Coverage cannot reveal a wrong intention. The Pentium's 1994 division bug began, by Ken
Shirriff's analysis, with
[a slip in the mathematics](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html)
that left entries out of a lookup table. Intel
[blamed a faulty script](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html).
The chip could even test its own table, but not see this fault, because
[the mistake lay in what the table was meant to hold](https://www.righto.com/2024/12/this-die-photo-of-pentium-shows.html).

## From code to a layout that meets timing

Layout is a chain of steps, each run by software.

1. **Synthesis** picks logic cells that together do what the RTL says. The result is
   [the netlist](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html).
   The tools work to
   [limits that the designers set](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html),
   such as
   [the clock period](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html).
2. **Floorplanning** sets
   [the chip's area, its outside connections and its power wiring](https://openroad.readthedocs.io/en/latest/main/README.html).
3. **Placement** finds [a spot for every cell](https://openroad.readthedocs.io/en/latest/main/README.html).
   The software can be told
   [to favour timing, or to leave room for the wires](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html).
4. **Clock tree synthesis**
   [evens out the clock's arrival](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html) by
   adding buffers on its way to the registers.
5. **Routing** [draws the wires](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html) in the metal layers, after
   [a rough plan of where each connection should run](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html).
6. **Sign-off** is
   [the last check before manufacture](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html).

Static timing analysis
[looks for paths that break the limits](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html).
Data that arrives
[too late breaks the setup limit, and data that changes too early breaks the hold limit](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html).
The remedies are small ones, such as
[a cell of another size or an added buffer](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html).
Guess: a setup failure in finished silicon can be escaped with a slower clock, but a hold
failure cannot, because it does not depend on the length of the cycle.

When such repairs are not enough, the internal design has to change, as it did for BOOM's
second version. Its team worked from
[trial layouts](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html), and
names the register file as
[the chief brake on the clock](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
Measured in standard inverter delays, the cycle after layout fell from
[65 to 50](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html). The bill
was
[up to 20% fewer instructions per clock](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).
The same report shows how far an early estimate can be from the layout: after synthesis
alone, the new design looked like
[37 delays](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-157.html).

Sign-off asks several separate questions. Within the chip's stated limits, would
[heat or a low supply](https://openlane2.readthedocs.io/en/latest/usage/timing_corners.html) make any
path late? Does any shape
[break a rule of the foundry](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html)? Is the
drawing
[still the circuit in the netlist](https://openlane2.readthedocs.io/en/latest/getting_started/newcomers/index.html)? Is
[too much voltage lost on the way to the cells](https://openlane2.readthedocs.io/en/latest/reference/step_config_vars.html)?

## Clock, power, reset and test access

**Clock.** The buffers of the clock tree are there to limit
[skew](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html), the gap
between the clock's arrival at one register and at another. When a hold limit is broken,
[skew is usually to blame](https://openlane2.readthedocs.io/en/latest/usage/timing_closure/index.html).

**Power delivery.** The cells are fed by
[crossing straps on the upper metal layers](https://openlane2.readthedocs.io/en/latest/usage/pdn.html).
Circuits
[slow down](https://openlane2.readthedocs.io/en/latest/usage/timing_corners.html)
when this network's wires
[take a share of their voltage](https://openroad-flow-scripts.readthedocs.io/en/latest/tutorials/FlowTutorial.html).
Capacitors beside the transistors help, as
[small reserves of energy](https://ansys.synopsys.com/blog/minimizing-ir-drop-in-integrated-circuit-design).
Against a brief dip, or droop, one defence is a margin. AMD engineers put it at
[10 to 15% above the ideal voltage](https://search.isc.ac/inventory/49/262082.htm),
which wastes power. AMD's Steamroller core, described in 2014,
cut that margin by
[stretching its clock](https://www.realworldtech.com/steamroller-clocking/), having sensed
the droop
[within one to three cycles](https://www.realworldtech.com/steamroller-clocking/). Real World
Tech reports
[up to 9% less voltage](https://www.realworldtech.com/steamroller-clocking/) at 4 GHz.

**Reset.** Someone can press a reset button at any moment, so the signal
[pays no regard to the clock](https://patents.google.com/patent/US11681324). If it changes
at a bad time,
[one block may start while another is still held](https://patents.google.com/patent/US11681324).
One remedy is a short chain of registers that
[passes the release on only at a clock edge](https://patents.google.com/patent/US11681324).

**Test access.** To test the chip,
[a pattern is fed in and the answer read out](https://semiengineering.com/knowledge_centers/test/scan-test-2/)
through scan chains. These are made of ordinary registers that, in test mode,
[pass data from one to the next](https://semiengineering.com/knowledge_centers/test/scan-test-2/).
The extra circuitry typically adds
[1 to 5% to the gate count](https://semiengineering.com/knowledge_centers/test/scan-test-2/).
A test port called JTAG is
[one way to reach the debug unit](https://docs.riscv.org/reference/debug/v1.0/dtm.html), as
the RISC-V debug specification shows.

## Tape-out, first silicon and errata

Tape-out is the hand-over of the finished design files, from which
[the foundry makes its masks](https://newsletter.semianalysis.com/p/the-eda-primer-from-rtl-to-silicon).
Intel said in August 2024 that two processors on its 18A process
[could already start an operating system](https://intel.com/content/www/us/en/newsroom/news/intel-foundry-achieves-major-milestones.html),
[within six months of tape-out](https://intel.com/content/www/us/en/newsroom/news/intel-foundry-achieves-major-milestones.html).

Bring-up is the work of getting those samples to run. Debugging them is hard, because
[little of the inside can be watched](https://ar5iv.labs.arxiv.org/html/1907.12901). One aid
is a trace buffer, an on-chip memory whose record of events
[is read out after the run](https://ar5iv.labs.arxiv.org/html/1907.12901). It
[holds only so much](https://ar5iv.labs.arxiv.org/html/1907.12901), so engineers need to
pick
[the events that explain most](https://ar5iv.labs.arxiv.org/html/1907.12901). Before new
masks are ordered, a focused ion beam can rewire a sample to
[show whether a fix works](https://patents.google.com/patent/US10735004B1/en).

In the 2026 Siemens and Wilson survey,
[a second attempt or more](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/)
was the normal case. Reported success with first silicon
[fell from 14.4% of custom-chip projects in 2024 to 5%](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).
Faulty logic
[is behind many of the repeats](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).
These figures cover custom chips in general, not processors alone. Siemens sells
verification tools, and its own Harry Foster says that the first-silicon figure
[should not be taken at face value](https://blogs.sw.siemens.com/verificationhorizons/2026/09/08/the-2026-functional-verification-study/).

A revised version is called a stepping. At Intel, a new stepping code does not always mean
[a repaired or dropped feature](https://www.intel.com/content/www/us/en/support/articles/000057218/processors.html).
It can also mark
[a better way of making the chip](https://www.intel.com/content/www/us/en/support/articles/000057218/processors.html).
Some repairs leave the transistors as they are and
[change the wiring alone](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/).
Guess: that is cheaper than a full revision, because the masks for the transistor layers
can be used again.

Faults that remain are published as errata. The Linux documentation sorts those in Arm's
own processors into three classes, which come down to two questions. Would anyone
[meet the fault in ordinary use](https://docs.kernel.org/arch/arm64/silicon-errata.html)?
If so, is there
[a usable way round it](https://docs.kernel.org/arch/arm64/silicon-errata.html) or
[none](https://docs.kernel.org/arch/arm64/silicon-errata.html)? Software can sometimes be
the way round, by
[never issuing the instructions in the order that fails](https://docs.kernel.org/arch/arm64/silicon-errata.html).
A fault can also be left in place.
[The BIOS may be able to soften](https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processor-specification-update/errata-details/)
one Hyper-Threading fault, but Intel's list for its 13th-generation Core chips, in the
version of November 2026, marks it
["No Fix"](https://edc.intel.com/content/www/us/en/design/products/platforms/details/raptor-lake-s/13th-generation-core-processor-specification-update/summary-tables-of-changes/):
no repair is planned.

A remedy can cost speed. AMD's quad-core Barcelona chips carried a TLB fault,
[erratum 298, in their B2 stepping](https://www.pcgameshardware.de/CPU-CPU-154106/News/AMD-TLB-Fehler-Auch-bekannt-als-The-Layoff-Bug-1451316/).
In one set of tests on the related Phenom, the firmware remedy cost
[2 to 11.7%](https://www.legitreviews.com/amd-phenom-tlb-patch-benchmarked-and-explained_618/2).
Replacing chips costs money instead. For the Pentium's division bug, Intel took
[a charge of $475 million](https://www.intc.com/filings-reports/all-sec-filings/content/0000050863-95-000004/EX-13.txt)
in 1994, for replacements and for stock that lost its value.

## Time, people and money

No audited figure for a leading design was found, only estimates that disagree widely. At
5 nm they come from two research firms, International Business Strategies (IBS) and Gartner,
as reported by Semiconductor Engineering. IBS's three figures all fall inside Gartner's
range. For 2 nm, IBS's is the only one found.

| Who estimates | Figure | What it covers |
| --- | --- | --- |
| IBS, 5 nm | [$542.2 million in 2018](https://semiengineering.com/what-will-that-chip-cost), [$436.3 million in 2020](https://semiengineering.com/5-3nm-war), [$416 million in 2022](https://semiengineering.com/transistors-reach-tipping-point-at-3nm/) | Not stated in the text of these reports. The 2020 figure is for [a year after production starts](https://semiengineering.com/5-3nm-war) |
| IBS, 2 nm, quoted in Arm's 2023 share prospectus | [$725 million](https://www.sec.gov/Archives/edgar/data/1973239/000119312523228059/d393891df1a.htm) | [Software, verification and IP qualification are 71%](https://www.sec.gov/Archives/edgar/data/1973239/000119312523228059/d393891df1a.htm) |
| Gartner, 2019 | [$210 to 680 million at 5 nm](https://semiengineering.com/5nm-vs-3nm/); [$120 to 420 million at 7 nm](https://semiengineering.com/5nm-vs-3nm/) | For chips in general, [about two-thirds hardware design, then software, masks and yield work](https://semiengineering.com/5nm-vs-3nm/) |
| Dylan Patel, SemiAnalysis, 2022 | [$50 to 75 million at 7 nm](https://newsletter.semianalysis.com/p/the-dark-side-of-the-semiconductor) | [Software, design and tape-out](https://newsletter.semianalysis.com/p/the-dark-side-of-the-semiconductor), at start-ups his firm worked with |
| Team led from the University of Washington, 2023 | [About $35 million at 7 nm](https://ar5iv.labs.arxiv.org/html/2307.02666) | A model for one AI chip: [masks, tools, licences, packaging, server design and labour](https://ar5iv.labs.arxiv.org/html/2307.02666); software is not listed |

One reason for the spread is the chip itself: Gartner's Samuel Wang says that cost
[depends heavily on complexity](https://semiengineering.com/5nm-vs-3nm/). Another is timing,
because it also
[falls as the years pass](https://semiengineering.com/5nm-vs-3nm/). Brian Bailey of
Semiconductor Engineering adds that the early figures
[were extrapolated, not measured](https://semiengineering.com/what-will-that-chip-cost).

People and time vary as much. Marc Swinnen of Ansys puts a new Apple chip at
[hundreds of designers for 18 months](https://semiengineering.com/what-will-that-chip-cost).
BOOM's test chip was taped out by
[two graduate students](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html),
who
[started from open tools and designs](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2018/EECS-2018-151.html).
Plans also slip. In the 2026 survey, only about
[one project in four was keeping to its first schedule](https://blogs.sw.siemens.com/verificationhorizons/2026/10/28/are-we-looking-beyond-the-numbers-in-the-2026-functional-verification-study/),
counting custom chips and FPGA designs together.

## One open processor, start to finish

Ariane, from ETH Zurich, is a useful case because
[anyone can read the whole design, down to its RTL](https://ar5iv.labs.arxiv.org/html/1904.05442).
Unlike BOOM, it
[starts one instruction at a time, in order](https://ar5iv.labs.arxiv.org/html/1904.05442).

- **Need.** It had to be able to
  [run Linux](https://ar5iv.labs.arxiv.org/html/1904.05442). Much of an operating system's
  work
  [cannot be split into parallel parts](https://ar5iv.labs.arxiv.org/html/1904.05442), so
  the authors put weight on clock speed.
- **Internal design.** The pipeline has
  [six stages](https://ar5iv.labs.arxiv.org/html/1904.05442), a number the authors reached
  by working from synthesis results. A register
  [catches the instruction cache's output](https://ar5iv.labs.arxiv.org/html/1904.05442), so
  that
  [the slow read](https://ar5iv.labs.arxiv.org/html/1904.05442) does not eat into the time
  for the next step.
- **Checking.** An FPGA version
  [comes ready to load](https://ar5iv.labs.arxiv.org/html/1904.05442), beside support for
  simulating the RTL.
- **Layout and tape-out.** Commercial tools did the
  [synthesis](https://ar5iv.labs.arxiv.org/html/1904.05442) and
  [layout](https://ar5iv.labs.arxiv.org/html/1904.05442). The chip was made on
  [GlobalFoundries' 22 nm process](https://ar5iv.labs.arxiv.org/html/1904.05442).
- **Silicon.** The chip ran from
  [220 MHz at 0.5 V to 1.7 GHz at 1.15 V](https://ar5iv.labs.arxiv.org/html/1904.05442).
  At lower voltages
  [its caches failed](https://ar5iv.labs.arxiv.org/html/1904.05442). For power alone, the
  paper also compares estimates from the layout with the silicon. They agree
  [to within 10%, but the authors had calibrated the estimates to the measurements](https://ar5iv.labs.arxiv.org/html/1904.05442).

The most telling result is about energy. In simple arithmetic instructions, the
calculation itself used
[less than 1% of the energy](https://ar5iv.labs.arxiv.org/html/1904.05442).
Guess: the rest is mostly the machinery described in this section, which fetches,
translates, stores and keeps order. Raising the clock alone, the authors conclude,
[gains less than adding instructions](https://ar5iv.labs.arxiv.org/html/1904.05442).

Looked up 23 and 24 December 2026.
