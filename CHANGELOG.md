# Changelog

## [Unreleased]
### Changed
- Repo root tidied: the boardroom pitch kit (decks, `build_*.py` builders and playbook docs) moved to `pitch/`; sample decks moved to `examples/`. Each builder now writes its output next to itself, so it works from any folder
- Decks `generate.py` writes to the repo root are gitignored
- Pitch materials say Claude Opus 5.5 (they still said Opus 4.6); the pitch deck .pptx and .html were rebuilt
- CI tests Python 3.11–3.14 and lints with ruff (syntax errors and pyflakes); GitHub Actions are pinned to commit SHAs

### Removed
- "The future of Iran vs USA_Israel War…" sample deck

### Fixed
- Unused imports and two unused test variables (found by ruff)

### Added
- `SECURITY.md`: report vulnerabilities privately through GitHub

## [4.7.1] — 2026-11-15
### Security
- `healthcheck.py` no longer prints any part of your API keys. It showed the first 8 characters of `UNSPLASH_ACCESS_KEY` (and the `ANTHROPIC_API_KEY` prefix); both now just say "set" (CodeQL `py/clear-text-logging-sensitive-data`)
- CI workflows declare read-only token permissions

## [4.7.0] — 2026-11-10
### Changed
- Default provider moves to **Claude Opus 5.5** (`claude-opus-5-5`), still with adaptive thinking at `high` effort. Measured: a 12-slide deck in 36 s for about $0.065. `max_tokens` 6000 → 16000, since thinking and the deck share it
- Draft mode (`--provider claude-haiku`, `--draft`) moves to **Claude Haiku 5.5** (`claude-haiku-5-5`) with thinking off and `medium` effort. Measured on a 12-slide deck: 7.5x cheaper ($0.0008 vs $0.0061) and about 1.8x faster than Haiku 4.5, with the requested slide count kept
- `--draft` cost estimates use Haiku 5.5 prices (the old figure used neither Haiku 4.5's nor Haiku 5.5's prices) and the measured Opus 5.5 cost
- `anthropic` 0.84.0 → 2.7.0 (API version `2026-10-21`)

### Fixed
- If Claude declines a topic, generation now says so (`ValueError` with the refusal category) instead of failing with a JSON or `StopIteration` error. Opus requests first retry on a fallback model (`fallbacks: "default"`)

## [4.6.1] — 2026-10-12
### Fixed
- Claude Code plugin manifest passes `claude plugin validate`: `repository` is a URL, `license` is MIT and the unsupported `components` field is gone
- Install docs: the plugin is now installed from the Moodswing9 marketplace (`claude plugin marketplace add Moodswing9/claude-plugins`, then `claude plugin install deck-generator@moodswing9`). The previously documented `npx skills add` installs only the skill, not the slash commands

### Changed
- Plugin renamed to `deck-generator`: Claude Code reserves plugin names starting with `claude-` for Anthropic. The repository name and the `/deck` and `/deck-remix` commands are unchanged

### Added
- CI validates the plugin manifest on every push and pull request

## [4.6.0] — 2026-06-18
### Changed
- SKILL.md documents Claude Opus 4.7 as the primary model, with a provider comparison (Opus 4.7, Haiku 4.5, NVIDIA Palmyra)
- `plugin.json` description corrected from Opus 4.6 to Opus 4.7

## [4.5.0] — 2026-05-15
### Added
- NVIDIA Palmyra-Creative-122B provider (`--provider nvidia`) via NVIDIA NIM
- Vision pass for `--remix`: Phi-4 multimodal describes embedded slide images; DePlot extracts chart data into tables
- Unsplash photo embedding (`--images`) — searches and embeds relevant photos per slide
- Streamlit web UI (`app.py`) — browser-based frontend for the generator
- GitHub Actions CI — pytest on Python 3.11 and 3.12
- `--slides N` flag to control slide count (4–20, default 12)
- `--no-notes` flag to omit speaker notes

### Changed
- `generate_content()` uses `thinking: {type: "adaptive"}` for deeper reasoning on complex topics

## [4.4.0] — 2026-05-09
### Added
- `--provider claude-haiku` — fast-draft generation with Claude Haiku 4.5, same slide schema as Opus without adaptive thinking
- 6 unit tests for the Haiku provider

## [4.3.0] — 2026-05-07
### Added
- Claude Code plugin: `/deck` and `/deck-remix` slash commands, `claude-deck-generator` skill and plugin manifest

## [4.2.0] — 2026-04-26
### Added
- `--vision` (with `--remix`) — analyses each image in the source deck with Phi-4 multimodal and extracts chart data with DePlot, adding visual context to the remix

## [4.1.0] — 2026-04-23
### Added
- `--provider nvidia` — generate slides with NVIDIA NIM (Palmyra-Creative-122B); same themes, formats and flags as the Anthropic path
- Slide image analysis (Phi-4 multimodal) and chart-to-table extraction (DePlot) helpers; requires `NVIDIA_API_KEY`

## [4.0.0] — 2026-04-21
### Added
- Claude Haiku 4.5 fast-draft provider (`--provider claude-haiku`) — 4,000-token ceiling, no adaptive thinking, same output schema
- `--slides` count control clamped to 4–20

## [3.0.0] — 2026-03-15
### Added
- `--remix old.pptx` — ingest existing deck via MarkItDown, rebuild with Claude while preserving structure and content

## [2.0.0] — 2026-03-15
### Added
- HTML output format (`--format html`) — self-contained single file with CSS custom properties
- 4 themes: `corporate`, `dark`, `minimal`, `vibrant`
- Speaker notes in PPTX and HTML output
- Custom slide builders: closing slide, objection handling deck, Q&A prep deck, visual direction brief

## [1.1.0] — 2026-03-15
### Added
- Generated pitch decks attached as release assets: PowerPoint, HTML, and an animated opening slide

## [1.0.0] — 2026-03-15
### Added
- Claude Opus 4.6 with adaptive thinking generates structured slide content
- PPTX output via `python-pptx` (blank layouts, all elements drawn manually)
- `SLIDE_SCHEMA` enforcing consistent JSON structure: title, subtitle, bullets, notes, quote, stat slide types
- Auto-derived output filename from topic
