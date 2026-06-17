# Resources and `http://cef/`

The plugin serves packaged resources through a custom internal HTTP endpoint:

```txt
http://cef/<resource_name>/<path>
```

## Directory layout

Server-side resource directory:

```txt
scriptfiles/cef/<resource_name>/
```

Example:

```txt
scriptfiles/
  cef/
    demo/
      index.html
      overlay.html
      world2d.html
      world3d.html
      empty.html
      css/app.css
      js/app.js
```

Register it:

```pawn
CEF_AddResource("demo");
```

Load it:

```pawn
CEF_CreateBrowser(playerid, 1000, "http://cef/demo/index.html", false);
```

## Correct URL format

Correct:

```txt
http://cef/demo/index.html
http://cef/demo/css/app.css
http://cef/demo/js/app.js
```

Incorrect:

```txt
cef://demo/index.html
/demo/index.html
file:///...
```

## Vite / React / Vue / frontend builds

For frontend build tools, asset paths must be relative.

Vite example:

```ts
import { defineConfig } from "vite";

export default defineConfig({
  base: "./",
});
```

Why:

- `assets/app.js` works inside `http://cef/demo/index.html`;
- `/assets/app.js` points to the root and usually fails.

## Common structure for a built frontend

```txt
scriptfiles/cef/demo/
  index.html
  assets/
    index-abc123.js
    index-def456.css
```

## Cache notes

If a resource does not update:

1. Restart the server
2. Delete the resource `.pak` if needed
3. Ensure `CEF_AddResource` points to the right resource name
4. Check server logs for resource validation messages
