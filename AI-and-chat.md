# AI and chat

## Talking to her
Write in chat with her name at the start, like `Jenny, follow me`, or put her name with an at sign anywhere in the message, like `come here @Jenny`. With a language model and **Hears all chat** on (the default), she answers everything her owner writes, without her name; with several such NPCs, the nearest one answers.

- Her **owner** reaches her anywhere in the same world.
- Other players only within 24 blocks, and only when her chat is public.

### Chat: private or public
In the **Character** tab (or `chat.visibility` in JSON):
- **only to you**: her lines (an ordinary `<Jenny> …` chat line) go to her owner only;
- **to everyone**: she talks in public chat like a player.

## Her brain
Pick it in **AI**: the list on the left. ● marks her brain, ✓ the services you have a key for.

### Internal
Works offline, for free. Understands orders in English and Russian and answers with short lines:

| Say | She does |
|---|---|
| *follow me, come, за мной, пошли* | follows you |
| *stay, stop, wait, стой, жди* | stops following |
| *home, домой* | goes home |
| *fight, attack, дерись, атакуй* | fights what's after her (not a warden) |
| *run, flee, беги* | runs away |
| *hide, спрячься, укройся* | walls herself in |
| *mine, копай, добывай* | mines the ores she sees |
| *gather, собери блоки* | gathers blocks to build with |
| *eat, поешь* | eats something |
| *gear up, экипируйся* | best weapon, shield and armor on |
| *how are you, как дела* | tells how she is |

### Language models
<p align="center"><img src="images/editor-ai.png" alt="AI tab" width="720"></p>

With a language model she really talks: she knows her character (from **AI → Prompt**), her health and food, what she holds and wears, the monsters she knows of (and whether they're after her), how a fight would go, the ores she sees, whether it's dark. When **you** ask for it she gives herself the same orders as above.

| Service | Where to get a key | Note |
|---|---|---|
| **Claude** (Anthropic) | console.anthropic.com → API keys | paid per use |
| **ChatGPT** (OpenAI) | platform.openai.com → API keys | paid, add credit first |
| **Gemini** (Google) | aistudio.google.com → Get API key | has a free tier |
| **DeepSeek** | platform.deepseek.com → API keys | cheap |
| **Qwen** (Alibaba) | Model Studio (international) | |
| **Grok** (xAI) | console.x.ai | |
| **Mistral** | console.mistral.ai → API keys | has a free tier |
| **OpenRouter** | openrouter.ai/keys | one key for hundreds of models |
| **Ollama** | no key | runs locally, free |
| **LM Studio** | no key | runs locally, free |
| **OpenAI-compatible** | depends | vLLM, llama.cpp, text-generation-webui, proxies… |

**To connect one:**
1. Open the service's page in **AI**.
2. **Get a key ↗** opens the site. Make a key and copy it.
3. Paste it into the key field and press **Save key**. It's stored on the server and never shown again (not even while you type).
4. **Load list** loads the models the service offers; click one, or type any model id.
5. **Use for her**, then **Save** at the bottom.

Answers take a few seconds. If something goes wrong (wrong key, no credit, a model that doesn't exist) she tells you in chat.

### Local models (Ollama)
1. Install [Ollama](https://ollama.com/download) **on the computer the game or the server runs on**.
2. In a terminal: `ollama pull llama3.1` (or any other model).
3. In the editor: **Ollama** → the address stays `http://localhost:11434/v1` → **Load list** → pick the model → **Use for her** → **Save**.

LM Studio: start its local server (Developer tab), load a model, then the same in the editor with `http://localhost:1234/v1`.

> On a server "localhost" is the **server's** computer. By default only operators (and the singleplayer host) may use local and custom addresses, see [Config](Config).

## Talk
The **Talk** page of the AI tab:
- **Can speak**: off, she says nothing at all, in chat or in voice chat, and the language model knows she's mute (it still decides what she does).
- **Chattiness**: only answers · quiet · as she is · talks about everything (and says she's hungry early).
- What she may say by herself: **hunger**, **pain**, **calls for help** (with her coordinates), **her joys**, **your joys** (advancements), **greets** you, **comments** on deaths, advancements and who comes and goes.
- For language models: **Hears all chat**, **Decides herself** (picks what to do when nothing's going on), **Vision** (a model that sees images gets what she sees, rendered from her eyes by her owner's game).
- [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat): **Hears voice chat** (players talking near her, turned into text) and **Speaks aloud** (her answers as speech). Both use her owner's OpenAI (or compatible) key.

## Privacy and costs
- Keys are kept per player in the world save (`data/velvet_ai_keys.dat`) and are only used by the server. A girl talks through **her owner's** key.
- What's sent: her character text, her state (health, food, inventory, threats) and the last 20 chat lines with her.
- You pay the service for what you use. `maxTokens` and `cooldownSeconds` in the [Config](Config) keep it small.
