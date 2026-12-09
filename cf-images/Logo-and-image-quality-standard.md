# Logo & image quality standard

Kyle's minimum bar for every CurseForge logo, thumbnail and listing image (set 2026-12-02, repeated 2026-12-09 after the Villager Language and Wandering Herds logos fell short). Check every new image against this **before** it is uploaded.

## The bar
The logo must look as good and as eye-catching as **Pocket Door**'s logo. If it would look out of place next to these, it is not done:
Pocket Door, Message in a Bottle, Portable Workshop Tent, Atomic Sky, Villager Language (v2), Wandering Herds (v2).
Reference sheet: `/mnt/project-files/mod-images/logo-reference-sheet.png` (project files).

## What makes the good ones work
- **One clear hero subject**, big and fully in frame, readable at 64 px (the size CurseForge shows in search).
- **A scene, not a sticker**: sky, horizon, ground, a time of day (night, dusk, golden hour). Never a flat colour or a plain circle badge.
- **Real Minecraft pixels**: built from the game's own textures and model shapes (blocks, items, mob boxes in 3/4 view), crisp 8 px texels, no blurry upscales.
- **Soft light on top of crisp pixels**: glows, bloom on lights, rim light, sparkles, a vignette. This is what makes it pop.
- **Depth**: something in front, something behind (far herd, distant houses, stars).
- **Shows what the mod does** in one glance (door into a pocket, a herd on its trail, a villager speaking half-learned words).
- **Little or no text.** If text is used, it is chunky pixel text with an outline/plate, and fully inside the frame.

## Pre-upload checklist
- [ ] 512x512 PNG, nothing important cut off at the edges
- [ ] Put it side by side with the Pocket Door logo: same quality level?
- [ ] Shrink it to 64 px: can you still tell what it is?
- [ ] Hero subject from real Minecraft textures/models, not a hand-drawn blob or a stretched 16 px icon
- [ ] Scene background with lighting and depth
- [ ] No flat placeholder shapes, no muddy or mushy faces, no unreadable text
- [ ] Recipe images: dark sheet in the Pocket Door style, under 850 px wide, real item icons
- [ ] Generator script saved next to the image (`<mod>/images/<mod>-logo-make.py`) so it can be tweaked later

## Tools (project files)
- `/mnt/project-files/mod-images/`: `logokit.py` (scene, glow, vignette helpers), `boxkit.py` (Minecraft model boxes in 3/4 view), `mcimg.py` + `make-recipes.py` (recipe sheets)
- Example generators: `pocketdoor/logo-make.py`, `messagebottle/images/messagebottle-logo-make.py`, `villagerlanguage/images/villagerlanguage-logo-make.py`, `animalmigration/images/wanderingherds-logo-make.py`
