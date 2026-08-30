# Registering recipes

Vanilla recipes are already on the host. Register only **your** recipes.

Each world load after `waitReady`:

1. `clearRecipes()` when you rebuild the pending list.
2. `addRecipe(…)` for every recipe you own.
3. **One** `register({ source })`.

`addRecipe` only queues. `register` fingerprints that set and pings the host. On match, no recipe payload is sent. On miss, the client automatically sends the full list; the host **replaces** that source and stores the fingerprint.

```ts
registry.clearRecipes();
registry.addRecipe({
  id: "mymod:crush_cobble",
  stations: ["mymod:crusher"],
  inputs: ["minecraft:cobblestone"],
  outputs: ["minecraft:gravel"],
});
await registry.register({ source: "mymod" });
```

| Field | Meaning |
|-------|---------|
| `source` | Stable pack id (`^[a-z][a-z0-9_]{0,62}$`). Call `register({ source })` every world load. |
| omit `source` | Session-only; always sends the full list; gone on reload. |

Open fields (`extra` and unknown top-level keys) round-trip through the wire `extensions` JSON string — you still write normal recipe objects on the client.

There is **no** public `sync` or hand-maintained `rev`. Schema-2 JSON-in-String IPC is unsupported.

## unregister

```ts
await registry.unregister(["mymod:crush_cobble"]);
```
