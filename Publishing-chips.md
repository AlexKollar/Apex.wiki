## Publishing a chip on GitHub

Publishing means putting your chip on **GitHub** (a website that holds code) so any Navi can find and install it. The export builds the whole package — you never copy files by hand:

1. Forge the chip in Chip Studio first.
1. Open Chips → Navi User Repo (NUR) → Local Chips and find your chip — installed chips under **Installed**, your own makes under **Forged**.
1. Type a version like `0.1.0` (a version is just a label: this is the first one) and press **Export for GitHub**, then download the ZIP (one file holding many files).
1. On GitHub, make a new **public** repository (one project's folder on GitHub; public means everyone can see it) and unzip the export at its top.
1. On the repo page, open the About gear and add the topic `navi-chips` — a topic is a label, and this label is how Navi finds chips.
1. Make a **release** (GitHub's way of saying: this exact version, ready to download) whose tag is the same version.

**Inside the export:** `root.py` and the helper files at the top (install downloads every Python file at the repo root — root.py, or the entry named in the manifest, is the chip; the rest are its modules); `navi-chip.json`, a small card with the name, description, version, and entry file; the chip `.png`; and a generated `README.md` page. **Installs and updates:** Navi User Repo (NUR) searches GitHub for the `navi-chips` topic; Install brings the whole file set down as a chip; a release with a bigger tag offers every install an update. Knowledge packs publish the same way — see the RAG page.