# ADR-0001: Platform + Runtime Decisions

## Status
Accepted (default)

## Context
We need an initial platform and runtime baseline for the Minecraft-2027 AI companion so we can scaffold the plugin, define event/action schemas, and start a vertical slice. Early decisions should minimize rework while keeping the system deployable and safe in multiplayer.

## Decision
- **Minecraft server platform:** **Paper**
- **Target Minecraft version:** **1.21.x** (latest stable compatible with Paper at time of writing)
- **Java runtime:** **Java 21 (LTS)**
- **TS integration pattern:** **Out-of-process Node/TypeScript service** connected to the Java plugin via **WebSocket** (or HTTP fallback)

## Rationale
- Paper offers broad plugin ecosystem, performance, and mature event APIs.
- 1.21.x provides current APIs and community support; avoids legacy constraints.
- Java 21 LTS aligns with modern server deployments and performance improvements.
- Out-of-process TS isolates JS runtime, improves stability, and enables hot reload without JVM restarts.

## Consequences
- Plugin should emit structured event payloads and accept action commands over a stable IPC protocol.
- We must define a minimal schema package shared between plugin and TS service.
- IPC latency must be bounded; actions should be validated on the server side.

## Follow-ups
- Define minimal event/action schema for the first vertical slice.
- Scaffold repo structure with `server-plugin/`, `ai-service/`, `shared-schema/`.
