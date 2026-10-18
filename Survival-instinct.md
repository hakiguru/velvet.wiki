# Survival instinct

Every half second she looks at everything that could hurt her (also monsters she lost sight of a moment ago) and at herself: health, weapon, armor, food, blocks. Then she picks a **tactic**.

<p align="center"><img src="images/survival.png" alt="On her pillar" width="640"></p>

## Tactics

| Tactic | When | What she does |
|---|---|---|
| 🤫 **Sneak** | in the deep dark, near sculk, with a warden around that hasn't noticed her | Sneaks like a player: **no vibrations**, smaller hitbox (1.5 blocks), much slower. Creeps away from the warden. |
| 🏃 **Flee** | something is after her and she can't win | Looks at places all around her and runs to the safest one: furthest from every threat, without passing them, out of their sight, near you. Keeps going for as long as they hunt her. |
| ⚔️ **Fight** | she's armed and stronger than what's near | Goes for the most dangerous monster, raises her shield against archers. Never creepers, never the warden or bosses. |
| 🧱 **Pillar** | cornered by monsters that can't climb or shoot, with 3 blocks in her inventory | Builds a pillar three blocks up under herself and waits there. |
| ⛏️ **Dig in** | weak, unarmed or cornered | Digs two blocks down into soft ground (dirt, sand, gravel…), covers the hole and waits. Leaves when it's safe and she has healed, or when you come close. **The ground is put back exactly as it was.** |
| 💧 **Put out fire** | burning, nothing around | Runs to the nearest water. |

## What she uses
- the best weapon, armor and shield from her inventory;
- a **totem** in her off hand when she's nearly dead;
- **golden apples** and potions of healing, regeneration, fire resistance, strength and swiftness;
- an **ender pearl** thrown away from the threat as a last resort.

## Calling for help
When she has nothing to defend herself with (or is badly hurt) she writes in chat, with her coordinates. Also when she's starving and has no food, and when she has dug in. Who sees it: see *Chat* in [AI and chat](AI-and-chat).

## Settings
In the [NPC editor](NPC-editor), tab **AI → Internal**, or in the `self_preservation` block of her [Behavior JSON](Behavior-JSON):

| Switch | Off means |
|---|---|
| Survival instinct | only plain running away |
| Fights back | never fights |
| Sneaks | never sneaks |
| Digs in | never digs |
| Pillars up | never builds |
| Uses items | doesn't touch her potions, apples, totems, pearls |
| Calls for help | stays quiet |

*Runs from monsters* (Behavior) switches fleeing itself off.

Digging respects the `mobGriefing` game rule.
