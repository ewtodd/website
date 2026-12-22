---
title: "Analysis-Utilities"
description: "C++/ROOT toolkit for nuclear measurement data — binary readers, waveform processing, and GPU-accelerated photopeak fitting, single-spectrum or simultaneous."
summary: "The C++/ROOT library the rest of the analysis is written against: digitizer readers, waveform processing, and photopeak fits that can run on the GPU."
weight: 10
status: "Active"
role: "Author"
license: "MIT"
stack: ["C++", "ROOT", "RooFit", "CUDA", "Python", "Nix", "CMake"]
repo: "https://github.com/ewtodd/Analysis-Utilities"
lastmod: 2026-11-27
docs: "https://docs.ethanwtodd.com/analysis-utilities/"
docsKind: "Guides and API reference"
---
<!---->
C++ utilities for analysis of nuclear measurement data, built on
[ROOT](https://root.cern/), with a focus on ergonomics and performance.
It reads
CAEN digitizer output via CoMPASS and WaveDump, and SOL-format data from the
[SOLARIS DAQ](https://github.com/goluckyryan/SOLARIS_DAQ), then takes it through
waveform processing and into photopeak fits.
<!---->
Everything downstream of it — the MUSIC analysis, the machine-learning work on
scintillator pulse shapes — starts from this library rather than from a fresh
pile of macros.
<!---->
## What it does
<!---->
**Binary readers.** CoMPASS `.bin`, WaveDump DT5742, and SOLARIS `.sol`,
including trace-carrying block formats. CoMPASS and SOL files also read
straight into in-memory hit vectors with no ROOT I/O, and SOLARIS runs split
into time-bounded chunks close to disk speed.
<!---->
**Waveform processing.** A source reads records from any supported format —
the three binaries directly, or their ROOT conversions — and a processor runs
baseline subtraction, fraction-of-peak triggering and cropping, then its own
features: short and long integrals for pulse shape discrimination, or
pole-zero deconvolution and a trapezoid filter for charge-sensitive
preamplifiers. Quality cuts, baseline RMS and parallel multi-file processing
are shared.
<!---->
**Photopeak fitting.** Two backends sharing a constructor, flags and result
type — a `TF1` binned chi-squared fit, and an unbinned extended
maximum-likelihood RooFit fit built from custom `RooAbsPdf` components for the
step and tail structure seen in segmented semiconductor detectors.
Components are selected by a
group-and-prune search rather than being fixed up front.
<!---->
**Simultaneous fits.** The RooFit backend also fits several spectra jointly,
with parameters or whole peak shapes linked across channels, parameters held
at external values, and lines of known position added at fixed yields or fixed
ratios to a fitted peak — X-ray escape peaks, for example. Every fit reports
its minimiser status, covariance quality and any parameter sitting at a limit.
<!---->
**Interactive fitting.** A ROOT GUI editor for each backend, including
simultaneous fits, for adjusting a fit by hand when the automated pass needs
help, with a live residual panel.
Accepted parameters are
persisted and reloaded, so the manual step happens once.
<!---->
**Python bridge.** The whole C++ API is reachable from PyROOT, alongside a
loader that pulls ROOT TTrees into NumPy arrays and pandas DataFrames with
on-disk caching, for downstream machine learning work.
<!---->
## GPU acceleration
<!---->
Each custom PDF ships a CUDA kernel.
When RooFit hands `doEval` device-resident
buffers, the PDF launches the kernel instead of running the host loop.
The
practical effect is that an unbinned likelihood fit over four million events
stops being something you start and walk away from.
<!---->
Getting there took a workaround: ROOT's CUDA backend allocates and frees a
small buffer on every kernel dispatch, which at these sizes left the GPU under
10% busy and the CUDA path slower than the CPU. Holding one small allocation
for the life of the process keeps the driver's memory mapped.
<!---->
| Path | Single fit, 4 M events | Simultaneous fit, 4 × 1 M events |
|------|-----------:|-----------------:|
| OpenMP batched `doEval` | 67 s | 236 s |
| CUDA, without the allocator workaround | 83 s | 612 s |
| CUDA kernels | 7.5 s | 32 s |
<!---->
On the pinned ROOT master the simultaneous fit drops to 7.5 s; a likelihood
evaluation costs about 4% of the CPU's.
<!---->
## How it is built
<!---->
Nix flake and CMake, against a pinned ROOT master commit rather than a
release: released ROOT up to 6.40.04 builds the wrong likelihood for ranged
simultaneous fits, and lacks the CUDA evaluator fixes. The flake exposes that
ROOT with and without CUDA, CPU and CUDA library variants built against them,
and a Python package; downstream projects start from a template. A binary
cache serves both ROOT builds and the CUDA library, so collaborators do not
have to compile them.
<!---->
{{< terminal title="e-work@e-workstation — new project" >}}
$ nix flake init -t github:ewtodd/Analysis-Utilities --refresh
$ nix develop
# ROOT, the compiled libraries and the include paths, pinned
Analysis-Utilities version: 26.11.26

$ root -l macro.cpp+
{{< /terminal >}}
<!---->
The Python template is a second entry point, adding the Python package, NumPy,
pandas and matplotlib on top of the same pinned ROOT.
