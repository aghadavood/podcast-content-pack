# Podcast Content Pack

Turn one source (article, transcript, podcast text, PDF, or URL) into a publish-ready Persian podcast episode and its full content pack: a 20-minute episode script, titles and descriptions, 10 practical tweets, an HTML poster, a trailer script, and a Telegram post.

## What's inside

- `OpenCode-Guide-NuNBNRuZ.pdf` — Persian step-by-step guide (free from the «نون به نرخ روز» group): from a YouTube video to a complete podcast episode using OpenCode, this skill, and a free model.
- `podcast-skill.txt` — the reusable skill/instructions. Give it a source and it produces the whole pack, based only on that source (no invented facts, no ads).
- `episode-legora-yc-story/` — a complete worked example: the Legora / Y Combinator episode produced with the skill.

## Example episode

`episode-legora-yc-story/`

| File | Content |
|---|---|
| `0-notes.md` | Fact sheet extracted from the source (internal notes) |
| `1-script.md` | ~20-minute Persian episode script (~2,600 words) |
| `2-titles-description.md` | 7 titles, podcast description, YouTube description with chapters |
| `3-tweets.md` | 10 standalone practical Persian tweets |
| `4-poster.html` | Self-contained 1080×1350 poster (open in a browser and screenshot it) |
| `5-trailer.md` | 45–60 second trailer/reel script |
| `6-telegram.md` | Short Persian Telegram post |

## How to use

1. Copy `podcast-skill.txt` into your agent/assistant instructions, or paste its contents as a prompt.
2. Give it one source: a file path, a URL, or pasted text.
3. It creates an `episode-<slug>/` folder with the seven files above.

Show name, host name, and call-to-action are optional — placeholders are used when they are not provided.

## License

MIT — see `LICENSE`. The example episode is based on a public talk transcript; please respect the original speakers' rights for any reuse of that episode's text.
