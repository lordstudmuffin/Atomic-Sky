# Real Ocean Tides (CurseForge listing)

**The sea rises and falls with the sun and moon.**

Two high tides and two low tides every day: high at noon and midnight, low at dawn and dusk. Ordinary days move the sea
one block; full and new moon bring spring tides that move it two.

**Low tide** pulls the top of the sea back and uncovers the shallows: sand bars, causeways between islands you can walk at
low water, and tide pools in every dip of the sea floor. The uncovered seabed washes up finds: fish, kelp, sea pickles,
prismarine, bones, and now and then a nautilus shell or a heart of the sea. Fish left high and dry slip back into the
water. Kelp, seagrass and waterlogged blocks in the shallows dry out with the sea and come back when it returns.

**Every coast, not just ocean biomes.** The tide follows all sea water joined to the ocean, whether the shore is a beach,
plains, a swamp or a forest. Lakes and ponds that are not joined to the sea stay still.

**High tide** pushes the sea up the beach and into anything left open at beach level. A wall, a closed door or one block
up keeps you dry. Boats on the sand float off.

**Tide Chart:** paper, a compass and a prismarine shard. Hold it to see the tide on the action bar; right-click for the
forecast with the moon phase and the next spring tide. Players at beach level get a warning when a spring tide starts
coming in.

**Built to be light.** Only the top layer or two of water ever changes. A tide step is spread over as many ticks as it
needs (8 chunks per tick by default), writes blocks with no neighbour updates and no fluid cascades, and remembers
exactly which blocks it changed so it restores only those. Nothing a player placed is ever removed. Chunks without
players cost nothing.

**Config:** amplitudes, tides per day, how far inland the flood reaches, flooding above sea level on or off, chunk budget,
beachcombing loot, dimensions. Datapack tags: `realtides:tidal` (biomes) and `realtides:seabed`.

**Commands:** `/tides status`, `/tides set <-2..2>`, `/tides reset` (ops).

**For modders:** `com.realtides.api.RealTides` gives the tide level, direction, phase and spring tides to other mods
(Ocean Currents uses it).

Works alongside Pocket Door, Ocean Currents, Message in a Bottle and the rest of the family.
