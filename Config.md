# Config

## Server and game: `config/velvet-common.toml`

```toml
configVersion = 2

[ai]
    # Language models at all. Off: every NPC uses her internal brain.
    enabled = true
    # Local and custom addresses (Ollama, LM Studio, any URL) for every player.
    # Off: only operators and the singleplayer host.
    localForEveryone = false
    # How long to wait for an answer, seconds.
    timeoutSeconds = 40
    # Longest answer, in tokens.
    maxTokens = 300
    # Least time between two requests of one NPC, seconds.
    cooldownSeconds = 3
```

`configVersion` is set by the mod; don't change it.

## Each NPC: `<world>/velvet/npcs/<her id>.json`
Her survival instinct and the debug switches, see [Survival instinct](Survival-instinct) and [Debug tool](Debug-tool).

## Client: `config/velvet-client.toml`
Visual settings of your own game, for example how soft her shading is.

## Keys
In **Options → Controls → Velvet**:

| Key | Default |
|---|---|
| Open NPC menu (the one you look at) | G |
| Scene: faster (hold) | Space |
| Scene: camera view | V |
