# Threat Intelligence Center

The Threat Intelligence Center (Apps → Threat Intelligence, shipped in 0.1.9e Build 15) keeps a local store of vulnerability intelligence on the machine, matches it against what you actually run and work on, and puts it in Navi's hands in chat. The engine is `intel.py`, a standard-library module beside the bridge; the store is `config/intel.db`.

## Sources (keyless only)

- **NVD API 2.0** — keyless tier, incremental last-modified windows, politely paced. Owns a record's title, description, CVSS, products (CPEs), references, and dates.
- **CISA KEV** — the known-exploited-vulnerabilities catalog JSON. Owns exploited status, date added, due date, and ransomware use.
- **EPSS** — exploit-prediction scores from FIRST, batched over the store; keeps score history so movers can be ranked.
- **CISA advisories RSS** and curated RSS (**Krebs on Security**, **BleepingComputer**) — advisories ride along with the digest.

No API key or account is needed — or supported — in v1. A record's identity is its CVE ID; sources merge field-by-field, fetches are conditional (ETag / Last-Modified), and every source carries a freshness stamp: **fresh** under 12h, **aging** under 48h, **stale** beyond. Last-good data is served with its age labeled — never a silent old picture.

## Matching — local, declared, labeled

**Matching — declared, local, honest.** The Center matches records against a small, specific profile: the **watchlist** you declare on the page (the software you run), the **Mesh roster** (node names, this machine's platform), and **your cases' registers** — their observables, entity names and tags (since v0.3.0e — Build 2, the values an investigator wrote down, not words scraped from the manifest). A match to a declared product through its CPE identity is an *exact* match; a watch term appearing in a record's text is a *keyword* mention — the queue labels which, because the grades mean different things. Matching happens **on this machine**: the watchlist and the case terms are never sent to a feed. The only outbound traffic is the feed pulls themselves, on vendor-published schedules.

## Navi's awareness

- A **standing brief** — collector, KEV totals, match counts, top records, per-source freshness — rides Navi's chat context within a ~700-token budget whenever the Center is enabled and the store is nonempty.
- **Deterministic lookup:** `intel: <query>`, "what do we know about CVE-…", or "look up CVE-…" answers straight from the store, no model round-trip — and says honestly when the store is empty or the record absent.
- **Seams:** naming a CVE or a watched term in ordinary chat pulls that record into that reply; in a case-bound chat, the case's matched records ride too.
- From any record, **File into the open case** files it as a finding (severity mapped from CVSS) with its citation — CVE ID plus digest stamp — written into the note, so case exports carry it.

## The Mesh carries the weight

One node collects; the **digest** (`navi-intel-digest/1` — collector identity, per-source stamps, ranked sections, up to 300 records, the brief text) travels the peer-authenticated Mesh door (`GET /mesh/intel-digest`) to thin clients, which import it and match locally. Set `intel.collectorPeer` to pin a collector. If the collector is unreachable, the failure is recorded on the Mesh source line, and a receiver collects locally **only** if the fallback setting is on — never silently. There is no automatic collector election in v1.

## Deferred beyond v1

OSV.dev on-demand lookups, vendor PSIRT feeds beyond the curated pair, NVD API-key support, installed-package inventory reading, automatic collector election, and any mobile whisper for intel.

### The awareness home — Dashboard, News, CVEs, CTFs, Bounties

The Center's page is the awareness home. It opens on a **Dashboard**: one glance card per family — top news, the newest CVEs, the next CTFs, the bounty programs — each with its **freshness stamp**, each opening its full view. Every family then has its own **tab** carrying as much data as its source gives, and the Center itself keeps the last tab, whole.

**News — the wire.** A bridge-side fetcher pulls a curated set of security news feeds (BleepingComputer, The Hacker News, Krebs on Security, Dark Reading, SecurityWeek, The Record, CISA advisories) plus the CVE sources — **NVD recent** and **CISA KEV additions** — on a 30-minute default interval into a local store. Stories dedupe by link; a story whose text changes after first sighting **updates in place and is marked DEVELOPING**. Retention is 7 days by default and the operator's to set. The wire is **outbound-only**: no accounts, no keys, nothing uploaded. A feed that stops answering is **named on the tab** with its failure, and the headlines it already gave stay up as last-good — never silent emptiness.

**Ask her "what's the sitch."** The wire, the CTF board and the bounty board ride her chat context as one bounded briefing, staleness included. Asked for the situation, she gives the facts first — each with its source and date — and then, clearly separated under **"My take,"** her own assessment: what matters, what is noise, what she would watch. The take is opinion and reads as opinion, never dressed as reporting.

**Reading, in the app.** Tapping a headline tries the **in-app reader** first: the bridge fetches that one article (on demand, nothing prefetched in bulk, and only for links the wire itself is carrying) and extracts a readable view — the story's text, its furniture stripped — presented with the source, the date, and an **Open original** button always present. When extraction cannot honestly produce the article — a paywall, a script-built page, a non-article — the reader says which, and falls back: on desktop the original opens in a **new tab**; on mobile it opens the article proper. A failed extraction is never dressed up as the article.

**The reader on a phone (Build 10, #196).** Tapping a headline on The Wire opens the in-app reader. On desktop it is a centered popup over a scrim, as before. At phone widths it presents as a **full-screen sheet above its scrim**: a pinned header carrying the source and date with a Close button, **Open original** at the foot, the article scrolling inside the sheet, and the background scroll locked while it is up. (Before Build 10 the reader rendered inside the page's scrolling column — on a phone the scrim grayed the screen and the panel itself anchored off-screen, so the article never appeared. It now renders into the app's static frame, where every other overlay lives.) When an article cannot be honestly extracted — a paywall, a script-built page — the reader still says so by name and falls back to the original; a failed extraction is never dressed up as the article.

**The reader (Build 11, #196 rider).** Tapping a headline on The Wire opens the in-app reader: on desktop a centered popup over a scrim — now a wider one, `min(1120px, calc(100vw - 48px))`, the page rather than a column of it — and at phone widths a full-screen sheet above its scrim, the background scroll locked while it is up. On both doors the reader's bar (source, date, Close) is a fixed strip at the top and the article scrolls in its own box beneath it: the headline's first line always stands fully below the bar, at open and at every scroll position. (Build 10's reader kept the bar as a sticky first child inside the scrolling panel, and on some engines its place at open could ride over the headline's first line; the structure, not a pixel, is what changed.) **Open original** sits at the foot, and when an article cannot be honestly extracted the reader still says so by name and falls back to the original — a failed extraction is never dressed up as the article.

## The fused home, re-laned tabs, and your own feeds (v0.3.0e — Build 3)

Build 3 fuses the **Center and the Dashboard into one surface** — and that surface is now **Home**: the first entry on the menu rail and the page Apex opens to. One page carries a **situation strip** (the wire's freshness and the Center's counts), the glance cards the Dashboard always showed (the Center card's top rows are the matching queue's highlights), **feed health**, and the tab set. The old Dashboard tab and the separate CVEs tab retire; everything they showed lives on here or on the Center tab.

**News is news only.** The News tab carries news articles — nothing else. The wire's CVE items moved to their own **CVE tab** and its KEV additions to a **KEV tab**, same cards, same reader, same honest fallback; the families stay separated and no record is lost in the move. The Center's graded queue (CVSS, EPSS, your matches) is a different store and stays on the **Center tab** — the CVE tab's header says so, so the two never blur.

**Your own feeds.** On the News tab you can add any **RSS or Atom feed** — a name and a URL. The bridge fetches and parses it *before* saving: unreachable, unparseable, or not-a-feed is **refused by name** and nothing is saved. A saved feed is first-class: its stories flow into News badged with your name for it, on the normal pull cadence, and if it later stops answering, its pill in Feed health names the failure instead of going silently stale. Feeds can be removed from the same card. They live in this install's config (`navi.config.json`) and deliberately do **not** ride Sync — each seat keeps its own.

**Feed health, folded.** The source pills live in a collapsible field at the top of Home: collapsed, they cost one slim row that still names how many sources are not answering; expanded, the full pill set with each failure's sentence. The choice persists, per operator.

Home is the board only (v0.3.0e — Build 4)

Build 4 narrows Home to the board itself: the situation strip and the four glance cards — Top News, Newest CVEs, Next CTFs, Bounties — and nothing else. The tab set retired, and feed health moved to the top of the News view, in the same collapsible field with the same persisted choice. Every family is now its own view, reached by the Open button on its glance card or through the menu; each carries a way back to the board, and the News view carries the doors to the CVE and KEV families, so nothing the tabs pointed at is stranded. Home is built as a host surface — the board is its first resident, not its last word. The menu rail also lights exactly one entry now: the board lights Home, a family lights The Wire.

## v0.4.1e — the Wire's tab bar, Navi's Brief, one reader, and the route pill

**The Wire's families, as pages (#230).** The Wire carries a top tab bar — **News | CVEs | KEVs | CTFs** — on every family page: one family per page, each page holding only its own list, switching in place inside The Wire. The CVE and KEV pages' *Open the Center* doors are gone — the bounce out of The Wire to read a family's list was the anti-pattern; the Center remains its own surface, reached from Home. The selected tab is persisted, so the tab you left is the tab you return to. **Navi's Brief** joins Home as its second resident, ahead of the board: her read of the picture, composed only from data the page already holds — the wire's freshness and counts, the Center's catalog and queue, the CTF board, the Mesh's state, her model's state — and honest silence where a store has not answered. And the reader is uniform: CTF information now opens in the same centered reader as news, CVE and KEV items — the event's listing as the board carries it, captioned as exactly that, with the same Open-original fallback.

**One pill, three roads (#228).** The composer's route pill is now the chat's route control — the single one; the answer pill keeps its job of recording the route an answer took, and this pill decides the road before the question is asked. It cycles **Local** (neutral — *Use Local Resources*), **Mesh** (blue — *Connected to Mesh*) and **Federation** (green — the fedinet's own name), per chat, stored by the bridge in `config/chat-routes.json`. A road the operator has no access to reads **Mesh Not Available** / **Federation Not Available** in amber and cannot be flipped into; a flip the bridge refuses names its reason on the pill itself, and the face does not move — the switch gate's three-way contract (the flip, the stored route, the post-reload view) is benched, adversarial flips included. A stored route whose road is empty at ask time answers locally and says so under the reply, naming the route rather than blaming a machine that was never asked. Unrouted chats keep the historical automatic behavior exactly. The same item removes the *Navi is typing…* indicator from the top banner entirely — the banner keeps her living presence line while she thinks.

## Notifications — Needs your eyes (v0.4.7e, #242)

The bell in the rail — in the top bar on a phone — carries a badge with the unread count. Tapping it opens the **Needs your eyes** panel: every item with its title, its story, and when it landed, each with a **Go** button that takes you to the surface it belongs to — a federation knock to Federation, a device at the door to DHD, a case item to that case in Case Files, an update to the Updater in Settings — and marks the item read on the way. **Mark all read** clears the whole list's unread state in one tap. The same card stands **first on Home** whenever anything is unread, carrying the first four; a quiet list shows nothing at all.

**What notifies** is what needs the operator: federation knocks waiting on your admission, devices asking to pair at the door, case entries that landed as unverified leads, an Edge update staged and waiting on the Updater. **What never does**: routine traffic — feed pulls, ordinary replies, a sync that simply worked. Navi also **announces a notification in chat herself** when it lands, in her own words; the bell is the record, the announcement is the tap on the shoulder. Read state lives in the **bridge**, not in any browser window, so every seat agrees on what has been seen.

## Home (v0.4.7e, #243)

Home opens with Navi's Brief as a designed element — her portrait, the greeting set as a headline, her read typeset in weighted lines — and the Situation as glanceable tiles: the counts stand as figures, the stamps ride as one quiet metadata line, and color is spent only where it means something (a feed down, a match waiting). What each tile counts is covered in the sections for the Center, the Wire, and the Mesh.