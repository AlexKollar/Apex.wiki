# Changelog — 0.9.0
## 0.9.6

Release tag: v0.9.6e — the bridge holds
the mic. On the operator's seat,
push-to-talk in the standalone window
produced silent nothing: the window
reported its mic granted, no
transcription request ever reached the
bridge, and no message named the
failure. The diagnosis was field-proven
piece by piece (the OS mic records; the
window holds an active capture stream
on it; Firefox on the same seat,
bridge, and voice venv transcribes
fine) and convicted WebKitGTK's
MediaRecorder: a zero-byte recording
from a live stream, swallowed by the
one silent exit in the page's
push-to-talk flow. This build routes
around the convicted component and
kills the silence. Stable stays
v0.8.0; this is an Edge prerelease.

- In the standalone window, the bridge
  holds the mic. Push to talk now sends
  the bridge start/stop acts
  (/api/voice/ptt/start|stop); the
  bridge records the OS default source
  itself (sounddevice, in her voice
  venv) and the stop act transcribes
  the clip through the same
  faster-whisper path /api/voice/stt
  uses, answering in its shape — so the
  page's standing transcript handling
  serves both roads unchanged. A plain
  browser keeps the MediaRecorder road,
  which works there.
- The recording state machine names
  every edge: a start while one is
  running, a stop with none, a device
  that cannot open ("the bridge could
  not open a microphone: …"), and the
  120-second cap (the capture stops
  there and transcribes what it has,
  flagged capped) each resolve to a
  named outcome. Recordings are
  transient — frames live in memory,
  are transcribed at stop, and are
  discarded; nothing is persisted.
- The silent exit dies. finishPtt's
  empty-recording return used to leave
  without a word; it now paints the
  named failure ("The recording came
  back empty — the window's recorder
  produced no audio, so nothing was
  sent."), and a bridge-side empty
  recording answers with its own named
  error the page paints the same way.
- Benches: 665/665 on the candidate
  and on the extracted artifact
  (self-check OK). New: ptt_bridge
  31/31 — the recorder's state machine
  driven with sounddevice and the
  whisper seam faked at module level:
  the happy path hands the transcriber
  a real WAV of exactly the captured
  frames; double-start, stop-with-none,
  the cap, device-open failure, the
  empty capture, voice-off, and
  transience (no file written anywhere
  in the round) each assert their
  named outcome. The page harness
  gains the four ptt scenarios
  (send_path 186/186): the shell road
  with MediaRecorder never constructed
  and start before stop, the named
  start refusal, the browser road
  unchanged, the empty recording
  named. Honest level: real-device
  recording cannot be proven in the
  build sandbox — the field proof is
  the operator's push-to-talk in the
  standalone window transcribing his
  voice on the pull, owed and named
  in the release notes; on it, the
  November known-issue card retires.

## 0.9.5

Release tag: v0.9.5e — the four-wall
window round. Every new-window road in
the shell was dead, and the operator's
own terminal work named all four walls:
the framework's unhandled Deny, the
missing ACL grant, the bridge's
boot-time environment, and the page's
discarded refusals. Alex's ruling:
"Patch it all — v0.9.5e." Stable stays
v0.8.0; this is an Edge prerelease.

- The invoke door is granted. The
  dashboard (http://localhost:8675) is
  a remote origin to Tauri v2; with no
  app manifest in build.rs the allow-*
  permissions were never generated, and
  with no capability the IPC refused
  every invoke — "Command <name> not
  allowed by ACL" — so the Docs
  pop-out, its dock poll, the GitHub
  windows and the external hand-off
  never reached their sound handlers.
  build.rs now declares the manifest
  over the five window commands, and
  one capability (dashboard-windows,
  inlined in tauri.conf.json so the
  launcher's source stamp covers it)
  grants exactly those five, to
  exactly that origin, for the main
  and docs windows. In the same item,
  the page's seven invoke catches —
  which discarded every rejection and
  painted "did not answer," the reason
  the field could never name this —
  now keep the shell's own words; the
  blocked card and the refusal toast
  name the refusal.
- The new-window floor is laid. The
  main window is built in code from
  its config (create:false in the
  config; identity unchanged) with an
  on_new_window handler: http(s) goes
  to the OS browser and the request is
  denied in-shell; every other scheme
  is denied outright. The bridge act
  remains the deliberate road for
  OAuth-class flows; the handler is
  the floor for everything else.
- The bridge breathes session air at
  open time. Started at boot under
  linger, the bridge's environment
  held only XDG_RUNTIME_DIR, so every
  opener the sensing-first chain
  launched exited 1. browser_open now
  composes the launch environment per
  open — its own env, then the user
  manager's show-environment, then
  gaps filled from the shell process's
  /proc environ — for DISPLAY,
  WAYLAND_DISPLAY, XDG_RUNTIME_DIR and
  DBUS_SESSION_BUS_ADDRESS. The merge
  rides the launch only; the bridge's
  own environment is never mutated,
  and a seat with no source launches
  exactly as before, named failure
  and all.
- The vault export takes the
  deliberate road. In the shell it
  died on the Deny (window.open of
  /api/vault/export); it now fetches
  the export and hands the bytes to
  the bridge's downloads act, naming
  where the .zip landed, with a named
  failure and the manual address
  spelled out. Browser mode is
  unchanged.
- Benches: 605/605 on the candidate
  and on the extracted artifact
  (self-check OK). New: shell_acl
  22/22 — the real tauri-build over
  the candidate's own build.rs and
  config; the compiled manifests carry
  the five permissions, and a
  one-letter mutation of a permission
  name fails the build with the
  validator naming the typo; the
  new-window decision compiles
  verbatim from main.rs over its
  scheme table; the stamp contract
  covers the changed files.
  env_import 18/18, incl. the field
  case variable-for-variable and a
  live /proc donor read. The page
  harness gains the docs-ACL and
  vault-export scenarios (157/157);
  breakout 64/64. Honest level: the
  shell binary is not linked or
  clicked in the sandbox (WebKitGTK
  dev libraries blocked by a pinned
  system library) — the grant is
  proven as compiled through Tauri's
  own machinery; the click-through
  is the operator's field proof on
  the pull, owed and named in the
  release notes.
## 0.9.4

Release tag: v0.9.4e — Live Test
Three's second patch round. The Mesh
proof held and v0.9.3e repaired the
card; the same sitting's screen showed
three more defects — the whole-window
flicker, the breakout dying on one
opener's refusal, and Persona Studio's
bare nav entry. Alex's ruling:
"Patch both — v0.9.4e," the Studio's
icon named in the same minute. Stable
stays v0.8.0; this is an Edge
prerelease.

- The flicker is closed at its four
  roots. The view entrance animation
  replayed over the whole window on
  every render and every message
  re-ran its fade; the entrance now
  plays only on a genuine view/tab
  change, and a message's fade only on
  its first appearance. The status
  column and the presence bar rebuilt
  by innerHTML on every poll answer;
  both now paint on change — an
  identical answer writes nothing, and
  the avatar, equalizer and pulse dot
  live on standing nodes. The Guardian
  (3s) and Doors (60s) ticks render
  only when their answer moved. A
  background render no longer drags
  the chat to its foot: the scroll
  offset survives unless the operator
  stood at the foot or the paint is
  their own send. Potato mode and
  prefers-reduced-motion now zero the
  entrance too.
- The breakout senses the seat's
  browser (owner sharpening: "it
  should sense it on every other OS by
  default"). v0.9.3e's act treated
  xdg-open's non-zero exit as terminal;
  on the live seat — Firefox installed
  and running, no default configured —
  the sign-in open died at exit 3. The
  act is now a sensing-first chain: it
  asks the seat's own association
  layer what the default browser IS
  (Linux: xdg-settings + the mimeapps
  associations; macOS/Windows: the
  platform road) and opens with that
  browser explicitly when one is
  registered; otherwise it falls
  through xdg-open, webbrowser, and
  directly detected binaries, the
  address always one argv element.
  Every attempt is recorded; the
  terminal failure names what was
  tried (and the old string's doubled
  period is fixed at the source).
- Persona Studio holds its icon. The
  break was at the nav entry, not the
  header: the Studio shipped with no
  entry in the nav's icon map and no
  renderer special case, so its
  sidebar button composed around an
  empty svg — a bare indent among
  glyph'd siblings — while the header
  mark (the split-mask WebP) was wired
  and probed sound all along. The nav
  entry now carries the artwork's
  two-non-matching-halves in the nav's
  durable stroke form, and a
  completeness sweep over every nav
  entry stands in the bench.
- The benches decide by painting.
  flicker-poll / flicker-entrance /
  flicker-scroll / flicker-guardian
  prove the paint discipline against
  instrumented DOM writes; breakout
  is rebuilt for the chain (63/63,
  sensing sections included);
  studio-nav paints the expanded
  group and the rebuild. 530/530 on
  the candidate and on the shipped
  zip's own tree; the stamps were all
  set before packaging — no
  superseded zip this time either.
## 0.9.3

Release tag: v0.9.3e — Live Test
Three's patch. Live Test Three passed
its proof: v0.9.2e on the operator's
live seat answered over the founding
Mesh ("Answered by Neo-Arcadia"), full
shell, no freeze — §6.3(5) field-passed.
The same sitting found two defects in
the Row Account surface, and this build
repairs both. Stable stays v0.8.0; this
is an Edge prerelease.

- The Row Account card paints its
  answer. The card's state fetch fired
  with render-on-settle off, so the
  bridge's answer stood in memory
  unpainted — "Loading Row Account
  state…" until an unrelated navigation
  forced a repaint (the field datum:
  leave the screen, come back, it's
  loaded). The load now repaints on
  settle on the surface that owns the
  card; a settle landing after the
  operator navigated away waits in
  state and paints on return, never
  yanking the view.
- The wait is bounded and failure is
  named. The fetch was bare: no timeout,
  no retry — a stalled answer held the
  latch forever and the guard forbade
  re-asking; a rejected fetch painted
  the simulated record as if live. The
  card's load (and its acts) now ride
  the page's bounded state-fetch
  pattern: a 10-second abort bound, two
  bounded retries, then a named failure
  on the card with a Retry act. The
  simulated record never dresses as a
  live answer. The loading state always
  terminates — answer, named failure,
  or bounded retry.
- The sweep. The GitHub state load was
  the identical twin (fired render-off
  from the status column, same mock
  substitution): same treatment, and
  while its named failure stands the
  automatic refires stand down instead
  of thrashing the bridge. Three milder
  siblings — the Context Weight measure,
  the Doors tracker settings, the
  engine state — got the bounded /
  named / repainted subset (the engine
  state's malformed-answer latch is
  closed too). Federation, Guardian,
  issues/pulse, hardware, Rows Own, the
  updater poll, notifications and the
  status poll were audited and stand
  as checked-and-clean.
- Every breakout opens the real
  browser (owner amendment). On the
  live seat, breakouts from the app
  never reached the system browser —
  the Row Account sign-in hop was the
  instance that surfaced it. Breakouts
  are now executed by the bridge: a new
  POST /api/open act opens the seat's
  OS default browser (xdg-open,
  webbrowser fallback), http(s)
  addresses only, the address as a
  single argument, refusals named. The
  page asks; it no longer relies on the
  app window honoring an open.
- Every breakout reports back. Opened,
  or a named failure on the surface
  that asked — never a silent no-op.
  The sign-in card claims the browser
  only on the bridge's confirmation; a
  refused open is named on the card
  with the address spelled out. The
  GitHub Roadmap / Discussions / issue
  shell-webview windows are retired
  onto the same act; the cross-origin
  link interceptor and the Wire
  reader's open-the-original fallback
  ride it too. Loopback and same-origin
  navigation stays inside the app; the
  vault export and the docs pop-outs
  stay in-app by design.
- The card is driven now. The hole
  that shipped the latch was "bridge
  benched, card never driven" —
  rowaccount_bench gains the card's
  first-paint harness section
  (delayed / hung / rejected+Retry /
  settle-after-navigating /
  double-mount), and breakout_bench is
  new. 484/484 on the candidate and on
  the shipped zip's own tree; the
  stamps were all set before
  packaging — no superseded zip this
  time.
## 0.9.2

Release tag: v0.9.2e — Live Test Two's
patch. v0.9.1e healed the federation on
the operator's second live boot — Mesh
Online, the gateway introduced, the
engine source reading "Mesh · Neo-Arcadia
· up" — and the seat still could not
talk to her: every send froze the app,
and the first load painted a degraded
factory shell wearing a v0.3.0e footer.
Both defects were seat-side, in the
page, and both are fixed at their named
mechanisms here. The build also lands
the Row Account as a sign-in option in
Settings → GitHub & Backup (beside
GitHub, never replacing it) and gives
the Persona Studio its own icon.
Stable stays v0.8.0; this is an Edge
prerelease.

- The send gate reads the engine's
  truth. sendChat() judged a send by
  llama.status alone — a local-llamafile
  fact — so on a Mesh seat (local server
  stopped by design) a Navi-mode line
  was silently diverted into the shell,
  and the shell call had no .catch: a
  rejected or non-JSON answer vanished
  without a trace in the thread. The
  gate now consults the bridge's engine
  summary like the presence bar does:
  Mesh arranged or a founding join
  pending → the turn rides the model
  path; a Navi-routed line ALWAYS rides
  it, so a stopped local engine is the
  bridge's named model state, never a
  silent shell execution. The shell
  call carries its catch: a failure
  paints a block naming the command as
  never run.
- The bridge held the same divert one
  layer down, and it is closed too.
  Its command-line gate executed ANY
  line while the local llamafile was
  down — a Navi-routed question on a
  Local seat included. The gate now
  serves only lines that routed to the
  CLI (plus the founding-join pending
  answer it already carried); a Navi
  line falls through to the model
  route, where engine resolution names
  the state and nothing is executed.
  A CLI line with the model down still
  runs as a command, exactly as
  before.
- Every send reaches a terminal state.
  A chat stream that never emits its
  final frame hung liveChat() forever —
  naviThinking never cleared, the status
  poll stayed suppressed behind it, the
  seat froze. Stream reads are raced
  against a 30-second stall bound (the
  bridge heartbeats every 5 seconds; 30
  is a dead road, not a slow answer) and
  the fetch itself aborts at the same
  bound: a stall resolves as the named
  delivery failure, the thinking flag
  always comes down, and the composer
  and navigation stay usable.
- Rendering is fault-isolated. render()
  was monolithic and unguarded, and
  syncNav() ran before the destination
  pane was built — a throwing view
  builder left the sidebar highlight on
  the destination, the old pane up, and
  every later navigation throwing at
  the same builder. The builder chain
  now runs under guard: a failure
  paints a fallback pane naming the
  view and the error, syncNav() runs
  only after the pane commits, and the
  rest of the app — including every
  other view — keeps working. The
  bench that proved it caught a third
  freeze mechanism on the way: the
  status painter read its payload
  unguarded on the no-answer path, so
  every render while a reply was in
  flight threw inside the painter and
  killed the render — and the send —
  before the turn ever left the page.
  The read is guarded; a send's render
  now completes.
- The ghost shell is gone. The factory
  defaults carried "version": "0.3.0"
  since long before decoupling, so a
  first load painted the factory shell —
  stripped chrome, a v0.3.0e footer,
  "model disconnected" — and the first
  /api/status fetch rode inside render()
  with no retry: a delayed or failed
  first fetch latched the factory UI
  until a manual reload. The factory
  version is now stamped from the build
  (0.9.2); /api/status acquisition is a
  named function with its own boot
  driver — bounded backoff until the
  bridge answers, a named
  bridge-unreachable state past the
  bound, and a slow knock after that —
  and until the first answer lands the
  page stands in a designed boot state
  ("Waking up — asking the bridge where
  Navi is…"), never presenting the
  factory snapshot as a fact about the
  seat.
- Engine source and chat route are
  reconciled. The composer pill could
  show FediNet while Settings said
  Local, and the bridge ran a legacy
  federation-borrow pre-step before
  engine resolution whenever the stored
  route was not "local" — choosing
  Local created no clean local path.
  With the source Local (or None), the
  turn's effective route is local on
  both sides: the bridge runs no
  pre-step, and the route answer the
  pill renders says Local and names the
  governing source. The stored route is
  untouched and rules again when the
  source changes; a flip stored under
  governance is named on the pill row,
  never a silent snap-back.
- Member rosters refresh themselves.
  A member seat's roster moved only on
  a join, a knock, or a manual sync, so
  a seat that joined at roster v12 sat
  at v12 while the gateway published
  v18. The bridge's health loop now
  refreshes joined member rosters on a
  15-minute cadence (first pass at
  bridge start); a current roster costs
  one ask and only the sync stamp
  moves.
- The Row Account stands beside
  GitHub. Settings → GitHub & Backup
  carries a Row Account card: sign in
  with the house GitLab identity
  (authorization-code + PKCE against
  git.nocturnerow.com; the app is
  registered, client id in the shipped
  seed-config, so the card is live out
  of the box). The callback mints only
  a PENDING identity — the bind is the
  operator's explicit press — and the
  link record is keyed by the GitLab
  sub, holding a profile snapshot only.
  Local operator login stays sovereign,
  Mesh trust is untouched, and the
  backup's machine credential never
  sees the link record.
- The Persona Studio has its own
  face: a faceted crystal persona mask,
  shipped as assets/persona-studio-
  icon.webp and worn in the Studio's
  header.

## 0.9.1

Release tag: v0.9.1e — the Founding Grant,
made true in the field. Field proof
§6.3(5) failed on v0.9.0e's first live
boot: the seed-config pre-answered the
Mesh switch off, the founding join fired
once into a not-yet-ready road and was
never re-driven, the Mesh refusal read
identically to the standing status line
(a silent snap-back in effect), and
presence judged a Mesh seat by its local
llamafile — a chat sentence was executed
by the shell. This build repairs each
defect at its root and rebuilds the
gates so the field's shape is the test's
shape. Stable stays v0.8.0; this is an
Edge prerelease.

- Seed-config factory state. The shipped
  seed-config and load_config()'s
  fallback carried mesh "enabled": false
  as a present value, so the founding
  pass — which enables the Mesh only
  where no explicit choice stands —
  could never fire on a real install.
  The key now ships absent: absence is
  the factory state the founding pass
  reads.
- The founding join is a standing
  errand. A retry driver (backoff,
  failure audits on change, stand-down
  when every grant fedinet has joined or
  is gone) replaces the one-shot thread;
  reachability transitions kick it, and
  the Federation page carries a
  retry-the-founding-join act for grant
  fedinets, with join state (joining /
  road dark / refused, reason, attempts)
  presented on the page, the Engine card
  and the status payload.
- Presented founding state. While a
  grant arrangement stands and no local
  engine exists, the Engine card
  presents Mesh with the named join
  state and the join's own words as the
  detail — never a bare None. The chat
  gate answers a grant seat's sentence
  with the pending state while the join
  stands: a question for Navi is never
  executed as a shell command.
- Engine-truth presence. presenceState()
  and the chat CLI mode consult the
  engine payload (the status poll now
  carries a compact engine summary):
  Mesh with a lender up is here; a dark
  road names the lender; the
  llamafile-disconnected banner belongs
  to the local world only.
- The switch gate on the source
  selector. A refused flip returns
  refusedAt and a structured remedy and
  renders on the Engine card as a
  distinct event ("That flip was
  refused — just now") with the remedy
  as a working action on the card; the
  standing state renders separately,
  labeled. The Federation enable toggle
  regression-passed untouched.
- Gateway self-freshness. A gateway
  holding its own signed roster is
  fresh by construction — the signer
  cannot be stale against its own
  signature (a quiet gateway's no-op
  publish never re-stamped the member
  stamp; the defect was armed, it did
  not fire on the field night).
  Members' staleness still degrades,
  named.
- Gates rebuilt. The founding bench
  seeds its fresh seat with the
  seed-config extracted from the
  release zip byte-for-byte (never an
  empty dict); against the shipped
  v0.9.0e artifact it fails exactly one
  check — the Mesh default. New
  founding_chain_bench (36/36): the
  chain over real transport, the
  dark-at-first-start heal inside one
  session, adversarial flips, the seed
  guard, the aged-gateway case.
  foundingGrantApplied is retired as a
  gate metric. Regression on the
  shipped zip's tree: founding_grant
  83/83, engine_decoupling 37/37,
  persona_shards 70/70, identity_feed
  32/32, federation_evaporation 31/31 —
  289 checks; stamp self-check OK
  (build 2026-12-04.94, seq 94).
  Honest label: the chain bench's model
  leg is a bench double behind a real
  gateway; the borrow protocol is real.
  Field proof §6.3(5) re-runs on the
  Rowhouse 1.1.9 live boot.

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
