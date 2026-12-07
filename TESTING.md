# Donut Manager 3.7 — validation report

Base: supplied Donut_Manager_3.6_Interactive_UI.zip. Changes are confined to interactive game menus, UI, version metadata, upgrade script and documentation. No VPN routing, credentials or network isolation changes.

## Executed in build container
- `node --test`: 98 tests passed, 0 failed (89 existing plus 9 new), Node v22.16.0.
- JavaScript syntax checks for source, public assets, scripts and tests.
- Shell script syntax checks.
- `python tests/vpn-admin-python.py`: broker tests.

New tests: inline NBT Java confirmation, manual command selection, dialog replacement and clear, cross-account protection, unsupported dialog actions, close safety, Bedrock settings form field validation, inventory capture without guessed cursor state, one manual take with server-reported state, close and serializer error protection. Tests use synthetic packets and test doubles.

## Not verified
No real Minecraft login, DonutSMP menu packet capture, native RakNet, actual installed protocol serializer, live server inventory click, browser interaction or real systemd upgrade in this environment. The target VPS upgrade invokes the existing Bedrock serializer check, now including custom form responses. Container actions additionally preflight the real serializer at runtime; they remain conditional on authoritative state. Java custom callbacks, registry-only dialogs and dynamic input dialogs are not supported. See README for limits. This release does not guarantee that the live `/tpa`, `/home` or `/settings` menus are supported; use only where clients are permitted.
