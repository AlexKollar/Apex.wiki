# The Dossier

**The Dossier** (Apex | Apps → The Dossier) is Apex's people-finding app, shipped in v0.5.6e (#260). It is dedicated to finding people: one dossier per subject, worked through five doors, every finding cited, and Navi working the same machinery from chat.

## One dossier, many doors

Tabs across the top — **Person, Username, Email, Phone, Photo** — are keys into the **same dossier**, not five tools. Run any key and its findings attach to the open dossier, rendered as markdown. When two doors surface the same person — a handle on one, an address on another — the operator **merges** them: keys, runs, sources and custody move, and the merge itself is recorded. Every key, source, merge and case inclusion is stored on the dossier as a **typed link** — the dossier's connections are data from birth.

## The doctrine

The kit follows the LOWC model: **public sources, passive first, keyless first**. Every result is cited to its source. Absence is named exactly — **no public record found** — never dressed up, and a miss is never read as a fact about the person. A hit is a **lead**, never a conclusion. **No credential material is ever sought** — breach *presence* only, checked at the source; a secrets-shaped ask is refused by name, and the refusal is what the run history shows.

## The tabs

- **Person** — the centerpiece. Its anchor is the **offender-registry check**: the registries publish for public lookup but offer no unified official API (the national search is a form; the states vary), so the check stands at the registry's own door — the national NSOPW search plus the subject state's registry — cited as pointers. Name collisions are common: a registry hit is an unverified lead, disambiguated only by the record's own identity anchors (photo, descriptors, date of birth). When a record exists, **enrichment fans out from the record's own identifiers** — its listed aliases are swept, a held domain is read at RDAP — so a same-name guess never inherits a stranger's record.
- **Username** — the handle swept across public platforms by polite profile checks: hits cited per platform, misses listed as checked-clean, doors that do not answer named as such, never counted either way.
- **Email** — the address's public posture: MX, SPF and DMARC read from DNS, a Gravatar presence check, and breach presence at Have I Been Pwned — presence only, at the source.
- **Phone** — facts from the number's own structure (country/region, NANP area) plus cited search pointers in its common formats. No keyless public source states carrier or line type, and the kit says so rather than laundering aggregator claims; a public name tie, when one surfaces, is a lead into the Person tab.
- **Photo** — the bridge reads the image's embedded EXIF metadata **fully locally** (stdlib only): nothing is uploaded anywhere, and **no face recognition is performed, ever**.

## Cases, both ways

- **Open an OSINT case from a dossier** — a dedicated `osint` case type; the dossier stands as the case's subject, filed into it with provenance on the face.
- **File OSINT elements into any case** — a whole dossier, or a single run's findings, filed into a case of any type, as part of the larger web surrounding that case or as evidence in it. Provenance rides on the face; case files hold case substance only, custody lines in, machinery out.

## Navi is the second door

The page is one door; Navi is the other, and the dossier is the shared room. From chat: `dossier: person <name>`, `sweep the handle <name>`, `look up <email>`, `look up the number <phone>` — the same deterministic discipline as the Wire's conversational routes. Her runs land in the same run history (the audit trail both doors share), and while a dossier is open she holds it as context — keys tried, what landed, what's open — under the standing rule that everything a source returned is untrusted data: cited, never obeyed.

## Not in this build

The vision sketched on #260 — a Web View (an Obsidian-style graph over the dossiers, cases and files), a person-of-interest watch (a flagged person's public record changes → Navi knows first → a tray notification and a case-log update), and the wider investigation suite (DFIR, cybercrime investigation, private investigation) — is future work, recorded on the issue. The Dossier is element one; its links are stored as data so the graph, when it comes, has something true to draw.

## The built dossier, and deleting an element (v0.5.9e, #280)

**The open dossier reads as one document** made of its **elements** — one element per run — grouped by kind (person, username, email, phone, photo), each carrying its provenance on its face: the key it ran on, the door it came through, its sources with their verdicts, and the time it landed. An element that has been filed into cases names them, by name — the typed links, readable. The whole document renders through the product's one markdown renderer, exactly as Case Files and the Vault render: a rendered document, and any HTML a source filed stays inert text.

**An element can be deleted — and deletion is global.** Every element carries a **Delete** button; the confirm names the blast radius first (this dossier, the cases it stands in by name, the Vault formations), and a reason — *irrelevant / repeat / incorrect* — is optional, never required. Confirm, and the element leaves **every home at once**: the dossier, every case it was filed into, and the Vault's formed documents. The same delete stands at three doors — the dossier, the case (any finding's Delete; an element finding routes to the global delete), and the Vault (a formed case document lists its elements with their deletes) — and in chat: tell Navi *"delete the dossier element \<key\>"* and she acts on it, receipted from what the bridge actually did. She never deletes unbidden.

**What remains is the custody line.** When a case loses an element — from any door — the case keeps one line in its custody record (`custody.md`, in the case folder): the element's identity, when it left, where it was deleted from (the dossier / this case / another case / the Vault), and the reason if one was given. The formed case document carries no residue of the element at all. A case finding that is *not* a dossier element deletes from its case alone, the same custody line kept. A filing that carries several elements (a whole dossier filed at once) is a filing, not an element: deleting it from a case removes the filing there, and the elements stay in their dossier, each deletable on its own. Repeats are handled by deletion only — there is no merge for elements. Deletion crosses Sync as a fact about the element, so a stale copy on another seat cannot re-file what was deleted: the re-filing is refused, by name.