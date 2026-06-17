# What is omp-cef?

`omp-cef` embeds Chromium Embedded Framework rendering into GTA San Andreas Multiplayer clients through a client/server plugin architecture.

## Components

### Client side

The client side runs inside the GTA SA process and is responsible for:

- initializing CEF
- rendering off-screen browsers
- uploading browser frames to DirectX/RenderWare textures
- drawing Overlay2D and World2D browsers
- swapping browser textures onto world objects for WorldObject3D
- forwarding input, focus, keyboard state and JavaScript events

### Server side

The server side is responsible for:

- detecting whether the player has the CEF client plugin
- establishing the secure CEF connection/handshake
- distributing packaged resources
- exposing Pawn natives and callbacks
- forwarding server -> client and client -> server events

## What it is not

`omp-cef` is not a general-purpose gameplay enhancement plugin.

Features unrelated to CEF rendering, CEF input, CEF audio, browser lifecycle, resources or browser communication should usually live in a separate plugin.

Examples of features that should be carefully scoped:

- blocking all GTA/SA-MP keys globally
- replacing unrelated engine systems
- general anti-cheat logic
- generic client mod management

## Typical use cases

- login/register UI
- inventory and shops
- phone UI
- interactive TV / billboard / boombox
- world labels and interaction prompts
- custom ESC/pause menu
- server information panels
- help center / rules / changelog UI

## Data flow

```txt
Pawn script
  -> server component/plugin
  -> CEF network protocol
  -> client plugin
  -> CEF browser
  -> JavaScript
```

And for JavaScript events:

```txt
JavaScript
  -> client plugin
  -> CEF network protocol
  -> server component/plugin
  -> Pawn callback
```
