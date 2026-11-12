# Fishing Cat Data

Turn Roblox clan screenshots or video, and photos of household bills, into Excel sheets. An AI reads the pictures and the page makes the sheet.

- **Use it:** https://fishing-cat-data.pages.dev
- **Code:** https://github.com/Ginger-Hermit/Fishing-cat-data

## At a glance
- **Clan sheet:** screenshots or a video of a Roblox clan member list (any Roblox game) become a sheet with Rank, Username, Role and Points. Add last week's sheet to see the change.
- **Bills:** photos of power, gas, water, phone and other bills become a sheet with one row per charge, plus a **Summary** tab with cost by type.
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
A clan leader scrolls a member list and types the points into a sheet by hand. This page does that from screenshots or a video. The whole page is one file with no new packages, and every line of code was written by an AI, with the author giving the ideas and testing it. See [How it was built](How-it-was-built) and [What broke](What-broke) for the honest version.

## Where things stand
**Next**
- **Bills slow on Gemini = Google overload** (12 Nov: 503 "high demand" after 54s on gemini-3.8-flash). Built: 3 tries, and the 2nd and 3rd switch to gemini-3.7-flash then gemini-3.5-flash-lite (a missing backup model, 404, also moves on to the next). Not tested with real Gemini. If it still fails often, consider making 3.7 the default.
- **Post to Discord (approved 12 Nov, not built).** First check that Discord takes a file from a web page (CORS), else post the message only. Settings box "Discord webhook link" + Test (stored in browser as `fcd_hook`, shown and deletable in Privacy, scrubbed from Log and bug report, only `https://discord.com/api/webhooks/...`). After a clan read: **Post to Discord** (preview: clan, date, top 3 gained, total, new players; built by the page, no AI; message plus .xlsx; on tap only; never on Bills) and **Copy message**. Needs `https://discord.com` in `_headers`, a Stay safe line, "nothing leaves your PC" wording updated. Never ask for the webhook link.
- Ginger: one real run of each tab on the live site, then a screenshot.
- Offered, not approved: one AI request per clan run (saves ~20s on Gemini); PDF-bill and compare-with-last-bill ideas; preview tabs for Leaderboard and Points history.

**Not tested yet**
- Any real AI call since 11 Nov (Bills tab, JPEG re-save, PDFs). OpenAI.
- Real Excel by eye (new clan tabs, new Bills Summary): only LibreOffice.
- A real phone by eye. The live `_headers` security header. "Remember my key" beyond one sighting.

## Latest changes
- **12 Nov 2026:** The busy-AI backups are now gemini-3.7-flash then gemini-3.5-flash-lite, and a backup that no longer exists is skipped.
- **12 Nov 2026:** When Google says gemini-3.8-flash is overloaded, the retries now use older Gemini models, which are usually less busy.
- **12 Nov 2026:** When Google (or another AI company) says it is busy, the page waits a few seconds and tries again, up to 3 times, instead of failing at once.

Every change is in the [Changelog](Changelog).

## Find your way
- **[Using it](Using-it):** [How to use it](How-to-use), [What you get](What-you-get), [Features](Features), [Privacy](Privacy), [Security](Security), [Known limits](Known-limits), [FAQ](FAQ), [Licence](Licence)
- **Progress:** [Status](Status), [Changelog](Changelog)
- **[Developers](Developers):** [Read the code](Read-the-code), [Tests](Tests), [AI rules](AI-rules), [How it was built](How-it-was-built), [Stress test log](Stress-test-log), [What broke](What-broke), [Lessons learnt](Lessons-learnt), [Project checklist](Project-checklist)

## Good to know
- Runs use credit on your own AI account.
- Check the sheet before you rely on it. The AI can misread.
- All rights reserved. See the [Licence](Licence).
