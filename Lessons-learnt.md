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
