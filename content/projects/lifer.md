---
title: "lifer"
description: "Finds the birds in my raw photos, suggests species with BioCLIP against the local species list, and keeps my life list and the birds pages here current."
summary: "Turns a card full of raw bird photos into reviewed sightings, an up-to-date life list and a gallery, with first-pass darktable edits for the keepers."
weight: 50
status: "Active"
role: "Author"
license: "MIT"
stack: ["Python", "Nix", "YOLO11", "BioCLIP", "darktable", "Flask"]
repo: "https://github.com/ewtodd/lifer"
lastmod: 2026-10-25
---
<!---->
The pipeline behind the [birds pages](/birds/). A trip's raw photos go in;
what comes out is a short list of sightings for me to check, a life list that
picks up where my old spreadsheet stopped, and a gallery of the finished
photos.
<!---->
## How a trip becomes sightings
<!---->
**Find.** YOLO11 locates the birds in each raw's embedded full-size JPEG,
taking the one under the camera's autofocus point as the subject, and groups
bursts of frames into encounters. A second species in the same burst becomes
an encounter of its own.
<!---->
**Identify.** BioCLIP 2.5 ranks candidate species for each encounter against
the species recorded on iNaturalist for that county, weighted gently by how
common each is that time of year. Species that are rare for the place and
season are flagged rather than suppressed, and so is anything not yet on my
life list.
<!---->
**Review.** A small web app groups encounters by species. I confirm or correct
each group, fix a crop when the detector picked a branch, drop stray frames,
draw in a bird it missed, and choose the best frame. No trip sighting reaches
the list without that review.
<!---->
**Edit.** For the keepers, lifer writes a first-pass darktable edit in my usual
style, exposed for the bird and cropped around it, and hands the raw and its
sidecar to darktable from the review app. I finish the ones that need local
work there.
<!---->
`lifer publish` writes the results into this site: every species with its
first and latest sighting, its place in the taxonomy, and a photo from each
recent trip, on [the life list](/birds/lifelist/). Photos I rate five stars in
darktable go to [the gallery](/birds/gallery/).
