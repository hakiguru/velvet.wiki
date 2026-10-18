# NPC editor

Right click with the **NPC editor wand**:
- **on an NPC**: opens the editor on her;
- **anywhere else**: opens it on the NPC you edited last.

Sneak + right click on an NPC copies her custom model code, as before.

On the left there's a tab for **each of your NPCs** with her face and name; click one to switch. NPCs far away are listed too (hover for where they are) but can be edited only while their chunk is loaded. With many NPCs the tabs scroll like the creative inventory.

Nothing changes until **Save** (Ctrl+S). The editor's model shows your changes meanwhile.

## Character
- **Name**: shown above her head.
- **Character (for AI)**: who she is, how she talks, what she likes. Language models get this as her personality.
- Her type, owner, position, home, health, food and brain.

## Model
<p align="center"><img src="images/editor-model.png" alt="Model tab" width="720"></p>

A small Blockbench:

| Part | How to use it |
|---|---|
| **Bone tree** (☰ shows or hides it) | Click a name to pick a bone, the arrow to fold it, the eye to hide it. |
| **View** | Click a bone to pick it. Drag: turn. Right drag: move. Wheel: zoom. |
| **Handles** | Drag the red, green and blue handles to move, turn or scale the picked bone along X, Y, Z. |
| **Toolbar** | Tools: move (G), rotate (R), scale (S) · undo (Ctrl+Z), redo (Ctrl+Y) · copy (Ctrl+C), paste (Ctrl+V), mirror to the other side · views front, side, back, top · turntable · reset view |
| **Poses** | Right of the view: standing, walk, run, sit, lie, wave, dance and every scene stage. Pause freezes the animation. |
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
Her behaviour, survival instinct, chat and brain. See [Survival instinct](Survival-instinct) and [AI and chat](AI-and-chat).

## JSON
Everything about her behaviour as text, including settings the forms don't show. See [Behavior JSON](Behavior-JSON). If what you typed isn't valid, the editor shows the error and stays on the tab.
