# Fishing Cat Data

Turn Roblox clan screenshots or video, and photos of household bills, into Excel sheets. An AI reads the pictures and the page makes the sheet.

- **Use it:** https://fishing-cat-data.pages.dev
- **Code:** https://github.com/Ginger-Hermit/Fishing-cat-data

## At a glance
- **Clan sheet:** screenshots or a video of a Roblox clan member list (any Roblox game) become a sheet with Rank, Username, Role and Points. Add last week's sheet to see the change.
- **Bills:** photos of power, gas, water, phone and other bills become a sheet with one row per charge, plus a **Summary** tab with cost by type.
- **Discord:** post a finished sheet to your Discord channel with a webhook link you paste. Optional.
- **Check before you download:** after the AI reads your pictures, an Excel-style table lets you fix any cell first.
- **Your own AI key:** Google Gemini is the default and has a free key. Anthropic works too. OpenAI is not tested yet.
- **Private:** no accounts and no server of ours. Pictures go only to the AI company you pick, straight from your browser.

## What it looks like
Sample data, not real people.

## How it works
1. You add pictures, or a short video of you scrolling the list.
2. The AI works out the game and clan, then reads the names and points.
3. The page checks the reply and shows you a table to fix.
4. You tap **Download sheet** and get an Excel file.

For bills the AI only copies what it sees. The sheet does all the sums and conversions.

## The story in short
A clan leader scrolls a member list and types the points into a sheet by hand. This page does that from screenshots or a video. The whole page is three small files with no new packages, and every line of code was written by an AI, with the author giving the ideas and testing it. See [How it was built](How-it-was-built) and [What broke](What-broke) for the honest version.

## Where things stand
**Next**
- **Bills slow on Gemini = Google overload** (12 Nov: 503 "high demand" after 54s on gemini-3.8-flash). Built: 3 tries, and the 2nd and 3rd switch to gemini-3.7-flash then gemini-3.5-flash-lite (a missing backup model, 404, also moves on to the next). Not tested with real Gemini. If it still fails often, consider making 3.7 the default.
- **Post to Discord: built 12 Nov (clan and Bills); tab simplified 13 Nov (link first, header picture and ping under More options, help links to Discord's guide).** Link box sits on both tabs (not saved unless "Remember my link"; never in Log or bug report; only `discord.com/api/webhooks/...`). Clan message has a detailed what-changed summary; no AI. Not tested with a real Discord channel. **Table picture built 12 Nov:** canvas picture (no AI) posted with the message and .xlsx; header artwork picked once in Settings, kept in the browser only. Clan: #, Username, Role, Points, Change with gold/silver/bronze; Bills: simple charges table. Looked at in headless Chrome only; not tested with a real Discord channel or a real poster.
- **Fix first:** nothing from the 12 Nov break report (items 1 to 5 fixed). `tests/check.py` now scans for risky code patterns on every push.
- **Later:** break-test round 2 is planned in `developer/BREAK_TEST_PLAN.md` (security first, then bad input). Not started.
- Offered, not approved: one AI request per clan run (saves ~20s on Gemini); PDF-bill and compare-with-last-bill ideas; preview tabs for Leaderboard and Points history.

**Not tested yet**
- OpenAI. (12 Nov: Ginger tested every tab on the live site with real AI.)
- Real Excel by eye (new clan tabs, new Bills Summary): only LibreOffice.
- A real phone by eye. The live `_headers` security header. "Remember my key" beyond one sighting.

## Latest changes
- **13 Nov 2026:** Settings has an Easier reading option with wider spacing, a Don't save anything switch for shared computers, and a choice of how long a saved key or Discord link is kept. New free checks test the keyboard and the privacy switches.
- **13 Nov 2026:** Home now has a short directory of pages, each with its own colour on the tab and side bars. The clan tab has fewer notes and bigger tick boxes, and the tabs no longer get cut off.
- **13 Nov 2026:** Sheet names use normal time, like 'Loki - 13 Nov 2026 2.05pm.xlsx'.

Every change is in the [Changelog](Changelog).

## Find your way
- **[Using it](Using-it):** [How to use it](How-to-use), [What you get](What-you-get), [Features](Features), [Privacy](Privacy), [Security](Security), [Known limits](Known-limits), [FAQ](FAQ), [Licence](Licence)
- **Progress:** [Status](Status), [Changelog](Changelog)
- **[Developers](Developers):** [Read the code](Read-the-code), [Tests](Tests), [AI rules](AI-rules), [How it was built](How-it-was-built), [Stress test log](Stress-test-log), [What broke](What-broke), [Lessons learnt](Lessons-learnt), [Project checklist](Project-checklist)

## Good to know
- Runs use credit on your own AI account.
- Check the sheet before you rely on it. The AI can misread.
- All rights reserved. See the [Licence](Licence).
