# A checklist to copy into the next project

Before calling any feature done, try each of these against it:

- [ ] Empty input
- [ ] Huge input (10 times the most you expect)
- [ ] Wrong type (a number where text should be, a list where one thing should be)
- [ ] Hostile text (`<script>`, `=FORMULA()`, 40,000 letters, hidden characters, emoji)
- [ ] The reply is cut off half way
- [ ] The reply never comes
- [ ] The reply is an error page
- [ ] The user taps twice, or taps something else mid-way
- [ ] The user changes a setting mid-way
- [ ] Saved settings contain rubbish
- [ ] A part of the page fails to load
- [ ] A phone-width screen, largest text size
- [ ] The same action 50 times in a row
- [ ] For each failure above: is the message true, plain, and does it say what to try?
