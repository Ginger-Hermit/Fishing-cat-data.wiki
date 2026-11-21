<div align="center">

# Fishing Cat Data

**Roblox clan lists and household bills → tidy Excel sheets.**

[![Live](https://img.shields.io/badge/live-fishing--cat--data.pages.dev-2ea44f)](https://fishing-cat-data.pages.dev)
![Free](https://img.shields.io/badge/price-free-blue)
![Built by AI](https://img.shields.io/badge/built%20by-Claude-purple)

[**Open the site**](https://fishing-cat-data.pages.dev) · [Code](https://github.com/Ginger-Hermit/Fishing-cat-data)

</div>

## At a glance
- **Clan sheet:** screenshots or a video of a Roblox clan member list (any Roblox game) become a sheet with Rank, Username, Role and Points. Add last week's sheet to see the change.
- **Bills:** photos of power, gas, water, phone and other bills become a sheet with one row per charge, plus a **Summary** tab with cost by type.
- **Discord:** post a finished sheet to your Discord channel with a webhook link you paste. Optional.
- **Check before you download:** after the AI reads your pictures, an Excel-style table lets you fix any cell first.
- **Your own AI key:** Google Gemini is the default and has a free key. Anthropic works too. OpenAI was removed on 14 Nov.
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
- **Post to Discord: built 12 Nov (clan and Bills); tab simplified 13 Nov (link first, header picture and ping shown before Post (no More options), help links to Discord's guide).** Link box sits on both tabs (not saved unless "Remember my link"; never in Log or bug report; only `discord.com/api/webhooks/...`). Clan message has a detailed what-changed summary; no AI. **Table picture built 12 Nov:** canvas picture (no AI) posted with the message and .xlsx; header artwork picked once in Settings, kept in the browser only. Clan: #, Username, Role, Points, Change with gold/silver/bronze; Bills: simple charges table. Looked at in headless Chrome only. Ginger has posted to a real Discord channel several times (14 Nov).
- **Fix first:** nothing from the 12 Nov break report (items 1 to 5 fixed). `tests/check.py` now scans for risky code patterns on every push.
- **Break test:** 17 Nov one extra Discord batch (down, hangs, junk reply, broken header picture) in `tools/attack.py`, 79/79 pass; 2nd batch: 404, 401, 403, 413, slow reply; 3rd: header picture uploads; 4th: odd links in the link box (ptb/canary/discordapp links refused on purpose). Ginger: no more break-test rounds.
- **Google Sheet sync, approved 19 Nov. Batch 1 (sign-in) built 19 Nov, v1.1.115, works with real Google (Ginger signed in, 19 Nov; Google project Default Gemini Project, external, PUBLISHED 19 Nov, privacy.html live; no longer test-only). Client ID now built into the page (v1.1.117), so anyone taps Connect Google; Sign out button always shown (v1.1.121). Old unused client secret (ends 4mzj) still to delete. Batches 2 and 3 not built. Batch 2 also adds a Connect Google button + status above Post on Clan and Bills tabs (mockup shown 19 Nov, Ginger liked it, not yet formally approved); update the wiki pages (WIKI_HOME/USING/DEV) for Google then. Break check of sign-in, AI replies, Discord link, bills/Excel done 19 Nov: clean, 79/79.** Settings > Developer > Connect Google. 3 batches: (1) sign-in, (2) make the sheet, then each read replaces it with the newest data incl. history (no earlier sheet upload or download; anything typed in the sheet is overwritten), (3) history tabs, sheet link in Discord post, typed Season points and Rank boxes. Ginger sets up Google once; give steps one at a time. Mockups were pictures only. One batch per chat. Gemini backup is now lite only (19 Nov, v1.1.112), not tried with real Gemini.
- **Later (19 Nov):** tidy up. Remove ~40 unused CSS styles (`s11`, `s12`, `c30` to `c37`, etc.) and element `dccol` (check none are made at runtime first). Delete ~25 old session branches and the old `developer/before-after/` pictures. Ginger said later.
- Offered, not approved: one AI request per clan run (saves ~20s on Gemini); PDF-bill and compare-with-last-bill ideas; preview tabs for Leaderboard and Points history.

**Not tested yet**
- Real Excel by eye (new clan tabs, new Bills Summary): only LibreOffice.
- A real phone by eye. The live `_headers` security header. "Remember my key" beyond one sighting.

## Latest changes
- **[1.1.181] - 2026-11-21:** **One What changed box in Discord post** · What changed is one green and red box with the whole clan line, who went up, who went down and who is new.
- **[1.1.180] - 2026-11-21:** **Green and red lists in Discord post** · What changed now shows Went up, Went down and New as green or red lists. The Colours setting is gone.
- **[1.1.179] - 2026-11-21:** **Old Google link no longer blocks the sheet update** · A Google sheet link left in the link box no longer stops the sync. When connected, it is replaced by the synced sheet link.

Every change is in the [Changelog](Changelog).

## Find your way
- **[Using it](Using-it):** [How to use it](How-to-use), [What you get](What-you-get), [Features](Features), [Privacy](Privacy), [Security](Security), [Known limits](Known-limits), [FAQ](FAQ), [Licence](Licence)
- **Progress:** [Status](Status), [Changelog](Changelog)
- **[Developers](Developers):** [Read the code](Read-the-code), [Tests](Tests), [AI rules](AI-rules), [How it was built](How-it-was-built), [Stress test log](Stress-test-log), [What broke](What-broke), [Lessons learnt](Lessons-learnt), [Project checklist](Project-checklist)

## Good to know
- Runs use credit on your own AI account.
- Check the sheet before you rely on it. The AI can misread.
- All rights reserved. See the [Licence](Licence).
