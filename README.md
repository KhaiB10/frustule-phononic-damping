# Frustule Phononic Damping

A defensive publication of a composite-material concept I had originally drafted as a provisional patent: **intact diatom frustules** — the natural silica shells of microscopic algae — embedded in a polymer matrix as a structural vibration-damping composite, where the frustule's periodic pore architecture acts as a phononic metamaterial.

I am not a materials scientist. I am a 23-year-old machinist from Wichita who has been pulling on a diatom thread for a while. Everything here is a hypothesis, not a measurement. I am putting it in the open so people who actually run DMA rigs and ASTM E756 tests can pick at it.

## Plain English — what is this, really?

Take a sound or a vibration. Pretend it is a wave moving through a wall. If the wall is uniform, the wave goes through pretty cleanly. If the wall has lots of evenly-spaced little holes, the wave hits the holes, bounces off them, interferes with itself, and gets attenuated. In some frequency ranges it gets killed almost completely. Physicists call those ranges **band gaps**.

People build artificial materials with little drilled holes or stacked layers to do this. They call them **phononic crystals** or **phononic metamaterials**. They work, but making them at the nanometer scale and at the size of an actual engineering panel is hard and expensive.

Diatoms are microscopic algae that build little glass houses. Those houses (called **frustules**) have *naturally* arranged, species-specific arrays of holes at the right size to produce phononic band gaps. They grow in seawater. There are over 100,000 species. Some have hundreds of nanometers between holes, some have tens, some have both at different layers in the same shell.

The idea here is straightforward:

> If you put **intact** frustules (not crushed up into diatomaceous earth dust) into a polymer at the right loading, the natural pore architecture should behave as a phononic metamaterial and damp vibration across wide frequency bands — cheaply, biologically, and at structural-panel scale.

The crushed-vs-intact distinction is the whole point. Crushed frustule (which industry calls diatomaceous earth) is already used as a cheap filler. Intact frustule with its geometry preserved is a different beast: the geometry is the function.

## What this is **not**

- This is **not** a tested composite. I have not made one. Nobody has measured a loss factor on this.
- This is **not** novel in the sense that "nobody has ever put diatoms in a composite." Patel et al. (2015) is one example of diatomaceous-earth composites. What I have not been able to find is a composite that specifically claims the **intact frustule geometry functions as the active phononic element**, as opposed to treating the silica as an inert filler.
- This is **not** a patent claim. I am publishing this publicly so it becomes prior art and stays in the open.

## Why I think this is worth publishing

There is one specific experimental test that could falsify or support the core claim cheaply: a **DMA (dynamic mechanical analysis)** sweep comparing a neat epoxy specimen vs. an intact-frustule-loaded epoxy specimen at 15–40% volume fraction. A university with an existing DMA rig could run this for a few hundred dollars in consumables. If the loss factor is meaningfully better than the neat polymer in any frequency band between 100 Hz and 100 kHz, the hypothesis has legs. If it is the same, it does not.

That is a real, cheap, falsifiable experiment. I cannot do it. Maybe someone reading this can.

## What is in this repo

```
frustule-phononic-damping/
├── README.md                       <- this file
├── LICENSE                         <- Apache 2.0
└── docs/
    ├── DEFENSIVE_PUBLICATION.md    <- the full provisional-style writeup
    └── PLAIN_ENGLISH.md            <- a longer "explain it like I'm 12" version
```

## What I am asking for

I am posting this because I would rather see somebody build a real version than own a paper version. If you are a materials researcher, a DMA-rig owner, a composites engineer, a damping-material company, or anyone who works in this space:

- Tell me what is wrong with the physics intuition.
- Point me at prior art I missed, especially anything where intact frustule geometry is the claimed phononic element rather than the silica being treated as inert filler.
- If you have a DMA rig, run the cheap test. I will help you write up whatever you find.
- If you work at a damping-materials company (3M, LORD, Sorbothane) or a wind-turbine, EV, or aerospace company that cares about damping, tell me where the actual pain points are. The composite is interesting in proportion to the damping problems it can plausibly help with.

Open an issue. Be blunt. I would rather hear "this is wrong because X" than nothing.

## License

Apache License 2.0. Use it, fork it, build on it, ship it. If something here ends up in a real product, all I ask is a mention somewhere in the credits and that the chain of open-source attribution stays intact.

— Khai Bustos, Wichita, Kansas
