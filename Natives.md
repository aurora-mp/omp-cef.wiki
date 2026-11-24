# Natives

This page documents the Pawn natives exposed by `cef.inc`.

## Initialization and resources

### `CEF_PlayerHasPlugin`

```pawn
native bool:CEF_PlayerHasPlugin(playerid);
```

Returns whether a player has successfully completed the CEF handshake.

### `CEF_AddResource`

```pawn
native CEF_AddResource(const resourceName[]);
```

Registers a resource directory from:

```txt
scriptfiles/cef/<resourceName>/
```

Call this during startup, before players need the resource.

## Browser creation

### `CEF_CreateBrowser`

```pawn
native CEF_CreateBrowser(playerid, browserid, const url[], bool:focused, bool:controls_chat = true, Float:width = 0.0, Float:height = 0.0);
```

Creates an Overlay2D browser.

Parameters:

| Parameter | Meaning |
|---|---|
| `playerid` | Player who receives the browser. |
| `browserid` | Unique browser ID for that player. |
| `url` | URL to load. Use `http://cef/...` for packaged resources. |
| `focused` | Whether the browser receives focus. |
| `controls_chat` | Whether chat input is controlled while typing in HTML inputs. |
| `width` | Browser viewport width. `0.0` uses default/fullscreen behavior. |
| `height` | Browser viewport height. `0.0` uses default/fullscreen behavior. |

### `CEF_CreateWorld2DBrowser`

```pawn
native CEF_CreateWorld2DBrowser(playerid, browserid, const url[], Float:worldX, Float:worldY, Float:worldZ, Float:width = 0.0, Float:height = 0.0, Float:offsetZ = 0.0, Float:pivotX = 0.0, Float:pivotY = 0.0);
```

Creates a browser whose screen position is projected from a world coordinate.

### `CEF_CreateWorldBrowser`

```pawn
native CEF_CreateWorldBrowser(playerid, browserid, const url[], const textureName[], Float:width, Float:height);
```

Creates a WorldObject3D browser that can replace an object texture.

Attach it with:

```pawn
CEF_AttachBrowserToObject(playerid, browserid, objectid);
```

## Browser lifecycle

### `CEF_SetBrowserVisible`

```pawn
native CEF_SetBrowserVisible(playerid, browserid, bool:visible);
```

Shows or hides an existing browser.

### `CEF_DestroyBrowser`

```pawn
native CEF_DestroyBrowser(playerid, browserid);
```

Destroys a browser instance.

### `CEF_ReloadBrowser`

```pawn
native CEF_ReloadBrowser(playerid, browserid, bool:ignore_cache = false);
```

Reloads the current page.

### `CEF_LoadUrl`

```pawn
native CEF_LoadUrl(playerid, browserid, const url[]);
```

Loads a new URL in an existing browser without destroying/recreating it.

Example:

```pawn
CEF_LoadUrl(playerid, 1000, "http://cef/demo/empty.html");
```

### `CEF_EnableDevTools`

```pawn
native CEF_EnableDevTools(playerid, browserid, bool:enabled);
```

Shows or hides Chromium DevTools for a browser.

## WorldObject3D attachment

### `CEF_AttachBrowserToObject`

```pawn
native CEF_AttachBrowserToObject(playerid, browserid, objectid);
```

Attaches a WorldObject3D browser to an object.

### `CEF_DetachBrowserFromObject`

```pawn
native CEF_DetachBrowserFromObject(playerid, browserid, objectid);
```

Detaches a WorldObject3D browser from an object.

### `CEF_SetWorld2DBrowserPos`

```pawn
native CEF_SetWorld2DBrowserPos(playerid, browserid, Float:worldX, Float:worldY, Float:worldZ);
```

Updates the world coordinate used by a World2D browser.

## Events

### `CEF_RegisterEvent`

```pawn
native CEF_RegisterEvent(const eventName[], const callback[], E_CEF_ARGUMENT_TYPE:...);
```

Registers a JavaScript -> Pawn event.

### `CEF_EmitEvent`

```pawn
native CEF_EmitEvent(playerid, browserid, const eventName[], {E_CEF_ARGUMENT_TYPE, Float, _}:...);
```

Emits a Pawn -> JavaScript event.

Argument helpers:

```pawn
CEF_STR("text")
CEF_INT(123)
CEF_FLOAT(12.5)
CEF_BOOL(true)
```

## Audio

### `CEF_SetBrowserMuted`

```pawn
native CEF_SetBrowserMuted(playerid, browserid, bool:mute);
```

### `CEF_SetBrowserAudioMode`

```pawn
native CEF_SetBrowserAudioMode(playerid, browserid, E_CEF_AUDIO_MODE:mode);
```

### `CEF_SetBrowserAudioSettings`

```pawn
native CEF_SetBrowserAudioSettings(playerid, browserid, Float:max_distance, Float:reference_distance);
```

## Focus and input

### `CEF_FocusBrowser`

```pawn
native CEF_FocusBrowser(playerid, id, bool:focused);
```

### `CEF_ToggleChatInput`

```pawn
native CEF_ToggleChatInput(playerid, bool:toggle);
```

### `CEF_IsChatInputOpen`

```pawn
native CEF_IsChatInputOpen(playerid);
```

### `CEF_EnableKey`

```pawn
native CEF_EnableKey(playerid, key, bool:enabled);
```

### `CEF_SetKeyCapture`

```pawn
native CEF_SetKeyCapture(playerid, bool:enabled);
```

## HUD and utilities

### `CEF_ToggleHudComponent`

```pawn
native CEF_ToggleHudComponent(playerid, E_HUD_COMPONENT:componentid, bool:toggle);
```

### `CEF_ToggleSpawnScreen`

```pawn
native CEF_ToggleSpawnScreen(playerid, bool:toggle);
```

### `CEF_ClearChat`

```pawn
native CEF_ClearChat(playerid);
```

### `CEF_ExitGame`

```pawn
native CEF_ExitGame(playerid);
```

### `CEF_SetEscapeMenuMode`

```pawn
native CEF_SetEscapeMenuMode(playerid, E_CEF_ESCAPE_MENU_MODE:mode);
```

### `CEF_SetPlayerListMode`

```pawn
native CEF_SetPlayerListMode(playerid, E_CEF_PLAYER_LIST_MODE:mode);
```

Modes: `CEF_PLAYER_LIST_DEFAULT`, `CEF_PLAYER_LIST_DISABLED`, `CEF_PLAYER_LIST_CUSTOM`. In custom mode, browsers receive `cef:player_list(visible)`.
