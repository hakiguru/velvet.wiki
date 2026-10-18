# Behavior JSON

Everything about how an NPC behaves is one JSON document, saved with her. Edit it in the editor's **JSON** tab; the forms on the **AI** tab change the same values. Keys the mod doesn't know are kept, so you can store your own notes in it.

```json
{
  "format": 2,
  "wander": true,
  "pick_up_items": true,
  "auto_eat": true,
  "flee_monsters": true,
  "follow": {
    "stop_distance": 3,
    "run_distance": 8,
    "teleport_distance": 24
  },
  "self_preservation": {
    "enabled": true,
    "fight_back": true,
    "stealth": true,
    "dig_in": true,
    "pillar_up": true,
    "use_items": true,
    "ask_for_help": true
  },
  "chat": { "visibility": "private" },
  "brain": {
    "provider": "internal",
    "model": "",
    "endpoint": "",
    "persona": ""
  },
  "loot": { "castes": {} }
}
```

| Key | Values | Meaning |
|---|---|---|
| `wander` | true / false | walks around by herself when idle |
| `pick_up_items` | true / false | picks up and goes for items |
| `auto_eat` | true / false | eats by herself |
| `flee_monsters` | true / false | runs from danger at all |
| `follow.stop_distance` | 2–8 | stops this close to you |
| `follow.run_distance` | 4–24 | runs when further than this |
| `follow.teleport_distance` | 12–64 | teleports to you when further than this |
| `self_preservation.*` | true / false | see [Survival instinct](Survival-instinct) |
| `chat.visibility` | `private` / `public` | who sees what she says |
| `brain.provider` | `internal`, `anthropic`, `openai`, `gemini`, `deepseek`, `qwen`, `xai`, `mistral`, `openrouter`, `ollama`, `lmstudio`, `custom` | her brain |
| `brain.model` | model id | empty: the service's first suggested model |
| `brain.endpoint` | URL up to `/v1` | only for `ollama`, `lmstudio`, `custom` |
| `brain.persona` | text, up to 4000 characters | her character for language models (the **Character** tab) |
| `loot.castes` | `"item id or #tag": "caste"` | her own [castes](Items-and-castes) for some items |

Numbers outside the ranges are clamped. A wrong type (text where a number belongs) is an error, and the editor won't save it.
