# AGENTS.md — 02-political-parties

Servidor WebSocket de votación de partidos políticos.

## Stack

- Bun
- TypeScript
- Zod 4.3.6

## Comandos

Gestor de paquetes: `bun`.

| Comando | Ejecuta |
|---|---|
| `bun run start` | `bun src/index.ts` |
| `bun run dev` | `bun --hot src/index.ts` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/server.ts` | `Bun.serve`: HTTP + upgrade a WebSocket |
| `src/handlers/` | Despacho de mensajes por tipo |
| `src/schemas/` | Validación Zod |
| `src/services/` | Lógica de partidos |
| `src/store/` | Estado en memoria |
| `src/config/` | Variables de entorno |

## Arquitectura

- Flujo: mensaje → Zod → handler → service → store → publish al canal (`DEFAULT_CHANNEL`).

## Convenciones

- Mensaje nuevo: tipo en `types/`, esquema en `schemas/`, caso en `message.handler.ts`.

## Precauciones

- Estado en memoria: se pierde al reiniciar.
- Puerto esperado por los clientes: 3200.
- Variables de entorno: `PORT`, `DEFAULT_CHANNEL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
