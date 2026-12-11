Follow ~/code/AGENTS.md.

This repo is a Claude skill, not an app. SKILL.md is the entry point Claude loads; README.md is the public install page. It is installed by cloning into ~/.claude/skills/cinematic-game-video (check that path for a second copy before editing, and keep them the same).

- Layout: SKILL.md, references/ (porting, physics, quality, music-and-sound, craft, lessons), templates/film/ (director, post, title), scripts/ (render, studio, stream-render, mix.py, measure.py, cdp.mjs), examples/.
- Audio rules for every video it makes: no game sound effects, no noise-based sounds, sine and triangle voices only, nothing timed to a kill. scripts/measure.py checks the final mix (under 1% of energy above 6 kHz in the worst 0.25 s, max sample jump under 0.1).
- Every Chrome it launches must pass `--mute-audio` (scripts/cdp.mjs already does). Never add a launcher without it.
- No captions or text overlays in the videos; the title card is the game's name in heavy angular lettering with its link.
- No em dashes in anything it writes for a game or site.
- Do not commit zips or .skill bundles (releases carry them). Never commit renders or frames.
