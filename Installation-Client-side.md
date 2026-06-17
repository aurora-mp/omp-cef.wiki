# Installation: Client-side

The client-side files must be installed in the GTA San Andreas directory used by SA-MP/open.mp.

## Requirements

- GTA San Andreas
- SA-MP/open.mp compatible client
- ASI loader
- the `omp-cef` client files
- the CEF runtime folder

## Expected layout

Example:

```txt
GTA San Andreas/
  cef.asi
  cef/
    client.dll
    renderer.exe
    libcef.dll
    icudtl.dat
    locales/
    resources/
    ...
```

The exact CEF runtime contents depend on the release version.

## Important notes

- `cef.asi` must be loaded by the game process.
- The `cef/` folder must be next to the game executable.
- `renderer.exe` is the CEF renderer subprocess. It is expected to run while CEF browsers are active.
- Antivirus software may block injected DLLs, ASI plugins or subprocesses. Whitelist your game directory if needed.

## First connection check

When a player joins, the server should eventually receive:

```pawn
public OnCefInitialize(playerid, bool:success, E_CEF_INIT_REASON:reason, const message[])
```

If `success` is false, inspect:

- server logs
- client logs
- firewall rules
- CEF UDP port (`server_port + 2`)
- version mismatch between client and server binaries

## Common client-side issues

### CEF never initializes

Possible causes:

- client plugin not installed
- ASI loader not installed
- wrong GTA directory
- `cef/` runtime missing
- blocked by antivirus
- CEF UDP port blocked
- client/server version mismatch
- other conflicted mods

### Browser is created but not visible

Possible causes:

- wrong resource URL
- resource not registered with `CEF_AddResource`
- browser hidden via `CEF_SetBrowserVisible`
- invalid viewport size
- transparent page with no visible content
- for WorldObject3D, browser not attached to the object
