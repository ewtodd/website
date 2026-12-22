---
title: "NixOS"
description: "One flake describing ten machines — router, bastion, storage, two inference hosts, workstations and a kiosk — most of them deployed with Colmena."
summary: "One flake describing ten machines: router, bastion, storage, two inference hosts, workstations and a kiosk, the servers built on one workstation and pushed with Colmena."
weight: 40
status: "Active"
role: "Author"
license: "MIT"
stack: ["Nix", "NixOS", "Colmena", "agenix", "Caddy"]
host: "10 hosts, all x86_64"
repo: "https://github.com/ewtodd/NixOS"
lastmod: 2026-12-18
---
<!---->
The configuration behind everything else on this site, including the machine
serving this page.
Ten hosts described by one flake: a router, an SSH bastion, a
storage and media server, two inference hosts, four workstations and a
living-room kiosk.
<!---->
## How it is organised
<!---->
Three layers, and a host is the intersection of them.
`modules/` holds
system-level configuration, `home-manager/` holds user-level configuration, and
`hosts/<name>/` enables what that machine actually is.
<!---->
The connective tissue is a set of `systemOptions` flags.
A host declares its
owner, its device type and its graphics vendor, and the modules derive drivers
and the desktop from that; hardening and every service are flags in the same
set, so a host's `configuration.nix` reads as a list of what it is.
Users get a **work**,
**play**, **root** or **server** profile, and package selection is gated on the
profile rather than repeated per machine.
<!---->
{{< terminal title="e-work@e-workstation — colmena" >}}
$ colmena apply --on @server
# build on e-workstation, push closures to the five servers
$ nrs
# rebuild the workstation in front of me
10 hosts · 1 build host · 0 servers compiling

{{< /terminal >}}
<!---->
The hive reuses each host's NixOS modules rather than redefining them, so the
deployment and `nixosConfigurations` cannot drift. One workstation is the build
host: the servers and the kiosk are built there and pushed, so they never
compile anything themselves. My own workstation and laptop rebuild in place
with `nrs`.
<!---->
## Services worth naming
<!---->
**Reverse proxy and TLS.** Caddy on the router terminates every public web
hostname. This site and the [documentation]({{< param docsURL >}}) are static,
so Caddy serves their Nix store paths directly with no backend at all; the
interactive services sit behind a proof-of-work challenge or answer only their
API paths.
<!---->
**Binary cache.** The workstation serves its own store over `nix-serve-ng`,
published through Caddy, and every other host is configured against it. That
keeps the git-tracked inputs practical: each is compiled once, on the
workstation, and fetched everywhere else.
<!---->
**Local inference.** Two inference hosts, each serving one `llm-mode` at a
time, switched without a redeploy: the larger splits models across two
discrete GPUs and an integrated one, and the smaller runs a chat model,
embeddings and a reranker on an Intel Arc card with
[eklow](https://github.com/ewtodd/eklow). The bastion hosts the AI front:
[maitred](https://github.com/ewtodd/maitred), a gateway that routes every
model and aggregates the tool servers, a metasearch instance and Open WebUI.
This is what [son-of-anton]({{< relref "son-of-anton" >}}) runs against.
<!---->
**The unglamorous half.** AdGuard and DNS, dynamic DNS for the apex and its
subdomains, Prometheus and Grafana, a ZFS pool with a Borg backup server,
Nextcloud, Jellyfin, secrets with agenix, and a deploy user that logs in only
with a hardware key and whose sudo stops at activation and the Nix store.
<!---->
## Theming
<!---->
Colours come from `base16.nix` with schemes from `base16-schemes`, chosen per
user: Kanagawa for work, Eldritch for play, Dracula on the servers. When no
wallpaper is set, one is drawn from the scheme. Kanagawa is where this site's
palette and the one in the generated API references both come from.
