# Contributing to WebNotes

Bug reports, ideas and pull requests are welcome.

## Set up
Use **Node 22**, the version CI runs (`.nvmrc`). On Node 26, one unit test fails.

```bash
git clone https://github.com/Haru-bit-code/webnotes.git
cd webnotes
npm ci
npm run dev
```

## Check your change
```bash
npm test          # unit tests
npx next build    # production build and type check
```

Browser tests need Python and Playwright, and run against a built app:

```bash
pip install playwright==1.63.0 python-docx openpyxl pypdf
python -m playwright install chromium
npx next build
npx next start -p 3190 &
python tests/e2e/run.py              # all suites
python tests/e2e/run.py two_tabs     # one suite
```

The Send & receive suite also needs `ffmpeg`.

## Pull requests
- Branch from `main` and keep each pull request to one change.
- Add or update a test when behaviour changes.
- Include screenshots for visible changes, on desktop and phone widths.

## What to keep true
- Notes stay in the browser. Do not add a backend that stores them.
- AI keys and settings are never sent between devices or written into backups.
- The site runs under a Content-Security-Policy without `unsafe-eval`.

## Android app
`npm run build:app` builds the static site and syncs it into `android/`. Pushing a `v*` tag publishes a signed APK as a GitHub Release.

By contributing, you agree that your work is released under the [MIT License](LICENSE).
