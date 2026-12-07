---
name: horror-animation
description: Horror Animation Studio (v0.17.2, converted from the lumenstick-2d-horror plugin). Use for 2D horror animation, horror cartoons, rules horror, creepypasta animation or scary animated shorts built from a voiceover, script or idea; for writing rules-based horror stories, survival guides, handbook stories and narration scripts; for DreadRules scene-only videos (rules on in-world TV, clipboard, chalkboard, monitor, mirror, door note, intercom) and the DreadRules browser renderer PWA; for horror sound design, rule cards, captions, thumbnails, post text, monster prompts (Warden, Bagface); and for installing or repairing the studio (Node, Python, ffmpeg, "ffmpeg is missing").
---

# Horror Animation Studio

One skill, everything from the plugin kept. This folder is the plugin root: `tools/`, `skills/`, `dreadrules-renderer/`, `tests/` sit exactly where the docs expect them, so every relative path in the guides still works. Run commands from this folder.

## Route first

Read the matching guide fully before acting. A request can use more than one.

| The person wants | Read | Then |
|---|---|---|
| A horror video or animation from a voiceover, script or idea; monsters, sets, captions, thumbnails, post text | `skills/2d-horror-animation/GUIDE.md` | follow its intake, build and audit steps |
| A rules horror story, survival guide, handbook story, or a narration script | `skills/rules-horror-writer/GUIDE.md` | run its intake, write, then `scripts/audit.py` and `scripts/make_narration.py` |
| Rules shown on in-world objects (DreadRules scene-only), rule cards | `skills/2d-horror-animation/references/DREADRULES.md` and `STRICT-RULES.md` | `node tools/dreadrules.mjs`, `node tools/rules_check.mjs` |
| A `.dreadrules` file for the portable DreadRules Renderer EXE | `skills/2d-horror-animation/references/DREADRULES.md` (section: Export) | `node tools/dreadrules.mjs ... --project .` writes `exports/<safe-title>.dreadrules` every time |
| A render in the browser | `dreadrules-renderer/README.md` | serve the folder, import a `.dreadrules` project, Record |
| Install, check or repair the studio | `skills/animation-setup/GUIDE.md` | `python3 tools/doctor.py` |

First video on a new machine: run the setup guide before building anything.

## Map

- `skills/2d-horror-animation/`: `GUIDE.md`, `references/` (DREADRULES, STRICT-RULES, SCENE-DETAIL, RULES-TO-VIDEO, angle and monster references), `kit/` (three.js engine, `kit/web/dreadcore.js`, `three.module.js`, characters, sets, `kit/dreadproject.mjs` = the `.dreadrules` exporter, `kit/exports/` = exported projects)
- `skills/rules-horror-writer/`: `GUIDE.md`, `references/` (rule-craft, prose-style, narration and video), `scripts/` (audit, narration export)
- `skills/animation-setup/`: `GUIDE.md`
- `tools/`: `new_project.py`, `dreadrules.mjs`, `rules_check.mjs`, `rules_extract.py`, `scene_audit.mjs`, `tts.py`, `words.py`, `align.py`, `captions.py`, `srt.py`, `thumbnail.mjs`, `sheet.py`, `mix.py`, `dread_audio.py`, `horror_sounds.py`, `instruments.py`, `dsp.py`, `doctor.py`, `STANDARDS.md`, `requirements.txt`
- `dreadrules-renderer/`: static PWA (needs the three.js CDN once, record WebM in-browser)
- `tests/`: `node --test tests/unit.test.mjs tests/dreadrules-export.test.mjs`; `chk_*.mjs` are engine sanity scripts
- `licenses/THIRD-PARTY.md`, `LICENSE` (MIT), `.claude-plugin/plugin.json` (original metadata, version 0.17.2)

## Rules that carry across modes

- The guides name each other as "skills" (rules-horror-writer, animation-setup). Read those names as the matching `GUIDE.md` above.
- Network may be off. Rendering needs a browser or Chromium plus ffmpeg; if a step cannot run, say so and hand over the project files and exact commands instead of claiming a render.
- API keys come from environment variables only. Never write a key into a file, script or the conversation record.
- Never claim a build, render or test passed unless it ran.
