# Skyrune data

Skyrune is a client mod for Hypixel SkyBlock, for Minecraft 26.2 on Fabric. It is a personal project and is not publicly released.

This repository holds the mod's game data, and nothing else: no code and no programs. When Hypixel renames a menu or changes a chat line, the fix ships here as a data release, so the mod picks it up without a new build.

## What the data is

- `data/game/`: Hypixel's own wording that Skyrune recognises, such as menu titles, button names, slot positions, tab-list labels, chat lines and scoreboard titles.
- `data/loadouts/`: gear guides for SkyBlock activities, listing which items cover each need at each stage. Each guide names the sources its facts came from.
- `keys.json`, `manifest.json` and their `.sig` files: the signatures that prove a release is genuine.

## How releases are checked

Skyrune trusts one root key, built into the mod. The root key signs `keys.json`, the list of keys allowed to publish releases. Each release's `manifest.json` is signed by one of those keys and lists every file with its SHA-256 hash and size.

Before using a release, Skyrune checks both signatures, every hash, every size and every file's format. It refuses a release whose number is lower than one it has already used. It downloads only from this repository over https and sends nothing about the player. If any check fails, it keeps the data it already has. The data is only ever read: Skyrune never runs anything from this repository.

## No downloads here

This repository never contains a Skyrune jar or any other program. A jar, an installer, or a download link in this repository, in its releases or in a fork is not from the Skyrune project. Don't run it.

## Hypixel API use

With the player's own Hypixel API key, Skyrune reads that player's SkyBlock profile to compare their gear with the guides. Bazaar prices come from Hypixel's public Bazaar endpoint, which needs no key. Nothing Skyrune reads is shared with anyone.

## Credits

- Jacob's contest times and lowest BIN prices come from [EliteSkyblock](https://eliteskyblock.com).
- Bazaar prices come from the [Hypixel API](https://api.hypixel.net).
- Some chat-line patterns were checked against [SkyHanni](https://github.com/hannibal002/SkyHanni) and [Skyblocker](https://github.com/SkyblockerMod/Skyblocker). The storage overlay and inventory buttons follow [NotEnoughUpdates](https://github.com/NotEnoughUpdates/NotEnoughUpdates).

Skyrune is not affiliated with Hypixel or Mojang.

## Licence

The data in this repository is licensed under [CC BY 4.0](LICENSE). You may reuse it if you credit Skyrune.
