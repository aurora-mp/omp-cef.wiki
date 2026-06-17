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
