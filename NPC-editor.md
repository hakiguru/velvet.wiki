# NPC editor

Right click with the **NPC editor wand**:
- **on an NPC**: opens the editor on her;
- **anywhere else**: opens it on the NPC you edited last.

Sneak + right click on an NPC copies her custom model code, as before.

On the left there's a tab for **each of your NPCs** with her face and name; click one to switch (the editor stays where it is). NPCs far away are listed too (hover for where they are) but can be edited only while their chunk is loaded. With many NPCs the list scrolls smoothly (wheel or scroll bar). **New NPC** at the bottom makes a blank one next to you (a spawn egg in survival).

Nothing changes until **Save** (Ctrl+S). The editor's model shows your changes meanwhile.

## Character
- **Name**: shown above her head.
- **Behaviour**: wanders when idle, picks up items, eats by herself, runs from monsters; who hears her in chat; follow distances.
- Her preset, owner, position, home, health, food and brain.

## Preset
The model she wears, see [Presets](Presets).

## Model
<p align="center"><img src="images/editor-model.png" alt="Model tab" width="720"></p>

A small Blockbench:

| Part | How to use it |
|---|---|
| **Bone tree** (☰ shows or hides it) | Click a name to pick a bone, the arrow to fold it, the eye to hide it. |
| **View** | Click a bone to pick it. Drag: turn. Right drag: move. Wheel: zoom. |
| **Handles** | Drag the red, green and blue handles to move, turn or scale the picked bone along X, Y, Z. |
| **Toolbar** | Tools: move (G), rotate (R), scale (S) · undo (Ctrl+Z), redo (Ctrl+Y) · copy (Ctrl+C), paste (Ctrl+V), mirror to the other side · views front, side, back, top · turntable · reset view |
| **Poses** | Right of the view: every animation of her preset (walk, run, sneak, sit, scene stages…). Pause freezes the animation. |
| **Shape** | Exact numbers: scale 0.25–2.5, shift ±8 px, turn ±180°. Reset bone (Delete) / reset all. |
| **Colour** | Tints the bone and everything on it: swatches or `#RRGGBB`. *Hidden* (H) hides it. |
| **Skin** | Her texture, see below. |

Changes go on top of her animations, so a bigger head stays bigger in every pose.

## Skins
1. **Export** saves her own texture as a PNG into `.minecraft/velvet/skins`.
2. Paint over it in any image editor (keep the layout).
3. Pick it from the list (or **Choose a PNG…** for any file). She wears it right away in the editor.
4. **Skin: replaced / over hers**: replaced paints her whole texture; *over hers* draws only the non-transparent parts on top of her own texture (good for tattoos, makeup, clothes).
5. **Save.** The file goes to the server and everyone sees her with it.

PNG, square, up to 4096×4096 and 6 MB.

## AI
Two parts: **Brain** (the built-in one or a language model, each with its icon) and **Prompt** (who she is, for the language models). See [AI and chat](AI-and-chat). Her survival instinct is always on and isn't here: see [Survival instinct](Survival-instinct).

## Debug tabs
Only with the [debug tool](Debug-tool) in creative: instinct, character, levels, flags.

## JSON
Everything about her behaviour as text, including settings the forms don't show. See [Behavior JSON](Behavior-JSON). If what you typed isn't valid, the editor shows the error and stays on the tab.
