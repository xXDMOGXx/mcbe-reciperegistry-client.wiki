# Asking the catalog

## Station

A **block type id**. Examples: `minecraft:furnace`, `minecraft:crafting_table`, `mymod:crusher`.

Recipes list one or more stations. Every ask uses exactly one.

## Bag ask (`inputs`)

```ts
await registry.result({
  station: "minecraft:furnace",
  inputs: ["minecraft:beef"],
});
```

Ingredients can be a string type id, or an object with `item` / `tag` / `count` / `slot`.

## Shaped ask (`pattern` + `key`)

```ts
await registry.match({
  station: "minecraft:crafting_table",
  pattern: ["A", "A"],
  key: { A: "minecraft:oak_planks" },
});
```

## Grid ask (`grid`)

Nine cells, left-to-right, top-to-bottom. Use `null` for empty:

```ts
await registry.result({
  station: "minecraft:crafting_table",
  grid: [
    null, "minecraft:oak_planks", null,
    null, "minecraft:oak_planks", null,
    null, null, null,
  ],
});
```

## match vs result

| Method | You get |
|---|---|
| `match` | Recipe **ids** |
| `result` | **Outputs** (and optional leftover / timing fields) — no id |

Empty catalog hits: `[]`. Host missing / timeout: `undefined` for `match` / `result` / `get`.

## Browse (`list`)

Compact rows: `{ id, stations, type?, leftover? }` — **no outputs**. Filters **AND**. Timeout → `[]`.

```ts
await registry.list({ station: "minecraft:furnace" });
await registry.list({ output: "minecraft:stick" });
await registry.list({
  station: "minecraft:crafting_table",
  output: "minecraft:stick",
});
```
