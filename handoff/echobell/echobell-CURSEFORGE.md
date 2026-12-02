# Echo Bell: CurseForge listing

## Project name
Echo Bell

## Summary (CurseForge limit is 250 characters; this is 196)
A bell that remembers where mobs walked. Ring it and everyone nearby watches translucent ghosts and glowing trails replay the last five minutes: where the creeper came from, where the sheep went.

## Categories
Utility & QoL, Mobs, Cosmetic (Adventure and RPG also fits)

## Files to upload (one per game version, each with this changelog)
- `echobell-1.0.0-mc1.21.1.jar`: 1.21.1, NeoForge
- `echobell-1.0.0-mc26.2.jar`: 26.2, NeoForge
- `echobell-1.0.0-mc1.20.1.jar`: 1.20.1, Forge
- `echobell-1.0.0-mc1.12.2.jar`: 1.12.2, Forge

Changelog 1.0.0: first release. The bell records every mob within 48 blocks for 5 minutes; ring it (click or redstone) to replay translucent ghosts with coloured trails, a burst where each mob was last seen, death echoes, lingering markers, sneak-click filter, comparator output, memory saved in the block, "Listen Closely" advancement.

## Media
- Logo: `images/echobell-logo.png` (512x512, generator images/echobell-logo-make.py)
- Gallery: `images/echobell-recipe-echo-bell.png` (820 px wide, under the 850 px limit; generator images/echobell-recipe-make.py), plus screenshots from a replay (a ghost zombie mid-trail with its red motes, the burst at the end of a trail, and the bell glowing)
- Relations: none (no dependencies)

## Description

---

# Echo Bell

**A bell that remembers where mobs walked. Ring it and watch their ghosts walk it again.**

Something blew up your door, your cows are missing, and the villagers scattered when the raid horn sounded. You could guess. Or you could ring the bell.

## How it works

Place an **Echo Bell** and it quietly keeps track of every mob within 48 blocks, once a second, for the last 5 minutes. Ring it (right-click, or a redstone pulse) and everyone within 64 blocks sees the replay:

- A **translucent ghost** of each mob walks its path, sped up so the whole memory plays in about 15 seconds, oldest first. Baby mobs come back as babies. Named mobs keep their name tags.
- A **trail of glowing motes** follows each ghost. Red for hostile mobs, green for animals, purple for villagers, white for players.
- Each trail ends in a **bright burst** where that mob was last seen. A mob that is still around ends its trail where it stands right now.
- A mob that **died** in range ends its replay with its ghost keeling over and a bigger red burst: there is where the creeper went off.
- After the replay, a few motes **linger for half a minute** at each mob's last spot so you can walk to it.
- **Sneak + right-click** the bell to pick what it replays: everything, hostiles, animals, villagers or players. The bell remembers the choice.

The bell glows and sheds motes while a replay plays, so you can see which one was rung. A **comparator** beside it reads how many trails it remembers (through its filter): a bell on "hostiles" plus a comparator is a mob alarm. The memory is saved with the block, so it survives relogs and restarts.

## Uses

- Find the tunnel the zombies keep coming from.
- See where that creeper walked in, and where it was hiding.
- Track down the animal that wandered out of the pen.
- Watch the villagers' night-time routes before you build their walls.
- Server owners: turn on `recordPlayers` to replay who walked through the base. It is **off by default**, because people may not want their walks replayed.

## Recipe

A bell, an amethyst shard on each side, an echo shard above. Echo shards come from ancient cities, so you will have been under the deep dark first. JEI and EMI show it.

## Config

`serverconfig/echobell-server.toml`: record radius, minutes kept, sample rate, mobs per bell, players on/off, ring radius, replay length, ghosts on/off, name tags on/off.

## Good to know

- A bell records while its chunk is loaded. Its memory is saved in the block (a few kilobytes per bell).
- The ghost is a copy of the mob's kind, not its exact look: wool colours, horse markings and worn armour are not kept.
- Ghosts are not entities. You cannot hit them and they block nothing.
- Needed on both the server and every client, like any mod that adds a block.
- No keybinds, no commands. Works alongside claim mods, Create, JEI/EMI, Jade, shaders and Sodium-style renderers.

Builds for Minecraft 1.21.1 (NeoForge), 26.2 (NeoForge), 1.20.1 (Forge) and 1.12.2 (Forge). On 1.12.2 the recipe is ender pearl + nether quartz + gold ingot + planks (no bell or amethyst there) and the config is `config/echobell.cfg`. MIT.
