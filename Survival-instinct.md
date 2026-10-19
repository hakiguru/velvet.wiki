# Survival instinct

She looks after herself the way a player would. Every half second she checks what she knows of (monsters she **sees**, not through walls, up to 32 blocks; ones right next to her she hears; a warden she hears from 20 blocks) and herself: health, weapon, armor, shield, food, blocks. Then she picks a **tactic**. Monsters hunt her just like they hunt players.

<p align="center"><img src="images/combat.png" alt="Fighting zombies behind her shield" width="640"></p>

## Fight or not
She works out how the fight would go: **how long they'd need to kill her** (their damage against her health, armor, shield, golden apples, potions and totems) against **how long she needs to kill them** (her best weapon's damage per second). She fights when she clearly wins and keeps fighting while it's still going her way. With a netherite sword and a shield she takes on a few zombies; bare-handed she runs. Never the warden or bosses.

## How she fights
- Armor on, best weapon in hand, shield in the other hand as soon as something is after her.
- Strikes only with a fully charged weapon (a sword about every 0.6 s), and jumps for **critical hits** when there's room above.
- Between hits she stays just out of reach and circles.
- **Shield** up when a monster is about to strike, a skeleton draws at her or an arrow comes; down for her own hit.
- Goes in right after a monster has struck or shot (it's reloading), or while it's busy with someone else.
- **Bow** (with arrows) for far, flying or unreachable monsters.
- **Creepers**: alone with one (and healthy, with a weapon or a shield) she runs in, hits and steps back; when it hisses close by she blocks the blast with her shield, or runs if she has none.

## Tactics

| Tactic | When | What she does |
|---|---|---|
| 🤫 **Sneak** | she sees a warden that hasn't noticed her, sculk right by her, or the darkness of a shrieker | Sneaks like a player: **no vibrations**, lower, about a sneaking player's speed. Creeps away from the warden. Just being in the deep dark isn't enough. |
| ⚔️ **Fight** | she'd win | See above. |
| 🏃 **Flee** | something is after her and she'd lose | Runs to the safest place around: far from every threat, without passing them, out of their sight, near you, not into a dead end. Much further from a warden. |
| 🧱 **Shelter** | cornered, with 6+ blocks | Walls herself in: around her feet and head, the side they come from first, and a roof against arrows. Takes it down when it's safe (only a door if she has no tool for those blocks). |
| 🗼 **Pillar** | cornered by monsters that can't climb or shoot | A pillar three blocks up, waits on top. |
| ⛏️ **Dig in** | weak, unarmed or cornered, soft ground | Digs two blocks down, covers the hole, waits. **The ground is put back as it was.** |
| 💧 **Put out fire** | burning, nothing around | Runs to the nearest water. |

## When it's quiet
- **Eats** like a player (it takes a moment, with the food in her hand) when she's hungry or hurt: a full stomach heals her quickly.
- Puts on better armor from her inventory.
- **Mines ores** she sees, if she has a tool that fits (a stone pickaxe for iron, iron for diamonds).
- **Gathers blocks** (dirt, stone…) to build with when she has fewer than 16.
- Places a **torch** where it's dark, if she has torches.
- She **swims after you underwater**, straight to you at a swimmer's pace, instead of bobbing or being swept by the current; her air works like a player's (a turtle shell and water breathing help).
- Following you she **jumps over gaps** of 2–4 blocks, if she dares (see [Character](Character)), and **gets out of lava and water** by herself.
- Following you she **gets herself unstuck**: a block under her feet to climb up to you, or digging through dirt or stone in the way; teleporting is the last resort.

## What she uses
Best weapon, armor and shield; a **totem** in her off hand when nearly dead; **golden apples** and potions of healing, regeneration, fire resistance, strength and swiftness; an **ender pearl** as a last resort while running or fighting.

## Hunger
She can starve to death only on **Hard**. On Easy hunger stops at 5 hearts, on Normal at half a heart; on Peaceful she doesn't get hungry at all.

## Calling for help
When she has nothing to defend herself with (or is badly hurt) she writes in chat with her coordinates; also when she's starving without food, and when she has hidden.

## Settings
The survival instinct is **always on** and isn't in the editor. Each NPC has her own file: `config/velvet/npcs/<her id>.json`, written whenever she's saved:

```json
{
  "self_preservation": {
    "enabled": true, "fight_back": true, "use_shield": true, "stealth": true,
    "shelter": true, "pillar_up": true, "dig_in": true, "gather_blocks": true,
    "mine_ores": true, "use_items": true, "ask_for_help": true
  },
  "debug": { "ai": true, "damage_from_players": true, "invulnerable": false }
}
```

Her levels and character are in the same file, see [Debug tool](Debug-tool). Edit it by hand while the world is closed (it's read whenever she's loaded) or with the [debug tool](Debug-tool). Digging, building and mining respect the `mobGriefing` game rule.
