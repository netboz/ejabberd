# Onia carry-patches

These `.patch` files are the Onia-specific delta this fork carries on top of
upstream ejabberd. They are committed as separately-reviewable copies of the
commits on the `onia-26.04` branch; the branch itself is the source of truth.

| Patch | Hook | Where |
|---|---|---|
| `0001-mqtt-session-open-hook.patch` | `mqtt_session_open` | `mod_mqtt_session.erl` `handle_connect/2`, after `open_session/3`, before CONNACK |
| `0002-mqtt-session-close-hook.patch` | `mqtt_session_close` | `mod_mqtt_session.erl` `terminate/2` + `stop/2` (linger branch), after the mainline LWT publish; process-dict once-guard |

Both fire `ejabberd_hooks:run/3` host-scoped. `mqtt_session_close` carries a
canonical Reason atom: `clean | unclean | takeover | keepalive_timeout |
server_shutdown`.

This fork is **carried long-term and never PR'd upstream** (Onia
doc/architecture-h/16-scope-protocol.md §16.15). Rebases onto a new upstream
tag happen inside this repo; re-verify the two patches apply and re-check the
`#state{}` record layout that Onia's `onbrater_mqtt_session_compat.hrl` pins.
