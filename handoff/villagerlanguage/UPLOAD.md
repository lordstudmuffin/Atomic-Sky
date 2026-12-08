# Villager Language 1.0.22: CurseForge upload (Kyle typed the approval in the project thread)

Kyle's approval, typed by him: "Create the CurseForge project Villager Language and upload the four 1.0.22 jars".

1. Download every file listed in SHA256SUMS from
   https://raw.githubusercontent.com/lordstudmuffin/atomic-sky/claude/project-thread-moecnr/handoff/villagerlanguage/<file>
   into C:\Users\lords\Downloads\villagerlanguage-1.0.22\ and check each sha256 against SHA256SUMS.
2. In Chrome (Kyle's profile, signed in to CurseForge as ChuckleForge), authors.curseforge.com -> Create Project,
   Minecraft -> Mods. Fields from villagerlanguage-curseforge-project.md: name "Villager Language", summary,
   categories (Adventure and RPG + Mobs + Utility & QoL if offered), licence MIT, logo villagerlanguage-logo.png.
   If the name is reported taken, STOP and report back (Kyle must type a new name).
   Description: paste villagerlanguage-curseforge-description.md WITHOUT its "Changelog" sections, in Markdown mode.
   Put the recipe image (villagerlanguage-recipe.png) under the Phrasebook section and the screenshots 01, 04 and 05
   in the description too (CurseForge image upload in the description editor), or add all 8 PNGs to the Images tab.
3. Upload 4 files (one at a time), per file: display name "villagerlanguage-1.0.22 for mc<version>", Release,
   Client + Server, exactly one game version + one loader + one Java tick, no relations, Markdown changelog from the
   matching section of villagerlanguage-changelogs-1.0.22.md (switch the editor back to Markdown if it flips):
   - villagerlanguage-1.0.22-mc1.21.1.jar: Minecraft 1.21.1, NeoForge, Java 21
   - villagerlanguage-1.0.22-mc26.2.jar: Minecraft 26.2, NeoForge, Java 25
   - villagerlanguage-1.0.22-mc1.20.1.jar: Minecraft 1.20.1, Forge, Java 17
   - villagerlanguage-1.0.22-mc1.12.2.jar: Minecraft 1.12.2, Forge, Java 8
4. Cross-promo: GET /_api/projects?range=[0,49] for ids/avatars; append the "More mods by ChuckleForge" block
   (see the end of the description file; pick Echo Bell, Message in a Bottle, Mob Photo Album) via
   PUT /_api/projects/description/{id}. Then add Villager Language to the Echo Bell and Message in a Bottle pages,
   replacing their weakest pick (keep 3 per page).
5. Close every tab you opened. Report: project id + URL, the 4 file ids and their status, which images went up.
Never route around a permission/safety block: stop and report it.
