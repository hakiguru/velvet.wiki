# Character

Every NPC is born with a **personality**: 28 traits (sociability, courage, playfulness, anxiousness, impulsiveness…), each from 0.01 to 1.00, rolled so they fit together. It decides how strongly she feels things and how fast she calms down.

## Emotions
Seven emotions (joy, sadness, anger, fear, anxiety, disgust, shame) rise and fall with what happens to her: gifts, fights, getting hurt, a finished scene, being ignored, levelling up. Strong ones show as **emotes** (she cries, jumps for joy, stamps her foot) and colour what she says. See them in the editor, tab **Emotions**.

## Adrenaline
In danger her adrenaline goes up: she notices more, thinks faster and fights more boldly, and it wears off when it's over.

## What it changes
- **Fights**: a brave one takes on more; an anxious one runs sooner.
- **Parkour**: following you she jumps over gaps of 2 to 4 blocks. How daring she is depends on her courage, impulsiveness and playfulness, and on her mood right now (joy helps, fear holds her back).
- **Talk**: language models get her character and mood; chattiness and what she says by herself are set on the AI tab's **Talk** page, see [AI and chat](AI-and-chat).
- **Scenes**: she can be not in the mood.

## File
`config/velvet/npcs/personalities/<her id>.json`: her traits, her emotions when she was last saved, her adrenaline. Her traits are also copied into her settings file (see [Debug tool](Debug-tool)); edit either while the world is closed, the one changed last wins. The [debug tool](Debug-tool) has a **Personality** tab to set the traits with sliders.
