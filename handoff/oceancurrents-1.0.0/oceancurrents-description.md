**The ocean finally does something.**

![Ocean Currents](oceancurrents-showcase.png)

Long, winding **current lanes** run through every sea. Row into one and your boat picks up speed and carries you for thousands of blocks; row against it and it's slow going. Jump in and you're swept along. Drop something and it drifts off down the lane. The lanes come from your world seed, so they're the same for everyone on your server, and they're marked by **foam streaks** on the surface, so you can read the water from the deck of your boat.

Where a lane bends hard the water turns in a slow **eddy**. Boats get spun around, and anything floating spirals in and collects at the middle: drifting items don't despawn while they travel, so the flotsam of the whole lane ends up there, waiting for a beachcomber.

**Dolphins ride the lanes**, so a pod shooting past shows you where one runs. **Fishing from a boat in a strong lane** gives better odds of hauling up treasure.

## Three things to craft

- **Drift Compass**: the needle points downstream, and holding it reads out the current's strength and heading.
- **Sea Anchor**: hold it (either hand) and the current lets go of you and your boat. Fish or wait in a lane without drifting off.
- **Drift Buoy**: a glowing float whose flag points the way the current runs. Boats within 3 blocks are **moored**, so your boat is still there when you come back. Right-click it to read the current.

![Recipes](oceancurrents-recipes.png)

Four advancements, a `/currents` command (`here` for everyone; `strength`, `on`, `off` for ops) and a config for everything: lane width, speeds, what gets pushed, eddies, dimensions and biomes, foam density.

## Pairs with

- **Real Ocean Tides**: near shore the current sets toward the land as the tide comes in and out again as it falls; spring tides make every lane stronger.
- **Message in a Bottle**: a bottle thrown into a lane is caught by the current and gets where it's going twice as fast.

Both are optional; Ocean Currents works on its own.

## Performance

The current is a pure function of position, so nothing is stored or scanned. Each tick it only looks at boats, items and swimmers already in loaded sea water. Foam is client-side and only near you.

## Versions

Minecraft 1.21.1 (NeoForge 21.1+), 26.2 (NeoForge), 1.20.1 (Forge 47+) and 1.12.2 (Forge 14.23.5+). On 1.12.2 there are no dolphins, so that part is left out, and because items sink in 1.12 water they bob up to the surface on open sea to drift. Two 1.12.2 recipes differ, since kelp and chains don't exist there:

![1.12.2 recipes](oceancurrents-recipes-1.12.2.png)

**Known limits:** water blocks don't visibly flow (the foam shows the current). Create and Valkyrien Skies ships are not moved; other mods' boats only with the `otherModBoats` option.

MIT licence.
