# github-trending-skill

A Claude Code skill that fetches GitHub Trending repositories — no API token required.

## Features

- Scrapes the public GitHub Trending page directly
- Supports **daily**, **weekly**, and **monthly** time ranges
- Optional **language filter** (Python, JavaScript, Rust, etc.)
- Shows repo name, language, period star gain, total stars, and description
- Works on Windows, macOS, and Linux (only requires Python 3)

## Install

```bash
npx skills add l1546/github-trending-skill@github-trending -g -y
```

Or manually copy `skills/github-trending/SKILL.md` to `~/.claude/skills/github-trending/SKILL.md`.

## Usage

In Claude Code, use the slash command:

```
/github-trending                  # Daily top 10, all languages
/github-trending weekly           # Weekly top 10
/github-trending daily python     # Daily top 10, Python only
/github-trending monthly rust     # Monthly top 10, Rust only
```

## Example Output

```
============================================================
  GitHub Trending - Daily Top 10
============================================================

1. user/awesome-project [Python]
   +3,257 today | 29,314 total
   An awesome project that does awesome things

2. org/cool-tool [TypeScript]
   +1,867 today | 15,287 total
   A cool tool for developers
...
============================================================
```

## Requirements

- Python 3.6+
- Internet access (no API token needed)

## License

MIT
