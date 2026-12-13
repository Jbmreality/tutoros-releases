# TutorOS releases

Downloads for TutorOS, a calm business app for a private tutor. There is no
source code here.

This repository exists so the app can update itself. TutorOS reads
`latest.json` from the newest release, checks the signature against a public
key compiled into the app, and installs the update only if it matches.

Each release carries three files.

| File | What it is |
| --- | --- |
| `TutorOS.app.tar.gz` | the signed, notarised and stapled app |
| `TutorOS.app.tar.gz.sig` | its signature |
| `latest.json` | the manifest the app reads |

Releases are published by a script that notarises the build with Apple, waits
for the ticket and staples it, packs the tarball from the stapled bundle,
signs it, uploads everything to a draft, verifies each asset arrived whole,
and only then makes the release live. The app never installs an update whose
signature does not name the version the manifest announced.

Apple silicon only.
