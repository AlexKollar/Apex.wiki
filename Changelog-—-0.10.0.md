# Changelog — 0.10.0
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
