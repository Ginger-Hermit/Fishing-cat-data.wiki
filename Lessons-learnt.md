# Lessons for future projects

### 5.1 Anything that comes from outside is hostile until checked

"Outside" means: the AI's reply, the user's files, saved settings, the network.
The AI is the big one. It was treated as a careful colleague who always returns tidy data.
It should be treated as a stranger who usually returns tidy data.

Rule: **one function cleans each outside value, and nothing else touches it raw.**
Here that is `tidy` (text), `parsePoints` (numbers), `parseRows` (the list), `clean` (names for files).

### 5.2 A wrong answer is worse than no answer

`1.2.3K` becoming 1,200 looked like success. The user would never know.
When unsure, flag it (`?`) and say so in the result message. Never guess silently.

### 5.3 Every wait needs a way out

Two "wait forever" bugs were found (videos, AI requests). Both had the same cause:
waiting for something to happen, with no plan for it never happening.
Rule: **every wait gets a time limit and a message.**

### 5.4 Check limits before spending the user's time or money

The page used to upload everything and let the AI refuse.
Now it checks count and size first, before the first request.
Rule: **fail early, fail cheap, and say exactly which thing is the problem.**

### 5.5 Error messages are part of the product

Three messages blamed the wrong thing (key, internet). A wrong hint is worse than no hint,
because the user goes and "fixes" something that was fine.
Rule: **each message names the real cause, in plain words, with one thing to try.**
Raw programming errors never reach the screen; they go in the Log (`plain`).

### 5.6 Optional steps must not be able to kill the main job

The layout step is a nicety. Its failure used to stop the whole run.
Rule: **if a step only improves the result, its failure falls back to a default.**

### 5.7 Lock what must not change while work is in progress

Buttons were locked during a run; the company list was not.
Rule: **list everything the run depends on and freeze all of it.**

### 5.8 Do not make up facts in records

Earlier update entries had invented times. They were corrected from the real commit times.
Rule: **times, versions and hashes are read from the system, never typed from memory.**

### 5.9 Read before you overwrite

A 155-line README written in another session was replaced with a 20-line one, by a session that did not look first. It was restored from history.
Rule: **look at what is there, and pull the latest version, before writing a file.**

### 5.10 Blockers look like bugs (Discord, 12 Nov 2026)
Posting to Discord failed in Firefox with a vague "something went wrong". The cause was an ad blocker, not the code. Log the real reason, say it in plain words ("an ad blocker may be blocking it"), and put a one-line note next to the feature.

### 5.11 A Test button must say what it tests
Test sent a text message only, so it worked while the picture post never ran, and it looked like the picture was broken. Log every step (files, sizes, answer) so a bug report shows what was actually tapped.

### 5.12 Remember the last good value instead of a placeholder
When the AI could not name the game, the file was called "Game". Keep the last name it did recognise and use that.

### 5.13 Compact screens: hide, but point to it
Rarely used boxes (key, last sheet, Discord, Log) now sit under closed arrows, with one grey line saying where they are. If a script moves an element, wrap the element itself in the closed section, not its parent. Rows of buttons need to wrap on a phone.
