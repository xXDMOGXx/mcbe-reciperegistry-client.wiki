# Troubleshooting

## `waitReady()` is false

- Host pack not imported or not enabled on the world.
- Host still speaks schema 2 (update the Recipe Registry pack to schema 3).
- This client is older than the host (update `@mcbe-reciperegistry/client`).
- Timeout too low — try `createBedrockClient(20)`.
- Script errors in the host (check content log).

## Content log: Recipe Registry is outdated

The host advertised a schema below 3. Update the host pack to a schema-3 release.

## Content log: This addon is outdated

The host speaks a newer schema than this client. Update the client.

## MCBE-IPC `not enough bytes` / duplicate fragment on `reciperegistry.*`

Almost always a schema mismatch (schema-3 client against a schema-2 host, or the reverse). Align both packs to schema 3 and reload the world.

## `match` / `result` return `undefined`

Host did not answer in time. Same causes as `waitReady`. Do not invent outputs.

## Empty `[]` but host is up

No recipe matched. Check `station` spelling, ingredient ids, and that you sent `inputs`, `grid`, or `pattern`+`key`.

## Content log: schema 1 deprecated

Something still sends old JSON RPC (`v: 1` on `reciperegistry:match`, etc.). Switch that pack to this client. The host still answers during the deprecation window.

## Drop-in `recipe-registry-client.js` fails to load IPC

`mcbe-ipc.js` must sit next to `recipe-registry-client.js` with that exact name.

## Two catalogs / weird results

Two host packs enabled, or a mod that embedded a second host. Keep a single Recipe Registry BP.
