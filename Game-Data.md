# Game data in JavaScript

Some game information is available directly in the page, without going through the server.
It is read by the client every few milliseconds, so it suits HUDs, speedometers and minimaps.

## Player stats

Start polling from the page:

```js
// cef.emit("game:data:pollPlayerStats", enabled, intervalMs)
cef.emit("game:data:pollPlayerStats", true, 100);
```

- `enabled`: `true` to start, `false` to stop. Defaults to `true`.
- `intervalMs`: polling interval in milliseconds. Defaults to `50` (also used for `0` or negative values).

Receive the data. The payload is a **JSON string**:

```js
cef.on("game:data:playerStats", (json) => {
    const stats = JSON.parse(json);

    document.querySelector("#health").textContent = stats.hp;
    document.querySelector("#money").textContent = `$${stats.money}`;

    if (stats.in_vehicle) {
        document.querySelector("#speed").textContent = Math.round(stats.speed * 1.8) + " km/h";
    }
});
```

Stop polling:

```js
cef.emit("game:data:pollPlayerStats", false);
```

How updates are sent:

- An update is sent when a value changes, and at least once per second even if nothing changed.
- Polling is per browser. Each browser starts its own polling, and it stops when the browser is destroyed.
- Nothing is sent while the local player does not exist yet (before spawn, during class selection).
- These events stay in the client: they are not sent to the server.

### Payload

| Field | Type | Description |
|---|---|---|
| `hp`, `max_hp` | int | Health, maximum health |
| `arm` | int | Armour |
| `breath` | int | Underwater breath |
| `wanted` | int | Wanted level |
| `weapon` | int | Current weapon ID |
| `ammo` | int | Ammo in the current clip |
| `max_ammo` | int | Total ammo for the current weapon |
| `money` | int | Money |
| `speed` | float | Speed of the player, or of the vehicle when driving. Raw game value: multiply by `1.8` for km/h, `1.12` for mph |
| `pos` | `{x, y, z}` | World position |
| `heading` | float | Player heading, in degrees (0 to 360) |
| `camera_heading` | float | Camera heading, in degrees (0 to 360) |
| `in_vehicle` | bool | `true` when in a vehicle |
| `flags` | `{in_vehicle, aiming}` | State flags. `aiming` is `true` while aiming a weapon |
| `vehicle` | `{model, health}` | Current vehicle model ID and health. `0` when on foot |

Example:

```json
{
  "hp": 100, "max_hp": 100, "arm": 50, "breath": 1000, "wanted": 0,
  "weapon": 24, "ammo": 7, "max_ammo": 49, "money": 2500, "speed": 0.0,
  "pos": { "x": 1958.3, "y": 1343.1, "z": 15.4 },
  "heading": 270.0, "camera_heading": 268.5, "in_vehicle": false,
  "flags": { "in_vehicle": false, "aiming": false },
  "vehicle": { "model": 0, "health": 0.0 }
}
```

> Values come from the local game. Use them for display only, never to make server-side decisions (money, health, position): the server remains the source of truth.

## Native menus

When the server replaces a native menu, every browser is told when it opens or closes.

| Event | Arguments | Enabled with |
|---|---|---|
| `cef:escape_menu` | `visible` (bool) | `CEF_SetEscapeMenuMode(playerid, CEF_ESCAPE_MENU_CUSTOM)` |
| `cef:player_list` | `visible` (bool) | `CEF_SetPlayerListMode(playerid, CEF_PLAYER_LIST_CUSTOM)` |

```js
cef.on("cef:player_list", (visible) => {
    document.querySelector("#scoreboard").hidden = !visible;
});
```

See [HUD and Utilities](HUD-and-Utilities) for the server side.

## Controlling the HUD

The GTA HUD is controlled from the server, with `CEF_ToggleHudComponent`. See [HUD and Utilities](HUD-and-Utilities) and [Natives](Natives).
