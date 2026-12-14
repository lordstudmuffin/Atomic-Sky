# Ocean Currents 1.0.0: CurseForge handoff (new project)

Kit: this folder (handoff/oceancurrents-1.0.0 on branch claude/project-thread-1jhjoa of lordstudmuffin/atomic-sky).
Fetch it into C:\Users\lords\Downloads\oceancurrents-1.0.0\ (sparse checkout or `git archive`), then verify every file
with `certutil -hashfile <file> SHA256` against the list at the end. Do not commit anything to the repo.

## 1. Create the project: authors.curseforge.com -> Create a Project -> Minecraft -> Mods
- **Name**: Ocean Currents. Search CurseForge and Modrinth for that exact name right before creating (checked free on
  2026-12-07). If the form says the name is taken, STOP and report back; do not pick another.
- **Summary**: The sea moves: current lanes carry boats, swimmers, items and bottles across the ocean. Read them by the foam, follow them with a Drift Compass, moor at a Drift Buoy.
- **Logo**: oceancurrents-logo.png (512x512, made by the logo thread).
- **Categories**: World Gen, plus Adventure and RPG and Utility & QoL if more are allowed.
- **Licence**: MIT License.
- **Allow Comments: ON. Distribution: "Allow distribution to 3rd party".** (Kyle's standing rule; no question needed.)
- **Description** (Markdown editor if offered): paste oceancurrents-description.md. Upload the three images with the
  editor's image button where the `![...](file.png)` lines are (showcase at the top, recipes after "Three things to
  craft", the 1.12.2 recipes under "Versions"). Paragraphs are single lines on purpose; check the preview has no hard
  line breaks in the middle of sentences.
- Then add the "More mods by ChuckleForge" table at the end (same HTML block as our other pages; method in the
  curseforge-cross-promo note): Real Ocean Tides (1863006), Message in a Bottle (1847117), Light Pollution (1848357).
- Source / Issues: leave blank. Save and note the project id.

## 2. Upload the four files: project -> Files -> Upload file (one each)
| Jar | Display name | Game version tick | Loader | Java |
|---|---|---|---|---|
| oceancurrents-1.0.0-mc1.21.1.jar | oceancurrents-1.0.0 for mc1.21.1 | 1.21.1 | NeoForge | Java 21 |
| oceancurrents-1.0.0-mc26.2.jar | oceancurrents-1.0.0 for mc26.2 | 26.2 | NeoForge | Java 25 |
| oceancurrents-1.0.0-mc1.20.1.jar | oceancurrents-1.0.0 for mc1.20.1 | 1.20.1 | Forge | Java 17 |
| oceancurrents-1.0.0-mc1.12.2.jar | oceancurrents-1.0.0 for mc1.12.2 | 1.12.2 | Forge | Java 8 |

- Release type: Release. Environment: Client and Server (both sides need it). Relations: none.
- Changelog: the matching block from oceancurrents-changelogs-1.0.0.md (the 1.12.2 jar has its own block). Switch the
  changelog editor back to Markdown if the form flips it after a paste, and check the text.
- Record each file id and the project id.

## 3. Afterwards
- Put Ocean Currents into the cross-promo tables of Real Ocean Tides (1863006) and Message in a Bottle (1847117),
  replacing the least related entry, keeping 3 (RoT: replace Pocket Door; MiB: replace Real Time Capsule).
- Close the Chrome tabs that were opened.
- Report project id, file ids and the page URL back in the thread.

## SHA256
- oceancurrents-1.0.0-mc1.12.2.jar: `3e96c6013b7c3059c9cabc59074782be1a345ac2bff12caaf36b9e4a3d54e214`
- oceancurrents-1.0.0-mc1.20.1.jar: `d756d80872202178b13898a5be130685b172693e7df2ecc93fae43b3a38d8d40`
- oceancurrents-1.0.0-mc1.21.1.jar: `5875f941a91b7756fde4ba05f737a81480fd8e7ad37a73f270943c10573c0bd4`
- oceancurrents-1.0.0-mc26.2.jar: `7dfbdf746b514d6cd1eea4ea5363119547b603e7ba20c8b1965ef63fe7ad780b`
- oceancurrents-logo.png: `bba9056337d514f09ad58567e2853f75331383d4eec57c01493478e40bd251ac`
- oceancurrents-recipes-1.12.2.png: `81bf361eec7b1f60d68d0641043d713ed40358b9a42dbc4b4fe78a85cbf531ae`
- oceancurrents-recipes.png: `593ea5cd91590bbd2c1feca16870ed2b9559217c43f1d598e3f75b83cd4d4f5c`
- oceancurrents-showcase.png: `8d291b67d1742210b0c3462a5a4c17e0d4153ed8f831a5654868bfa0307c0540`
