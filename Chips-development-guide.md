## Chips — chips, the catalog, and the Studio

A chip is a small Python module shipped as a **chip**: a .png whose entire codebase rides inside the image. A loadable chip declares `command`, `use`, `aliases` and `params`, and defines `run(arguments)`. Chips reach Navi through `navi_internal.navi_instance` — `print_message(text)` to speak, `llm_chat(message)` to ask her model, `process_message(text)` for her full pipeline. Every method is written up in full on this wiki's **Navi Chip Functions** page — the documentation is their home; Chip Studio's one pointer is a button that opens the Docs there.

**Navi User Repo (NUR)** searches GitHub for repos tagged `navi-chips` — that topic is the whole store. Install tracks the latest release; a newer release offers an **Update**. **Chip Studio** is where chips are written: a full code editor with highlighting, find, templates, and a live structure check. To publish: public repo, the `navi-chips` topic, a release tag as the version.

**Editing a chip you already have.** Any chip in the folder can go back to the Studio — pick it in the Studio's **Open a chip** list: forged chips, GitHub installs, and chips you once exported and installed again all open with their whole file set, root.py and modules together. Saving re-forges the chip with your changes inside. If the chip came from GitHub, saving marks it **edited locally**: the app says plainly that your copy no longer matches the published one, and an Update will refuse rather than quietly overwrite your edits. To share your version, use **Export for GitHub** in Navi User Repo (NUR) and cut a new release. Knowledge packs work the same way: **Edit in RAG Studio** on the RAG tab reopens any pack — documents in or out, name and description adjusted — and saving rebuilds its index on your machine.

## Running chips from chat, and Workflows

Any loaded chip runs from the conversation: `/chip <name>`, “run the <name> chip”, its name alone, or its pill in the row above the composer — its output lands in the thread. The bridge genuinely runs it: code defining `run()` executes with a working `navi_internal`; a chip that only declares an output shows that instead. **Workflows** chain chips in order — each chip's output becomes the next chip's input, and the last output is the result.

## Writing a chip, step by step

A **chip** is a small Python program Navi can run. A chip is a set of files: `root.py` — the main file, the one Navi runs; every chip has exactly one — and helper files like `helpers.py`, extra Python files root.py brings in with `import helpers`. The rules root.py follows (the Studio checks them and underlines what is missing):

1. It brings in Navi with `import navi_internal` and takes hold of her with `navi_instance = navi_internal.navi_instance`.
1. It says its name with `command` — the word people type to run it.
1. It says what it does with `use` — one short line.
1. It can list other names in `aliases` and describe its inputs in `params` (what `-help` shows).
1. It defines `run(arguments)` — the part Navi calls; `arguments.text` is the words typed after the chip's name.

Through navi_instance a chip can `print_message(text)` (show a line), `llm_chat(text)` (ask her model), `process_message(text)` (hand text to Navi as if typed), `get_user()`/`set_user(name)`, `clear_terminal()`, and `chat_with_navi()`. Every one of those functions is explained in full — what it takes, what it gives back, and when to reach for it — on this wiki's **Navi Chip Functions** page, in the sidebar. **Making one:** Chips tab → Chip Studio → name it, write root.py, add helper files in the file list, Forge chip. The whole file set packs into the chip picture. The editor colors code, guides indents, folds blocks, finds words in every file, saves on its own, underlines missing pieces, and goes full screen — its toolbar holds the rest (command palette, outline, zoom, wrap).