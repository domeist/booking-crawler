# Booking Crawler

[![CI](https://github.com/domeist/booking-crawler/actions/workflows/ci.yml/badge.svg)](https://github.com/domeist/booking-crawler/actions/workflows/ci.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
[![MIT licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)

**Get every guest review of a Booking.com property into one text file, then ask an AI what guests
really think.**

Reading hundreds of reviews before you book takes hours. Paste the link, wait a few minutes, and
ask your AI "is it noisy at night?" or "what do people complain about?"

```
$ booking-crawler "https://www.booking.com/hotel/al/guest-house-shtaka.en-gb.html"
Property: Guest House Shtaka
Fetching reviews from the review API
  25 of 79 reviews
  ...
  79 of 79 reviews
Done. 79 reviews scraped.
Report saved to results/guest-house-shtaka.txt
```

## Use it with an AI agent

For [Claude Code](https://claude.com/claude-code), install it as a skill:

```bash
git clone https://github.com/domeist/booking-crawler.git ~/.claude/skills/booking-crawler
```

Then just ask:

> Get the reviews for https://www.booking.com/hotel/al/guest-house-shtaka.en-gb.html and tell me
> the main complaints.

The agent sets everything up on first use. Other agents that support `SKILL.md` skills can use the
same folder.

## Use it yourself

You need **Python 3.10+** and Git.

```bash
git clone https://github.com/domeist/booking-crawler.git
cd booking-crawler
python3 -m venv .venv
source .venv/bin/activate                  # Windows: .venv\Scripts\activate
pip install .
playwright install --with-deps chromium    # macOS and Windows: leave out --with-deps
```

The last line downloads the browser the tool drives. On Linux it asks for your `sudo` password.

Then run it with any property link:

```bash
booking-crawler "https://www.booking.com/hotel/al/guest-house-shtaka.en-gb.html"
```

A browser window opens while it works. That's expected: hidden browsers get blocked more often.
When it finishes, upload the file from `results/` to [Claude](https://claude.ai) or any other AI.

## What you get

The property's details and category scores, then every review with its date, score, text, room,
length of stay, traveller type and the property's reply.

```
PROPERTY: Guest House Shtaka
Address: Rruga Gole Gushi, 6001 Gjirokastër, Albania
Overall score: 9.6 (Exceptional) from 79 reviews

Score breakdown:
  Staff: 9.9
  Cleanliness: 9.9
  Location: 8.9
  ...

--- Review 1 ---
Eric, United States, 2025-10-03
Stay: Solo traveller | Double or Twin Room | 1 night, October 2025
Score: 10
Title: Excellent value and location.
Liked: Spotless clean. Good sized room. Amazing breakfast!
Disliked: Needs handrail on stairs.
Property replied: thank you very much
```

Tracking codes are removed from the link saved in the file.

## Options

| Option | What it does |
|---|---|
| `-o`, `--output PATH` | Where to save the report. Default: `results/<property-name>.txt` |
| `--mode standard` | Click through the reviews page by page. Much slower, but a good fallback |
| `--headless` | No browser window. More likely to be blocked |
| `--debug` | Save a screenshot and the page source. These can contain your session details, so don't post them publicly |
| `--traceback` | Show the full error, for bug reports |
| `--version` | Print the version |

## Troubleshooting

| Problem | Fix |
|---|---|
| "Chromium is not installed" | `python -m playwright install chromium` |
| Bot check | Run without `--headless`, solve it in the browser window, then run again. Wait a while between repeat runs |
| No reviews, or blank ones | Try `--mode standard`. If that fails, [open an issue](https://github.com/domeist/booking-crawler/issues) describing the problem. Don't attach the `--debug` files publicly: they can contain your Booking.com session details |
| Dates or property type look wrong | Use the English (`.en-gb.html`) link |

## How it works

A real browser opens the property page and clicks "Read all reviews". The tool captures the request
Booking.com makes for them and repeats it, 25 reviews at a time. If that fails, it reads the reviews
off the page instead. If Booking.com stops responding part-way, you get what was collected and a
warning saying how many are missing.

Your computer talks only to Booking.com. Nothing is sent to the author, and there are no accounts
or API keys.

## Fair use

This is an unofficial tool, not affiliated with Booking.com, and it can break when their site
changes. Their Terms of Service restrict automated access, so read them and use it at your own risk,
for personal research only. No bulk or commercial scraping.

Reports contain guests' names, countries and words. That's personal data: don't republish it.

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
```

Tests need no browser or network. Read [CLAUDE.md](CLAUDE.md) before changing the scraping code.

## Licence

[MIT](LICENSE)
