# Input and Focus

Browser input is controlled by focus, chat control and keyboard capture settings.

## Create a focused browser

```pawn
CEF_CreateBrowser(playerid, browserid, "http://cef/demo/input.html", true, true);
```

Parameters:

```pawn
focused       // browser gets input focus immediately
controls_chat // chat input is disabled while typing in HTML inputs
```

## Change focus later

```pawn
CEF_FocusBrowser(playerid, browserid, true);
CEF_FocusBrowser(playerid, browserid, false);
```

## Chat input control

Disable/enable SA-MP chat input:

```pawn
CEF_ToggleChatInput(playerid, false);
CEF_ToggleChatInput(playerid, true);
```

Check if chat input is open:

```pawn
new open = CEF_IsChatInputOpen(playerid);
```

Callback:

```pawn
public OnCefChatInputState(playerid, bool:open)
{
    printf("Chat input state: player=%d open=%d", playerid, open);
    return 1;
}
```

## Key capture

Enable keyboard capture:

```pawn
CEF_SetKeyCapture(playerid, true);
```

Enable a specific key:

```pawn
#define VK_F2 0x71
CEF_EnableKey(playerid, VK_F2, true);
```

Callback:

```pawn
public OnCefPressKey(playerid, key, scancode, modifiers, bool:down, bool:repeat)
{
    printf("Key: player=%d key=%d down=%d repeat=%d", playerid, key, down, repeat);
    return 1;
}
```

## ESC / pause menu mode

```pawn
enum E_CEF_ESCAPE_MENU_MODE
{
    CEF_ESCAPE_MENU_GTA = 0,
    CEF_ESCAPE_MENU_DISABLED,
    CEF_ESCAPE_MENU_CUSTOM
};
```

Set mode:

```pawn
CEF_SetEscapeMenuMode(playerid, CEF_ESCAPE_MENU_CUSTOM);
```

In custom mode, JavaScript can listen for:

```js
cef.on("cef:escape_menu", (visible) => {
    console.log("Escape menu visible:", visible);
});
```

## Recommended patterns

### Modal UI

```pawn
CEF_SetBrowserVisible(playerid, LOGIN_BROWSER_ID, true);
CEF_FocusBrowser(playerid, LOGIN_BROWSER_ID, true);
CEF_ToggleChatInput(playerid, false);
```

On close:

```pawn
CEF_FocusBrowser(playerid, LOGIN_BROWSER_ID, false);
CEF_SetBrowserVisible(playerid, LOGIN_BROWSER_ID, false);
CEF_ToggleChatInput(playerid, true);
```

### Passive HUD

```pawn
CEF_CreateBrowser(playerid, HUD_BROWSER_ID, "http://cef/hud/index.html", false, false);
```

Do not focus passive HUD browsers.
