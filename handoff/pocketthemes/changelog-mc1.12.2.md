Pocket Themes 1.2.1 for Minecraft 1.12.2 (Forge 14.23.5.2860, Java 8)

Changes since 1.2.0.

**Bug and error check** (1.2.1)
- Every class, packet, recipe, advancement, blockstate, model and language key went through a full check; the code compiles clean and every game and Pocket Door reference it makes resolves.
- Fix: in singleplayer or on a LAN world, the theme could vanish on your screen (plain sky, white fog, no room weather) when the game loaded another dimension in the background, for example someone going through a portal, until the theme was next changed. The client now keeps the theme the server told it.
- Fix: 33 "Exception loading model for variant" errors in the log at startup. The invisible sky wall and scene light blocks pointed at a model that does not exist on 1.12.2; they now have an empty model of their own. Nothing changed in the world: those blocks were always invisible.
- Fix: using a theme kit for a theme that is already installed in the pocket switches to that theme (as before) and now counts as a successful use: the hand swings and the kit is kept, where it used to report a failed use.
- No id or save-format changes. Requires Pocket Door 1.10.2 or newer (1.12.0 on CurseForge).
