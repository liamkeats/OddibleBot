# Oddible Discord Picks Integration

This repo contains a self-contained Discord cog and helper modules that integrate
with the **Oddible** sports insights API. :contentReference[oaicite:0]{index=0}

It’s designed as a **code sample** to show how I structure:

- API integrations  
- Data transformation & deduplication  
- `discord.py` cogs and embed formatting  

The same logic powers production commands like `!nba`, `!nfl`, and `!nbaprops`
in my larger **AI Picks** Discord bot.

---

## What it does

This code takes raw Oddible data and turns it into a clean, Discord-ready “picks dashboard.” :contentReference[oaicite:1]{index=1}

It:

- Calls Oddible’s `/trending` endpoint for leagues like **NBA** and **NFL**
- Deduplicates and ranks picks based on hit rate and odds
- Groups picks by type:
  - Spread  
  - Totals  
  - Moneyline  
  - Player props  
  - Other  
- Builds clean, readable Discord messages & embeds, including:
  - A “Top insights for \<league\>” header line
  - Group header embeds (e.g. **Spread Picks**, **Totals Picks**)
  - One embed per pick with:
    - Matchup / market
    - Odds and hit rate
    - Multi-book deeplinks (DraftKings, FanDuel, BetMGM, PrizePicks, Underdog, Novig, etc.)
  - A bottom promo card for the Oddible 7-day free trial

This repo is intentionally focused on the **core logic and formatting**, rather
than being a full production bot.

---

## File overview

```text
books.py        # Canonical sportsbook slugs and helpers for validating / prioritizing books
utils.py        # Grouping, deduping, scoring, deeplink formatting, and message building
oddible_cog.py  # Discord cog that wires everything together into commands
bot.py          # Minimal example bot wiring the cog into a discord.py Bot (for local testing)
__init__.py     # Marks this directory as a Python package
``` :contentReference[oaicite:2]{index=2}

---

## Module details

### `books.py`

Handles sportsbook metadata and validation: :contentReference[oaicite:3]{index=3}

- Defines canonical sportsbook slugs (e.g. `draftkings`, `fanduel`, `betmgm`,
  `prizepicks`, `underdog`, `novig`)
- Tracks which books support **deeplinks**, so the bot can link directly to
  bet slips on specific sportsbooks
- Provides helpers such as:
  - `validate_books(...)`  
    Filters an input list of books down to known, supported ones
  - `prioritize_deeplink_books(...)`  
    Sorts and truncates a list of books according to deeplink priority

This module keeps the rest of the code from having to hard-code book names or
worry about invalid inputs.

---

### `utils.py`

This is where most of the “brains” live. It turns raw Oddible API responses
into **Discord-ready content**. :contentReference[oaicite:4]{index=4}

#### Grouping

- Buckets picks into categories, for example:
  - `spread`
  - `totals`
  - `moneyline`
  - `player_props`
  - `other`
- Defines:
  - `GROUP_ORDER` – the order in which groups should be displayed
  - `GROUP_LABELS` – human-friendly labels for each group
  - `GROUP_COLOURS` – colour mapping for group embeds

#### Deduplication & diversification

- Removes duplicate or near-duplicate picks
- Applies rules so users don’t see 10 versions of the same angle
- Ensures the final output is:
  - **High-signal** (strong picks ranked first)
  - **Diverse** (spread across games, markets, and sides)

#### Formatting

- `format_pick_line(...)` takes a raw Oddible pick and turns it into a
  human-readable text block that includes:
  - Matchup (teams or player name)
  - Market type (spread / total / prop)
  - Odds and hit rate
- Output is designed to:
  - Look clean in Discord
  - Work well with embeds
  - Respect Discord’s character limits

#### Deeplinks

- `parse_deeplinks(...)` parses Oddible’s deeplink payload into a usable structure
- `format_deeplink_block(...)`:
  - Chooses the best books using a priority list
  - Substitutes placeholders like `{state}` or `{wagerAmount}`
  - Produces a short block of text with clickable “Bet now on \<Book\>” links
    that can be placed inside an embed

Overall, `utils.py` takes unstructured API data and transforms it into **grouped,
ranked, and nicely formatted** content for Discord.

---

### `oddible_cog.py`

`oddible_cog.py` defines `OddibleCog`, a `discord.ext.commands.Cog` that exposes
the Oddible integration as standard Discord commands. :contentReference[oaicite:5]{index=5}

#### Commands

The cog provides:

- `!nba` – fetch NBA main-market picks  
- `!nfl` – fetch NFL main-market picks  
- `!nbaprops` – fetch NBA player props  

Each command follows a common pipeline:

1. **Build request payload**  
   (leagues, number of picks, risk level, sportsbooks, `player_props` flag, etc.)

2. **Call Oddible’s `/trending` endpoint** via `requests`:
   - Handle network errors and timeouts
   - Parse and validate the JSON response

3. **Shape the data** using `utils.py`:
   - Deduplicate & diversify picks
   - Group picks by type
   - Build Discord-friendly strings and deeplink blocks

4. **Create embeds**:
   - A “Top insights” header line (plain text)
   - For each group:
     - A header embed (e.g. **Spread Picks**)
     - One embed per pick in that group
   - A final Oddible promo embed (“Oddible 7 Days FREE”)

5. **Send messages** into the channel where the command was invoked

#### Error handling

If the API returns an error or the request fails, the cog:

- Shows a user-friendly error in Discord  
- Avoids crashing the bot or failing silently  

This keeps the Discord UX clean, even when the upstream API is unstable.

---

### `bot.py`

A minimal example `discord.py` bot that wires `OddibleCog` into a `commands.Bot`
instance. :contentReference[oaicite:6]{index=6}

High-level responsibilities:

- Create a `commands.Bot` with the appropriate intents
- Load environment variables (Discord token, Oddible API key)
- Add `OddibleCog` to the bot on startup
- Start the bot loop

This file is **not** intended to be a full production bot. It exists as:

- A reference for how the cog is used inside a bot
- A simple entry point for local testing or code review

In production, this cog is integrated into a much larger Discord bot
(**AI Picks Bot**). Here, the emphasis is on showing the integration in isolation.

---

## High-level flow (`!nba` example)

End-to-end flow for a command like `!nba`: :contentReference[oaicite:7]{index=7}

1. **User command**  
   A user types `!nba` in a channel.

2. **Command handler**  
   `OddibleCog.nba_cmd` runs and calls `_run_oddible_command(...)` with:
   - `league_label = "NBA"`
   - `leagues = ["NBA"]`
   - `player_props = None`

3. **API request**  
   `_run_oddible_command` calls `fetch_trending(...)`:
   - Sends a POST request to Oddible’s `/trending` endpoint
   - Includes leagues, risk level, and sportsbook preferences
   - Uses the configured `ODDIBLE_API_KEY`

4. **Data shaping**  
   The JSON response is passed through utilities from `utils.py`:
   - Deduplicate & diversify picks
   - Group by type (spread, totals, etc.)
   - Format each pick’s display line and deeplink block

5. **Embed generation**  
   For each group:
   - Build a header embed with a title and colour
   - Build one embed per pick, including:
     - **Title** – matchup / bet description  
     - **Description** – odds, hit rate, deeplinks  
     - **Footer** – group label + “Powered by Oddible”

6. **Discord output**  
   The cog sends, in order:
   - `Top insights 📈 for **NBA** tonight 👇`
   - One message per group, containing:
     - The group header embed
     - All pick embeds for that group
   - A final promo embed for Oddible’s 7-day free trial

The result is a structured, scannable dashboard of today’s best picks for a
league, presented directly inside Discord.

---

## Tech stack

- **Python** (3.11+ recommended)  
- **[discord.py](https://discordpy.readthedocs.io/)** – bot framework and embed utilities  
- **requests** – HTTP client for the Oddible API  
- **python-dotenv** (optional) – managing API keys / tokens via environment variables  

All dependencies are listed in [`requirements.txt`](./requirements.txt).

---
