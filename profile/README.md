<p align="center">
  <img src="https://raw.githubusercontent.com/stonebreak-labs/.github/main/assets/stonebreak-labs-banner.png" alt="Stonebreak Labs" width="540" />
</p>

<h1 align="center">Stonebreak Labs</h1>

<p align="center">
  <a href="https://stonebreak.dev">stonebreak.dev</a> &nbsp;·&nbsp; <a href="mailto:hello@stonebreak.dev">hello@stonebreak.dev</a> &nbsp;·&nbsp; <a href="mailto:security@stonebreak.dev">security@stonebreak.dev</a>
</p>

<br/>

I started Stonebreak Labs because I got tired of every corner of software acting like you can only have one good thing at a time.

I want the performance and hardware respect of the handmade crowd without spending 5 years building one-off code nobody else can use. I want the clean abstractions, layout, and accessibility of modern web dev without shipping Electron, a garbage collector, and 400 MB of idle RAM. I think modern backend architecture overcomplicates everything with microservices and distributed systems for workloads a single machine could run easily.

I also think people massively overestimate what stuff like Rust's borrow checker and huge dependency trees actually buy you — compile times and ceremony are just another kind of bloat, and they aren't free. Strictness shouldn't stop at "memory safety" anyway. If an app is memory-safe and still drops frames, leaks VRAM, or ships broken accessibility, you're missing the forest for the trees. Between data-oriented design, sanitizers, fuzzing, and formal verification, we can check way more than pointers, and do it in the build instead of bolted on later in an audit.

Most of the heavy abstraction layers we live with today only existed because of budgets, timelines, and human cognitive load. With AI agents and proper native verification tools, a lot of those layers feel pretty outdated. A ton of people are using AI to churn out more slop on top of bloated stacks, and the anti-AI crowd is so busy dunking on that slop that they're completely writing off the one thing that actually lets a small team collapse all that bloat back down to the raw machine.

I'm not pretending to have all of this figured out, I'm just done accepting the status quo during a pretty wild moment of change in software. This is where I build stuff to see how far it actually goes.

---

### Projects

- **[Ignite UI](https://github.com/stonebreak-labs/ignite-ui)** *(experimental · [ignite-ui.dev](https://ignite-ui.dev))* — Pure C11 GPU UI framework targeting native desktops and WebAssembly.
- **[stonebreak.dev](https://github.com/stonebreak-labs/stonebreak.dev)** *([live](https://stonebreak.dev))* — Our homepage, built in pure C11 on Ignite UI with a real-time 3D SDF raymarcher.
- **Ogreland** *(private / incubating)* — Pure-Vulkan, atomic DRM/KMS Linux Wayland compositor and desktop tools.

### Stuff that inspired this

- [Handmade Network Manifesto](https://handmade.network/manifesto) & [Mike Acton — Data-Oriented Design](https://www.youtube.com/watch?v=rX0ItVEVjHc)
- [SolidJS](https://www.solidjs.com/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), and [axe-core](https://github.com/dequelabs/axe-core) (accessibility should live in the build, not a late-stage audit)
- [Frank McSherry — Scalability! But at what COST?](https://www.usenix.org/conference/hotos15/workshop-program/presentation/mcsherry) & [Unison Cloud](https://www.unison.cloud/) / [Distributed Datasets](https://www.unison-lang.org/articles/distributed-datasets/)
- [How SQLite Is Tested](https://sqlite.org/testing.html), [TigerStyle](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md), and [Lean 4](https://lean-lang.org/)
- [Bun 1.5](https://bun.sh/blog/bun-v1.5) (compiling JS AOT as a good example of collapsing the stack)
