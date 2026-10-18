# Installation

## You need
- **Minecraft 1.21.1** with **NeoForge 21.1.x**
- **[GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib) 4.7 or newer** (draws her animated model)
- Java 21 (the NeoForge installer and most launchers bring it along)

## Install
1. Download `velvet-x.y.z.jar` from [Releases](https://github.com/hakiguru/velvet/releases).
2. Put it into the `mods` folder together with the GeckoLib jar.
3. Start the game. Velvet shows up in the mod list with its logo.

## Servers
Install the same jar on the server **and** on every client. Client and server must run the same Velvet version: the network protocol changes between versions and the game refuses to connect otherwise.

On a server:
- every NPC belongs to a player, and only he (or an operator) can command and edit her;
- language models are called by the server, each player with his own API key (see [AI and chat](AI-and-chat));
- local model addresses are allowed only for operators by default (see [Config](Config)).

## Updating from Velvet Lite (1.3 and older)
The mod used to be called Velvet Lite with the id `velvet_lite`; since 1.4 it's `velvet`. Old worlds keep working: NPCs, items and blocks are mapped to the new ids automatically. When you open such a world the game may warn that `velvet_lite` is missing; that's expected, just continue.

- Old API keys and the editor's NPC list start empty and fill up again as you play.
- The config file is now `config/velvet-common.toml` (the old `velvet_lite-common.toml` can be deleted).
