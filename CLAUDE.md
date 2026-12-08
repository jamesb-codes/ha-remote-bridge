# Remote Bridge: notes for working on this repo

## Rules
- `custom_components/remote_bridge/protocol/` must not import Home Assistant. It must also run standalone: `PYTHONPATH=custom_components/remote_bridge python -m protocol.dev --name "Test TV" -v`.
- Don't guess protocol bytes. Every constant gets a source in `docs/protocol-notes.md`, which uses pyatv and atv-core as references.
- Don't use "Apple" or "Apple TV" in user-facing names (trademark).
- Commit per change with a `CHANGELOG.md` entry, bump `manifest.json` `version`, and tag a release (`vX.Y.Z`) so HACS sees it.
- Ask James to test on his iPhone for anything touching pairing or discovery. Tests can't prove Control Center behaviour.

## Environment
- Python 3.14 via uv. Two venvs:
  - `.venv`: HA 2026.10.x
  - `.venv-ha2609`: HA 2026.9.x, the minimum in `hacs.json`
- Run the tests in **both**: `.venv/bin/pytest` and `.venv-ha2609/bin/pytest`.
- Pin `srptools==1.0.1`; 2.x breaks pyatv, which is the test client.
- HA tests block sockets. Protocol tests opt in with `socket_enabled`; config-flow tests patch out setup; the zeroconf fixture is autouse.

## Lessons from real bugs
- Bind IPv4 only (`0.0.0.0`). A dual-stack bind gave IPv4 and IPv6 different ports, and the iPhone couldn't connect. Only a LAN test found this.
- Pairing callbacks run in an executor thread, so marshal them onto the loop (`pending_pin` / `new_client`, `call_soon_threadsafe`).
- Redact `_systemInfo`, `PublishPresenceEvent` and `SwitchActiveUserAccountEvent` from logs, because they contain the iCloud email and the app list.
- Flush the store on unload, or the remembered port is lost across reloads.
- Import from the package root (e.g. `homeassistant.components.binary_sensor`) for compatibility with HA 2026.9.
- `server.stop()` mustn't await `wait_closed()`; drain late accepts instead.
- Options pages apply live via the update listener, with no reload, so phones stay connected.

## iPhone facts (iOS 27.0.1)
- The Companion advert alone is enough for discovery.
- Mute arrives as `_hidC` 18 and power as `_hidC` 19.
- A long TV-button press arrives as down/up, and is mapped to `input/long`.
