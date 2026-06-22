# JavaScript Events

`omp-cef` supports server <-> browser event communication.

## Pawn -> JavaScript

Pawn:

```pawn
CEF_EmitEvent(playerid, browserid, "hud:update", CEF_INT(100), CEF_FLOAT(42.5), CEF_STR("hello"));
```

JavaScript:

```js
cef.on("hud:update", (health, speed, message) => {
    console.log({ health, speed, message });
});
```

## JavaScript -> Pawn

Pawn registration:

```pawn
CEF_RegisterEvent("login:submit", "OnLoginSubmit", Argument_String, Argument_String);
```

Pawn callback:

```pawn
forward OnLoginSubmit(playerid, browserid, const username[], const password[]);
public OnLoginSubmit(playerid, browserid, const username[], const password[])
{
    printf("Login submit: browserid=%d, player=%d username=%s", browserid, playerid, username);
    return 1;
}
```

JavaScript:

```js
cef.emit("login:submit", "Neeko", "secret");
```

## Argument helpers

Pawn helpers:

```pawn
CEF_STR("text")
CEF_INT(123)
CEF_FLOAT(12.5)
CEF_BOOL(true)
```

Argument enum:

```pawn
enum E_CEF_ARGUMENT_TYPE
{
    Argument_String,
    Argument_Integer,
    Argument_Float,
    Argument_Bool
};
```

## Recommended event naming

Use namespaced event names:

```txt
login:submit
login:error
hud:update
phone:open
phone:close
inventory:select
```

Avoid generic names:

```txt
click
submit
update
```

## Security notes

Treat JavaScript events as client input.

Always validate server-side:

- player state
- permissions
- distance to entity
- item ownership
- cooldowns
- value ranges
- string lengths
- ...

Never trust a CEF event just because it came from your own UI.
