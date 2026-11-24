# JS API

The browser side exposes a `cef` JavaScript bridge.

## Listen for server events

```js
cef.on("hud:update", (health, armour, money) => {
    console.log("HUD update", health, armour, money);
});
```

Pawn:

```pawn
CEF_EmitEvent(playerid, browserid, "hud:update", CEF_INT(100), CEF_INT(50), CEF_INT(2500));
```

## Emit events to Pawn

JavaScript:

```js
cef.emit("login:submit", "Neeko", "secret");
```

Pawn:

```pawn
CEF_RegisterEvent("login:submit", "OnLoginSubmit", Argument_String, Argument_String);

forward OnLoginSubmit(playerid, browserid, const username[], const password[]);
public OnLoginSubmit(playerid, browserid, const username[], const password[])
{
    printf("Login attempt from browser %d: %s", browserid, username);
    return 1;
}
```

> Registered callbacks always receive `playerid` and `browserid` first, followed by the arguments declared in `CEF_RegisterEvent`, in the same order. Pawn does not check public signatures at runtime: omitting `browserid` shifts every argument by one and silently delivers wrong values.

## Built-in events

### `cef:escape_menu`

When the server enables custom ESC mode:

```pawn
CEF_SetEscapeMenuMode(playerid, CEF_ESCAPE_MENU_CUSTOM);
```

JavaScript can listen with:

```js
cef.on("cef:escape_menu", (visible) => {
    document.body.classList.toggle("pause-open", visible);
});
```

### `cef:player_list`

When the server enables custom TAB mode:

```pawn
CEF_SetPlayerListMode(playerid, CEF_PLAYER_LIST_CUSTOM);
```

JavaScript can listen with:

```js
cef.on("cef:player_list", (visible) => {
    document.querySelector("#scoreboard").hidden = !visible;
});
```

### `game:data:playerStats`

Player stats (health, armour, money, weapon, position, vehicle…) read directly by the client, without going through the server:

```js
cef.on("game:data:playerStats", (json) => {
    const stats = JSON.parse(json);
    console.log(stats.hp, stats.money);
});

cef.emit("game:data:pollPlayerStats", true, 100);
```

See [Game data in JavaScript](Game-Data) for all fields.

## Defensive JS wrapper

For development, you can guard against loading the page in a normal browser:

```js
window.cef = window.cef || {
    on(name, callback) {
        console.warn(`[mock cef.on] ${name}`);
    },
    emit(name, ...args) {
        console.warn(`[mock cef.emit] ${name}`, args);
    }
};
```

This lets you preview UI in Chrome/Edge without crashing because `cef` is undefined.

## Recommended event bridge file

```js
// js/cef-bridge.js
export function onCef(name, callback) {
    if (!window.cef || typeof window.cef.on !== "function") {
        console.warn(`CEF bridge unavailable for event: ${name}`);
        return;
    }

    window.cef.on(name, callback);
}

export function emitCef(name, ...args) {
    if (!window.cef || typeof window.cef.emit !== "function") {
        console.warn(`CEF bridge unavailable for emit: ${name}`, args);
        return;
    }

    window.cef.emit(name, ...args);
}
```

## Server-side validation

Never trust JS events. Always validate everything in Pawn/server-side code.
