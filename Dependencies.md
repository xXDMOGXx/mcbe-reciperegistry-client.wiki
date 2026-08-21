# Dependencies

| Package / pack | Role |
|---|---|
| **Recipe Registry** host BP | Shared catalog in the world. Required. |
| [`mcbe-ipc`](https://github.com/OmniacDev/MCBE-IPC) | Messaging between packs. Required in **your** pack. |
| `@minecraft/server` | Bedrock Script API (peer). Provided by the game. |
| `@mcbe-reciperegistry/client` | This library. |

## mcbe-ipc

Install from OmniacDev (npm dependency of this client, or copy their build into your pack).

- Host and client each load **their own** copy in their own script isolate.
- Do not treat a host-bundled IPC file as a substitute for installing IPC in your pack.
- Do not republish Omniac’s sources as if they were part of this client.

## Host pack

See [Host pack](Host-Pack). Without it, `waitReady()` fails and asks return empty / unavailable — by design.
