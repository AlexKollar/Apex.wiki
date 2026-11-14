# GitHub — the pulse, issues & backups

## The pulse — a peek into the project

The **GitHub** item in the side menu, under **Apex | Utilities**, is her window into the project itself: `AlexKollar/Apex`, the repo this rebuild lives in (the original Navi she grew from stays at SaintsSec/Navi as the legacy archive). The section has four tabs:

- **Overview** is the pulse: the repo's description, its stars, forks, and watchers, the latest release, the most recent commits, the open-issue count, and when it last moved — read live from GitHub through the bridge, with a Refresh button, and honest about it when a read fails.
- **Issues** is the repo's current open-issues list — number, title, labels, author, when it last changed — also live, also refreshable.
- **Roadmap** is Alex's project board for Apex.
- **Discussions** are the project's open forum.

In her desktop window, Roadmap and Discussions each open as a webview in its own window — GitHub will not be framed inside a web page, so where no webview exists the tab says so and links out to GitHub instead of showing a blank frame. At the bottom of the Issues, Roadmap, and Discussions tabs sits one quiet link to the matching place on GitHub — file an issue, open the board, start a discussion. **Looking needs no account at all**, in any tab. Clicking an issue opens its log in a window of its own — in her desktop window, a native window of the app — and the GitHub section's live issues, roadmap, and discussions live in **Settings → GitHub & Backup**; this section is for looking at the project.

## Signing in — only for GitHub things, never for Navi

Navi **never** needs you to sign in. She starts, chats, runs commands, uses her chips and knowledge packs, and works with no internet at all — signed out, forever, if you like. Signing in exists for one reason: a few actions write to GitHub (backups and imports, below), and GitHub only lets an account write to its own things.

**What signing in turns on:**

- **Publish to GitHub** for your RAG packs and chips (Navi does the whole chain: repo, topic, files, tag, and the published release with the picture attached).
- **Automatic backups** to a repo under your own account.
- **Taking part** in the GitHub section's live issues, roadmap, and discussions — looking never needed an account; joining in does.

None of it is required: **Export for GitHub** is always available, signed in or not — sign-in only adds the upload route; it never gates exporting or publishing by hand.

Sign-in uses GitHub's **Device Flow** — the way made for apps like hers. Press **Sign in with GitHub** and you get a short code. Open `github.com/login/device` in your browser, type the code, and say yes. GitHub tells Navi you're in. Your password is never typed into Navi, and there is no secret key hidden inside the app. The token GitHub hands back is kept in one file on your own machine (`config/github-auth.json`, readable only by you). It is **never** written into a backup and never logged.

One thing has to exist before sign-in can work: a **client ID**. That is a short public label for the app, made by registering an “OAuth App” on GitHub — and it has to be registered under the project owner's own GitHub account, so Navi does not ship with one filled in. If Settings → GitHub & Backup says no client ID is configured, it shows the three short steps to make one and the box to paste it into. Until then, everything else — the GitHub section's pulse and Issues included — works as always.

## Backups — the ready-to-fly essentials

A backup is a copy of Navi, kept in a **repository** (a project's folder on GitHub) under **your own account** — the name is yours to pick; `navi-backup` is the starter suggestion. It is made **private** unless you choose otherwise, and the page warns you plainly if you pick public: a public backup puts her Soul and Memory on the open internet.

The backup carries **only the essentials** — the things a fresh Navi needs to be fully herself. Fresh install + import = **ready to fly**:

- Her **Soul** document — who she is.
- Her **Memory** document — what she carries.
- **Settings & config** — what she calls you, her theme, her installed commands, and her voice choice and voice settings.
- Her **installed chips** — the whole chips, so they come back working, not just named.
- Her **RAG packs** — their documents, their built indexes, and which ones are switched on.
- Her **workflows** — the saved chains of chips.
- **Vault** — your encrypted notes and files, carried encrypted.
- **Mesh pairing cards** — this machine's own card as a PNG, plus one PNG per paired peer; the node keypair never rides a backup.

Some things are **never** backed up, on purpose: your chat transcripts and call logs (those are history, not identity), caches and log files, her **hardware profile** (a new machine gets profiled fresh at its own install — an old machine's numbers must never be forced onto it), and her voice model files (big downloads that reinstall themselves; her voice *settings* are backed up).

The essentials checklist in Settings → GitHub & Backup starts with all eight essentials ticked. **Soul, Memory, and Settings & config are ticked automatically and stay ticked** — they are what makes an imported Navi her, so every backup carries them. Installed chips, RAG packs, and workflows are yours to choose; untick one of those and it tells you what it means: an import from that backup will no longer be fully ready-to-fly, because the unticked part stays behind.

## When backups happen, and bringing her back

You pick how often: **every day, every 3 days, every 5 days, or every 7 days**. Navi checks the clock herself — when she starts, and while she is running — and when a backup is due and she is signed in, she runs it. That is the honest limit: **backups happen while Navi is running**. If the machine is off when one comes due, it simply runs at her next start. Settings → GitHub & Backup shows the last backup's time and what it wrote, and the same for the last import — and the status column carries a **Backup** section with the last backup's time and result at a glance (or says plainly that no backup has run yet).

**Import** (in Settings → GitHub & Backup) is how a backup becomes a Navi again — on a fresh install, or any time you want to roll back to the backed-up her. Press **Preview what would change** first: it lists, essential by essential, what the backup holds and what restoring it would replace. Nothing is overwritten until you press **Confirm import**. What was never backed up — transcripts, the old machine's hardware numbers, voice models — starts fresh, which is exactly what a new home should do.

## Three identities, and failures with names (0.2.0e Build 2)

**Who Apex speaks as.** Settings → GitHub & Backup carries an **Identities** card, because Apex keeps three GitHub identities apart. **Operator** is your own sign-in (the Device Flow): it acts as you, and backup and import are all it is used for. **Apex Runtime** is the app's own credential — a dedicated fine-grained personal access token you paste into the same card — used only by the app's own reads: the Updater's checks, the NUR's catalog searches and repo reads, downloads, and the GitHub section's pulse and issues. **Release Automation** holds no credential in Apex at all, by design: releases are published from your signed-in browser session and the local git remote, and the card says so rather than implying a third token exists.

**Why the Runtime token matters.** Before Build 2, those app reads sent **no credential at all** — they shared the unauthenticated allowance, 60 requests an hour per network address and 10 a minute for search, with everything else on your network, and when it ran dry the only answer anywhere was a bare HTTP 403 that could not be told apart from a refused sign-in. With a Runtime token configured, the reads ride their own allowance; without one, they still work, and their failures now name the unauthenticated limits they hit. The token is stored the way the sign-in token is stored — its own file (`config/github-runtime.json`), readable only by you, never in the backup, never logged — and read-only access is all it needs.

**Failures have names.** Every GitHub failure Apex shows is classified and worded: **auth** — the credential itself is refused (missing, expired, revoked, or under-scoped; waiting will not cure it); **rate** — a rate-limit bucket is spent, and the sentence carries the reset time GitHub reported; **abuse** — GitHub's secondary/abuse safeguard tripped, and the sentence carries the wait GitHub asked for. When GitHub asks Apex to back off, Apex honors it and stops — nothing anywhere retries on its own. The Identities card also shows the last Core and Search bucket readouts GitHub reported to this machine. The NUR's two topic searches are additionally cached for five minutes and run one at a time, so an impatient refresh cannot spend the Search bucket twice.

## Quick Sync — one tap, both ways (0.2.0e Build 3)

The badge round is the deliberate ceremony; **Quick Sync** is the everyday gesture it grew from. **Sync** sits in the menu's **Apex | Utilities** group. It opens no page: one tap pops a small card and runs the whole round — **pull, converge, push** — so work started on the laptop is waiting on the phone over DHD, and the other way around. The card says only the essentials: the state (*Syncing…*, *Synced*, *Can't reach — held*, *Needs your eyes*), what moved, the route actually used — in this build, the **backup repo** — and at most one action, **Retry**. A success lingers five seconds and dismisses itself; a held or *Needs your eyes* card stays until you deal with it.

What rides is the living work: the **chat store** and **Case Files** — case chats, findings, evidence, report state. Settings, Soul/Memory, chips and knowledge packs stay with the full backup (chips and packs keep themselves current through their own channels). The round rides the **Operator** identity — never the read-only Runtime credential — and the badge in its slot stays what it has always been: a pointer and a trigger, not a key. Signed out, the round is refused and the card names it, with the sign-in one tap away. Pulls also happen on their own at **app start** and when a **DHD session starts** — refresh on arrival; publishing stays the button's act. There is no polling daemon.

Convergence is the badge round's: per chat, the newest copy wins; a pair that genuinely diverged parks **both** copies — the later one as a dated sibling — and only then does the card say *Needs your eyes*, naming the chat or case. **Deletions travel as tombstones**: delete a chat, a case, or a note on one machine and the deletion itself syncs, so the other machine's older copy cannot resurrect it — while a copy genuinely edited *after* the deletion counts as newer work and survives. The one law that does not bend: backups already taken are snapshots and are never reached into — a tombstone governs live machines, not history. Failures are named in the usual discipline: offline is *held* and retried at the next trigger, a spent rate limit is named with its wait, a refused credential is named as auth.

On the wire, the round lives under a `sync/` prefix in the same backup repo — a manifest, the chat store, the tombstone ledger, and the Case Files payload — in its own format (`navi-sync/1`), which the badge backup's restore path never reads and never disturbs. The two systems share a repo and an identity, and nothing else.

**One sign-in for the whole product.** Build 2 taught Apex to keep its GitHub identities apart — your sign-in for backup and import, a separate pasted token for the app's own reads — and Build 6 finished the thought by collapsing them to **one**: your GitHub account sign-in, and nothing else. There is no token to create, paste, or rotate; the Updater's checks, the NUR's catalog searches, downloads, Quick Sync's repo transport, backup and import all ride the one sign-in, which lives in `config/github-auth.json` (readable only by you, never backed up, deleted by signing out). The separate Apex Runtime credential is retired — a leftover `config/github-runtime.json` is simply ignored. Sign-in needs nothing configured: Apex ships the project's registered OAuth client ID (a public identifier, no secret) in `config/github-signin.json`, with Device Flow enabled on the app, so **Sign in with GitHub** works out of the box — press it, open github.com/login/device, type the code. Release Automation still holds no credential in Apex at all, by design: releases are published from your signed-in browser session and the local git remote. And failures keep their names everywhere GitHub is read: **auth** (the credential itself is refused), **rate** (a bucket is spent — the sentence carries its reset), **abuse** (GitHub's secondary safeguard — the sentence carries the wait it asked for, and Apex stops rather than retrying). No surface shows a bare "HTTP 403".

**The Operator card travels as itself.** Since Build 6, a backup also writes the Operator card to the backup repo as its own plain file — `cards/operator-badge.png`, exactly the card's bytes, no archive — listable and fetchable one card at a time, on a phone over DHD, without opening the whole backup. An import lists the card as its own change item and a restore reproduces it byte-for-byte from that file. The Mesh node keypair — and the door certificate's and tunnel keypair's private halves — never appear in any file a backup writes; the card is the operator's picture and profile, nothing of the node's keys.

**Sign-in that stays signed in (Build 11, #197).** GitHub's device-flow tokens expire in about eight hours; the sign-in has always stored a refresh token beside them. Since Build 11, **every** authenticated call Apex makes — Updater checks and downloads, the NUR's catalog searches and reads, the GitHub section, backups and Quick Sync, chip publishing — rides one shared wrapper that renews the token **before** it expires (the sign-in now records an absolute expiry, and a token inside its last five minutes is renewed ahead of the call) and, if a call still meets a 401, renews **once** and retries **once**. The morning re-sign is gone: sign in once, and Apex keeps itself signed in. If renewal itself fails — the refresh token revoked or expired — the failure surfaces exactly as before, in the named sentence, once; nothing loops.