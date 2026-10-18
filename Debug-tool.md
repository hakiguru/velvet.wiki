# Debug tool

`debug.npc.tool.500` in the creative tab (it looks like a glowing stick). **Creative only.** Right click on an NPC (or anywhere, for the one edited last): the [NPC editor](NPC-editor) with four more tabs, marked red.

<p align="center"><img src="images/debug.png" alt="Debug tabs" width="720"></p>

| Tab | What's there |
|---|---|
| **Instinct** | every part of her [survival instinct](Survival-instinct) on or off |
| **Character** | her character (temper, likes, fears); coming later |
| **Levels** | her skill levels, 0–10 each: starting levels for a new NPC |
| **Flags** | **AI on** (off: she stands still like a mob without AI), **players can hurt her**, **invulnerable** |

**Save** writes it all to her file `<world>/velvet/npcs/<her id>.json` and applies it right away.
