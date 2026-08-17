# Running the Hermes dashboard as a systemd user service

Drop-in example for running `hermes dashboard` as a **user** service on
Linux desktops, so the dashboard comes up with your graphical session
and restarts on failure.

## Install

```sh
mkdir -p ~/.config/systemd/user
cp docs/systemd/hermes-dashboard.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now hermes-dashboard.service
```

Verify:

```sh
systemctl --user status hermes-dashboard.service
curl -sf http://127.0.0.1:9119/ >/dev/null && echo dashboard up
```

## Why `graphical-session.target` (not `default.target`)

This unit is deliberately ordered against `graphical-session.target` —
the target systemd starts once your desktop session is up — rather than
enabled against the generic `default.target`. Motivation:

- **The dashboard depends on services provided by the desktop session.**
  Clipboard ownership, the DBus session bus, and desktop portals only
  become available after the compositor / display server and its
  session-scoped helpers finish starting. On cold boot, a unit ordered
  only against `network.target` can win the race and come up while
  those services are still initialising.
- **Symptoms of losing that race are silent.** Because the missing
  pieces are session services rather than hard dependencies, the
  dashboard starts fine and most functionality works. What breaks is
  the desktop-integration surface — clipboard reads, portal-mediated
  file pickers, notifications — which fail without an error until the
  user restarts the service *after* logging in.
- **Ordering against `graphical-session.target` and marking the unit
  `PartOf=` it fixes both.** The dashboard starts only after the
  desktop session is ready to provide those services, and it stops
  cleanly when the user logs out (rather than lingering across
  sessions).

The same reasoning applies on Wayland: the compositor owns the
clipboard and hosts the portals, and it becomes available at the same
point in the startup sequence.

## What you likely want to change

- `ExecStart=%h/.local/bin/hermes dashboard` — swap for wherever your
  `hermes` binary lives (`which hermes`). Leave `%h` in place; systemd
  expands it to `$HOME` for the user running the unit.
- `Environment=HERMES_DASHBOARD_PORT=9119` — dashboard's default port.
  Delete the line to accept the default, or change it to your preferred
  port. Match any reverse-proxy / firewall configuration.

## Not for system-wide install

This is a **user** unit (`systemctl --user`,
`~/.config/systemd/user/`), not a `/etc/systemd/system/` service. The
dashboard reads per-user Hermes state under `~/.hermes/`, so running it
as root or under a different user account would just point it at the
wrong data.
