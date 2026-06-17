# Contributing

## Pull request expectations

For rendering/browser lifecycle changes, include:

- short technical summary
- why the change is needed
- affected browser modes
- manual QA results
- screenshots or short video when useful

## Manual QA matrix

At minimum, test:

| Area | Required |
|---|---|
| Overlay2D | create, hide/show, reload, LoadUrl, destroy/recreate, alt-tab |
| World2D | create, move, hide/show, LoadUrl, destroy/recreate, alt-tab |
| WorldObject3D | create, attach, hide/show, LoadUrl, detach/destroy, alt-tab |
| JS events | JS -> Pawn and Pawn -> JS |
| Resources | `http://cef/...` packaged resource loading |

## Commit style

Keep commits scoped:

```txt
Add browser URL loading API
Skip WorldObject3D texture swaps for hidden browsers
Fix resource path validation
Update CEF build configuration
```

Avoid mixing unrelated changes:

```txt
bad: fix rendering, add API, rewrite samples, update docs
```

## Code review notes

Rendering changes should explicitly mention:

- thread assumptions
- browser visibility behavior
- texture update path
- device lost/reset behavior
- hidden browser paint behavior
- dirty rect/full texture upload behavior if relevant

## Documentation updates

If a PR adds or changes a native/callback, update:

- [Natives](Natives)
- [Callbacks](Callbacks)
- relevant sample page
- [Troubleshooting](Troubleshooting) if it changes common failure modes
