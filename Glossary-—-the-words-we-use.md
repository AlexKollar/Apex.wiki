# Glossary — the words we use

## Glossary — the words we use, in plain words

Every special word in this wiki, explained once, in the order you are most likely to meet it. If a page ever uses a word that is not clear, it should be in this list.

**Dashboard** — the page you are looking at. The buttons, the chat, the lists: all of it is the dashboard.

**Bridge** — a small helper program that lives in the install folder. The dashboard asks it to do things — run a command, start the model, save a setting — and it does them.

**Model** — the part that thinks and writes her answers. Hers lives inside one big file.

**navi.llamafile / llamafile** — that big file. It holds the model and the program that runs it, all in one file, so there is nothing else to install.

**Port** — a numbered door on your own computer that programs talk through. The bridge listens at door 8675; the model at door 8080. Nothing from the internet comes through them.

**Chip** — a small program that gives Navi a new skill. You write it, or install one somebody else wrote.

**Chip** — a chip packed into one picture file. The code hides inside the image. Share the picture and you have shared the chip.

**ChipDeck** — the binder for everything that rides a picture: every installed chip, every Mesh pairing card, and every knowledge pack, each shown as its actual picture with its actions gathered on its own sleeve. Drop a picture onto it and the picture installs through its own door.

**Glyph** — the single chunky pixel symbol drawn on a chip's face that says what the chip does — a key for cryptex, a hash mark for a hasher, a book for knowledge. It is named in the chip's manifest (`glyph` in `navi-chip.json`); with none named, a keyword read of the chip's name and description picks one. Glyphs are drawn at 20×20 as filled silhouettes. A manifest may declare its own icon art instead, on the same grid; declared art outranks the glyph.

**root.py** — a chip's main file, the one Navi runs. Every chip has exactly one. Other files are helpers it can bring in with `import`.

**Workflow** — chips lined up in a row, where each one's answer is handed to the next one, like a bucket brigade.

**Pack** — a bundle of documents Navi can look things up in before she answers. One pack is one topic.

**Index** — the map a pack builds from its documents, so Navi can find the right page fast instead of reading everything every time.

**Knowledge cartridge** — a pack's picture: one PNG carrying the pack's manifest and every document's full text, compressed inside the image. Hand someone the picture and they install the pack from the picture alone; the index is built on their machine at install time.

**Active** — switched on. Only active packs feed her answers.

**Repository (repo)** — one project's folder on GitHub, the website that holds code.

**Topic** — a label on a repository. The label `navi-chips` is how Navi finds chips; `navi-rag` is how she finds packs.

**Release / tag** — a release is GitHub's way of saying “this exact version, ready to download”. Its tag is the version's name label, like `0.1.0`. A bigger tag than the one you have is what offers an update.

**Manifest** — a small card inside an export (like `navi-chip.json`) that says what the package is: its name, its version, and which file starts it.

**Soul / Memory** — two plain documents in the config folder: who Navi is, and what she carries with her. Together they are her **persona** — the way she acts.

**Sudo / root** — **root** is the master account that can do anything on the machine. **Sudo** is asking to borrow it for one job.

**Backend** — the engine the dashboard talks to. In the shipped app it is always **Live**: the real bridge and model. (The Apex test bench in the space keeps its own labeled Mock/Live switch for testing; that switch is not part of this app.)

**Catalog** — the list the Chips and RAG tabs build by searching GitHub. It is a search result, not a store — the chips and packs themselves live in their repositories.