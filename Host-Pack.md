# Host pack

The **Recipe Registry** behavior pack is the shared catalog. This client only talks to it.

## Install

1. Download `recipe-registry.mcaddon` from the host’s GitHub Release (MCBAB Recipe Registry releases).
2. Import / enable **recipe-registry (BP)** on the world. There is no resource pack.
3. Depend on it from your pack’s `manifest.json`.

**UUID:** `33303c67-a05d-4964-b2c3-ba7c42d8d3b6`

## Rules

- One host per world. Do not ship a second copy of the host scripts inside your addon.
- Players must import the host themselves; Bedrock does not auto-download UUID dependencies.
- Schema **2** is current. Prefer this client over hand-rolled JSON.

## Debug (optional)

With the host enabled, chat `/scriptevent` text dumps still work for humans (content log). Ship addons should use this client, not parse content-log text.
