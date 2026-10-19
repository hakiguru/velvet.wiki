# Presets

The spawn egg makes a **blank NPC**: a white player called `unknown.entity.404`. What she looks like is her **preset**, picked in the [NPC editor](NPC-editor), tab **Preset**.

<p align="center"><img src="images/presets.png" alt="Preset tab" width="720"></p>

<p align="center"><img src="images/blank-npc.png" alt="A blank NPC" width="480"></p>

| Preset | Scenes made for her (18+) | Note |
|---|---|---|
| `unknown.entity.404` | — | the blank white player: walking, running, sneaking, sitting, attacks… |
| **Jenny** | blowjob, boobjob, doggy (on a bed) | |
| **Ellie** | cowgirl, missionary | has her own sneaking animations |
| **Bia** | anal, prone doggy | |
| **Slime** | blowjob, doggy (on a bed) | smaller: 1.44 blocks |
| **Allie** | deepthroat, reverse cowgirl | floats instead of walking |
| **Luna** | on the lap, touching | pays in fish |
| **Galath** | — | has her own sneaking animations |

Every preset has the same bones, so armor, items in her hands, the Model tab, skins, the crouch and **every scene** work on all of them: see [Scenes](Scenes). Her name, bone changes and skin stay when you switch. Each one has her own voice (presets without one use Jenny's).

## Your own presets
**New preset** in the Preset tab makes one: a name, the built-in preset it starts from, height, voice, whether she undresses. Or make an editable copy of a built-in preset. Its model, texture and animations are then changed in the editor (tabs Model, Texture, Animation); everything it doesn't have of its own comes from the preset it started from. Custom presets live on the server in `config/velvet/presets/<id>/` and every player gets them.
