<p align="center">
  <img src="https://raw.githubusercontent.com/stonebreak-labs/.github/main/assets/stonebreak-labs-logo.png" alt="Stonebreak Labs" width="148" />
</p>

<h2 align="center">Stonebreak Labs</h2>

<p align="center">
  <em>Handmade shouldn't take years, modern shouldn't be bloated, strict shouldn't be slow, and AI shouldn't be slop.<br/>A lab breaking the rules to see what's next.</em>
</p>

---

Most software camps are right about one thing and pretty stubborn about everything else. Every niche has habits worth stealing, yet they barely talk to each other.

Stonebreak Labs is an independent lab built around a simple experiment: what happens if you pull the best ideas from all of them instead of picking a side?

- **Handmade shouldn't take years (or stay bespoke).** The handmade crowd gets performance, hardware, and low-level craft right, but building everything solo from scratch usually means multi-year timelines and one-off codebases nobody else can reuse. I want to see how much of that raw control can live inside clean, reusable libraries and tools.
- **Modern UI shouldn't be bloated.** People act like Electron, virtual DOMs, GC pauses, and 400 MB of idle RAM are just the unavoidable cost of CSS Grid, fine-grained reactivity, good typography, and real accessibility. I want to see how close native GPU rendering, explicit memory, and tiny binaries (both native and WebAssembly) can get to modern web ergonomics without dragging a browser engine along.
- **Scale shouldn't mean microservices.** Modern hardware is ridiculously fast, yet the default move in backend engineering is still to chop a single-machine problem into dozens of garbage-collected services, container layers, serialization boundaries, and distributed-systems failure modes. Most teams are paying cluster-level complexity and latency for workloads a single tight binary on one box would chew through without breaking a sweat.
- **Strict shouldn't be slow.** Borrow checkers, 500-crate dependency trees, and multi-minute builds get treated like "free" safety, and people overestimate how much they actually buy. Compile time and dependency sprawl are just another kind of bloat. Flat data-oriented layouts, generational handles, sanitizers (ASan/UBSan/LSan), fuzzing, unity builds, and fast automated test suites can get you serious determinism without paying that tax.
- **AI shouldn't be slop.** Vibe-coding ships brittle garbage, and anti-AI purists are walking away from a massive force multiplier. There's a middle ground: pairing agents with hard mechanical checks (zero-warning builds, layout and contrast auditors, fuzzers, and real interactive pixel-diff tests) so you keep the speed without lowering the bar.

### What's being built here

Right now: a pure-Vulkan Linux desktop compositor, hardware-aware desktop tools, and a tiny native UI framework built to run straight on the GPU (both desktop and WebAssembly).

I'm not pretending to have all of this figured out. I'm just done accepting the status quo during an important time of change. This lab is for channeling that change into faster, cleaner, more deliberate software that respects the hardware and the people using it, instead of just shipping more bloat faster.

*Projects are private while they're still cooking and will open up as they're ready.*
