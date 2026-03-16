---
name: github-trending
description: Fetch GitHub Trending repositories (daily/weekly/monthly top 10). Use when the user wants to see today's hottest GitHub repos, trending projects, or star rankings.
argument-hint: "[daily|weekly|monthly] [language]"
allowed-tools: Bash
---

# GitHub Trending Top 10

Fetch the GitHub Trending repositories by scraping the public trending page. No API token required.

## Arguments

- `$0` (optional): Time range — `daily` (default), `weekly`, or `monthly`
- `$1` (optional): Programming language filter — e.g., `python`, `javascript`, `rust`, `go`

Examples:
- `/github-trending` — daily top 10, all languages
- `/github-trending weekly` — weekly top 10
- `/github-trending daily python` — daily top 10 Python repos

## Instructions

Determine the `since` and `language` parameters from arguments:
- If `$0` is provided and is one of `daily`, `weekly`, `monthly`, use it. Otherwise default to `daily`.
- If `$1` is provided, use it as the language filter.

Run the following script using `python -X utf8`:

```python
import urllib.request
import re
import sys
import html as html_mod

since = "$0" if "$0" in ("daily", "weekly", "monthly") else "daily"
language = "$1".strip() if "$1" else ""

url = f"https://github.com/trending/{language}?since={since}"
req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
resp = urllib.request.urlopen(req, timeout=15)
raw = resp.read().decode("utf-8")

articles = raw.split('<article class="Box-row">')
results = []

for article in articles[1:11]:
    # Repo name (owner/repo)
    m = re.search(r'<h2[^>]*>\s*<a[^>]*href="(/[^"]+)"', article)
    name = m.group(1).strip("/") if m else "unknown"

    # Description
    m = re.search(r'<p class="col-9[^"]*"[^>]*>(.*?)</p>', article, re.DOTALL)
    desc = html_mod.unescape(re.sub(r'\s+', ' ', m.group(1)).strip()) if m else ""

    # Stars in this period
    m = re.search(r'([\d,]+)\s+stars\s+(today|this week|this month)', article)
    period_stars = m.group(1) if m else "N/A"
    period_label = m.group(2) if m else "today"

    # Total stars
    m = re.search(r'href="/[^"]+/stargazers"[^>]*>\s*(?:<[^>]+>\s*)*?([\d,]+)', article)
    total_stars = m.group(1).strip() if m else "N/A"

    # Language
    m = re.search(r'<span itemprop="programmingLanguage">(.*?)</span>', article)
    lang = m.group(1).strip() if m else ""

    results.append({
        "name": name,
        "period_stars": period_stars,
        "period_label": period_label,
        "total_stars": total_stars,
        "lang": lang,
        "desc": desc,
    })

lang_display = f" ({language})" if language else ""
print("=" * 60)
print(f"  GitHub Trending - {since.capitalize()} Top 10{lang_display}")
print("=" * 60)

for i, r in enumerate(results, 1):
    lang_str = f" [{r['lang']}]" if r["lang"] else ""
    print(f"\n{i}. {r['name']}{lang_str}")
    print(f"   +{r['period_stars']} {r['period_label']} | {r['total_stars']} total")
    if r["desc"]:
        print(f"   {r['desc']}")

if not results:
    print("\n  No trending repos found. The page structure may have changed.")

print("\n" + "=" * 60)
```

Present the output to the user in a clean, readable format (e.g., a markdown table). If the script fails due to network issues or HTML structure changes, inform the user and suggest retrying.
