<p align="center">
  <img src="https://raw.githubusercontent.com/stonebreak-labs/.github/main/assets/stonebreak-labs-logo.png" alt="Stonebreak Labs" width="144" />
</p>

<h1 align="center">Stonebreak Labs</h1>

<p align="center">
  <em>Handmade shouldn't take years, modern shouldn't be bloated, strict shouldn't be slow, and AI shouldn't be slop.<br/>A lab breaking the rules to see what's next.</em>
</p>

<p align="center">
  <code>stonebreak.dev</code> &nbsp;·&nbsp; <a href="mailto:hello@stonebreak.dev">hello@stonebreak.dev</a> &nbsp;·&nbsp; <a href="mailto:security@stonebreak.dev">security@stonebreak.dev</a>
</p>

<br/>

Most software camps are right about one thing and pretty stubborn about everything else. Every niche has habits worth stealing, yet they barely talk to each other.

**Stonebreak Labs** is an independent lab built around a simple experiment: what happens if you pull the best ideas from all of them instead of picking a side?

---

#### ◆ Handmade shouldn't take years (or stay bespoke)

The handmade crowd gets performance, hardware, and low-level craft right, but building everything solo from scratch usually means multi-year timelines and one-off codebases nobody else can reuse. I want to see how much of that raw control can live inside clean, reusable libraries and tools.

#### ◆ Modern UI shouldn't be bloated

People act like Electron, virtual DOMs, GC pauses, and 400 MB of idle RAM are just the unavoidable cost of CSS Grid, fine-grained reactivity, good typography, and real accessibility. I want to see how close native GPU rendering, explicit memory, and tiny binaries (both native and WebAssembly) can get to modern web ergonomics without dragging a browser engine along.

#### ◆ Scale shouldn't mean microservices

Modern hardware is ridiculously fast, yet the default move in backend engineering is still to chop a single-machine problem into dozens of garbage-collected services, container layers, serialization boundaries, and distributed-systems failure modes. Most teams are paying cluster-level complexity and latency for workloads a single tight binary on one box would chew through without breaking a sweat.

#### ◆ Strict shouldn't be slow (or stop at memory safety)

Waiting minutes for a borrow checker and 500 crates just to prove a pointer didn't dangle is missing the forest for the trees. Calling an app "safe" when it still leaks VRAM, drops frames, breaks protocols, or ships unreadable accessibility is a joke. Data-oriented layouts, sanitizers, fuzzing, and formal verification catch far deeper bugs without the compile-time bloat. Real strictness means the build refuses to pass until the *whole* stack is right, from the metal all the way to the pixels.

#### ◆ AI shouldn't be slop

Decades of heavy frameworks, runtimes, and abstraction layers existed to survive tight timelines, budgets, and human cognitive load. Right now one camp is using AI to pile even more slop on top of them, while the anti-AI crowd swears off the tool completely and misses what it actually makes possible. Paired with next-gen native tooling, AI flips that equation: it lets us collapse those outdated abstraction layers straight down to the raw machine and move software forward instead of burying it under more bloat.

---

### What's being built here

| Track | Focus | Status |
| :--- | :--- | :--- |
| **Desktop Compositor** | Pure-Vulkan, atomic DRM/KMS Linux desktop compositing & linear-light optical craft | `Incubating` |
| **Systems Tooling** | Hardware-aware multi-GPU, telemetry, and zero-bloat static desktop utilities | `Incubating` |
| **[Ignite UI](https://github.com/stonebreak-labs/ignite-ui)** | Zero-runtime pure-C11 reactive GPU UI for native desktops and WebAssembly ([live demo](https://ignite-ui.dev/)) | `v0.1.0` |

### Influences & Prior Art

- **Handmade & DOD** — [Handmade Network Manifesto](https://handmade.network/manifesto) · [Mike Acton — *Data-Oriented Design and C++*](https://www.youtube.com/watch?v=rX0ItVEVjHc)
- **Modern UI & Accessibility** — [SolidJS](https://www.solidjs.com/) (fine-grained reactivity without a virtual DOM) · [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [axe-core](https://github.com/dequelabs/axe-core) (proof accessibility can be automated, though it belongs in the build itself rather than a late-stage audit)
- **Scale & Rethinking the Cloud** — [Frank McSherry — *Scalability! But at what COST?*](https://www.usenix.org/conference/hotos15/workshop-program/presentation/mcsherry) · [Unison Cloud](https://www.unison.cloud/) & [*Distributed Datasets in Unison*](https://www.unison-lang.org/articles/distributed-datasets/)
- **Strictness & Formal Verification** — [How SQLite Is Tested](https://sqlite.org/testing.html) · [TigerBeetle's *TigerStyle*](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) · [Lean 4](https://lean-lang.org/) (formal verification entering real languages)
- **Collapsing Abstraction Layers** — [Bun 1.5](https://bun.sh/blog/bun-v1.5) (compiling JS ahead-of-time as an early sign of stack collapse)

<br/>

> I'm not pretending to have all of this figured out. I'm just done accepting the status quo during an important time of change. This lab is for channeling that change into faster, cleaner, more deliberate software that respects the hardware and the people using it, instead of just shipping more bloat faster.

<br/>

<p align="center">
  <em>Some projects are still private while they're still cooking and will open up as they're ready.</em>
</p>
