# Skyrune data

Skyrune is a client mod for Hypixel SkyBlock, for Minecraft 26.2 and 26.3 on Fabric. It is a personal project: only its author uses it, and it is not publicly released.

This repository holds the mod's game data, and nothing else: no code and no programs. When Hypixel renames a menu or changes a chat line, the fix ships here as a data release, so the mod picks it up without a new build.

## What the data is

- `data/game/`: Hypixel's own wording that Skyrune recognises, such as menu titles, button names, slot positions, tab-list labels, chat lines and scoreboard titles.
- `data/core/`: the numbers Skyrune's gear engine uses: the list of stats, reforges, gems, enchants, pets, attributes and armor set bonuses.
- `data/loadouts/`: gear guides for SkyBlock activities, listing which items cover each need at each stage. Each guide names the sources its facts came from.
- `keys.json`, `manifest.json` and their `.sig` files: the signatures that prove a release is genuine.

## How releases are checked

Skyrune trusts one root key, built into the mod. The root key signs `keys.json`, the list of keys allowed to publish releases. Each release's `manifest.json` is signed by one of those keys and lists every file with its SHA-256 hash and size.

Before using a release, Skyrune checks both signatures, every hash, every size and every file's format. It refuses a release whose number is lower than one it has already used. It downloads only from this repository over https and sends nothing about the player. If any check fails, it keeps the data it already has. The data is only ever read: Skyrune never runs anything from this repository.

## No downloads here

This repository never contains a Skyrune jar or any other program. A jar, an installer, or a download link in this repository, in its releases or in a fork is not from the Skyrune project. Don't run it.

## Hypixel API use

Skyrune runs only in its author's own game, with the author's own Hypixel API key. The key stays in that game's settings: it is never in the mod's code, in this repository or in a release, and Skyrune never asks anyone else for a key.

With that key, Skyrune reads the author's own SkyBlock profile and garden to compare the author's gear with the guides. It asks only when the author opens those pages or refreshes them, and keeps the answer cached. Bazaar prices come from Hypixel's public Bazaar endpoint, which needs no key. Skyrune collects nothing about other players and shares nothing it reads.

## Credits

- Jacob's contest times and lowest BIN prices come from [EliteSkyblock](https://eliteskyblock.com).
- Bazaar prices come from the [Hypixel API](https://api.hypixel.net).
- Some chat-line patterns were checked against [SkyHanni](https://github.com/hannibal002/SkyHanni) and [Skyblocker](https://github.com/SkyblockerMod/Skyblocker). The storage overlay and inventory buttons follow [NotEnoughUpdates](https://github.com/NotEnoughUpdates/NotEnoughUpdates).
- Sea creature catch messages (`data/game/fishing.json`), base slayer XP per tier (`data/game/slayer.json`) and dungeon chat lines (`data/game/dungeons.json`) come from [SkyHanni-REPO](https://github.com/SkyHanniStudios/SkyHanni-REPO), used under the MIT License below.
- `catalogue/<hash>.zip` is Skyrune's item catalogue: item files, the newest item models and the reforge and gem tables from [NotEnoughUpdates-REPO](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO), unchanged, used under the MIT License below. The signed manifest lists it by hash.
- Pet levels (`data/core/petlevels.json`: XP per level, rarity offsets, and the dragons' levels to 200) come from [NotEnoughUpdates-REPO](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO), used under the MIT License below. The item list reads that repository directly from GitHub.
- Skill, Catacombs, slayer and Heart of the Mountain level tables (`data/game/profile.json`) come from [NotEnoughUpdates-REPO](https://github.com/NotEnoughUpdates/NotEnoughUpdates-REPO) (`constants/leveling.json`), used under the MIT License below.
- Hoppity egg spots (`data/game/hoppity.json`) come from [SkyHanni-REPO](https://github.com/SkyHanniStudios/SkyHanni-REPO) (`constants/HoppityEggLocations.json`), used under the MIT License below.
- Dungeon room names, shapes, secret and crypt counts and room fingerprints (`data/game/dungeon-rooms.json`) come from [Odin](https://github.com/odtheking/OdinFabric) (`assets/odin/rooms.json`), used under the BSD 3-Clause License below.
- Dungeon secret positions (`data/gpl/dungeon-secrets.json`) come from [Skyblocker](https://github.com/SkyblockerMod/Skyblocker), which credits much of them to [DungeonRoomsMod](https://github.com/Quantizr/DungeonRoomsMod) (Copyright 2021 Quantizr(_risk)). They are GPL-3.0: see the Licence section.

Skyrune is not affiliated with Hypixel or Mojang.

## Licence

The data in this repository is licensed under [CC BY 4.0](LICENSE). You may reuse it if you credit Skyrune. The parts taken from SkyHanni-REPO and NotEnoughUpdates-REPO stay under their MIT Licenses, and the part taken from Odin under its BSD 3-Clause License (all below).

Everything in `data/gpl/` is licensed under the GNU General Public License version 3 (or later), not CC BY. The full licence text is in `data/gpl/copying.json`. These files are kept apart from the rest of the data, and Skyrune only reads them as data.

SkyHanni-REPO:

> MIT License
>
> Copyright (c) 2022 hannibal2
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

NotEnoughUpdates-REPO:

> MIT License
>
> Copyright (c) 2020 Moulberry
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Odin:

> BSD 3-Clause License
>
> Copyright (c) 2025, odtheking
>
> Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
>
> 1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
> 2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
> 3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
