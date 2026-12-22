---
title: "son-of-anton"
description: "An always-on agent daemon, written in Go, that you talk to from a terminal or from Signal, with an experimental physics mode."
summary: "One Go daemon per account runs the agent, answers Signal and runs scheduled jobs, with the terminal UI as its client; an experimental physics mode works lab analyses in a sandbox under a reviewer."
weight: 30
status: "Active"
role: "Author"
license: "0BSD"
stack: ["Go", "Bubble Tea", "SQLite", "Nix", "bubblewrap"]
host: "e-workstation, against maitred in front of local models"
repo: "https://github.com/ewtodd/son-of-anton"
lastmod: 2026-12-11
---
<!---->
An always-on agent you can talk to from a terminal or from Signal.
Most of it is the ordinary agent; the rest is an experimental physics mode
that works an analysis problem in a sandbox and has it reviewed.
<!---->
One daemon per instance, `soa-d`, holds the sessions, runs the agent loop and
its tools, answers Signal and runs scheduled jobs; the terminal UI and the
`son-of-anton` command are clients on its socket. A NixOS module runs each
instance as a system service, so the agent is up at boot without anyone
logging in. The builtin tools take Claude Code's names and parameters
(`Bash`, `Read`, `Edit`, `Grep`, …), the shape most models are trained on,
beside its own memory, session search, cron and MCP tools.
<!---->
On Signal the agent is fiona, a front desk: she answers, looks things up and
keeps her own notes, and hands real work to a worker session through her
`relay` tool. A worker is an ordinary session with no terminal attached, so
`/resume` in the terminal takes one over. Terminal sessions never see the
chats themselves.
<!---->
It began as a hard fork of [Nous Research's
hermes-agent](https://github.com/NousResearch/hermes-agent) v0.20.5, stripped
to an always-on daemon. In November 2026 it was rewritten in Go against a
spec, with the Python as the behavioural reference rather than a source to
port; none of hermes-agent's code or text remains, only the names of options,
config keys and environment variables, so existing setups kept working.
It still speaks to one OpenAI-compatible endpoint and one messaging platform,
Signal. The daemon design and permission modes come from the archived
[temple](https://github.com/ewtodd/temple) harness I ran before it.
<!---->
The terminal UI is a Go port of [opencode](https://github.com/sst/opencode)'s
session layout: transcript, sidebar, prompt, command palette and a subagent
view. The design is theirs and a few pieces follow their code closely, kept
under their MIT notice; the rest is new. Beside it, `son-of-anton "a
question"` prints one answer, and `sessions report` renders any session as a
PDF.
<!---->
## The physics mode is experimental
<!---->
The physics mode is implemented but not yet tested, so what follows describes
its design, not its results.
<!---->
A message never starts a run by itself: there is no keyword routing. A problem
is a TOML spec — the problem text, the data paths, and the checks the answer
is scored on, each an expected value with a tolerance — and
`son-of-anton problem run` starts it in the daemon; `list`, `watch`, `stop`
and `resume` follow it.
<!---->
A run is two ordinary sessions. A worker does the analysis in a git-versioned
run directory, keeping `NOTES.md` and writing its numbers to `RESULTS.txt`;
each time it stops, a manager reads the directory and a log of every command
it ran, and either accepts or sends it back with feedback. Token, session and
wall-clock budgets bound the run, and the expected values never enter the run
directory: the daemon scores `RESULTS.txt` against them at the end.
<!---->
## Where generated code runs
<!---->
The physics mode executes code the model wrote. It does not use the Python
that the agent's own tools and cron scripts run, which deliberately carries no
scientific stack, since most deployments never run a physics turn.
<!---->
Instead `physics.python` names a separate runtime, and every command the
worker runs goes through [bubblewrap](https://github.com/containers/bubblewrap):
no network, a cleared environment with no API keys, a `PATH` holding only that
runtime (Python with ROOT and the SciPy stack, `root`, `g++`, `make` and shell
basics), the Nix store read-only, the run directory as the only writable
place, and the lab's data read-only at the path the problem names. If the
sandbox cannot start, the command does not run.
<!---->
{{< terminal title="e-work@e-workstation — son-of-anton" >}}
$ nix build .#physics-runtime
# ROOT, analysis_utilities, NumPy, SciPy, SymPy, matplotlib, pandas,
# scikit-learn, xgboost, h5py, uproot, awkward; root, g++, make
$ son-of-anton problem run problems/run42.toml --max-sessions 5
$ son-of-anton problem list
<!---->
{{< /terminal >}}
<!---->
That runtime is built from the
[Analysis-Utilities]({{< relref "analysis-utilities" >}}) flake input with
that project's own nixpkgs, not this one's: its Python package has to be
paired with the interpreter it was built against, and its ROOT is the one the
library links, so PyROOT, the library and anything the worker compiles all
load the same ROOT.
<!---->
## Why the physics mode was rebuilt
<!---->
The physics mode began as a port of
[physics-intern](https://github.com/huggingface/physics-intern), which was
built for theoretical physics — a sub-agent derives a result and there is
nothing to look up.
This one is for experimental data: calibrating a detector, training a
classifier on recorded waveforms. The first version spent its runs finding the
data, the compiler and ROOT's headers, because its sandbox held only the
interpreter and mounted the data somewhere other than where the problem said.
<!---->
So the rebuild gives the worker the whole toolchain inside the sandbox and the
data at its real path, has it run every command itself and see the output,
and tells it exactly how it is scored. The reviewer judges the evidence and
the method without ever seeing the expected values, and the worker and
reviewer can run on different models. No code of physics-intern remains.
<!---->
## Disclosure
<!---->
This project is developed with strong assistance from AI, with humans leading
the ideas, testing and debugging.
It is not my day job, and it is written that
way deliberately.
If you are not happy with AI-developed code guided by competent humans, this software is
not for you!!
