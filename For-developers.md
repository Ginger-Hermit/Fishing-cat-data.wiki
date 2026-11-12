# For developers

- Plain static site: `index.html` (all the page's code) and `exceljs.bare.min.js` ([ExcelJS](https://github.com/exceljs/exceljs) 4.4.0, used to make and read `.xlsx`). No build step.
- The AI models are listed in `PROVIDERS` near the top of the script (`MODEL` is the Anthropic default). If a model is retired, change it there.
- Each change to `index.html` is released with `python3 tools/release.py`, which bumps the version and writes the changelog entry (see `CLAUDE.md`).
- `python3 tests/check.py` is the auto check. GitHub runs it after every push, along with the other tests, including `tests/browser.test.js` in Chrome, Firefox and Safari's engine.
- Every push to `main` publishes automatically after about a minute.
- [developer/HOW_TO_BE_LAZY_WITH_CLAUDE.md](How-to-be-lazy-with-Claude): a copyable guide to getting Claude to do almost everything when you make an app on GitHub, including the manual setup steps, costs and Free vs Pro.
- [developer/THE_LAZY_WAY.md](The-lazy-way): how a non-coder got Claude to build all of this, the lazy way, including what went wrong.
- [developer/GINGERS_PROMPTS.md](Gingers-prompts): the real prompts the owner used, how often they repeated them, and what each caused.
- [developer/HOW_IT_WAS_BUILT.md](How-it-was-built): how the whole page was built, step by step, in plain words.
- [developer/STRESS_TEST_LOG.md](Stress-test-log): how the page was stress tested and broken on purpose, what was found, and lessons for future projects.
- `node tests/rows.test.js` and `node tests/bills.test.js` check how AI replies are read. `node tests/fuzz.js` throws thousands of scrambled replies at the same code. Full history of changes: [CHANGELOG.md](Changelog).
