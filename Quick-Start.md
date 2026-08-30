# Quick start

1. Install the [host pack](Host-Pack) (schema 3) and enable it on the world.
2. [Install this client](Installation) and [`mcbe-ipc`](https://github.com/OmniacDev/MCBE-IPC).
3. Wait for the host, register your recipes if any, then ask the catalog:

```ts
import { createBedrockClient } from "@mcbe-reciperegistry/client/bedrock";

const registry = createBedrockClient(5); // timeout in ticks

const ok = await registry.waitReady();
if (!ok) {
  // Host missing, slow, or schema mismatch — do not invent a craft
  return;
}

registry.clearRecipes();
registry.addRecipe({
  id: "mymod:crush_cobble",
  stations: ["mymod:crusher"],
  inputs: ["minecraft:cobblestone"],
  outputs: ["minecraft:gravel"],
});
await registry.register({ source: "mymod" });

const yields = await registry.result({
  station: "minecraft:furnace",
  inputs: ["minecraft:beef"],
});
// e.g. [{ outputs: ["minecraft:cooked_beef"], type: "smelt" }]

const ids = await registry.match({
  station: "minecraft:crafting_table",
  pattern: ["A", "A"],
  key: { A: "minecraft:oak_planks" },
});
// e.g. ["minecraft:stick"]

const stickRecipes = await registry.list({
  output: "minecraft:stick",
});
```

## Rules of thumb

- Always call `waitReady()` before other methods (or handle `undefined` / empty failures).
- A **station** is a **block id**.
- Vanilla recipes are already in the host. Queue yours with `addRecipe`, then one `register({ source })`.
- If the host is down or outdated, fail closed.

Next: [API reference](API-Reference) · [Registering recipes](Registering-Recipes) · [Asking the catalog](Asking-the-Catalog)
