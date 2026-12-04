# Changelog — 0.9.0
## 0.9.0

Release tag: v0.9.0e — Chapter 0.9, the
llamafile decoupling chapter: out of the
gate. Apex ships with zero engine bytes;
the Rockport Mesh gateway card is baked
into the install, so a fresh seat joins
the founding Mesh at first run under the
Founding Grant and Navi answers by
borrowing — no knock, no local model
required. Custom personas become Persona
Shards: markdown-only chips with a Studio,
a ChipDeck section and a pill under her
post. And Row's Own retires as a toggle,
because it was never a persona: Navi is
herself now, for everyone — the register
is identity, the sync consent survives as
the Feed switch, and Light survives as a
context-weight setting. Stable stays
v0.8.0; this is an Edge prerelease.

- Build A — Engine decoupling. Zero
  engine bytes in the install; installs
  succeed offline; an existing
  navi.llamafile is adopted in place and
  the updater never deletes an engine.
  config[engine] is the one truth: source
  Local/Mesh/None, a download state
  machine (not downloaded / downloading /
  ready / failed, each named), and a
  manifest-driven offer whose size,
  version and digest are read at offer
  time. The download lives in Settings →
  Persona; the source selector lives in
  Settings → Engine; both read and write
  the same bridge-owned state. The switch
  gate holds throughout: Mesh with no
  introduced lending peer refuses in
  place; Local with no engine offers the
  download inline and flips only when the
  engine is present and digest-verified;
  failover asks, never switches silently;
  local-first once Local is chosen. With
  no source, chat answers with the honest
  empty state — no generated greeting.
  Bench: engine_decoupling 37/37.
- Build B — Mesh by default + the
  Founding Grant. The founding gateway
  card (docker/gateway-card.png, minted
  by the Rockport Mesh gateway itself)
  rides inside this package; at first run
  the bridge imports it with
  trust-by-default ON, enables the Mesh
  where no explicit choice stands, knocks
  once, syncs the signed roster and
  auto-pairs. Granted against the signed
  Rockport Mesh roster only: presence,
  auto-pairing, borrow under each
  lender's caps with owner preemption
  absolute, and carriage. NOT granted:
  lending the seat's own engine (a
  separate, revocable, operator flip —
  off by default, including toward the
  roster), sync or account material, any
  other fedinet, anything transitive.
  Revocation is one flip per fedinet,
  never gated, effective on the next
  turn, named. The gateway's side:
  auto-admit as the gateway operator's
  own tick (Badge-gated via DHD to turn
  ON, never gated OFF), a concurrency
  cap of one active borrowed session
  refused-not-queued, and a thermal pause
  that refuses by name. Every
  default-grant act is written to the
  federation audit log in sentences.
  Bench: founding_grant 83/83.
- Build C — Persona Shards. A shard is
  one markdown file: YAML front matter
  (name, description, author, version,
  color) over a body whose ## Core stands
  in the persona assembly while the
  active shard is applied, and whose
  remaining sections are pulled per turn
  under #428. Markdown only, enforced at
  install — anything else in the package
  is refused by name. Precedence: Navi's
  identity core and the operator's Soul
  outrank the shard; a shard that
  conflicts with Soul loses, silently and
  completely. The Persona Studio (Navi
  section) authors shards on the system's
  shared markdown editor — create from
  blank, from the guaranteed starter
  template, or from the operator's
  current persona — with the card graphic
  rendering live, a verification bar at
  the editor's foot (clean / warnings /
  blocked, every problem named and
  located), and a preview sandbox that
  never touches the real assembly. The
  ChipDeck gains a shard section (cards,
  active mark, provenance, apply / clear
  / remove, refusals on the card). The
  chat quick-selection menu's Personas
  and RAG both become dropdowns, riding
  the same switch-gated apply as the
  Deck. A shard-shaped reply carries a
  pill under her post in the shard's
  color, fixed when the reply lands; no
  shard, no pill. The GitHub cycle rides
  the navi-shards topic through
  Management — read the full markdown
  before install; installs are
  audit-logged with author, source,
  version and digest. Rider: the Spell
  Book's code pills are now boxes sized
  to the measured longest reference (45
  characters), whole on one line at
  desktop and mobile widths. Bench:
  persona_shards 70/70.
- Build D — Identity is Navi, + the
  migration. The shipped default Soul and
  DEFAULT_PERSONA are rewritten as her:
  first person, English first, French as
  seasoning and delivery, Jinx if Jinx
  were a French hacker. NAVI_IDENTITY
  stands in every turn's assembly. The
  Row's Own toggle is retired and
  unbundled: the register becomes
  identity (no state); the sync consent
  becomes the Feed switch; Light becomes
  the context-weight setting, both under
  Persona. The migration runs once at the
  new build's first start, idempotently,
  and touches no Soul file — every Soul
  on every seat stays byte-for-byte what
  its operator wrote. The mapping:
  rowsOwn.enabled → feed.enabled, exactly
  (ON → on, OFF → off; an absent operator
  row maps to its effective pre-upgrade
  state, OFF; Ciel's provisioned block,
  whose default was ON, maps an absent
  row ON; a fresh install starts with the
  Feed on; a feed row already standing is
  kept exactly). rowsOwnLight.enabled →
  contextWeight.light (absent row → full
  weight). The retired rows are kept as
  inert history under
  identityMigration.legacy, their live
  slots tombstoned so no merge can
  resurrect them. The Feed surface stands
  in the rail from first run; feed sync
  defaults on for new installs;
  blur-until-consent is untouched; #428
  holds — feed content is pull-only per
  turn, so default-on widens the door,
  not her standing context. Bench:
  identity_feed 32/32. Regression:
  federation_evaporation 31/31.
