# FAQ

**She doesn't pick up what I throw her.**
Her inventory may be full of things of the same or a higher [caste](Items-and-castes). Thrown items also wait two seconds before anyone can pick them up. Check that *Picks up items* is on.

**She ran away and won't come back.**
She keeps fleeing while monsters hunt her. Once it's quiet she goes back to what she was doing. If she dug in, she writes her coordinates in chat; walk up to her and she climbs out.

**She stands still while I'm in her menu.**
On purpose: so she doesn't walk off while you're busy. In danger she leaves and the menu closes.

**The editor says she's too far away.**
Only NPCs in loaded chunks can be edited. Go closer, or load the chunk.

**She doesn't answer in chat.**
- Start the message with her name: `Elsie, hi`.
- Is the brain set and saved? Look for the ● in **AI**.
- Is your key saved (✓) and does the account have credit?
- With a local model: is Ollama or LM Studio running, and is the address right? On a server it has to run on the server's computer.
- Errors are written to her owner in red.

**I can't set a local address on a server.**
By default only operators may, because the server makes those requests. The owner of the server can allow it with `localForEveryone` in the [Config](Config).

**Can I use her on a server with friends?**
Yes. Install the mod on the server and every client (same version). Every player has his own NPCs and his own API keys.

**Where are skins stored?**
Uploaded skins are in the world folder, `velvet/skins/<hash>.png`. Your own files to pick from are in `.minecraft/velvet/skins`.
