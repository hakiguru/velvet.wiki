# First steps

## Get a companion
- **Creative:** the Velvet tab (the heart icon) has the white spawn egg `spawn_egg.npc.404`. It makes a blank NPC; whoever uses the egg becomes her **owner**. Pick her looks in the editor, tab **Preset** (see [Presets](Presets)).
- In the editor, **New NPC** under the list of NPCs makes one next to you (costs a spawn egg in survival).
- An NPC without an owner (summoned with a command, from an old world) becomes yours the first time you open her menu.

Only her owner (and operators) can open her menu, give her orders and edit her. Players can hurt NPCs like any mob (the [debug tool](Debug-tool) can switch that off).

## Her menu
Right click her, or look at her and press **G** (*Open NPC menu*, can be changed in Controls). The menu has four tabs:

| Tab | What's there |
|---|---|
| **Inventory** | Her model, armor and hand slots, her inventory, health, food and armor value, and your inventory. |
| **Levels** | Her skills: level and progress to the next one (hover for details). |
| **Commands** | Follow me / Stop following, Go home, Set home here, Dress up / Undress. |
| **Actions** | The scenes of her preset (18+), each with its price. |

While your menu is open she stands still and looks at you. She only leaves if she's in danger (then the menu closes by itself).

## Give her things
- Drop items next to her (**Q**): she picks them up when she can see them, even a few blocks away.
- Armor, a shield and weapons go straight into her slots when they're free or worse than what she has.
- Or put things into her slots directly in the menu (shift-click works too). Her inventory shows only the slots her capacity level opens.

## Follow and home
- **Follow me**: she follows you, runs to catch up and teleports to you if she gets left too far behind.
- **Set home here** saves her current spot; **Go home** sends her there and she stays.
- You can also give these orders in chat, see [AI and chat](AI-and-chat).

## The NPC editor wand
Craft it from a gold ingot and two sticks (diagonal, gold at the top) or take it from the creative tab. Right click: the [NPC editor](NPC-editor).

```
. . G
. S .
S . .
```
(G = gold ingot, S = stick)
