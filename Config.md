# Config

Everything is in the mod's own folder, `config/velvet/` (files from older versions are moved there):

```
config/velvet/
  common.toml                     server and game settings
  client.toml                     your own game's settings
  npcs/<her id>.json              each NPC's instinct, flags, levels and character
  npcs/personalities/<her id>.json  her character and how she feels
  presets/<id>/                   custom presets
  scene_fits.json                 scene fits made in the editor
  windows.json                    editor window sizes
```

## Server and game: `config/velvet/common.toml`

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

## Each NPC: `config/velvet/npcs/<her id>.json`
Her survival instinct, the debug switches, her levels and character, see [Survival instinct](Survival-instinct) and [Debug tool](Debug-tool). Her character and emotions also have their own file, see [Character](Character).

## Scene fits: `config/velvet/scene_fits.json`
How scenes are fitted to each preset, made in the editor, see [Scenes](Scenes#fitting-scenes-to-a-preset).

## Client: `config/velvet/client.toml`
Visual settings of your own game, for example how soft her shading is.

## Keys
In **Options → Controls → Velvet**:

| Key | Default |
|---|---|
| Open NPC menu (the one you look at) | G |
| Scene: faster (hold) | Space |
| Scene: camera view | V |
