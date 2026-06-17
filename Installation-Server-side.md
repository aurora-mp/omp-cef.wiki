# Installation: Server-side

This page describes the server-side installation for open.mp and SA-MP.

## Requirements

- open.mp server or SA-MP server
- the compiled `omp-cef` server component or plugin
- UDP access to the CEF network port

## Network port

The CEF network server uses:

```txt
server_port + 2
```

Example:

```txt
SA-MP/open.mp port: 7777
CEF UDP port:      7779
```

Open this UDP port in:

- Windows Firewall
- Linux firewall (`ufw`, `iptables`, `nftables`, etc.)
- provider/cloud security groups
- Docker/Caddy/reverse-proxy networking if applicable

## open.mp installation

Copy the compiled component into:

```txt
components/
```

Example:

```txt
my-server/
  components/
    Cef.dll
```

## SA-MP installation

Copy the compiled plugin into:

```txt
plugins/
```

Example:

```txt
my-server/
  plugins/
    cef.dll
```

Then add it to your SA-MP server configuration.

## Include file

Copy the Pawn include into:

```txt
pawno/include/cef.inc
```

Or:

```txt
qawno/include/cef.inc
```

Then include it:

```pawn
#include <cef>
```

For open.mp:

```pawn
#include <open.mp>
#include <cef>
```

For SA-MP:

```pawn
#include <a_samp>
#include <cef>
```

## Resource directory

Resources must be placed under:

```txt
scriptfiles/cef/<resource_name>/
```

Example:

```txt
scriptfiles/
  cef/
    demo/
      index.html
      css/app.css
      js/app.js
```

Register the resource during startup:

```pawn
public OnGameModeInit()
{
    CEF_AddResource("demo");
    return 1;
}
```

Load the resource with:

```pawn
CEF_CreateBrowser(playerid, 1000, "http://cef/demo/index.html", false);
```

## Resource packaging

When `CEF_AddResource("demo")` is called, the server validates/packages the resource and distributes it to clients.

If the resource changes, restart the server or reload the relevant server-side logic so the resource cache can be revalidated.

## Minimal server test

```pawn
#include <open.mp>
#include <cef>

#define BROWSER_ID 1000

new bool:gCefReady[MAX_PLAYERS];

public OnGameModeInit()
{
    CEF_AddResource("demo");
    return 1;
}

public OnCefInitialize(playerid, bool:success, E_CEF_INIT_REASON:reason, const message[])
{
    gCefReady[playerid] = success;
    return 1;
}

public OnPlayerCommandText(playerid, cmdtext[])
{
    if (!strcmp(cmdtext, "/cef", true))
    {
        if (!gCefReady[playerid])
        {
            SendClientMessage(playerid, -1, "CEF is not ready yet.");
            return 1;
        }

        CEF_CreateBrowser(playerid, BROWSER_ID, "http://cef/demo/index.html", false);
        return 1;
    }

    return 0;
}
```
