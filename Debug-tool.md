# Debug tool

`debug.npc.tool.500` in the creative tab (it looks like a glowing stick). **Creative only.** Right click on an NPC (or anywhere, for the one edited last): the [NPC editor](NPC-editor) with four more tabs, marked red, and three buttons at the bottom.

<p align="center"><img src="images/debug.png" alt="Debug tabs" width="720"></p>

| Tab | What's there |
|---|---|
| **Instinct** | every part of her [survival instinct](Survival-instinct) on or off |
| **Personality** | her 28 traits with sliders, see [Character](Character) |
| **Levels** | her skill levels, 0–10 each |
| **Flags** | **AI on** (off: she stands still like a mob without AI), **players can hurt her**, **invulnerable** |

Buttons: **Go to her** (teleports you), **Bring here** (teleports her to you), **Delete** (removes her for good, after asking).

**Save** applies it right away and writes it to her file `config/velvet/npcs/<her id>.json`. Everything the debug tool sets is in that file, so it can also be changed there while the world is closed:

```json
{
  "self_preservation": { "enabled": true, "fight_back": true, "use_shield": true, "...": true },
  "debug": { "ai": true, "damage_from_players": true, "invulnerable": false },
  "npc": { "name": "Jenny", "preset": "jenny" },
  "levels": { "capacity": 2, "endurance": 0, "...": 0 },
  "personality": { "sociability": 0.62, "...": 0.5 }
}
```
`npc` is only there to tell the files apart; her name and preset are changed in the editor.
