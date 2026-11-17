# The Vault

## A shared desk of plain markdown

The **Vault** is a folder of markdown notes you and Navi share — her desk, open to you. It lives at `config/vault/` inside the install folder: ordinary `.md` files in ordinary folders, no database, no proprietary format.

**Obsidian compatible, by construction:**

- Open `config/vault/` in Obsidian as a vault and everything just works — the same files, both ways.
- YAML frontmatter is preserved exactly as written; the editor shows it raw and the preview never mangles it.
- `[[wikilinks]]` and `#tags` are first-class text: clicking a wikilink in Preview jumps to that note, or offers to create it.

## Working in it, and how Navi uses it

**In the Vault view:**

1. The editor sits on the left and the Files tree — the navigation panel — on the right, Obsidian-style, each in its own column across the full width of the view. The panel's create row carries New note and New folder with their full labels, wrapping instead of crushing, and every note and folder carries a single ⋯ menu holding its actions — Move, Rename, and Delete (with a confirm) for notes; New note and Delete for folders — so the names take the row's full width. Drag a note onto a folder header — targets light up while you drag, and a drop anywhere else changes nothing — or use the note's ⋯ menu and pick the folder, which is how it works by touch. On a phone the panel becomes a toggleable full-width Files panel. Drop markdown files from your computer onto the vault to import them — other file types are refused in plain words.
2. The editor autosaves as you type and says when it saved; Edit, Split, and Preview modes sit on one toggle, rendered by the same markdown renderer as chat and these Docs.
3. The side panel shows each note's Backlinks, Outgoing links, and Tags; the top bar searches the whole vault, opens (or creates) today's Daily note, and exports the vault as a .zip of the folder itself. Files in a `Templates/` folder are offered as starting templates for new notes.

**Her side of the desk** is `Navi's Desk/`: when a conversation produces something worth keeping — a decision, a finding, something you asked her to remember — she files a dated note there and tells you she did; when a vault note informs one of her answers, she names it as a source, the way she names a RAG pack. **Your side** is `Operator/`, and she never edits it silently: she writes there only when you ask her to in chat, and she says what she filed.

**Keeping it.** The vault folder is on the installer's persistence keep-list beside her chips, packs, Soul, and Memory: updates, reinstalls, and `--fresh` installs preserve it. In Settings → GitHub & Backup it is listed with chips and packs as an optional include; Soul, Memory, and Settings stay the always-ticked core.

## On a phone: a list and a reader (v0.5.9e, #279)

At phone widths the Vault is **two states, one column**. The **list** is the entry state: the search pinned at the top, the RECENT chips in their own sideways-scrolling row (the page itself never scrolls sideways), and the note tree as full-width rows under it — the notes are the first content, not a card below a card. Open a note and the **reader** takes the whole view; its **← Notes** button returns to the list with its scroll position and your selection exactly as you left them. The header paragraph rests at a single line — the Docs keep the full text.

**Creating lives behind one New button.** New note, new folder, the daily note and the export all open from the **＋ New** button beside the search, in a floating sheet (tap the shade, the ×, or Escape to close it). The standing create card does not exist at phone widths; on the desktop nothing changes — the card stays where it always was, and the sheet's controls fire the very same acts.

**A formed case document names its elements.** Open one (`cases/<name>.md`) and a strip in the reader lists the dossier elements standing in the case, each with its **Delete** — the Vault door of the element delete (#280): confirm, and the element leaves the dossier, every case, and the Vault formations at once, with the case's custody record keeping the line.

## Reading first: the viewer, and press-to-edit (v0.5.11e, #284)

A note opens **rendered** — the document as it reads. The old Edit / Split / Preview toggle is gone, and the split view with it: there is no split view anywhere in Apex now. **Press inside the text** and the editor opens on the same words, automatically; the editor autosaves as you type, exactly as it always did, and leaving the note — backing out of the reader, opening another — returns it to its rendered form. The reader's furniture is unchanged: focus mode, the backlinks / outgoing / tags strip, and on a phone the list ↔ reader arrangement with its ← Notes return (the reader now opens in the viewer). A press on a wikilink still follows the link, and a press that ends as a text selection is a read, not an edit.

The same law holds on the app's other markdown editor: the chip and pack **README** documents open rendered, a press inside the text opens their editor, and Save returns the document to its rendered form.