# Real Ocean Tides 1.0.0: CurseForge handoff (new project)

Files: the four jars, `cf-images/realtides-logo.png` (512x512), `cf-images/realtides-recipe.png` (556 px wide),
`realtides-CURSEFORGE.md` (description, paste-ready) and `realtides-changelogs-1.0.0.md` (one block per jar), all in
/mnt/project-files/realtides/ (copied to C:\Users\lords\Downloads for a Remote Control session). Verify a jar with
`certutil -hashfile <jar> SHA256`; the hashes are listed at the end.

## 1. Create the project (once): authors.curseforge.com -> Create a Project -> Minecraft -> Mods
- **Name**: Real Ocean Tides (checked 2026-12-07: no CurseForge or Modrinth project of that name; "Tidal", "Tide" and
  "Tidal Waves" exist and are unrelated).
- **Summary**: The sea rises and falls with the sun and moon: low tide uncovers sand bars, tide pools and finds, spring high tides flood the beach.
- **Logo**: cf-images\realtides-logo.png
- **Categories**: World Gen, plus Adventure and RPG and Utility & QoL.
- **Licence**: MIT License.
- **Description**: paste realtides-CURSEFORGE.md; insert realtides-recipe.png after the "Tide Chart" paragraph with the
  editor's image button. Then add the "More mods by ChuckleForge" table (Message in a Bottle, Light Pollution, Pocket Door).
- Source / Issues: leave blank. Save and note the project id from the URL.

## 2. Upload the four files: project -> Files -> Upload file (one upload each)
| Jar | Display name | Game version tick | Loader | Java |
|---|---|---|---|---|
| realtides-1.0.0-mc1.21.1.jar | realtides-1.0.0 for mc1.21.1 | 1.21.1 | NeoForge | Java 21 |
| realtides-1.0.0-mc26.2.jar | realtides-1.0.0 for mc26.2 | 26.2 (or 26.2-snapshot if plain 26.2 is not listed) | NeoForge | Java 25 |
| realtides-1.0.0-mc1.20.1.jar | realtides-1.0.0 for mc1.20.1 | 1.20.1 | Forge | Java 17 |
| realtides-1.0.0-mc1.12.2.jar | realtides-1.0.0 for mc1.12.2 | 1.12.2 | Forge | Java 8 |

- Release type: Release. Environment: Client and Server. Relations: none (Ocean Currents may later list this mod as optional).
- Changelog: the matching block from realtides-changelogs-1.0.0.md. The form may flip the changelog editor to WYSIWYG
  after a paste; switch it back to Markdown and check the text.
- Tick only the one game version, loader and Java the jar is built for.
- Record each file id and the project id.

## 3. Afterwards
- Add the cross-promo table to the new page and put Real Ocean Tides into the tables of Message in a Bottle and Light
  Pollution (3 entries per page). Close the Chrome tabs that were opened.

## SHA256
- realtides-1.0.0-mc1.12.2.jar: `5f32528d3f5211488920fde201c162b76f8138d8acf8a7a0e68e2602b9b86154`
- realtides-1.0.0-mc1.20.1.jar: `c0fea569682e4ba27823f2cb067bb34fc4d3516ad63432325adaeee1aa8f7da5`
- realtides-1.0.0-mc1.21.1.jar: `f34e6eda8c2c2b2216dcc418a3dbe024874f287ebfc245bb166404e90bb8ef69`
- realtides-1.0.0-mc26.2.jar: `6869bd1f8a6a84025553bbb1ee1d0cb05261f362b98b023dff47531e3e634a4b`
- cf-images/realtides-logo.png: `a8485fbd71db045e0f039a667c81c2229ca5512bd602f159b850776fd7389b81`
- cf-images/realtides-recipe.png: `ef04ca1fdbed04acb33451a23f73bdb5546e0040a8edebb77fc23c433385bbb7`
