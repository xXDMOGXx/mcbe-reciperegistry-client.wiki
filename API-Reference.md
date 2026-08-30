# API reference

Create a client with `createBedrockClient(timeoutTicks?)` from `@mcbe-reciperegistry/client/bedrock` (or from drop-in `./recipe-registry-client.js`).

Default timeout is **5 ticks** if you omit the argument. Timeouts return “unavailable” values — never invented crafts.

Call `dispose()` when you no longer need the client (unsubscribes discovery listeners).

---

## `waitReady(): Promise<boolean>`

Waits until the host advertises **schema 3** (JSON `ready` and/or IPC hello).

| Return | Meaning |
|---|---|
| `true` | Host is up and schema matches |
| `false` | Timed out or schema mismatch — treat registry as unavailable |

---

## `catalogMinecraft(): string | undefined`

Vanilla snapshot version string from the host’s `ready` / hello, if provided. Not the running game version.

---

## `addRecipe(recipe): void` / `clearRecipes(): void`

Queue recipes for the next `register`. `clearRecipes` empties the pending list.

---

## `register(opts?): Promise<OkReply | undefined>`

Fingerprint the pending set and register with the host.

- With `source`: ping with fingerprint; on miss, auto-send the full list.
- Without `source`: session-only full list (no fingerprint ping).

Returns `{ ok, err? }` or `undefined` on timeout. See [Registering recipes](Registering-Recipes).

---

## `match(query): Promise<string[] | undefined>`

Which recipe **ids** match this ask. `undefined` = timeout / host down.

---

## `result(query): Promise<MatchResult[] | undefined>`

What this ask **yields** (no recipe id). Duplicate yields collapse to one row.

---

## `get(id): Promise<Recipe | undefined>`

Full stored recipe by id. `undefined` if missing or timed out.

---

## `list(filter?): Promise<ListEntry[]>`

Compact rows (`id`, `stations`, optional `type` / `leftover`). Filter by `station`, `output`, and/or `leftover` (AND). Timeout → `[]`.

```ts
await registry.list({ station: "minecraft:furnace" });
await registry.list({ output: "minecraft:stick" });
```

---

## `unregister(ids): Promise<void>`

Remove recipes by id. Missing ids are ignored.

---

## Query shape (`match` / `result`)

Always include `station`. Include **at least one** of `inputs`, `grid`, or `pattern`+`key`. If both `grid` and `pattern`+`key` are set, **`grid` wins**.

See [Asking the catalog](Asking-the-Catalog).

There is **no** `sync(source, rev)` on schema 3.
