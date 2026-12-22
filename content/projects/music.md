---
title: "MUSIC"
description: "Analysis for the MUSIC active-target ionization chamber at Argonne — pulse-height correction, event building, beam calibration, and absolute cross sections against TALYS."
summary: "Monorepo for the active-target ionization chamber at Argonne: one shared analysis tree, compiled separately against each experiment's configuration."
weight: 20
status: "Active"
role: "Author"
license: "MIT"
stack: ["C++", "ROOT", "CUDA", "TALYS", "Nix", "Python"]
repo: "https://github.com/ewtodd/MUSIC"
lastmod: 2026-12-12
docs: "https://docs.ethanwtodd.com/music/"
docsKind: "API reference"
---
<!---->
Analysis code for data from the Multi-Sampling Ionization Chamber at the ATLAS
accelerator facility, Argonne National Laboratory.
MUSIC is an active target:
the gas it is filled with is both the target and the detector, so as the beam
slows along the anode strips a single run records an excitation function, one
point per strip, rather than one point of it.
<!---->
I use it to measure the <sup>37</sup>Cl(α, n)<sup>40</sup>K cross section.
<!---->
## A monorepo, not a fork per experiment
<!---->
Every experiment that runs on MUSIC wants the same event building and a
different set of constants.
Forking the analysis per experiment is how that
usually goes, and it is how the two copies then drift apart.
<!---->
Instead there is one shared tooling tree, compiled separately against each
experiment's configuration.
Each dataset — `37Cl`, `87Rb`, and the `36Ar` proposal — lives under
`analysis/<dataset>/` and supplies only its own `Constants.cpp`, its
simulation control TOMLs, and the stopping and TALYS tables its results were
computed from. Run epochs let one dataset span acquisitions on different
DAQs, CoMPASS and SOLARIS, each with its own electronics settings.
A fix to event building is a fix everywhere, immediately.
<!---->
{{< terminal title="e-work@e-workstation — music" >}}
$ nix build
# builds music-tooling-37Cl, the default package; .#87Rb and .#36Ar for the others
$ nix develop .#37Cl
$ ./result/bin/pipeline
 MUSIC tooling | dataset=37Cl | git=3c916ec
Fused pipeline finished. Output logged to …/analysis/37Cl/pipeline_fused.log
$ ./result/bin/cross-section
<!---->
{{< /terminal >}}
<!---->
## What the analysis can do
**Offline correction for mismatched trapezoidal filter settings.** The preamps MUSIC uses can be less than reliable, so they are often swapped during experiments.
This can lead to pole zero settings that do not match preamp decay times, which leads to measured pulse heights being systematically wrong.
This analysis uses the known trapezoidal filter properties as well as unique properties of beam signatures in MUSIC to correct for this!
<!---->
**Offline time synchronisation.** Historic MUSIC experiments had four
digitizers free-running, so there is no hardware trigger tying them together.
The beam can play this role: its irregular gaps, stretches of more than about
150 µs with no beam hit, show up on every board, and scanning for the shift
that best lines one board's gaps up with the reference board's recovers the
offsets after the fact, first to a millisecond and then to half a microsecond.
<!---->
**GPU timestamp sorting.** Once four boards' hits are merged they have to be
back in time order before events can be built. Each subfile's sort ships only
the 64-bit timestamps and a 32-bit index to the GPU for a Thrust radix sort,
and applies the permutation on the host. The library is `dlopen`ed at runtime,
so the same binary still runs on a machine without a GPU, falling back to
`std::sort`.
<!---->
**Event building and calibration.** Events are seeded on the Frisch grid and
built in a coincidence window of a few microseconds. Each strip's two ends are
calibrated on the beam peak and the long/short charge-sharing ridge, then the
strip is aligned on two peaks, the beam at 1 and two-particle pile-up at 2,
which separates gain from offset. The beam is gated on a fitted 2-D spot, and
an ordered set of cuts tags reactions apart from the beam that produced them,
with the selection drawn as a block diagram straight from the configuration.
<!---->
**Cross-section extraction.** Absolute cross sections per reaction strip, from
the tagged counts against the beam that reached the same strip under the same
cuts. Strip energies come from the simulated unreacted beam rather than a
dE/dx table, net of the gas ahead of the first strip. Errors are
Feldman–Cousins, with the gas pressure and a joint variation of every cut
threshold as systematics.
<!---->
**Comparison with Hauser–Feshbach.** A `talys-xs` binary runs TALYS over the
strips' energies for each configured optical model, and the figures overlay
the curves. Where an exit cannot be separated in the detector, (α, p) under
(α, n) for <sup>37</sup>Cl, its TALYS share is subtracted from the count, with
a grid of nucleon potentials as the systematic. A dataset with nothing measured
yet, like the <sup>36</sup>Ar(α, p) proposal, gets the same figures as a
prediction: the curves, the point each strip would give, and the expected
reactions for a given beam.
<!---->
## Built on
<!---->
The flake pins ROOT with CUDA, a C++ toolchain,
[Analysis-Utilities]({{< relref "analysis-utilities" >}}) as a library input,
and TALYS from its own flake, whose store path is compiled into the tooling.
Nixpkgs follows Analysis-Utilities' pin rather than the reverse, so the two
projects are always compiled against each other at a known revision and the
CUDA build of ROOT comes from the binary cache instead of being rebuilt.
The documentation build fails on any Doxygen warning, which is what keeps the
published reference honest.
