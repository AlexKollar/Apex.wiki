# Headless Auto-Start: Setup, the Wi-Fi Secret Fix, and the No-Login Boot Test

Apex's headless mode starts the bridge on boot, with no app window and nobody
logged in — so a machine can power on and simply *be on duty*: answering
locally, over DHD, and lending to the Mesh. This guide covers the one-time
setup, the one environment trap that can silently defeat it (a Wi-Fi profile
with no stored secret), and the boot test that proves the whole chain.

Everything below is a one-liner where a command is needed.

## 1. One-time setup

Boot-arming lives **in the app**. In the status column's **Servers** group,
the **Boot** row carries an **Arm at boot** button — the same control
sits in **Settings → System**, on the **Startup — at boot** card. Press
it and the app:

- registers and enables two systemd user services —
  `navi-llamafile.service` and `navi-bridge.service` (the bridge unit runs
  `start.sh --headless`) — from the templates the package ships, and
- tries to enable **lingering** for your user, which is what lets user
  services start at boot rather than at login. If linger cannot be enabled
  from the app, the row shows the exact command instead of pretending:

  ```bash
  sudo loginctl enable-linger $USER
  ```

After any action the row re-reads the system, so what it shows is what the
machine reports now — and a half-done arm shows as half-done.
**Disarm — don't start at boot** disables the units (what is running
keeps running; it just won't come up at boot) and leaves linger as it is.
Arming is a local action — it is not offered through the DHD door.

The installer remains the alternative path: run it and choose
**At system boot**, and it registers the same units and tries linger the
same way, as the initial state.

You can also start the services headlessly at any time by hand — safe over
SSH, and safe to run twice (a service already answering is adopted, never
doubled):

```bash
./start.sh --headless
```

**Check the armed state in the app, no terminal needed:** the status
column's **Servers** group carries a **Boot** row that reads the state from
the system every time it shows — *Armed — Apex comes up headless at boot*,
or *Not armed — Apex starts when you open it* — with a detail line naming
both units and the linger state (on/off), read live, never assumed.

**Reaching the machine from your own network:** if you want other devices (a
phone, a second laptop) to reach this machine without DHD, turn the
**Local server** toggle on in **Settings → System**. Off (the default), the
bridge listens only on the machine itself (`127.0.0.1:8675`); on, it answers
on the LAN on port **8675**, and anything that isn't the machine itself must
present your Apex access code first.

Verify the boot machinery from a terminal:

```bash
systemctl --user is-enabled navi-bridge.service navi-llamafile.service
loginctl show-user "$(id -un)" --property=Linger --value
```

You want `enabled` twice and `yes`. If the linger query gives you trouble,
the ground truth is the directory — your username listed means linger is on:

```bash
ls /var/lib/systemd/linger/
```

If the Boot row says **Not armed**, press **Arm at boot** on the row (or in
Settings → System) — re-running the installer and choosing **At system
boot** is the fallback if the units cannot be registered from the app. If
it is armed but linger is off, run the `enable-linger` command the row
shows, once.

## 2. The trap: a Wi-Fi profile with no stored secret

Headless Apex can only answer on a network that exists. On Pop!_OS / Ubuntu
(the netplan-backed NetworkManager stack), a Wi-Fi connection created
without a system-stored password keeps its secret in the *desktop session*.
At boot, NetworkManager asks for the secret, no session agent exists yet,
and activation fails with:

```
<warn>  no secrets: No agents were available for this request
<info>  Activation: failed for connection '<SSID>'
```

NetworkManager then backs off and retries much later — so after a reboot the
machine is dark to SSH, DHD, and the Mesh until a human logs into the
desktop, at which point everything "mysteriously" comes back at once. This
is an environment defect, not an Apex defect: the bridge started fine; the
network underneath it never arrived.

### Check whether your profile stores its secret

```bash
sudo grep -c password /etc/netplan/90-NM-*.yaml
```

- `1` or more — the password is stored in the system profile. You're clean.
- `0` — the profile is secretless. Apply the fix below.

(The netplan source file is named `90-NM-<connection-uuid>.yaml`. Wired
connections don't have this problem; it is Wi-Fi-specific.)

### The fix

Type this yourself, at the machine, with your real Wi-Fi password — never
send the password through a chat, a ticket, or a screenshot:

```bash
sudo nmcli connection modify "<SSID>" wifi-sec.psk "<your-wifi-password>"
```

On the netplan-backed stack this writes through to the netplan source file,
so the generated boot profile carries the secret and NetworkManager can
activate Wi-Fi with nobody logged in. Expect the connection to bounce once
when you apply it (an SSH session may drop; reconnect).

Verify the write landed — again without printing the secret:

```bash
sudo grep -c password /etc/netplan/90-NM-*.yaml
```

You want `1` or more now.

## 3. The verdict test (local — no DHD required)

This proves auto-start on one machine using only a phone:

1. Reboot the machine.
2. **Do not log in.** Leave the login screen completely untouched — hands
   off is the whole test. If you log in, you've proven nothing.
3. Wait about two minutes.
4. On your phone, on the *same Wi-Fi*, open:

   ```
   http://<machine-LAN-IP>:8675
   ```

   and enter your Apex access code. (Requires the **Local server** toggle
   from §1.)
5. **Pass:** Navi answers while the login screen still sits untouched. The
   node auto-fired: service up, network up, no human involved.

Wrinkle: some networks (many workplace and guest Wi-Fi setups) isolate
clients from each other, so the phone can't see the machine. Then put the
machine on your phone's hotspot instead and browse to it there — same test,
your own network.

### The remote variant

Once the local test passes, the same proof works from anywhere, through
whichever doors you've set up — from another machine, try your SSH door
and/or your DHD address after a no-login reboot:

```bash
ssh -p <your-ssh-port> <user>@<your-host>
```

If either answers with the login screen untouched, headless auto-start is
proven end to end on that machine.

## 4. If it fails

Log into the desktop — everything recovers; that recovery is itself a clue
(it means the services were waiting on something the login provided). Then
read the boot record before changing anything:

```bash
journalctl -b -u NetworkManager --no-pager | grep -i -E "no secrets|activation.*fail"
systemctl --user status navi-bridge --no-pager
```

- The `no secrets` line is present → §2's trap; apply the fix and retest.
- The bridge unit is failed or missing → the problem is in the Apex layer;
  the unit's own journal lines say why.
- Neither → note the exact boot time and what *did* answer, and file it with
  those two outputs attached. Guessing wastes more time than the journal
  takes to read.

## 5. One-liner summary

| Purpose | Command |
|---|---|
| Boot units armed? | `systemctl --user is-enabled navi-bridge.service navi-llamafile.service` |
| Linger on? | `loginctl show-user "$(id -un)" --property=Linger --value` (fallback: `ls /var/lib/systemd/linger/`) |
| Turn linger on | `sudo loginctl enable-linger $USER` |
| Wi-Fi secret stored? | `sudo grep -c password /etc/netplan/90-NM-*.yaml` |
| Store the Wi-Fi secret | `sudo nmcli connection modify "<SSID>" wifi-sec.psk "<your-wifi-password>"` |
| Bridge alive right now? | `systemctl --user status navi-bridge --no-pager` |
| Boot-time network failures | `journalctl -b -u NetworkManager --no-pager \| grep -i -E "no secrets\|activation.*fail"` |