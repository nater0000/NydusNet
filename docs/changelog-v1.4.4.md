# NydusNet v1.4.4

## Features

- **Sync listeners moved off the stock port.** The bundled Syncthing now
  binds its TCP+QUIC sync listeners on 22310+ (first free port) instead
  of the stock 22000 — a coexistence fix for machines that also run
  upstream Syncthing or NerazimNet, where whichever instance started
  second silently lost its inbound listener and degraded to
  outbound/relay-only sync.
- **Never binds 22000, even once.** On a fresh install, `syncthing
  generate` pre-creates the config before the first launch so the
  listener rewrite happens before the process ever serves; existing
  installs get the rewrite at the next start. The chosen port is reused
  while free, and relay/dynamic listener entries are preserved.

## Fixes

- **Orphaned-process cleanup works on Windows 11 24H2.** `wmic` was
  removed from Windows, so the pre-start zombie cleanup silently did
  nothing; it now uses PowerShell CIM (`Get-CimInstance
  Win32_Process`) with a `taskkill` fallback.

## Version

- Bumped to 1.4.4.
