---
name: clayzo-animation-shipping
description: Ship an existing Clayzo animation as a web playback artifact, in an iOS or macOS app, or as rendered media. Use for renderer selection, React or Next integration, SwiftUI, assets and fonts, deployment, export preflight, loop verification, and approval of the exact revision being released.
---

# Clayzo animation shipping

Local preview, rendering, review, packaging and export need no login. Run them directly.

Always read [shipping animations](references/shipping-animations.md).

Before final output, read both [previewing work](references/previewing-work.md) and [self-review](references/self-review.md). If the artifact loops, also read [loop design](references/loop-design.md).

Ship the exact reviewed revision. Confirm renderer coverage, fonts and assets (audio included), playback behavior and states, sound, web playback cost, deployment paths, and export constraints. Use `clayzo` commands and the public player entries: `ClayzoPlayer`, `<clayzo-player>` and `createPlayer()` / `PlayerHandle` on the web, and the Swift `ClayzoPlayer` in apps. Playback runtimes never authenticate.
