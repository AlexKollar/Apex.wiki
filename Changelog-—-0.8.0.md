# Changelog — 0.8.0
## 0.8.8

Release tag: v0.8.8e — Chapter 0.8's eighth
build: the roster keeps its word. A
federation admission approved at the
gateway now survives the account sync
that used to overwrite it, so the signed
roster, the audit log and the seat's
paired peers tell the same story.

- #489 — Federation admissions no longer
  evaporate. The admit handler built,
  signed and saved the new roster
  correctly; the mutation died afterwards.
  save_config's merge-at-write preserves
  top-level keys a writer never knew, but
  a key the writer carries — mesh,
  federation — was overwritten wholesale
  with the writer's snapshot, however old.
  The account-sync round holds exactly
  such a snapshot across its network work
  and saves it when a deck card applies,
  so any admit, expel, deny, knock or
  pairing that landed mid-round was
  silently reverted. Between 2026-11-18
  and 2026-12-01, six admissions and two
  expulsions never persisted, while the
  audit log — a separate file no snapshot
  carries — recorded each one as done.
  The roster stayed at version 7 with its
  four founding members, and a seat the
  gateway had approved read no peers,
  because pairing flows from the roster
  it was never written into. The fix is a
  provenance guard at the funnel every
  writer crosses: load_config stamps each
  config with the fingerprints of the mesh
  and federation slices it was loaded
  from — the writer's base — and at write
  time a writer whose base no longer
  matches the disk's slice is stale for
  that slice alone: the disk's slice
  stands, and the writer's other keys land
  as the merge always arranged. Provenance,
  not content, is the judge, so a
  legitimate act that restores an older
  state byte-for-byte — a deny removing
  the only pending knock — is never
  refused. Writers whose config never came
  through load_config fall back to an
  observation ledger: a slice identical to
  a state the disk has already moved past
  is stale, and any novel slice wins. The
  deck's pairing-card path also loads
  fresh at the moment of the act, as its
  gateway sibling already did. The bench
  drives the real bridge functions against
  an isolated root: on the shipped
  v0.8.7e bridge it fails exactly the
  eight evaporation checks (23/31); on
  this build it passes 31/31 — admissions,
  expulsions, knocks and denials persist
  through a stale round's save, the
  departure sweep keeps a member's peer
  record and still removes a departed
  node's, and sync convergence is
  unharmed. The fix does not rewrite
  history: the gateway's roster still
  stands at v7, and the stale knocks in
  its pending queue stand until the real
  seats knock and are admitted through
  the path that now keeps its word.

## 0.8.7

Release tag: v0.8.7e — Chapter 0.8's seventh
build: the DHD door learns to move. Its
listen address — bind and ports — rides the
config's dhd block, defaulting to the
wildcard and 80/443 it has always bound, so
the door can sit behind a front-door proxy
without giving up its gate.

- The DHD proxy's listen ports are
  configurable. The door's gate — access
  code, trusted-device registry, per-device
  session tokens, throttling and lockout —
  lives in the proxy handler in front of the
  bridge backend, and its ports were
  hardcoded literals (0.0.0.0:80 and
  0.0.0.0:443), so no external proxy could
  take the public 443 without either
  bypassing the gate or re-implementing it.
  The dhd block now carries bind, http_port
  and https_port; unset, they read as the
  wildcard and 80/443, and an unconfigured
  install behaves byte-for-byte as before.
  Malformed values read as unset — a typo
  can never move the door somewhere
  unintended or silence it. Everything that
  names the door's ports — the bring-up
  ladder, the prerequisite check, the
  failure remedies, the state payload's own
  addresses — names the configured ports, so
  no surface reports the door somewhere it
  is not. The gate itself, the ACME
  self-renewal, the /__gate flow and the
  /mesh/* refusal are untouched: the proxy
  still terminates the door and forwards to
  the same loopback backend, and a front
  door in front of it passes through to the
  moved proxy — never to the ungated
  backend.

## 0.8.6

Release tag: v0.8.6e — Chapter 0.8's sixth
build: the War Room's chairs are bound by
nodeId. Membership moves out of names — which
the field proved were never the node's to
promise — into a host-owned member store the
mesh sync never writes.

- #484 — War Room chairs keyed by nodeId.
  The door bound chairs by name: the household
  road needed an operatorName mesh cards do
  not carry (every roster record read None,
  and the operator's own neondrip seat was
  refused at his own room), and Elric's road
  searched the paired peers for one NAMED
  elric — his node answers to its own mesh
  handle, so his chair stood unbound and no
  authenticated knock of his ever landed.
  Stamping names into the roster did not
  survive sync. Membership is now a
  host-owned store (config/warroom-members.json)
  mapping nodeId to chair, seeded once by
  migrating the bindings the name roads named,
  and the store's word is final: the door
  looks the authenticated nodeId up there and
  nowhere else. Names are display — the
  store's display name rides the door payload,
  the room roster and the door's stamps, so a
  node renaming itself changes nothing, and a
  stranger wearing a member's NAME is refused:
  a name is not a credential. The members
  payload's bound reading for the remote
  chairs is the store's word too, so a seat
  shows bound exactly when the door would open
  — the same fact on the host's record, at the
  asking seat, and after a reload. A missing
  store migrates once and is written down; the
  door's refusal names the store as the road
  back for a reinstalled seat's new nodeId.
  Authentication is untouched: the store maps
  an authenticated node, it authenticates
  nobody.

## 0.8.5

Release tag: v0.8.5e — Chapter 0.8's fifth
build, the War Room's first-night round:
the federation door learns to answer, seats
stop impersonating the operator, the room
stops flashing and keeps its one face, and
room-Navi runs the pull decision before she
speaks — plus the release/apply trio (tags
that point at the released code, an Apply
that names or spares the runtime it moves,
an Apply that hands the bridge back to its
systemd unit) and the podcast player's
episode-identity fix.

- #474 — The War Room federation door
  answers. mesh_handle_warroom passed the
  parsed dict to _fed_roster_auth, which
  expects the raw signed body and died on
  .decode() — every non-home knock was
  refused bad-request before membership was
  ever checked. The door now passes the
  body, like the other two callers: a
  properly signed member knock reaches the
  roster check, and a knock with no or an
  invalid signature answers unauthorized,
  never bad-request.

- #480 — A seat that matches nothing
  refuses by name. A War Room post carrying
  a seat credential (a navi_seat cookie, a
  door cookie) that matches no seat session
  and no door device is refused with a
  named error and nothing is posted — it
  no longer falls through to the operator
  and lands under his name. A request
  carrying no seat claim keeps the standing
  operator default, and matched seats
  (the operator's own session, a seat
  session, a door device) post as
  themselves, exactly as before.

- #479 — The War Room stops flashing. The
  20-second refresh ended every fetch with
  a full render(), replaying the view's
  entrance animation on a steady beat and
  rebuilding the composer under the
  operator's hands. The tick now compares
  the room's standing surfaces by key and
  paints incrementally: the transcript's
  lines are repainted in place with scroll
  preserved (pinned to the foot only when
  it already stood there), the tray's
  members and presence repaint in place
  while it stands open, the composer is
  never rebuilt — its half-typed text,
  focus and caret are untouched — and a
  tick that changes nothing repaints
  nothing. Structural changes (another
  chat, the door's state) still take the
  full render, from the actions that cause
  them.

- #470 — The room's one face, held to the
  gate. The desktop face is the phone face
  at every width (v0.8.3e's unification,
  re-benched whole at desktop width), and
  the naviJoins switch — which lives in
  the tray at every width now — gets the
  full switch gate: the flip posts the
  want and the card re-renders from the
  response, a refusal names itself on the
  same card, a reload agrees with the
  bridge's stored state, and a flip
  already in flight owns the switch (a
  second, adversarial flip against the
  unanswered state is a no-op, so the
  switch can never land somewhere the
  operator did not choose).

- #458 — Room-Navi pulls the show's
  record. The room's speak path has run
  the pull decision since v0.7.17e, but
  the decision had no pack for the show
  itself: asked where From The Night Shift
  stands, she could pull the talks and the
  Row's record and still have no episode
  in front of her. The decision now pulls
  the show's record on a show question —
  the podcast feed the bridge already
  follows, shaped as a brief (the show's
  shape, the latest episode's title, date
  and topics, its provenance named; the
  absence named, with the invention door
  closed in words, when the feed cannot
  stand). Persona-only questions stay
  persona-only, and what a turn pulled is
  evicted when the reply lands, as
  everywhere.

- #477 — Release tags point at the
  released code. The candidate tree's
  identity — its version and build stamps
  and a digest of its manifest — is
  recorded in the build's manifest at bake
  time, and the packaging path gains a
  verification step that fails loudly when
  a tag's tree does not match the release
  it names (VERSION and BRIDGE_BUILD at
  the tag must equal the manifest's). The
  ceremony for this release carries the
  exact tag procedure, so v0.8.5e's tag is
  the first correct one since v0.6.19e.
  The old tags are not retro-fixed.

- #476 — Apply names or spares the
  runtime it moves. The installer's
  profiling block preserves a standing
  runtime that disagrees with the profile
  it rode with — the operator's hand on
  the config — and logs the preservation;
  a clean auto seat re-derives as ever,
  and a manual override is never
  re-derived. The apply helper reads the
  seat's runtime before the installer
  runs and names any move on the Apply
  result itself (runtimeChanged, with a
  sentence: what it was, what it became).
  And the auto profile's thread pick on
  4–7 cores is sane at last: one short of
  the logical cores, in both derivation
  tables — no longer a flat 2.

- #475 — Apply hands the bridge back to
  its unit. The relaunch's systemd test
  keyed only on the job record's startup
  field, which a job written by an older
  bridge (the v0.6.1e shape) does not
  carry — the apply fell back to a
  start.sh relaunch and stranded a
  detached bridge for the health gate to
  find. A job that names its startup mode
  has spoken, as before; a job that does
  not name one now asks the seat itself —
  navi-bridge.service standing as a user
  unit (enabled or active) means systemd
  owns the bridge, and the restart rides
  the unit. The health gate's unit leg
  reads the same answer. Non-systemd
  installs keep their working path.

- #482 — The podcast player keys episodes
  by slug, not n. The feed's five specials
  all carry n "special", and the player
  keyed every identity on n: the refresh
  re-point landed on the last special,
  every special's card read as the
  standing episode, and Play played
  Building a NetNavi. The player now keys
  on rowEpKey — the episode's slug when it
  carries one, else its n — at every
  touchpoint (find, standing checks,
  toggles, queue seats, transcript state,
  the Play door, persistence), the
  refresh re-point prefers an exact audio
  match (healing saves made before the
  fix), and the card sort takes date as
  the tiebreak under numeric n. Display
  strings are unchanged. The live hotfix
  on NeoArcadia is superseded by this
  source fix.

## 0.8.4

Release tag: v0.8.4e — Chapter 0.8's fourth
build, the house-training round: Seraph gets
her mute button, the bell's Clear finally
obliterates (and the badge stays at 0), the
DHD door's TLS wedge is fixed at the root,
and a deletion that must stay deleted now
leaves the backup too — four field defects
from one morning's use, each fixed where
the field found it.

- #465 — A mute button for Seraph. Her
  voice is now one bridge-held switch on
  her console: while muted she makes no
  chat announcement — not the first word,
  not the hourly aggregate — and no bell
  record of hers stands or is born. Her
  eyes stay open: detection, her store,
  her console, and the notice ledger's
  memory all run whole, so unmuting
  resumes from new material only and the
  backlog never bursts. The switch is
  held to the full gate — UI flip, bridge
  state, and reload agree; a save the
  bridge cannot make is a named refusal
  on the same card, and the state
  survives a bridge restart.
- #463 — The bell's Clear obliterates.
  Clear deletes the standing records
  outright — never marks, never hides —
  and leaves a durable clear mark for
  each record that stood and each item
  the producers still want. The reconcile
  consults the marks before any birth:
  cleared material is not re-served,
  while genuinely new material (a new
  occurrence, a count that grew, a fact
  that changed) returns fresh and earns
  its word. The badge reads 0 and stays
  0 across reconcile cycles and bridge
  restarts.
- #469 — The DHD door's wedge, at the
  root. The TLS listener was wrapped
  whole, so every handshake ran inside
  the accept loop itself, unbounded,
  behind a five-deep listen queue: one
  stuck connection parked the door. The
  door's server now accepts raw sockets
  and wraps each connection under a
  bounded wait — a stalled handshake
  dies alone, the queue stands at 128,
  and the door keeps answering while
  stuck connections are reaped.
- #472 — Deletion integrity, part two.
  Deleting a formed dossier's shelf file
  now retires its RECORD in the same act,
  on every road into the delete, so the
  file does not re-form at the next
  start; formation itself never prints
  over a standing vault tombstone; and
  the backup's deletion leg is real at
  last — Quick Sync's push and the
  managed backup DELETE tombstoned
  vault/cases paths from the backup
  repo's HEAD in the same run, judged by
  the tombstone set, never by absence.

## 0.8.3

Release tag: v0.8.3e — Chapter 0.8's third
build: the War Room takes one face. The operator
looked at the room on his phone and on his
desktop and ruled the desktop should wear the
mobile look — "let the War room on desktop have
the same look as mobile." Since the second
sitting (#445) the room has rendered two faces:
on the desktop the members stood as an
always-open card grid, the chats bar and her
switch stood in the column, and the composer
carried a Post button and an Address Navi tick;
on the phone the window was the transcript and
the composer alone, the burger riding inside the
bar, everything else — the members behind a
dropdown, the chats, the switch — living in the
tray. Two faces meant every change to the room's
shape had to be made and proven twice, and the
field's hardest lessons (#451's frozen frame,
#454's no-send phone) were all learned on the
phone face the operator actually lives in. This
build retires the desktop face: one render path
at every width, the phone-only CSS promoted out
of the max-width block, the tray anchored right
everywhere, and the desktop-first rule reversed
for this one view by the operator's explicit
word. The carried laws stand guard over the
unification — #454's soft-keyboard send still
intercepted where the phone delivers it, a
hardware keyboard keeping its shipped roads
(Enter sends, Shift+Enter keeps the newline,
the interception never standing where it would
eat that newline), #456's locked axis untouched,
and her switch keeping its gate whole in its
tray home. The campaign law from #453's scar
stands over the round: the candidate runs the
bridge's own installer self-check and prints
SELF-CHECK OK, every version witness agrees —
this build's stamps are .87 / 87 — and the
shipped v0.8.2e tree stands as the healthy
control, failing the new one-face benches
exactly where its desktop still wears the old
face. The epoch does not move: 1795222078 stays
v0.6.12e's publish moment, and no ceremony may
re-stamp it. Board: #470 moves to Ready with
this build. The issue stays open for its field
half — the room's new face on the operator's
real desktop seat after the pull.

### What shipped

- #470 — War Room: desktop takes the mobile
  look. renderWarRoom and warRoomTrayHtml no
  longer branch on width: at every width the
  column is the transcript and the composer
  card, the composer is the phone shape (the
  bar row — a textarea naming its return key
  "send" under the "@Navi Enter Sends." hint,
  the burger at the bar's right end), and the
  tray carries the members behind their
  dropdown, the chats sub menu, and the
  naviJoins switch card. The @ offer and any
  refusal ride inside the composer card. The
  phone-only CSS is promoted into the base
  sheet — the tray button stands, the tray
  anchors right — the max-width block keeps
  only the Spellbook panel's phone rule, and
  the retired desktop rules (the topbar, the
  members grid) leave the sheet. Retired with
  the desktop face: the column members grid,
  the column chats bar, the column switch
  card, the Post button, and the Address Navi
  tick — @Navi in the words is the address at
  every width now. Untouched, by the build's
  own constraints: the soft-keyboard
  interception (#454), the Spellbook's locked
  axis (#456), the switch's markup and gate
  law, and every other view in the app.

## 0.8.2

Release tag: v0.8.2e — Chapter 0.8's second
build: deletions actually delete. The operator
reported both halves from the field on the same
morning — remove a pulse and it syncs back; delete
a vault item and it comes back too — and ruled the
pair baked and shipped together. The two defects
are one doctrine read from two stores: a deletion
is a write, and a write the synced record cannot
represent can never win. The pulse merge carried
no tombstone at all — its own comment admitted it —
so a removal was the one write with no
representation, and every seat still holding the
watch re-dealt it on the next round. The vault's
delete side was honest — it tombstoned — but the
GitHub-backup restore never consulted the set, and
re-dealt a deleted note whole from any backup that
still held it. This build gives the pulse store its
tombstones, teaches the restore to judge by them,
carries the tombstone set on the backup itself, and
makes every judgment — strike, refusal, and the
rare honest resurrection by a newer act — a named
line in the sync summary instead of a silence. The
campaign law from #453's scar stands over the
round: the candidate runs the bridge's own
installer self-check and prints SELF-CHECK OK,
every version witness agrees — this build's stamps
are .86 / 86 — and the shipped v0.8.1e tree stands
as the healthy control, failing the new benches
exactly where the field did. The epoch does not
move: 1795222078 stays v0.6.12e's publish moment,
and no ceremony may re-stamp it. Board: #461 and
#467 move to Ready with this build. Both issues
stay open for their field halves — a removal made
on one seat staying removed after real syncs, and
a vault delete surviving a real backup restore.

### What shipped

- #461 — Pulse removals actually remove. The pulse
  store gains a tombstone set — {watch id: removal
  epoch}, a citizen of `pulse.json` itself, so it
  rides the sync set with no new transport —
  recorded by `pulse_remove` in the same act that
  deletes, unioned by `_sync_apply_pulse` (newest
  removal wins) and pruned on the sync tombstones'
  90-day law. The unioned set judges both
  directions: a local watch a tombstone covers is
  struck, its batches with it; an incoming watch a
  tombstone covers is refused; a removed watch's
  batches are refused on their own stamps. The race
  is judged against the watch's `updatedAt` — a
  genuinely newer edit beats the removal, the
  tombstone drops, and the watch returns as an act.
  Every judgment is named in the sync summary
  (`pulseRemoved`, `pulseRefused`,
  `pulseResurrected`); nothing about a removal is
  silent anymore. Re-creating a removed topic
  stands, as it should: absence in a set is not a
  deletion, and a fresh watch is a new act.
- #467 — Deleted vault items actually delete, on
  every transport. The GitHub-backup restore leg
  in `github_apply_import` now consults the vault
  tombstone set — and the cases set for
  `cases/<slug>/…` paths — before it writes a
  single file: a tombstoned path is refused, by
  name, in the returned `vaultRefused` list and in
  the restore result text. The tombstones ride the
  backup itself: a backup with the Vault ticked
  carries `sync/tombstones.json`, the fetch admits
  it, and an import merges it into the local set
  before the vault leg judges — a delete recorded
  on the seat that wrote the backup is honored on
  the seat restoring it. On the Mesh side the
  machinery already vetoed; now it speaks:
  `_sync_apply_cases`' veto records its refusals
  in `vaultRefused` and its newer-edit
  resurrections in `vaultResurrected`, the
  whole-case tombstone skip names the case, and a
  local newer-work win in the tombstone phase is
  named too. A genuinely newer edit of a deleted
  path returns as an act, named; an older one is
  refused. The #163 law stands untouched — a
  backup's stored bytes are never reached into;
  the refusal happens at restore, on the restoring
  seat — and the fedinets/chats/cases tombstone
  behavior is exactly as it was.

## 0.8.1

Release tag: v0.8.1e — Chapter 0.8's first
build: the fifth chair. The War Room's roster was a
hand-built list of four — the operator, Ciel, Navi,
Elric — and Spartan was not on it. Not an unbound
chair like Elric's: no chair at all, though he is
Spartan0311 of SKYNET2-Apex, the second node to join
the Rockport Mesh and the fourth Rogue. The operator
named the addition in the room itself, reported the
empty place in the user list that morning, and ruled
him wired in. The build is bespoke — the proven
Elric pattern, not the record-driven roster, which
stays open on the issue as the fork not taken: a
paired node naming him or his node binds his chair,
his words through the mesh door land under his own
name and stamp his presence, and the room's brief
names five members now, so Navi knows he is one of
the room when he speaks and when he is spoken about.
The campaign law from #453's scar stands over the
round: the candidate runs the bridge's own installer
self-check and prints SELF-CHECK OK, every version
witness agrees — this build's stamps are .85 / 85 —
and the shipped v0.8.0 tree stands as the healthy
control. The epoch does not move: 1795222078 stays
v0.6.12e's publish moment, and no ceremony may
re-stamp it. Board: #462 moves to Ready with this
build. The issue stays open for its field half —
Spartan's node actually reaching the room, and the
five-chair sitting.

### What shipped

- #462 — Spartan's chair. `warroom_spartan_peer`
  stands beside `warroom_elric_peer`: the paired
  borrow peer whose record names him (Spartan0311)
  or his node (SKYNET2-Apex). `warroom_spartan_node_ids`
  gathers that peer's node id and any federation
  roster member whose record names him or his node,
  and `warroom_door_member` answers ("spartan",
  "Spartan") for them — so a post of his through the
  mesh door carries his authorship the way Elric's
  does, and the door stamps `spartanLastSeenAt` on
  any action of his, the stamp riding the room store
  beside Elric's. `warroom_members` gains the fifth
  entry in Elric's shape — seat "His own node", role
  "Member — remote", `bound` judged from the peer,
  `present` judged from the stamp inside Elric's
  window — never painted: no paired node naming him,
  and his entry reads unbound and not present, in
  words. `WARROOM_BRIEF` names five members, Spartan
  among them, and the app's room strings agree. The
  other four entries are byte-stable in shape —
  Ciel's lastSeenAt (#459) included — and the pacing
  law, the switch, the pull decision and the mark
  are untouched.
