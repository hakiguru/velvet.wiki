# Items and castes

Every item in the game belongs to one of five **castes**. It decides what she keeps when her inventory is full.

| Caste | Examples |
|---|---|
| 👑 **Legendary** | dragon egg, nether star, elytra, beacon, totem of undying, enchanted golden apple, heavy core, mace, conduit, trident |
| 💎 **Precious** | diamonds, netherite, ancient debris, smithing templates, diamond and netherite gear, rare enchantments (mending, or the top level like Sharpness V), golden apple, shulker boxes, echo shards |
| 🥇 **Valuable** | gold and everything made of it, emeralds, lapis, amethyst, good potions, tipped arrows, music discs, ender pearls, blaze rods, name tags, saddles, any enchanted item |
| 🪵 **Common** | iron, wood, wool, food, cheap armor and tools, most blocks: everything not listed elsewhere |
| 🗑️ **Junk** | cobwebs, rotten flesh, spider eyes, poisonous potatoes, dirt, gravel, cobblestone, netherrack, seeds, sticks, harmful potions |

## How she uses them
- **Free space:** she takes anything.
- **Full inventory:** she throws out her lowest stack only for something of a **higher** caste.

> Her inventory is full; on the ground lie a diamond, a smithing template and rotten flesh. She checks her inventory for lower castes, throws two of them out and takes the diamond and the template. The rotten flesh stays on the ground.

- She walks to items she wants that she can see, the most valuable first. While following you she only goes for things near you.
- When she's **hungry**, food counts as valuable (as precious when she's starving). In **danger**, weapons, armor, shields, totems and pearls count as precious.

## Changing castes
**For all NPCs (data pack):** the castes are item tags `velvet:caste/legendary`, `…/precious`, `…/valuable`, `…/common` and `…/junk`. Add items or tags in a data pack:

`data/velvet/tags/item/caste/valuable.json`
```json
{ "replace": false, "values": ["minecraft:torch", "#minecraft:logs"] }
```

**For one NPC:** in her [Behavior JSON](Behavior-JSON):
```json
"loot": { "castes": { "minecraft:stick": "valuable", "#minecraft:logs": "precious" } }
```

> Planned: situational priorities (in a cave wood and torches matter more than iron). The groundwork is already there for mods and future versions: `ItemCastes.registerPriority(...)`.
