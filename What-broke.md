# What broke

### 3.1 Found by reading the code

| What | What went wrong | Fix |
|---|---|---|
| Long videos | The page kept the first 24 changed pictures and stopped. The end of a long member list was silently lost. | Look at the whole video, then keep 24 spread evenly. |
| Unreadable videos | A video with no readable length or no picture made the page wait forever on "Reading...". | Reject with a plain message; give up on a stuck seek after 8 seconds. |
| Cut-off AI reply | If the reply ran out of room, the list had no closing bracket, so every row was thrown away. | Keep every complete row and warn that some may be missing. More reply room for Anthropic. |
| Unreadable names | Rows named `?` were treated as duplicates of each other, so only one survived. | `?` rows are never merged. |
| Date in the sheet | "Date Recorded" was stored in world time, so it could show yesterday or tomorrow depending on where you live. | Use the local calendar day. |

### 3.2 Found by the break test

| Attack | What went wrong | Fix |
|---|---|---|
| Reply with extra text containing `[1]` | Read, but with a false "cut short" warning. | Smarter fallback: only warn when no `]` follows the last row. |
| List inside a list | "No member rows found". | Flatten nested lists. |
| Points like `1.2.3K` | Guessed as 1,200. A wrong number with no warning is the worst kind of bug. | Stricter pattern; anything odd becomes a `?` to check. |
| Rank `1e99` or `-1` | Became rank 199 or 1. | Rank must be a whole number from 1 to 99,999, or it is left blank. |
| Name that is not text (a number, a list, `true`) | Went into the sheet as a number, a blob or TRUE. | Text and numbers become text; anything else drops the row. |
| 40,000-letter name, hidden control characters | Could make a file Excel refuses to open. | Clean and cap every value (`tidy`). |
| Layout step returns rubbish | The whole run failed, sometimes showing a raw programming error. | Fall back to the usual layout and carry on. |
| Layout says the clan name is a list or object | File named `[object Object]`. | Only real text is accepted. |
| AI answers with a web page instead of data | Raw error: `Unexpected token <`. | "The AI sent back something unreadable." |
| AI answers with nothing | Raw error about `null`. | Same plain message. |
| Error 400 (picture too big) | "Check the key", which is wrong. | "The AI turned the pictures down. They may be too big or too many." |
| Key with a stray space or non-English letter | "Check your internet", which is wrong. | Checked before sending, with its own message. |
| Empty file | Sent to the AI anyway. | Skipped. |
| Garbage "last sheet" file | Raw zip-file error. | "That file could not be read." |

### 3.3 Found by the stress test

| Attack | What went wrong | Fix |
|---|---|---|
| 30 big PNG screenshots | Nothing checked the total size. Real phone screenshots could go past what the AI accepts, after a long upload. | Every picture is re-saved as JPEG, 2000 px at most on the long side. |
| Corrupt picture | Sent as is; the AI's refusal did not say which file. | Each picture is opened first; the bad one is named. |
| 5 videos (120 pictures) | All sent in one request. | Limits: 100 pictures and about 18 MB, checked before any AI request is made. |
| AI never answers | The page waited forever with its buttons greyed out. | Requests give up after 3 minutes with a message. |
| Changing company mid-run | The second half of the run would go to the newly picked company, with the first company's key. | The company list is locked during a run. |
| Key repeated inside an AI error message | It would show in the on-screen Log. | Keys are masked in the Log, not only in the bug report. |
| Many runs | The Log grew without end. | Capped. |
| CSV backup with a name like `=HYPERLINK(...)` | Excel would treat it as a live formula. | A leading `'` makes it plain text. |

### 3.4 What held up with no changes

- **Script injection.** Names, roles, clan names, file names and tampered saved settings containing `<script>` or `<img onerror>` never ran. Reason: the page puts text on screen with `textContent`, never by building HTML from outside text.
- **Formulas in the Excel file.** `=HYPERLINK(...)` as a name is stored as text.
- **Error codes** 401, 404, 429, 500 and "no internet" already had clear messages.
- **Double taps.** Buttons are disabled during a run.
- **2,000-member clan.** Built correctly.
- **Phone widths.** No sideways scrolling in 70 combinations of tab, theme and text size.
- **Tampered saved settings.** Bad values are ignored and defaults used.
