# Dependencies

| Package / pack | Role |
|---|---|
| **Recipe Registry** host BP | Shared catalog in the world. Required. Schema **3**. ([CurseForge](https://www.curseforge.com/minecraft-bedrock/addons/recipe-registry)) |
| [`mcbe-ipc`](https://github.com/OmniacDev/MCBE-IPC) | Messaging between packs. Required in **your** pack. |
| `@minecraft/server` **2.8.0** | Bedrock Script API (stable; peer of this client). |
| `@mcbe-reciperegistry/client` | This library (schema 3). |

Minecraft Bedrock **1.21.100+** is required.

## mcbe-ipc

Install from [OmniacDev/MCBE-IPC](https://github.com/OmniacDev/MCBE-IPC).

- Host and client each load **their own** copy in their own script isolate.
- Do not treat a host-bundled IPC file as a substitute for installing IPC in your pack.
- Do not republish Omniac’s sources as if they were part of this client.

## Host pack

See [Host pack](Host-Pack). Without a schema-3 host, `waitReady()` fails closed.
