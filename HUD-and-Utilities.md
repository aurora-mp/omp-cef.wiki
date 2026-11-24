# HUD and Utilities

The plugin exposes several utility natives useful for CEF-based interfaces.

## Toggle GTA HUD components

```pawn
CEF_ToggleHudComponent(playerid, E_HUD_COMPONENT:componentid, bool:toggle);
```

Components:

```pawn
enum E_HUD_COMPONENT
{
    HUD_COMPONENT_ALL,
    HUD_COMPONENT_AMMO,
    HUD_COMPONENT_ARMOUR,
    HUD_COMPONENT_BREATH,
    HUD_COMPONENT_CROSSHAIR,
    HUD_COMPONENT_HEALTH,
    HUD_COMPONENT_MONEY,
    HUD_COMPONENT_RADAR,
    HUD_COMPONENT_WANTED_STARS,
    HUD_COMPONENT_WEAPON
};
```

Example:

```pawn
CEF_ToggleHudComponent(playerid, HUD_COMPONENT_RADAR, false);
CEF_ToggleHudComponent(playerid, HUD_COMPONENT_MONEY, false);
```

## Toggle spawn screen

```pawn
CEF_ToggleSpawnScreen(playerid, false);
```

Useful for fully custom login/character selection screens without the "Spawn button".

## Clear chat

```pawn
CEF_ClearChat(playerid);
```

This clears the chat client-side without spamming empty `SendClientMessage` calls.

## Exit game

```pawn
CEF_ExitGame(playerid);
```

Use carefully. This forcibly exits the game for the target player.

## Custom ESC menu

```pawn
CEF_SetEscapeMenuMode(playerid, CEF_ESCAPE_MENU_CUSTOM);
```

JavaScript:

```js
cef.on("cef:escape_menu", (visible) => {
    document.body.classList.toggle("pause-open", visible);
});
```

## Custom TAB player list

Replace the native SA-MP / open.mp player list (scoreboard) opened with TAB:

```pawn
CEF_SetPlayerListMode(playerid, CEF_PLAYER_LIST_CUSTOM);
```

| Mode | Behavior |
|---|---|
| `CEF_PLAYER_LIST_DEFAULT` | TAB opens the native player list (default) |
| `CEF_PLAYER_LIST_DISABLED` | TAB is consumed, nothing opens |
| `CEF_PLAYER_LIST_CUSTOM` | TAB is consumed and every browser receives `cef:player_list` |

JavaScript:

```js
cef.on("cef:player_list", (visible) => {
    document.querySelector("#scoreboard").hidden = !visible;
});
```

TAB is ignored while the player is typing in a text field of a browser.

## Player stats in JavaScript

HUD-like data (health, armour, money, weapon, speed, position…) can be read directly by the page. See [Game data in JavaScript](Game-Data).
