# Krakem

A static, five-page site for writing better AI prompts, in English, Polish, and Swedish:

- **Prompt creator** (`/`): turns a task description, task type, answer format, answer language and length, and optional source material into a complete prompt.
- **Humanize** (`/humanize/`): turns readers, original text, and an optional voice sample into an editing brief in English, Polish, Portuguese, or Swedish.
- **Claude.md** (`/claude/`): a concise, coding-focused CLAUDE.md to preview, copy, or download.
- **Claude outputs** (`/claude-outputs/`): a short guide to Claude Code output styles, and when CLAUDE.md fits better.
- **Evidence** (`/evidence/`): sourced checks of the claims behind the site, plus a dated review of eight skill and plugin repositories.

The site composes prompts in the browser. It does not call an AI model, and no visitor text is sent over the network.

## Use it

- **Online:** https://heliakon.github.io/krakem/ (English), https://heliakon.github.io/krakem/pl/ (Polish), https://heliakon.github.io/krakem/sv/ (Swedish)
- **Offline:** [download krakem.html](https://github.com/Heliakon/krakem/releases/latest/download/krakem.html) and open it in your browser. It's the whole site in one file, in all three languages, so there's nothing to install, and the prompt tools work without an internet connection. Links to outside sources still need one.
- **CLAUDE.md:** [download the coding rules](https://heliakon.github.io/krakem/assets/downloads/CLAUDE.md) or preview them on the [Claude.md page](https://heliakon.github.io/krakem/claude/#claude-md).

Every release also has a `krakem.html.sha256` file. To check your download, run one of these and compare the result with it:

```
Get-FileHash .\krakem.html -Algorithm SHA256
```

```sh
shasum -a 256 krakem.html
```

## Source

- `content/`: English page bodies, and `site.json` with page titles, descriptions, menu, and footer text. Edit these, not `dist/`.
  - `content/pl/` and `content/sv/`: the same files in Polish and Swedish. They must keep the English markup; only text and the `placeholder`, `aria-label`, `title`, and `alt` values change.
- `assets/`: styles, scripts, artwork, the social preview image, and `downloads/CLAUDE.md`.
  - `prompt.js` and `humanize-brief.js` compose prompts. `guide.js` and `humanize.js` connect them to the forms.
  - `drafts.js` keeps unfinished form drafts in `sessionStorage` for the current tab.
  - `text-en.js`, `text-pl.js`, and `text-sv.js` hold all text the scripts show or put into copied prompts, with the same keys. `i18n.js` picks the table for the page language.
  - `language.js` picks the language and saves a manual choice. The build also inlines it in each page's `<head>`.
  - `common.js` runs the menu and copy buttons.
  - `field.js`, `field-shapes.js`, and `screensaver.js` are decorative. They do not change the prompts.
- `site.config.json`: the public site URL, used for canonical URLs and social preview tags.
- `.github/workflows/pages.yml`: builds, checks, and deploys to GitHub Pages.
- `.github/workflows/release.yml`: when a release is published, attaches `krakem.html` and its SHA-256 checksum.
- `scripts/build.mjs`: assembles `dist/`.
- `scripts/build-offline.mjs`: turns `dist/` into `release/krakem.html`, one file with every page, style, script, and download inline.
- `scripts/check.mjs` and `scripts/check-html.py`: automated checks.
- `scripts/check-translations.mjs`: compares the Polish or Swedish files with English. Run `node scripts/check-translations.mjs pl` after editing a translation.
- `scripts/brand-mark.mjs`: the logo mark. The build inlines it in the header and footer; run it directly to regenerate `assets/icon.svg` and the mark in `scripts/social-preview.html`.
- `scripts/social-preview.html`: source for `assets/social-preview.jpg`.
- `evaluation/`: saved prompts, answers, and grades from two small evaluations.

## Build and verify

```sh
node scripts/build.mjs
node scripts/build-offline.mjs
node scripts/check.mjs
python3 scripts/check-html.py
python3 -m http.server 8765 --directory dist
```

Serve `dist/` over HTTP. Opening `index.html` directly from disk does not work: browsers block module scripts on `file://` pages, and folder links do not resolve to `index.html`.

## Deployment

The site is set up for GitHub Pages at https://heliakon.github.io/krakem/.

- `.github/workflows/pages.yml` runs on every push to `main`. It builds `dist/`, runs both check scripts, and deploys only if they pass. Pull requests are built and checked but not deployed.
- In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**. The repository must be named `krakem` for the URL above.
- `dist/` is built in CI and ignored by Git. Edit `content/` and `assets/`, never `dist/`.
- Pages are written with root-relative links (`/humanize/`). The build turns them into relative links, so the same output works at a domain root or under `/krakem/`. `check-html.py` fails on any root-relative link or CSS `url()` left in `dist/`.
- `siteUrl` in `site.config.json` sets canonical URLs and social preview tags. If the site moves, change it there, or set `SITE_URL` for one build.

After the first deploy, open https://heliakon.github.io/krakem/assets/social-preview.jpg and https://heliakon.github.io/krakem/assets/downloads/CLAUDE.md in a private window to confirm anonymous access.

To regenerate the 1200×630 preview image after a design change:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=2000 --screenshot="$PWD/social-preview.png" "file://$PWD/scripts/social-preview.html"
```

```sh
sips -s format jpeg -s formatOptions 86 social-preview.png --out assets/social-preview.jpg
```

## Behavior

**Prompt creator.** The creator is the first section below the menu. Prompts include the visitor's task, task-specific guidance, an answer format, and any source material, with no editing placeholders. Source material is included exactly as entered. Comparison mode requires two different subjects, a decision goal, and criteria before copying. Missing-detail links focus the relevant field. Summaries and checklists are available alongside the existing task and format options. Choosing a task sets a suitable answer format until the visitor picks a format explicitly, and shows a short hint about what to include. The status line reports only what the form can check, so a document can still be attached later in the AI tool.

**Checklists.** The checklist wording follows the task. `answerShape` in `prompt.js` picks it, and the text tables hold it. A summary lists only actions its source states. Website reviews, code reviews, troubleshooting, and research each have their own checklist. Every other task gets a neutral one that allows recommendations. Outside summaries, the prompt asks the AI to label its own fixes and recommendations, so they are not credited to a source.

**Answer language and length.** The answer language is the interface language unless the visitor picks English, Polish, or Swedish. The whole prompt is written in that language and asks for the answer in it, unless the task says otherwise. Hints, messages, and validation stay in the interface language, and nothing the visitor typed is translated or changed. Length is Balanced by default, which adds no instruction. Short and Detailed add one line. For a summary, Detailed draws only on the source; for website or slide text, it keeps rationale and labels out of the text. For code and HTML formats, that line keeps the detail inside the code or file instead of asking for text around it. Humanize keeps its own language menu.

**Humanize.** The brief starts in the page's language (English on English pages, Polish on Polish pages, Swedish on Swedish pages); the visitor can pick another. Readers and original text are required before copying. The voice sample is optional; when it is empty, its section is left out. The original text is inserted exactly as entered, as the last section of the brief.

**Drafts.** Creator and Humanize inputs are saved to `sessionStorage` as the visitor types, including task type, format, answer language, answer length, comparison fields, and the explicit-format flag. Drafts saved before a setting existed, and saved values that no longer match an option, use the default. They survive navigation and reload in the same tab and are discarded when the tab closes. **Clear draft** resets the form and removes the stored draft. If storage is blocked, the forms still work and the page says drafts are not kept. `localStorage` holds only the Motion setting, the screensaver on/off setting, and a language chosen in the switcher.

**Languages.** English pages are at the site root; Polish and Swedish pages use the same paths under `/pl/` and `/sv/`. Each page sets `<html lang>` and links its other versions with `hreflang`. When a visitor arrives from outside the site, a script in `<head>` picks the language before the page is drawn: first a language saved from the switcher, then the first supported language in the browser's preferences (`pl-PL` counts as `pl`, `sv-SE` as `sv`, `en-GB` as `en`), then English. Location and IP address are not used. A detected language is never saved, so a later change in browser settings takes effect. Links inside the site keep the current language, so switching also works when storage is unavailable. The switcher (English, Polski, Svenska) is a labelled list of links; the current language is marked with `aria-current`. Choosing one saves it in `localStorage` under `site-language`. The offline copy uses the same order and switches with `?lang=`.

**Evidence.** The page keeps its original research and review dates. GitHub star counts are a 23 October 2026 snapshot of popularity, not a quality or security signal. All eight reviewed repositories remain listed as historical research. Humanize, Claude.md, and Claude outputs do not recommend or install skills.

**CLAUDE.md.** Edit `assets/downloads/CLAUDE.md`. The build inserts that file into the Claude.md page preview and copies it to the download path. It has no external imports. The file and its preview are in English on every language version; the Polish and Swedish pages say so.

## Verification scope

`scripts/check.mjs` covers:

- every task with every answer format, in each interface and answer language. The lists come from the text tables and are compared with the menus on the pages, so new tasks and formats are covered automatically;
- required and prohibited checklist instructions for each task, in three languages;
- answer length, comparison validation, and exact preservation of the task, source, and comparison details;
- 36 Humanize combinations, including multi-line, quoted, and HTML-like text;
- draft restore, reset, older drafts, invalid saved values, and blocked or corrupt storage;
- task hints, heading order, named controls and regions, and the privacy note beside Copy;
- versioned module imports, a scan for network calls, social metadata, and the Evidence rows;
- the five-item menu on every page;
- language detection, preference order, saved and blocked storage, the redirect script, the switcher on all 15 pages, matching Polish and Swedish markup, and translated prompts and messages.

These are regression checks. They do not establish full accessibility conformance, real-device performance, or model-output quality. Small model evaluations are recorded in `evaluation/`; they are not benchmarks.

## License

MIT. See [LICENSE](LICENSE).
