# Read the code (quick guide)

**TL;DR:** the page is three files: `index.html` (words on screen), `app.js` (code), `style.css` (look). Search them for a word you see on screen. That's it.

### 1. What's in the repo (30 seconds)

| File | What it is | Open it? |
|---|---|---|
| `index.html` | The page's words and layout | Yes |
| `app.js` | All the page's code | Yes |
| `style.css` | Colours, sizes, spacing | Yes |
| `README.md` | This guide | You're here |
| `STATUS.md` | What's done, what's next | Yes |
| `tests/check.py` | Auto check, runs on every push | No |
| `tests/a11y.test.js`, `tools/attack.py` | Readability and break tests, run on every push | No |
| `developer/BUG_LOG.md`, `developer/LIVE_CHECK_LOG.md` | Bugs fixed; weekly live-site checks | Yes |
| `_headers` | Browser lock (who the page may talk to) | No |
| `exceljs.bare.min.js` | Excel maker, unreadable on purpose | Never |
| `CLAUDE.md`, `version.txt` | Rules for the AI, version number | No |

### 2. What the code does (6 steps)

1. `collectPictures`: gets your pictures
2. `pickProfile`: AI reads the game and clan
3. `buildPrompt`: writes the question
4. `ASKERS`: sends it to the AI
5. `parseRows`: turns the reply into a list
6. `buildWorkbook`: makes the Excel file

Search `app.js` for any of these names to jump straight there.

### 3. Read one line (1 minute)

```js
const nameOf = (p) => "Roblox - " + p.game + " - " + p.clan;
```

| Piece | Means |
|---|---|
| `const nameOf` | a helper called nameOf |
| `(p) =>` | give it one thing, call it p |
| `"Roblox - " + p.game + " - " + p.clan` | stick the words together |

Result: `Roblox - Gym League - Loki`. That's the Excel file name.

### 4. Cheat sheet

| You see | Read it as |
|---|---|
| `function` or `=>` | a small job |
| `const` / `let` | a labelled box |
| `if (...) {...}` | only when true |
| `await` | wait for the AI |
| `$("key")` | grab the box with that name |
| `clog(...)` | write in the Log box |
| `//` | a note, ignored |
| `{...}` / `[...]` | a group / a list |

### 5. Follow any feature (3 steps)

1. Search for the words on its button.
2. Copy its `id`, search for `$("thatid")`.
3. Follow the names it calls, one at a time.

### Stuck?

Paste the lines into any AI chat and ask: "what does this do, in plain words?"

Reading a commit on GitHub: **green = added, red = removed.**

</details>
