# Shared Schema (Draft)

## Minimal Event Schema (v1 vertical slice)

### EventEnvelope
```ts
{
  type: string;          // e.g., "chat", "player_state", "nearby_entities"
  ts: number;            // epoch ms
  playerId: string;
  payload: object;
}
```

### ChatEvent payload
```ts
{
  message: string;
  channel?: string;      // in-game or slack
  source: "minecraft" | "slack";
}
```

### PlayerState payload
```ts
{
  position: { x: number; y: number; z: number; world: string };
  health: number;
  hunger: number;
  inventory: Array<{ id: string; count: number }>
}
```

## Minimal Action Schema (v1 vertical slice)

### ActionEnvelope
```ts
{
  type: string;          // e.g., "chat", "move", "follow", "command"
  ts: number;            // epoch ms
  targetPlayerId?: string;
  payload: object;
}
```

### ChatAction payload
```ts
{
  message: string;
}
```

### CommandAction payload
```ts
{
  command: string;       // validated server command
  args?: string[];
}
```

## Notes
- Server validates and allowlists all actions.
- Add moderation hooks before any autonomous actions.
