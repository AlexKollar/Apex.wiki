# Changelog — 0.8.0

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
