# Changelog — 0.2.0e Build 1

**Build 1** — 0.2.0e opens on the Mesh: the #143 health check, failures that name their stage, and the Ring 2 design pass

### Build 1

- **The Mesh health check (#143).** The Mesh view gains a **Mesh health check** card — operator-triggered, it changes nothing and only reports: this node's certificate fingerprint **on disk** against the one its Mesh door (8765) **actually presents**; for every paired peer, the fingerprint **pinned by its pairing card** against the one the peer **presents** when probed; how many bridge processes are running on this node and **which process owns the Mesh door**; and a per-peer verdict — match / mismatch / unreachable — with the failed stage named and the actual fingerprints shown side by side in full.
- **Failures name the stage (#143).** A dark peer's row in the Mesh view now carries the full sentence: a fingerprint mismatch names the cure (a fresh pairing card replaces the pin in place — record and ledger history kept); an **unauthorized** probe names clock skew as the first suspect (the 120-second window); TLS and timeout failures say which they are. Pairing-card import refuses in specifics, and a refused Threat Intelligence digest import names the refusing check on the Center's Mesh source line.
- **Ring 2 design pass (#154).** The federation design is written and summarized on #154: task classes over whole-request routing, capability advertisement, strictly pairwise trust, per-class failure semantics, the Dropbox sensor's place (#152), and the Build 2+ order.

Package: `apex-0.2.0e-linux.zip` — 3,096,821 bytes, sha256 `959c3e360c03fad6bf06e8ab948c3c0f6719fd4052fdc9953fa20a83682c67e7`.

Gates on the extracted package: jsdom 597/597 (24 suites), geometry (real Chromium) including the health card at 390/430px, smoke both sections (the #161 model-filing trio fails identically on the v0.1.9 golden master in this environment — a bench caveat, tracked separately), convergence all-pass, headless 17/17, install sim 35/35, meshhealth1 bench 38/38.