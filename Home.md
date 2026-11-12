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

![The home page on a phone](https://raw.githubusercontent.com/Ginger-Hermit/Fishing-cat-data/main/images/home.png)

![Check your list: fix any cell before you download](https://raw.githubusercontent.com/Ginger-Hermit/Fishing-cat-data/main/images/clan-table.png)

![The Excel file you get](https://raw.githubusercontent.com/Ginger-Hermit/Fishing-cat-data/main/images/clan-excel.png)

![Bills: check your charges](https://raw.githubusercontent.com/Ginger-Hermit/Fishing-cat-data/main/images/bills-table.png)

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
- Ginger: one real run of each tab on the live site (real clan video, real bill photo), then a screenshot. Nothing since 11 Nov has been run with a real AI.
- **Approved by Ginger 12 Nov, not built: clan history in the Excel file.** No extra AI use: old numbers come from the earlier sheet, Excel does the sums.
  - **Leaderboard** tab (front): #, Username, Now, Gained (all time), Best run (+date), Avg / day, Since. Ranked by points gained (Ginger left the choice to Claude). Top 3 shaded like the main sheet. Players who left stay, greyed.
  - **Points history** tab (behind; was called Every run): one column per run with the gain under each number, Clan total row. At a new month, last month folds into one column.
  - **How it's worked out** tab (last): plain-words list of each column with one worked example from the sheet's own top player (Change, % Change, Gained, Best run, Avg / day, Clan total). Static text plus live cell references. No AI.
  - `readPrevious` must carry both tabs forward from the earlier sheet. Mockup was shown and accepted in chat. Add tests to `tests/excel-math.test.js`.
- **Approved by Ginger 12 Nov, not built: Post to Discord (webhook).** Build after the history tabs. First check that Discord takes a file posted from a web page (CORS); if not, post the message only.
  - Settings: one box "Discord webhook link" with a **Test** button (posts "Fishing Cat Data is connected"). Off until a link is pasted. Stored in the browser only (`fcd_hook`), shown and deletable in Privacy, scrubbed from Log and bug report like the key. Accept only `https://discord.com/api/webhooks/...`.
  - After a clan read: **Post to Discord** button next to Download sheet, with a preview of the message (clan, date, top 3 gained with medals, clan total, new players) built by the page, no AI. Posts message plus the .xlsx. Only on tap. Never on Bills.
  - Also a **Copy message** button (no webhook needed).
  - Needs `https://discord.com` in `_headers` connect-src, a Stay safe line, and the "nothing leaves your PC" wording changed to mention Discord when turned on. Never ask Ginger for the webhook link.
  - Sample sheet she approved the look from: built in chat 12 Nov (tabs Leaderboard, Points history, How it's worked out, simpler About, colour keys, Clan Summary without the empty Season Info box). Tab is called **Points history**, not Every run.
- Offered, not approved: one AI request per clan run instead of two; shorter AI replies; PDF bills; compare with the last bill; preview addresses instead of pushing straight to live.

**Not tested yet**
- Any real AI call since 11 Nov, including the whole Bills tab and re-saving pictures as JPEG before sending.
- A real phone by eye (widths were simulated).
- OpenAI. The live security header (`_headers`). "Remember my key" beyond one sighting.

## Latest changes
- **12 Nov 2026:** The first step no longer holds up the run.
- **12 Nov 2026:** Home now shows a sample of the sheet you get.
- **12 Nov 2026:** The Home button now says Make a Roblox clan sheet.

Every change is in the [Changelog](Changelog).

## Find your way
- **[Using it](Using-it):** [How to use it](How-to-use), [What you get](What-you-get), [Features](Features), [Privacy](Privacy), [Security](Security), [Known limits](Known-limits), [FAQ](FAQ), [Licence](Licence)
- **Progress:** [Status](Status), [Changelog](Changelog)
- **[Developers](Developers):** [Read the code](Read-the-code), [Tests](Tests), [AI rules](AI-rules), [How it was built](How-it-was-built), [Stress test log](Stress-test-log), [What broke](What-broke), [Lessons learnt](Lessons-learnt), [Project checklist](Project-checklist)

## Good to know
- Runs use credit on your own AI account.
- Check the sheet before you rely on it. The AI can misread.
- All rights reserved. See the [Licence](Licence).
