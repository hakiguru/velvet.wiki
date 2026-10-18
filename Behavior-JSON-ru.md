# Behavior JSON

Всё о поведении NPC — один JSON-документ, который хранится вместе с ней. Редактируется во вкладке **JSON** редактора; формы во вкладке **ИИ** меняют те же значения. Ключи, которых мод не знает, сохраняются — можно держать там свои заметки.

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

| Ключ | Значения | Что значит |
|---|---|---|
| `wander` | true / false | гуляет сама, когда нечего делать |
| `pick_up_items` | true / false | подбирает предметы и ходит за ними |
| `auto_eat` | true / false | ест сама |
| `flee_monsters` | true / false | вообще убегает от опасности |
| `follow.stop_distance` | 2–8 | останавливается на таком расстоянии от тебя |
| `follow.run_distance` | 4–24 | бежит, если дальше |
| `follow.teleport_distance` | 12–64 | телепортируется к тебе, если дальше |
| `self_preservation.*` | true / false | см. [Инстинкт самосохранения](Survival-instinct-ru) |
| `chat.visibility` | `private` / `public` | кто видит её сообщения |
| `brain.provider` | `internal`, `anthropic`, `openai`, `gemini`, `deepseek`, `qwen`, `xai`, `mistral`, `openrouter`, `ollama`, `lmstudio`, `custom` | её мозг |
| `brain.model` | id модели | пусто — первая предложенная модель сервиса |
| `brain.endpoint` | адрес до `/v1` | только для `ollama`, `lmstudio`, `custom` |
| `brain.persona` | текст, до 4000 символов | её характер для нейросетей (вкладка **Характер**) |
| `loot.castes` | `"id предмета или #тег": "каста"` | её собственные [касты](Items-and-castes-ru) для некоторых предметов |

Числа вне диапазона обрезаются до границы. Неверный тип (текст вместо числа) — ошибка, и редактор такое не сохранит.
