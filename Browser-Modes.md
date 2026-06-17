# Browser Modes

`omp-cef` supports three main rendering modes.

## Overlay2D

Created with:

```pawn
CEF_CreateBrowser(playerid, browserid, url, focused, controls_chat, width, height);
```

Use for:

- HUD
- menus
- login/register screens
- phone UI
- shop/inventory UI
- full-screen panels ...

Example:

```pawn
CEF_CreateBrowser(playerid, 1000, "http://cef/demo/overlay.html", true, true);
```

## World2D

Created with:

```pawn
CEF_CreateWorld2DBrowser(playerid, browserid, url, x, y, z, width, height, offsetZ, pivotX, pivotY);
```

Use for:

- labels projected from world positions
- interaction prompts
- floating nameplates
- small panels above objects or players ...

Example:

```pawn
new Float:x, Float:y, Float:z;
GetPlayerPos(playerid, x, y, z);

CEF_CreateWorld2DBrowser(
    playerid,
    2000,
    "http://cef/demo/world2d.html",
    x + 3.0,
    y,
    z + 1.5,
    512.0,
    256.0,
    0.0,
    0.5,
    1.0
);
```

Move it later:

```pawn
CEF_SetWorld2DBrowserPos(playerid, 2000, x, y, z + 1.5);
```

## WorldObject3D

Created with:

```pawn
CEF_CreateWorldBrowser(playerid, browserid, url, textureName, width, height);
CEF_AttachBrowserToObject(playerid, browserid, objectid);
```

Use for:

- TV screens
- monitors
- billboards
- boombox
- custom interactive object surfaces ...

Example:

```pawn
new objectid = CreateObject(14772, x, y, z + 1.0, 0.0, 0.0, 0.0);

CEF_CreateWorldBrowser(
    playerid,
    3000,
    "http://cef/demo/world3d.html",
    "CJ_TV_SCREEN",
    512.0,
    256.0
);

CEF_AttachBrowserToObject(playerid, 3000, objectid);
```

## Choosing the right mode

| Requirement | Recommended mode |
|---|---|
| Full-screen UI | Overlay2D |
| HUD element fixed on screen | Overlay2D |
| Label above a player/object | World2D |
| Browser rendered on an object texture | WorldObject3D |
| Interactive website on a TV/monitor object | WorldObject3D |
| Menu with keyboard/mouse input | Overlay2D |

## Visibility

Use:

```pawn
CEF_SetBrowserVisible(playerid, browserid, false);
CEF_SetBrowserVisible(playerid, browserid, true);
```

Hidden browsers should not render. For WorldObject3D, the object should not keep receiving the last CEF texture while hidden.
