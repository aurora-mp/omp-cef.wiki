# Installation

## Server-side

### open.mp
- Copy the component (`Cef.dll` / `Cef.so`) into `components/`.
- `config.json`:

```
{
  "cef": {
    "debug": true,
    "master_resource_key": "1234567897452369"
  }
}
```

### SA-MP
- Copy the plugin into (`Cef.dll` / `Cef.so`) `plugins/`.
- Add it to `server.cfg` (the `plugins` line).
- `server.cfg`:

```
...
cef_debug 1
cef_master_resource_key "1234567891234567"
```

---

> **Make sure any required ports are open (UDP port: Server Port + Offset 2).**

> **Make sur to set "Master Key" (16 characters) for encrypted resources**

---

## Client-side (player)

1. Copy the client plugin files into the GTA:SA root directory (`cef/` folder and `cef.asi`).
2. Check client logs (`client.log` / `debug.log` in `Documents/GTA San Andreas User Files/cef`) if the UI does not appear or the game crashes.
3. `config.json`:

```
{
  "debug": true/false
}
```
---

## UI resources

If you use a resource system (`CEF_AddResource(...)`):
- place UI under `scriptfiles/cef/<ui_name>/`
- call `CEF_AddResource("<ui_name>")` early on server startup (`OnGameModeInit`)

## Samples/Examples

### WIP