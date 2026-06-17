# omp-cef

### Client/Server CEF plugin for open.mp / SA-MP

## Start here

| Page | Purpose |
|---|---|
| [[What is omp-cef?|What-is-omp-cef]] | High-level overview and architecture. |

## Important convention

Local CEF resources use the plugin HTTP scheme:

```txt
http://cef/<resource_name>/<file>
```

Example:

```pawn
CEF_CreateBrowser(playerid, 1000, "http://cef/demo/index.html", false);
```

Do **not** use `cef://...` for packaged resources.

## Repository layout

```txt
src/
  client/          # injected client plugin: CEF OSR, DirectX9, SA-MP hooks
  server/
    common/        # shared server-side networking/resources/protocol
    omp/           # open.mp component integration
    samp/          # SA-MP plugin integration
  shared/          # shared protocol/types/utilities
```
