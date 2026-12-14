# Message in a Bottle 1.0.2: CurseForge upload handoff

Project: Message in a Bottle, CurseForge project id 1847117 (https://www.curseforge.com/minecraft/mc-mods/message-in-a-bottle).
Upload these four files as new files on that project, in the same style as the 1.0.1 files:

| file | display name | game version | loader | Java | sha256 |
|---|---|---|---|---|---|
| messagebottle-1.0.2-mc1.21.1.jar | messagebottle-1.0.2 for mc1.21.1 | 1.21.1 | NeoForge | Java 21 | 418768ae16a7fd2ef8e609dea6cd41e2336141d61b11248b03b54c3485c77330 |
| messagebottle-1.0.2-mc26.2.jar | messagebottle-1.0.2 for mc26.2 | 26.2 | NeoForge | Java 21 | ba36b8c9ceb0f1535fc4f2212fea435a385d0c7b14c3e73051f08f3662e12cd7 |
| messagebottle-1.0.2-mc1.20.1.jar | messagebottle-1.0.2 for mc1.20.1 | 1.20.1 | Forge | Java 17 | 0549422e7d04679e72bdc72dffe32fe8eadd39442a97193f2356ec4e452ce9a5 |
| messagebottle-1.0.2-mc1.12.2.jar | messagebottle-1.0.2 for mc1.12.2 | 1.12.2 | Forge | Java 8 | f2d995c9bd43bcd2561d3e9ef8984de79d5703cad9abb3f00e1a20792211b175 |

Every file: Release, Client + Server, only the one game version / loader / Java tick above, no relations,
and the per-file changelog below pasted in Markdown mode (the form flips the box to WYSIWYG; switch it back before saving).
Keep comments on and third-party distribution allowed (project settings; already set).

## Per-file changelogs (paste into each file's changelog box, Markdown)

**messagebottle-1.0.2-mc1.21.1.jar** (NeoForge 21.1+):
```
## 1.0.2
- Messages from the deep can be translated: the built-in sailor notes are now translation keys, so every player reads them in their own language. (Notes players write were always kept exactly as typed, in any language.)
- New config: `deepNotes` adds your own deep-sea notes (plain text or translation keys), `deepNotesReplaceBuiltIn` uses only yours.
- Deep-sea gifts now come from the loot table `messagebottle:gameplay/deep_bottle`, so datapacks and pack makers can change them. Default gifts are unchanged.
## 1.0.1
- Shore search walks to the nearest waterline, so bottles wash up on almost any bank or beach.
- Writing screen: counter and Anonymous box no longer overlap the Seal button; the note keeps focus after Seal.
- Reading screen wraps long footer lines.
- Sealed and washed-up bottles are fire-proof.
## 1.0.0
- First release.
```

**messagebottle-1.0.2-mc26.2.jar** (NeoForge 26.2), **messagebottle-1.0.2-mc1.20.1.jar** (Forge 47.x):
```
## 1.0.2
- Messages from the deep can be translated: the built-in sailor notes are now translation keys, so every player reads them in their own language. (Notes players write were always kept exactly as typed, in any language.)
- New config: `deepNotes` adds your own deep-sea notes (plain text or translation keys), `deepNotesReplaceBuiltIn` uses only yours.
- Deep-sea gifts now come from the loot table `messagebottle:gameplay/deep_bottle`, so datapacks and pack makers can change them. Default gifts are unchanged.
## 1.0.1
- First release for this Minecraft version. Same features as the 1.21.1 build: write, gift, seal, throw, drift, wash up near another player, read, reply; fishing, messages from the deep, /bottle commands, three advancements, full config.
```

**messagebottle-1.0.2-mc1.12.2.jar** (Forge 14.23.5):
```
## 1.0.2
- Messages from the deep can be translated: the built-in sailor notes are now translation keys, so every player reads them in their own language. (Notes players write were always kept exactly as typed, in any language.)
- New config: `deepNotes` adds your own deep-sea notes (plain text or translation keys), `deepNotesReplaceBuiltIn` uses only yours.
- Deep-sea gifts now come from the loot table `messagebottle:gameplay/deep_bottle`, so pack makers (LootTweaker or a resource override) can change them. Default gifts are unchanged.
- Fixed the Castaway advancement background (missing sand texture on 1.12.2).
## 1.0.1
- First release for 1.12.2. Same features as the 1.21.1 build. Config is config/messagebottle.cfg. Deep-sea gifts are prismarine, sea lanterns, sponges, emeralds, fish and (rarely) a golden apple. Items cannot be fire-proof on 1.12.2; a thrown bottle still pops back out of lava.
```

