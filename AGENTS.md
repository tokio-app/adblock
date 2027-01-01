# AGENTS.md

## Project

`@tokioapp/adblock` is a content blocker for Electron. It applies uBlock Origin's filter lists inside an Electron session: network filters, cosmetic and procedural cosmetic filters, scriptlet injection and redirect resources. It is written from scratch (clean-room), MIT-licensed, ESM only, and has no runtime dependency. Published to npm as `@tokioapp/adblock`; repository `tokio-app/adblock`.

Tokio, the Electron app at `../tokio`, uses it in its YouTube Music player, but the engine handles every rule uBlock Origin's lists contain, not only YouTube's (the user's call).

Stack: Node >= 24, TypeScript 7, Vitest (on Vite 7) with jsdom, esbuild for the preload, Yarn 1. The host app runs Electron 35 or later (`session.registerPreloadScript`); `electron` is a peer dependency, used for its types only (the user's call).

## Commands

```sh
yarn build             # tsc -p tsconfig.build.json: dist/ (JS and .d.ts, no maps), then dist/preload.cjs
yarn clean             # delete dist/ and coverage/
yarn test              # vitest run (yarn test:watch to watch)
yarn test:coverage     # vitest with a coverage report in coverage/ (text + lcov)
yarn typecheck         # tsc --noEmit over src/, test/, scripts/ and vitest.config.ts
yarn lint              # oxlint --type-aware, fails on any warning
yarn format            # prettier --write . (yarn format:check only checks)
yarn lists             # download the default lists into lists/ and print what parses (opt-in, needs network)
yarn bench             # build the engine from lists/ and print its times, heap and requests per second
yarn smoke [url]       # build, launch Electron on a page with the default lists, write reports/smoke.json (opt-in, needs network)
```

The `verify` skill says which checks a change needs, the opt-in runs included.

## Agent models

- **Planning:** Opus 5.6 at high effort. Be 90–95% confident in the plan before implementing or handing off; otherwise keep reading code or ask the user.
- **Implementation subagents:** Sonnet 5.6 at high effort for well-scoped changes that follow existing patterns. Otherwise Opus 5.6: medium effort for moderate tasks, high for complex or cross-cutting ones (architecture, IPC/schema changes across processes, concurrency, licensing-sensitive code).

## Layout

- `src/index.ts`: the public exports, the only entry point
- `src/engine.ts`: `Engine`, which loads the lists and the Public Suffix List, keeps them up to date and builds the engines
- `src/lists/`, `src/parser/`: downloads, storage and `!#if`; the text of a list to rules
- `src/network/`, `src/psl/`: request and response decisions; registrable domains
- `src/cosmetic/`: what a document gets; `src/content/`: what runs in the page, from the preload
- `src/scriptlets/`, `src/resources/`: the scriptlets and the redirect resources
- `src/electron/`: `ElectronBlocker`, the IPC channels and the scheme
- `test/`: setup, and `helpers/` (a stub `fetch`, a jsdom page, fakes of Electron)
- `scripts/`: one folder per command, and `build/` (the preload and scriptlet bundles)

Generated or downloaded, don't edit: `dist/`, `coverage/`, `lists/`, `reports/`. The package ships only `dist/`, `THIRD_PARTY_NOTICES.md`, `LICENSE`, `README.md` and `package.json`.

## Topic rules

Notes for one area live in `.claude/rules/<topic>.md`. Claude Code loads each one when it reads or edits a file its `paths` match; read one directly when planning across areas.

**Other agents:** these rules don't load on their own. Before you read or edit files a rule's `paths` match, read that rule.

- `lists-parser.md`: the default lists, downloads and expiry, `!#if`, and the parser's choices where the wiki is silent
- `network.md`: precedence, how rules are filed, the Public Suffix List, and what `yarn bench` should print
- `resources.md`: what a redirect resource must be, where each one's behavior comes from, and the ones that are guesses
- `cosmetic.md`: what a document gets, how the page applies it, and the operators' choices where the wiki is silent
- `scriptlets.md`: where scriptlets run and what that forbids, how to write and test one, and the ones not implemented
- `electron.md`: what `enable()` installs, the scheme, the preload, who a request comes from, and `yarn smoke`

A rule holds what its reader can't get quickly from the code: the user's calls, marked "(the user's call)"; gotchas, with the reason the obvious way breaks; contracts that other code or other repos depend on; and couplings between files. It leaves out what reading the code shows, history, and what AGENTS.md or another rule already says. When a change alters what a rule says, update the rule with it. A new area gets its own rule with `paths`.

## Skills

Procedures live in `.claude/skills/<name>/SKILL.md`. Claude Code offers each one as `/<name>` and loads it when a task matches its description.

**Other agents:** before doing one of these tasks, read its `SKILL.md`.

- `release`: publish a version to npm, only when the user asks
- `verify`: run the checks a change needs
- `add-dependency`: add, upgrade or remove a package, with the license checks

When a procedure changes, update its skill with it.

## Licensing

The library is MIT and must stay clean-room. Treat license compliance as part of every change.

- **The clean-room rule.** uBlock Origin (`gorhill/uBlock`, `uBlockOrigin/uAssets`, `uBlockOrigin/uBOL-home`) is GPL-3.0, Ghostery's `@ghostery/adblocker*` is MPL-2.0, and AdGuard's scriptlets and tsurlfilter and Brave's adblock-rust are GPL or MPL. Never read the source code of any of them, or of any other blocker's implementation, on GitHub, npm, unpkg or anywhere else. That includes uBlock Origin's `src/js/resources/*.js` and `src/web_accessible_resources/` (its scriptlets and redirect resources), the links to them in its wiki, `../tokio/node_modules/@ghostery` and the branch `feat/youtube-adblock` of `../tokio`. No code is copied or paraphrased.
- **Allowed references:** uBlock Origin's wiki documentation (<https://github.com/gorhill/uBlock/wiki>: "Static filter syntax", "Procedural cosmetic filters", "Resources Library", "uBO-flavored JSONPath", "Filter Performance", "Syntax quirks", "Strict blocking"), Adblock Plus's and AdGuard's public filter documentation, MDN, Chromium's and Electron's docs, and the filter lists themselves as data, to measure which syntax, scriptlets and resources real rules use. Read the docs to understand a behavior, then write the code yourself. Where the docs don't pin a behavior down, choose the sensible one, test it, and note it in the area's rule.
- **The filter lists are data under other licenses** (uBlock Origin's are GPL-3.0, EasyList's GPL-3.0 or CC BY-SA 3.0): never commit them or any line copied from them. The host app's machine downloads them at runtime; the package doesn't ship them. Tests use rules written by hand in the documented syntax. Downloaded copies for analysis go in `lists/` (gitignored).
- **Adding a runtime dependency needs the user's OK.** There is none. Check the license when adding or upgrading a dependency, even a minor bump, and ask before anything copyleft (GPL, AGPL, LGPL, MPL, EUPL, CC BY-SA), dev dependencies included. `vite` (Vitest's peer) stays on 7: Vite 8 depends on `lightningcss`, which is MPL-2.0. The `add-dependency` skill has the steps.
- Keep `THIRD_PARTY_NOTICES.md` in sync: the documentation credited, the Services list when the library downloads from a new host, and the default lists with their licenses.
- Keep `"license": "MIT"` in `package.json`.

## Testing

- Vitest. Tests sit next to the code as `*.test.ts`; shared fakes and helpers live in `test/`.
- Tests never touch the network, and neither does CI. Rules in tests are written by hand in the documented syntax, never copied from a filter list.
- `restoreMocks` and `unstubGlobals` are on: mocks and stubbed globals reset after each test.
- `yarn test:coverage` has no thresholds: the scriptlets and the redirect resources run as text inside a jsdom page, where the coverage tool doesn't see them, so their numbers read low whatever the tests do.

## CI and releases

- `ci.yml` checks pull requests and `main` on Linux and Windows, and every commit message of a pull request.
- `publish.yml` publishes to npm and GitHub when a `v<version>` tag is pushed. To release, use the `release` skill (`/release`).
- The user sets up npm trusted publishing (package `@tokioapp/adblock`, repository `tokio-app/adblock`, workflow `publish.yml`). Releases publish directly, as the connector's do, not through `npm stage publish` (the user's call). Never push without asking.

## Conventions

- Run `yarn format` on files you touch, and fix lint warnings in code you touch. Files use LF line endings.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `feat!:`), enforced by a husky hook and by CI on pull requests. Don't bypass hooks.
- No `Co-Authored-By` or "Generated with" lines in commits or PRs.
- Pull requests: a Conventional Commits title, which is their line in the release notes, and the sections of `.github/pull_request_template.md`. Merge them with a merge commit, not a squash or rebase.
- ESM with `NodeNext` resolution: relative imports end in `.js`. Type-only imports use `import type` (`verbatimModuleSyntax`).
- Logs and errors are in English.
- Respect inline `NOTE: DO NOT CHANGE` markers.
- Inside a folder with a barrel `index`, import sibling files directly, never through the barrel, to avoid import cycles.
- `npx fallow health` (also `dead-code`, `dupes`) reports import cycles, dead code and duplication.
- Never use `git stash`.

Keep these stable; host apps depend on them:

- the public API exported from `src/index.ts`. A breaking change is a `feat!:` and a new minor (0.x) or major version
- the scheme's name, `tokio-adblock`, and the `adblockScheme` entry: host apps register it by that name
- the preload's export path, `@tokioapp/adblock/preload` (`dist/preload.cjs`): host apps resolve it
- the ids of `DEFAULT_LISTS`: they name the lists in the host's storage, so a new id downloads the list again and leaves the old copy behind

## Writing the docs

- Check each fact against the code. Don't describe behavior you haven't confirmed.
- Give each fact one home, and have other docs point to it. Change an existing line before you add one.
- `AGENTS.md`, rules and skills are terse, with names and paths in backticks. `AGENTS.md` holds what crosses areas; one area's notes go in its rule. The README is plain English in the second person.
- No history ("renamed from", "an earlier version") unless it stops a revert.
