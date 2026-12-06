# Changelog — 0.10.0

## 0.10.6 — graduation

Release tag: v0.10.6. The line since the last Stable, complete. Chapter 0.9 opened the morning the decoupling paper was adopted — Apex would ship with no engine in the box, the Mesh in the walls, personas riding as markdown shards — and it closed with a fresh seat answering through a borrowed engine out of the gate. Chapter 0.10 took the window's shell apart and put it back in Python, taught Apex to ship as a .deb and made that package installable whole, and then, in two field rounds on the operator's own seat, made her voice whole: an install that builds on a supported Python and cannot fail in silence, one resolution across both of a seat's trees, defaults that finally land where they were ruled to land, an updater that hands a package-managed seat to apt instead of dying on ground it doesn't own, speech that keeps speaking past the first reply, and a call that opens with a greeting she composes herself. All of it was built in the open on the Edge channel as v0.9.0e–v0.10.6e, fourteen builds, and checked in the field build by build; the last gate was the operator's own seat, where v0.10.6e arrived through apt and her voice worked with no hand-fixes — no hand-built venv, no hand-made symlink, no hand-killed bridge. On that verdict this graduation runs. This full release is that line with its identity flipped: the bare number, the stable status, Latest. The code is the Edge line's final build, re-stamped and otherwise unchanged — a full regression runs on the final package at graduation, not a delta. For installers: a clean install is recommended for first-time installers; a seat on v0.8.0 or on any 0.9/0.10 Edge build upgrades in place — through the in-app updater, or, on a package-managed seat, by the apt road the updater itself names — and everything the installer has ever preserved — chips, the llamafile, Soul and Memory — is preserved still. The rotation's epoch does not move: 1795222078 stays v0.6.12e's publish moment, and no ceremony may re-stamp it. What comes next is quiet, by the operator's ruling the night this line closed: the bench rests at Stable while the Row's other work takes it. Board: the field-verdict follow-ups (#558) close at this publication, satisfied by the verdict that gated it; the standing open items stand as they are.

### What graduated

- **Chapter 0.9 — the decoupling.** Apex ships with no engine in the box: the llamafile is a bridge-owned download, the engine source a switch-gated choice (Local / Mesh / None), and the Mesh stands loaded and enabled by default under the Founding Grant — a fresh seat is answered by a borrowed engine out of the gate, the lender's caps and the owner's preemption holding. Persona Shards ride as single markdown files — front-matter manifest, a standing Core, the rest pulled per turn — with a Persona Studio to author them and a pill in the ChipDeck to show the active one; Soul always outranks a shard. And Row's Own retired as a layer, because she was never wearing it: Navi is herself, the default, French accent and all. The Row Account stands beside GitHub at sign-in — a second key on the ring, the local login sovereign as ever.
- **Chapter 0.10 — the shell rebuilt, the package made whole.** The window's shell was re-founded in Python — no Rust, nothing to compile — while the header learned to tell the truth about who is answering. Apex learned to ship as a .deb, and the field made that package honest: it declares its launcher relationship instead of colliding with it (#531), stages its payload at normalized modes with the launcher's log given a writable home (#532), and ships the shell stamp computed over its own staged payload (#533). The complete-install guarantee became the installer's law: the whole closure, on every supported OS, verified by doing — a device opened, a line synthesized — never by imports alone.
- **Her voice, whole (#552, #547, #546, #543, #553, #554).** The voice install builds on a supported Python — a per-user CPython 3.12 fetched by uv past kokoro's horizon — verifies by an actual synthesis, and writes its standing record on every outcome, so a failure is a named fact at install time (#552). One resolver probes every install tree by execution and adopts the working install by reference; the banner names the condition it finds (#547). The shipped defaults — Siwis at Speed 1.15× / Pitch 1.05× — reach the seats that stored the old ones unmarked, and a marked pick never moves (#537, #546). On a package-managed seat the updater downloads, verifies, stages — and hands off to apt in plain words on the card (#543). Speech rides a bridge-owned worker, every line whole and in order, failures named in the log (#553); and every call opens with a greeting Navi composes for the moment — or says plainly why she can't (#554).
- **Fourteen builds, verified one by one.** Everything above arrived on the Edge channel as v0.9.0e through v0.10.6e, each build gated on its extracted package, the line field-checked round by round on the operator's seat — the hand rebuilds of the 0.10.5 night becoming the 0.10.6 machinery, the machinery then proving itself with no hands at all. The line closes the way graduations close: the full carried campaign on the final package. The full release carries the graduation stamp — build 2026-12-06.107, build sequence 107 — the v0.10.6e tree with its identity flipped, and nothing else changed.

## 0.10.6

Release tag: v0.10.6e — the last
Edge before Stable. Six items,
every one of them found live on
the operator's seat during the
v0.10.5e field test the same
night: the voice install, the
voice resolution, the defaults
migration, the updater, the
spoken-reply latch, and the
call greeting. Nothing else
enters this build. Stable stays
v0.8.0 until the operator's
field verdict on this build;
this is an Edge prerelease.

- Her voice builds on a
  supported Python (#552).
  kokoro publishes nothing pip
  can install on Python 3.13+
  (Requires-Python <3.13); a
  seat whose system Python is
  past that horizon got an
  empty venv and no word about
  it anywhere. The installer's
  voice step now judges the
  Python first: past the
  horizon, it fetches a
  per-user CPython 3.12 with uv
  and builds the venv on it —
  the road walked by hand on
  the operator's seat the night
  this was filed. A venv already
  standing past the horizon is
  rebuilt, never pip-repaired.
  Verification is the
  complete-install guarantee:
  the engines import, a test
  clip decodes, a real line
  SYNTHESIZES, the venv's pip
  executes, and the output
  device is opened — its
  verdict recorded by name.
  And every outcome of the
  voice step writes its record
  (voice/voice-install-state
  .json): a failed install is a
  named, standing fact the
  settings banner reads, not
  an empty venv discovered
  weeks later.

- One voice-resolution truth
  across trees (#547). A seat
  can hold two install trees
  (the per-user zip tree, the
  system .deb tree); her voice
  may stand in either, and the
  .deb tree's empty voice
  skeleton hid a working
  install one tree over while
  the banner blamed "the
  Python running this bridge"
  and prescribed a system-pip
  install. Now one resolver
  probes every tree by
  EXECUTION — the venv's own
  Python imports the engines,
  or it doesn't — and the
  status surface, the banner,
  the recorder's refusals, the
  synthesis path, and start.sh
  (which launches the bridge on
  the winning venv's Python)
  all read that one truth. The
  banner names the condition
  actually found — no install
  anywhere, an install in the
  other tree, an install
  present but broken, an
  install that failed at a
  named step — and prescribes
  the remedy that matches. The
  installer adopts a working
  sibling install instead of
  building a second one. A
  hand-made symlink between
  the trees keeps working and
  is no longer needed.

- Her default speed and pitch
  reach the seats that carry
  the old ones (#546). The
  shipped defaults have been
  1.15× / 1.05× since v0.10.5e,
  but a stored 1.00 / 1.00
  written by an older build
  stood forever — resolution
  defaults only reach seats
  that never stored a value.
  The unmarked-default doctrine
  (#537) now covers prosody:
  a stored rate/pitch equal to
  the old factory default with
  no choice marked migrates,
  in resolution and persisted
  at first start; a deliberate
  pick — marked rate_chosen /
  pitch_chosen by any save
  that carries the field —
  never moves, even a
  deliberate 1.00.

- The in-app updater on .deb
  seats (#543). Pulling an
  update from inside the app
  died at staging:
  Permission denied on
  /opt/.apex-apply-stage —
  the stage home stood beside
  a root-owned tree while the
  bridge runs as the operator.
  The stage home is now
  resolved by execution probe:
  the sibling ground when this
  process can actually write
  there, else the operator's
  state home (XDG_STATE_HOME,
  else ~/.local/state) under
  navi-apex/apply-stage. And
  on a package-managed tree
  the updater hands off
  honestly: the package is
  downloaded, verified, and
  staged, then the record
  closes as a HANDOFF — the
  Updater card names the apt
  road (sudo apt update &&
  sudo apt install navi-apex)
  as this seat's update act,
  from the check itself. No
  process dies on a root-owned
  path; no tree dpkg owns is
  swapped behind its back.

- She keeps speaking (#553).
  Spoken replies were
  fire-and-forget: one shared
  default-stream play(), a
  success verdict returned
  before a frame was confirmed
  played, and that verdict
  rendered by no surface — so
  when a seat's audio stack
  took the first reply and
  dropped the rest, nothing
  anywhere said so. (Synthesis
  was never the latch: three
  consecutive full syntheses
  through the shipped path,
  proven at the bake.)
  Playback is now a managed
  lifecycle: one bridge-owned
  speech worker plays every
  line whole and in order on
  a stream it opens, writes
  to completion, and closes;
  failures are named in the
  bridge's log. The page
  renders a spoken refusal
  under the reply, and the
  call panel's per-sentence
  playback promise always
  settles, so one stuck clip
  can never silence the rest
  of a reply again.

- The call greeting is hers
  (#554). Pressing Call used
  to open with a canned line
  written into the page. It
  now opens with a greeting
  Navi generates — a real
  model turn in persona,
  composed for the moment:
  the hour, the operator, the
  standing thread — spoken
  aloud as the call's first
  utterance and filed as its
  first turn. Consecutive
  calls greet differently;
  every call greets. If her
  engine can't compose (dark,
  unchosen, a silent lender),
  the call surface says so in
  plain words and opens in
  text — no fake hello is
  ever filed in her name.

## 0.10.5

Release tag: v0.10.5e — by their
right names. Five items, frozen
scope, one thread: things on the
seat get called by the names they
actually have. Stable stays
v0.8.0; this is an Edge
prerelease.

- The Siwis migration fires
  through the real serving path
  (#537). v0.10.4e's migration
  read only the nested voice
  shape — the one every build's
  writer produces — and on the
  operator's seat it did not
  fire. Reconstructed through the
  page's own road (fixture config
  → load_config → voice_status):
  the flat API shape (a voice.json
  restored verbatim, a hand
  plant) was invisible to the old
  reader, which also lost the
  seat's stored rate and pitch;
  a bare-string voice section or
  tts crashed the old reader
  outright. The reader now
  normalizes every shape before
  judging, the chosen mark is
  honored in every shape, and
  the migration is persisted at
  first start — the file itself
  converges, so backups and sync
  converge with it. The
  two-trees half: a starting
  bridge's takeover claim was
  written only into its own
  tree's pid file, which an
  incumbent running from the
  other tree never reads; the
  claim now lands in the
  incumbent's own tree too.
  Named remainders stand in the
  release notes (a still-running
  old supervisor; a voice chosen
  under 0.10.4e stands; a launch
  that never happens).
- The PTT recorder runs under
  the voice venv's Python
  (#512). The shell looked only
  beside itself; the .deb's tree
  carries no venv, so the
  recorder ran under the system
  Python — no sounddevice —
  while the seat's healthy venv
  sat unconsulted in the
  per-user tree. The resolution
  now searches both trees and
  probes each candidate by
  execution. The import failure
  has its own exit code (6), and
  the banner composes its remedy
  from the detected condition:
  no venv on the seat (install),
  or a venv whose Python cannot
  import the package (the venv
  is the broken part). The
  bridge-side twin message names
  its condition the same way.
  Also in: capture stats logged
  BEFORE transcription, and the
  bridge recorder's stream close
  runs outside the lock under a
  watchdog — a hanging PortAudio
  stop is abandoned in words,
  never a wedge. The bench's
  fake device learned to HANG:
  the same stop takes 60 s
  against the old bridge and
  answers in the watchdog's span
  here.
- A Row Account misconfiguration
  is named at home (#538). The
  house app's client id — a
  public PKCE identifier — ships
  as the expected default. A
  seat configured for a different
  application (the field case:
  the Rockport app's id) is
  named on the sign-in card
  before any browser opens,
  sign-in refuses to start under
  the mismatch before any
  passport-office traffic, and a
  settings save cannot move the
  id silently — it refuses by
  name unless the operator
  confirms deliberately. GitHub
  sign-in and the local login
  are untouched.
- Her shipped voice defaults are
  Siwis at Speed 1.15×, Pitch
  1.05× (the operator's ruling).
  Bridge defaults and the page's
  fallback configs agree.
  Defaults only — a stored value
  always outranks them and is
  never migrated.
- The warning family speaks the
  Row palette. The default
  theme's warning tones are now
  amber #FFB454 and danger
  #E05C6B, and every raw warning
  hex in the page (200+ call
  sites) speaks through the
  theme variables — no raw
  yellow text anywhere in the
  warning family. A palette
  assertion benches it over the
  shipped page.

Gates: full regression 846/846
on the candidate and on the
shipped zip's own tree; install
self-check OK (build
2026-12-06.105, seq 105); the
.deb gates (mode audit A1–A10,
clean-root stamp verdict,
bare-root overwrite verdict)
green. Every new item gate ran
red against v0.10.4e first.
#537, #512 and #538 close with
this release.

## 0.10.4

Release tag: v0.10.4e — the last
unfucked build. The .deb fix:
v0.10.3e's code was field-proven
on the operator's seat — the
window popped — but its .deb
could not be installed or run
cleanly on any seat. Three
packaging defects, all filed
from the field (#531, #532,
#533), are this build's whole
scope; the shell sources are
untouched. Stable stays v0.8.0;
this is an Edge prerelease.

- The .deb declares its desktop
  file (#531). navi-apex ships
  /usr/share/applications/
  navi-apex.desktop, and
  rowhouse-firstrun 1.2.1 ships
  the same path, so dpkg refused
  the install on every Rowhouse
  seat. The control now declares
  Replaces: rowhouse-firstrun
  (<< 1.2.2): the launcher is
  navi-apex's to own, and the
  claim lapses at the firstrun
  version that drops its copy —
  Rowhouse 1.2.2 carries that
  side of the fix. No Breaks:
  firstrun does not malfunction
  with navi-apex owning the
  file (the two copies are the
  same launcher), and a Breaks
  would force an unreviewed
  removal of a system package
  on every seat as the price of
  installing Apex.
- The .deb stages its payload
  normalized (#532). The 0.10.3
  .deb faithfully reproduced its
  setgid staging tree —
  root:nogroup, directories
  2770, files 0660 — and the
  installed tree stood
  root-locked on every seat.
  The .deb build now stages
  from the shipped zip and
  normalizes the whole table
  (root:root; dirs 755; files
  644; the artifact's
  executables 755). A mode
  audit unpacks the BUILT .deb
  and asserts the table: no
  path group-locked or
  other-less, every
  zip-executable +x, every
  zip-readable file readable.
  Red against the 0.10.3 .deb,
  green against this one.
- The launcher's log finds a
  writable home (#532, the
  field addendum). start.sh
  wrote start.log beside
  itself; against a root-owned
  tree every log line died on
  the same Permission denied
  and no log was ever kept.
  The launcher now probes the
  beside-itself log once: when
  it cannot be opened, the log
  moves to the operator's state
  dir (XDG_STATE_HOME, else
  ~/.local/state) and the move
  is said once — on the
  terminal and as the fallback
  log's first line. A writable
  tree behaves exactly as
  before. The pyshell bench
  gains section W, which runs
  the launcher whole against
  an unopenable log; the
  v0.10.3e launcher fails it
  the field's way, one
  redirect error per line.
- The .deb ships its stamp
  (#533). The verify-and-stamp
  lives in install.sh, which a
  dpkg install never runs, so
  the apt-installed tree stood
  unstamped and the launcher
  refused its own shell as
  STALE on every clean apt
  install. The stamp is a pure
  function of the payload
  bytes, and the payload is
  the artifact's own files,
  carried by dpkg itself — so
  the .deb build computes
  shell_sources_hash over the
  exact staged payload and
  ships navi-apex-shell.stamp
  in the package. A clean-root
  gate unpacks the built .deb
  and requires the launcher's
  own verdict (shell_is_current:
  current) with no installer
  run and no hand-minting. Red
  against the 0.10.3 .deb,
  green against this one.
- Owner rider (Alex, 2026-12-05,
  a mid-flight amendment — not
  one of the three defects):
  her French voice is the
  shipped default. A fresh
  seat's voice now resolves to
  ff_siwis (Siwis, the
  catalogue's French female) —
  VOICE_DEFAULTS in the bridge,
  the page's fallback configs,
  its "Default:" note, and the
  in-app docs all say the
  same. Amended the same night
  on the operator's own seat
  evidence (his config carried
  Isabella, the old factory
  default): a stored voice
  equal to the old default is
  no active choice and
  MIGRATES to the French
  default; a config holding
  any other voice — an actual
  selection — is untouched,
  and an active pick is marked
  (voice_chosen) so even a
  deliberate Isabella stands.
  The PTT bench gains section
  V (five legs: fresh,
  migration, non-default,
  gap-fill, deliberate pick),
  red against v0.10.3e, green
  here. Full regression
  802/802 (pyshell 91, +5 new;
  ptt_bridge 36, +5 new).

## 0.10.3

Release tag: v0.10.3e — the
un-un-un-unfucked build. A
single-defect-class patch: v0.10.2e's
window verified OK on a WebKitGTK
6.0 seat — the loader fix was real —
and then died at first view
construction on a renamed enum
(#527). The audit this time was run
against the real GIR catalogues of
both backends, and it found a second
instance of the same class waiting
one step later. Stable stays v0.8.0;
this is an Edge prerelease.

- The frames enum resolves by
  capability (#527). _make_view read
  WebKit.UserScriptInjectedFrames
  unconditionally; WebKitGTK 6.0
  renamed it UserContentInjectedFrames,
  and current 4.1 typelibs carry only
  the new name too (the 2.46 GIRs are
  the evidence) — so the old name
  survives only on legacy 4.1 seats.
  The shell now tries the current
  name first and the legacy name as
  fallback, and names the refusal if
  a namespace carries neither.
- Downloads ride the object that
  carries the signal. 6.0 moved
  download-started from the web
  context to the network session;
  the old connect would have raised
  on the 6.0 context immediately
  after the enum fix. The shell
  connects to the view's network
  session where the backend offers
  one, the context otherwise.
- The parity bench that would have
  caught this. The pyshell bench
  gains section C: its fake gi is
  built from the real GIR catalogues
  (tests/gi_catalogues/, extracted
  from the gir1.2-webkit-6.0 and
  gir1.2-webkit2-4.1 GIR XML with
  provenance recorded) and the
  shell's whole view-construction
  path runs against each backend.
  The v0.10.2e code dies there with
  the field's verbatim AttributeError;
  the audit's findings are pinned as
  standing facts (C4) so a future
  rename benches red instead of
  crashing a seat. Full regression
  792/792 (pyshell 86, +29 new).

## 0.10.2

Release tag: v0.10.2e — the
un-un-unfucked build. A two-defect
patch, both defects field-proven on
Alex's seat within the hour after
v0.10.1e shipped. The window's loader
chose correctly and then could not
load what it chose (#523); and the
updater's own pull left the tree it
had just installed unstamped, so the
launcher refused it as stale (#522).
Stable stays v0.8.0; this is an Edge
prerelease.

- The loader loads by import (#523).
  v0.10.1e's load step imported the
  gi.repository package and then read
  the namespaces off it with getattr —
  but importing the package does not
  load its submodules, and on real
  PyGObject the bare getattr does not
  resolve them: the loader died with
  "module 'gi.repository' has no
  attribute 'Gtk'" on the first seat
  that carried the pair it chose.
  Each namespace is now loaded by
  importing its submodule —
  importlib.import_module(
  "gi.repository." + ns) — the road
  that loads it. GIRepository itself
  is reached the same way, versioned
  first (gi.require_version(
  "GIRepository", "2.0")), which also
  silences the PyGIWarning the bare
  access printed on the field seat.

- The bench's fake gi was part of the
  defect: it resolved getattr happily,
  so the seam passed while the real
  import died. The fake now models
  real PyGObject semantics — a
  namespace is not an attribute of
  gi.repository until its submodule
  is imported, and the submodule
  import is what loads it. Against
  that fake the v0.10.1e loader
  benches RED with the field seat's
  own words; the new loader benches
  green (B6).

- One stamp contract, every path
  (#522). The installer's
  verify-and-stamp of the shell
  sources was skipped whole under
  the headless determination — and
  the updater's apply path always
  runs the installer under that
  determination (a boot-startup seat
  implies it; a detached environment
  detects it), so no in-app pull
  could ever stamp the shell sources
  its own tree carried. The probe is
  display-free — it loads the
  runtime's imports and reads the
  shim, it opens nothing — so it now
  runs on every install, headless or
  not, and writes the stamp on a
  verified probe exactly as a headed
  install does. The determination
  still governs what it should:
  whether a window is OWED (the
  owed-window ledger never fires on
  a headless seat) and the menu
  entry. Where the probe fails on a
  headless install the failure is
  named as a missing runtime, not a
  failed install, and nothing is
  stamped.

- Benches: pyshell grows B6 (the
  chosen pair arrives by submodule
  import), T6 (the three
  implementations of the one hash —
  install.sh's, start.sh's, and the
  apply helper's — pinned to the
  same digest over one fixture tree),
  and U1–U4 (the updater-applied
  install run whole: the real
  install.sh invoked as the apply
  path invokes it over an existing
  seat, the seat stamped by the run
  itself, then start.sh run whole
  launching the shell — no STALE
  refusal, no browser fallback).
  Both defects carry red-to-green
  evidence against the v0.10.1e code
  path in the build record. Honest
  level, unchanged: the sandbox has
  no PyGObject and no display, so
  the window opening on Alex's seat
  is the field proof this patch
  exists to earn — named as owed,
  not claimed.

## 0.10.1

Release tag: v0.10.1e — the
un-unfucked build. A one-defect patch
for #518: on the operator's seat the
v0.10.0e window never opened — Apex
launched in the browser instead, and
start.sh exited in silence. The root
cause was in the Python shell's
backend loader, not the seat. It
required a "WebKitGtk" namespace that
does not exist (the WebKitGTK 6.0 GIR
namespace is "WebKit"), so the GTK 4
backend could never load anywhere;
and it pinned Gtk 4.0 before that
failure, so on any seat carrying a
Gtk 4.0 typelib the GTK 3 fallback
died on the pin — and the fallback's
error, not the real one, is what the
refusal reported, prescribing a cure
(install the pairs) that could not
cure it. The seat installed the
complete 6.0 pair and the refusal was
byte-identical. Stable stays v0.8.0;
this is an Edge prerelease.

- The loader is rebuilt. It reads the
  seat's typelib catalogue without
  require_version — looking never
  pins a namespace — chooses the
  first complete pair in preference
  order (GTK 4 / WebKit 6.0, then
  GTK 3 / WebKit2 4.1), and requires
  that pair exactly once. Where the
  catalogue cannot be enumerated,
  each pair is probed in an isolated
  subprocess. A refusal names the
  seat's real state: which pairs are
  complete and which exact typelibs
  are missing, or the chosen pair's
  real load failure — never a
  fallback's mask.

- The WebKit 6.0 path is audited
  against the real API: the namespace
  itself; script-message-received,
  which in 6.0 hands the handler the
  JSC value directly (no
  get_js_value() wrapper) — the
  handler takes either shape; and
  _run_js, which branches on the
  chosen backend (evaluate_javascript
  with the 6.0 signature on GTK 4,
  run_javascript on GTK 3).

- start.sh's window step always
  speaks. Before the launch it runs
  the shell's own --verify probe and
  speaks its verdict: a refusal is
  echoed to the terminal (the shell's
  own words) as well as the log, and
  the browser fallback follows it;
  the stale-stamp and no-shell paths
  speak on the terminal too.

- Benches: pyshell 50/50 — the
  backend decisions B1–B5 (the four
  #518 seats under a fake gi, plus
  the chosen-pair-fails case), the
  6.0 call shapes D11–D13, and the
  launcher bench R0–R5 (start.sh run
  whole against a fake seat with an
  adopted bridge). Full regression
  756/756 on the candidate and on the
  extracted artifact; self-check OK
  (build 2026-12-05.101, seq 101).
  Honest level: the build sandbox has
  no PyGObject and no display, so the
  window opening on the operator's
  mixed seat is the field proof this
  patch exists to earn — named as
  owed in the follow-ups issue, not
  claimed. #518 closes with this
  release, its fix shipped and
  benched.

- The .deb is rebuilt for 0.10.1
  (Depends offers either backend
  pair) and staged in the release
  packet with its publish script,
  superseding the 0.10.0 packet's
  staged .deb; the apt publish still
  rides the Rowhouse 1.2.1 publish.

## 0.10.0

Release tag: v0.10.0e — the unfucked
build. The standalone window's shell is
Python now. The Tauri/Rust shell that
stood from the first window build
through v0.9.6e is retired, and with it
the three costs it kept charging: the
ACL gate that made the dashboard a
remote origin in its own house
(v0.9.5e), the per-seat Rust toolchain
and twelve-module development closure
the installer carried only to compile
it, and the stale-binary failure class
(#233) that a stamp on a compiled
binary could never fully close. The
new shell is shell/apex_shell.py —
PyGObject over the seat's own
WebKitGTK — verified by the installer,
stamped over its sources, and run with
python3. There is no shell binary and
nothing to compile. Stable stays
v0.8.0; this is an Edge prerelease.

- The window does everything the old
  shell did. Main window, the Docs
  pop-out as its own window with "Pop
  back in" docking, GitHub windows,
  external links handed to the OS
  browser, downloads, single instance.
  The page's invoke door stands up
  unchanged: an injected shim serves
  window.__TAURI__.core.invoke over
  WebKit's script-message handler, so
  the dashboard's shell contract works
  with no ACL and no capability files —
  and a refused invoke still rejects
  with the shell's own words, named on
  the card (the v0.9.5e doctrine).

- The header stops lying (#514). The
  bridge's /api/status carried the key
  "engine" twice: the v0.9.1e summary
  payload was silently overwritten by
  the older compute payload, so the
  page judged presence and CLI mode
  from a payload missing the fields
  they read — painting "her model is
  disconnected" and the command-line
  banner over a live Mesh borrow. The
  status now carries one engine
  summary (the compute payload rides
  its own key) with an "effective"
  state — local-serving, mesh-serving,
  mesh-joining, mesh-down, local-down,
  none — and the page judges presence,
  banners, the CLI-mode banner, and
  the send gate from that one state.
  The CLI banner appears only when
  typing truly reaches the shell, and
  its copy names the actual state and
  remedy.

- The installer sheds the compiler.
  The Rust toolchain fetch is gone;
  the system step installs runtime
  libraries only (python3-gi and the
  WebKitGTK introspection family).
  The window step verifies the runtime
  loads and stamps the shell sources —
  read back before believed — and
  prints the proof line: no compiler
  on this seat is needed, and none is
  fetched. A leftover Rust-shell binary
  in an upgraded tree is retired aside,
  never deleted. The owed-window
  ledger (#237) stands unchanged: a
  window owed and not verified fails
  the apply by name.

- Push-to-talk gets a third road. In
  the Python shell's window, capture
  is the shell's own: shell_ptt_start /
  shell_ptt_stop run a short-lived
  recorder helper that records the OS
  default source, is stopped by flag
  file under a watchdog (a signal,
  never a blocking call against its
  own callback), and posts the WAV to
  the bridge's /api/voice/stt. Neither
  the webview's MediaRecorder (the
  v0.9.5e-era zero-byte wound) nor the
  bridge's recorder (the v0.9.6e
  stop-wedge, #512) is on that road.
  Every refusal on it is named at the
  press. #512 stays open: the road is
  built and benched at the seam; the
  real-device transcription proof is
  the operator's field verdict.

- Apex ships as a .deb as well as the
  zip: one tree, two packages. The
  .deb carries proper Depends on the
  Python/WebKitGTK runtime family and
  publishes to the house apt channel
  beside the rowhouse-* packages.

- Benches: 742/742 on the candidate
  and on the extracted artifact
  (self-check OK). New: pyshell 36/36 —
  the real shell module imported and
  driven (the pure decisions, the whole
  invoke door, the PTT state machine
  at its seams, the shim's contract
  under Node, the stamp contract);
  presented_state 20/20 — the
  effective verdict over all six
  states, the summary from the
  bridge's own evidence seams, and
  the duplicate-key regression guard;
  the page harness gains the two
  shell-PTT scenarios and the five
  presented-state scenarios
  (send_path 229/229). The bench
  caught one real defect on the way:
  a missing PyGObject raised an
  uncaught traceback where the shell's
  named BackendUnavailable belonged;
  fixed in the shell. Honest level:
  the build sandbox has no PyGObject
  and no display, so the window
  opening on Wayland, the pop-out
  clicked through, and a real-device
  PTT transcription are NOT PRODUCED
  there — they are the operator's
  field proofs on the pull, named in
  the release notes, never claimed.
