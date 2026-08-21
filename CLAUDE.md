# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

`.MD this page` is a **Plasmo**-based browser extension (Chrome MV3 + Firefox MV3)
that converts the current web page into clean, LLM-ready Markdown. The user can
open a preview tab, or run a "quick action" (copy / copy-as-prompt / download)
without leaving the page.

There is **no test suite, no linter, and no CI on push** — the only workflow is a
manual store-submission job. Correctness is verified by loading the built
extension in a browser (see *Verifying a change*).

## Repository layout

```
background.ts        MV3 service worker: context menus, keyboard command,
                     toolbar-icon click, quick-action orchestration
content.ts           Content script injected into every page: DOM extraction
                     (Defuddle + Turndown), clipboard writes, file downloads
options.tsx          Options page (Plasmo auto-detects this filename)
tabs/markdown.tsx    The preview tab — editor + live preview + KaTeX rendering
tabs/style.css       Tailwind entrypoint + scrollbar/KaTeX dark-theme overrides
lib/format.ts        PURE formatting logic: PageData/FormatSettings types,
                     formatMarkdown(), generatePageMap(), asPrompt()
lib/settings.ts      chrome.storage.sync persistence + defaults
assets/icon.png      Extension icon (Plasmo picks it up by filename)
.github/workflows/   submit.yml — manual (workflow_dispatch) store publish
```

Plasmo derives the manifest from **file locations and names**, plus the
`manifest` key in `package.json`. There is no hand-written `manifest.json`:

| File | Becomes |
| --- | --- |
| `background.ts` | MV3 background service worker |
| `content.ts` | Content script (no `export const config`, so Plasmo's default all-URLs match applies) |
| `options.tsx` | Options page |
| `tabs/markdown.tsx` | An extension page at `tabs/markdown.html` |
| `assets/icon.png` | Toolbar / store icon |

To add a new extension page, drop a `.tsx` file in `tabs/` — it is reachable via
`chrome.runtime.getURL("tabs/<name>.html")`.

## Commands

```bash
pnpm install            # pnpm is the package manager (pnpm-lock.yaml is committed)

pnpm dev                # Chrome dev build + watcher -> build/chrome-mv3-dev
pnpm dev:firefox        # Firefox dev build       -> build/firefox-mv3-dev
pnpm dev:verbose        # dev with verbose Plasmo logging

pnpm build              # production Chrome build -> build/chrome-mv3-prod
pnpm build:chrome       # production Chrome build, zipped
pnpm build:firefox      # production Firefox build, zipped, with source maps
pnpm build:all          # both of the above
pnpm package            # zip an already-produced build
```

There is **no `test`, `lint`, or `typecheck` script**. TypeScript is checked by
the bundler during `pnpm dev` / `pnpm build`; run one of those to surface type
errors. Prettier is configured (`.prettierrc.mjs`) but has no npm script —
invoke it directly (`pnpm exec prettier --write <files>`) if you need it.

## Architecture: the message protocol

Everything flows through `chrome.tabs.sendMessage` / `chrome.runtime.sendMessage`.
`content.ts` owns a single `chrome.runtime.onMessage` listener handling four
actions; `background.ts` is the only sender for the first three.

| `request.action` | Direction | Purpose |
| --- | --- | --- |
| `convert-to-markdown` | background → content | Extract, then fire `open-markdown-tab` back at the background |
| `extract-page-data` | background → content | Respond with a `PageData` object (quick-action path) |
| `copy-to-clipboard` | background → content | `navigator.clipboard.writeText`, responds `{success, error?}` |
| `download-markdown` | background → content | Blob + `<a download>`, responds `{success, error?}` |
| `open-markdown-tab` | content → background | Stash `pageData` in `chrome.storage.local`, then open the preview tab |

**Two distinct user paths share `lib/format.ts`:**

1. **Preview tab** — `openFullTab()` → content extracts → background writes
   `chrome.storage.local.pageData` → opens `tabs/markdown.html`, which reads that
   key, seeds its toggles from saved settings, and re-runs `formatMarkdown()` on
   every toggle change.
2. **Quick action** — `runQuickAction()` → content returns `PageData` via
   `sendResponse` → background formats it with the *saved* settings and asks the
   content script to copy or download → toolbar badge shows `✓` or `!`.

### Storage keys

- `chrome.storage.local` → `pageData` — one-shot handoff to the preview tab.
- `chrome.storage.sync` → `settings` — the `Settings` object from
  `lib/settings.ts` (syncs across signed-in profiles). Always read it through
  `getSettings()`, which merges stored values over `DEFAULT_SETTINGS` and
  `DEFAULT_FORMAT_SETTINGS` so new fields get defaults on existing installs.

### Extraction pipeline (`content.ts`)

`Defuddle(document).parse()` → `TurndownService().turndown(result.content)`.
If Defuddle yields nothing usable, there is a **fallback** that strips
`script/style/link/noscript/svg/[aria-hidden]`, then turns down
`[role=main]` → `main` → `article` → `body`, whichever matches first.
Keep both branches working when touching extraction.

> Note: the README still credits `@mozilla/readability`. It is **not** a
> dependency any more — Defuddle replaced it (commit `3440eee`).

## Cross-browser constraints — do not "simplify" these

`background.ts` and `content.ts` carry comments explaining deliberate detours.
Both exist because Chrome and Firefox disagree; reverting either breaks one browser:

- **Clipboard writes happen in the content script**, not in a background
  offscreen document. An offscreen document never has focus, and Chrome's
  Clipboard API refuses to write from an unfocused document. The
  `clipboardWrite` manifest permission is what makes the cross-context write
  succeed in Firefox.
- **Downloads happen in the content script** via `Blob` + `<a download>`, not
  `chrome.downloads.download()` with a `data:` URL. Firefox denies `data:` URLs
  requested from a background script. The Blob approach works in both browsers
  and avoids needing the `downloads` permission at all.

Manifest permissions are intentionally minimal: `activeTab`, `contextMenus`,
`storage`, `clipboardWrite`. Adding a permission is a store-review-visible
change — avoid it unless there is no alternative.

## Conventions

- **Imports:** use the `~` path alias for repo-root modules (`~lib/format`,
  `~lib/settings`) — configured in `tsconfig.json`. Relative imports are used
  only for CSS and same-directory files.
- **Formatting** (`.prettierrc.mjs`): no semicolons, double quotes, no trailing
  commas, `printWidth: 80`, `bracketSameLine: true` (JSX closing `>` sits on the
  last prop line), 2-space indent. Imports are sorted by
  `@ianvs/prettier-plugin-sort-imports` in the order: builtins → third-party →
  `@plasmo/*` → `@plasmohq/*` → `~*` → relative.
  *Exception:* `tabs/markdown.tsx` is indented with **4 spaces** and is not
  Prettier-clean. Match the surrounding style when editing it rather than
  reformatting the whole file in an unrelated change.
- **Styling:** Tailwind, dark theme only (`bg-zinc-950` / `text-zinc-100`,
  emerald accents). `tailwind.config.js` scans **only** `./tabs/**/*.tsx` and
  `./*.tsx` — a component placed anywhere else (e.g. a new `components/` dir)
  will silently get no styles until you add its glob. Every page that needs
  Tailwind must import `tabs/style.css` (`options.tsx` imports it as
  `./tabs/style.css`).
- **Formatting logic lives in `lib/format.ts`** and must stay pure and
  DOM/chrome-free — the background service worker, the preview tab, and the
  options page all import it. Put anything requiring `document` in `content.ts`.
- Settings shape changes go in `lib/settings.ts` / `lib/format.ts` **with a
  default added to `DEFAULT_SETTINGS` or `DEFAULT_FORMAT_SETTINGS`**, otherwise
  existing synced installs get `undefined`.

## Things to know before editing

- **Toggle polarity is inverted between layers.** `FormatSettings` is written as
  `includeImages` / `includeLinks`, but `tabs/markdown.tsx` holds local state as
  `removeImages` / `removeLinks` and negates on both read and write. Check which
  side you are on.
- **Image/link stripping is regex-based** (`formatMarkdown` in `lib/format.ts`),
  applied to the Markdown string, not the DOM. It is intentionally simple; don't
  assume it handles every nesting case.
- **Two different download filename rules exist.** `background.ts` strips
  filesystem-illegal characters (`[\\/:*?"<>|]`); `tabs/markdown.tsx` replaces
  whitespace with underscores. If you change one, consider whether the other
  should match.
- **The preview tab auto-copies** the Markdown to the clipboard on first render
  (`hasAutoCopied`), and its textarea is freely editable — user edits are lost
  when a toggle re-runs `formatMarkdown()`.
- **Math rendering is hand-rolled** in `tabs/markdown.tsx`: `preprocessLatex()`
  converts Wikipedia's `{\displaystyle …}` to `$$…$$`, `splitMathSegments()`
  splits on `$$…$$`, `\(…\)`, `\[…\]`, and `$…$`, and KaTeX renders each math
  segment while `markdown-to-jsx` renders the text segments.
- **`package.json` lists unused dependencies**: `react-markdown`, `remark-gfm`,
  `remark-math`, and `rehype-katex` are not imported anywhere. The actual
  renderers are `markdown-to-jsx` + `katex`. Don't reach for the unused ones
  assuming they're wired up.
- `tsconfig.tsbuildinfo` is committed even though builds are gitignored; leave it
  alone unless deliberately cleaning up.

## Verifying a change

There are no automated tests. To check work:

1. `pnpm dev` (or `pnpm dev:firefox`).
2. Chrome: `chrome://extensions` → Developer mode → *Load unpacked* →
   `build/chrome-mv3-dev`. Firefox: `about:debugging` → *Load Temporary Add-on* →
   the `manifest.json` inside `build/firefox-mv3-dev`.
3. Exercise **all four entry points**, since they take different code paths:
   right-click page menu, right-click toolbar-icon menu, `Alt+M`, and left-click
   on the toolbar icon (with One-Click enabled *and* disabled).
4. Inspect the service worker console for background errors and the page console
   for content-script errors — failures in the quick-action path only surface as
   a red `!` badge.
5. Anything touching clipboard or download behaviour **must be checked in both
   Chrome and Firefox** (see *Cross-browser constraints*).

## Release

`.github/workflows/submit.yml` runs on `workflow_dispatch` only. It builds,
packages, and publishes via `PlasmoHQ/bpp` using the `SUBMIT_KEYS` secret.
Bump `version` in `package.json` before dispatching.
