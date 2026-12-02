Pocket Themes 1.2.1 for Minecraft 1.20.1 (Forge 47, Java 17)

Changes since 1.2.0.

**Bug and error check** (1.2.1)
- Every class, mixin target (checked against the 1.20.1 SRG mappings), recipe, advancement, biome, model and language key went through a full check; the code compiles clean and every game and Pocket Door reference it makes resolves.
- Fix: on 1.20.1 the mod could crash with an AbstractMethodError (m_61035_ or m_203407_) when a theme was installed or when something touched the invisible sky wall. Two small pieces of code (the sky wall's "not solid, not view-blocking" rules and the biome painter) were left with their development names by the build tool, so Forge could not call them. Rebuilt with the fixed tool; checked with javap.
- Fix: using a theme kit for a theme that is already installed in the pocket switches to that theme (as before) and now counts as a successful use: the hand swings and the kit is kept, where it used to report a failed use.
- `/pocket admin theme <owner> <theme>` is registered as one command tree instead of one copy per theme (same words, same behaviour).
- No id or save-format changes. Requires Pocket Door 1.10.2 or newer (1.12.0 on CurseForge).

