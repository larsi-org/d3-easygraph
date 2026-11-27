# CLAUDE.md

d3-easygraph: line, bar, heatmap and scatter charts on D3 v7, as one UMD bundle (global `d3.easygraph`). MIT, github.com/larsi-org/d3-easygraph. **The README is the API reference** and states the patterns (build once / `update()` many, live vs build-time keys through `graph.set()`, strict config, `meta`, screen-axis `x`/`y`, data conventions); read the relevant section before changing behavior, and keep it describing the current state, not a history.

## Layout and build

- `src/`: `_intro.js`, `d3.easygraph.core.js`, `presets`, `colors`, `line`, `bar`, `heatmap`, `scatter`, `_outro.js`, and `d3.easygraph.css`. No module system: `npm run build` concatenates the files in that order (the order is in `package.json`) and minifies with terser into `dist/d3.easygraph.min.js`, copying the CSS to `dist/`. A new source file means a new entry in the `build` script.
- `dist/` is committed and must match `src/`: CI (`.github/workflows/build.yml`, every push) builds, runs the tests and fails on `git diff --exit-code -- dist/`. Always `npm run build` before committing a `src/` change.
- `npm test` is Playwright (Chromium) on the pages in `test/fixtures/`, one spec per family plus `api.spec.js`, `api-1.0.spec.js` and `timezone.spec.js` (run in Europe/Berlin across New York's clock-change days). A change in behavior comes with a test.
- `package.json` `files` is `src` and `dist`, so nothing else reaches npm.

## The consumer: larsi.org

The one real consumer is the larsi.org site (`~/Public/html`), which keeps only the built `dist/d3.easygraph.min.js` and `dist/d3.easygraph.css` in `lib/larsi.org/`, byte-identical (overwrite wholesale, `cmp` to check). How the site uses the library is in `~/Public/html/easygraph/CLAUDE.md`; its demo and docs pages are `~/Public/html/easygraph/` (`index.php` plus one page per example).

A change goes: edit `src/`, `npm run build`, `npm test`, commit and push here; copy the two files into the site, update the site's call sites if the API changed, load every affected page in a browser (the strict config throws on keys that used to be ignored), deploy and commit the site. A new feature updates the README, the site's `easygraph/index.php` and CHANGELOG `[Unreleased]` together.

## API changes before 1.0.0

Nothing is on npm yet (0.7.0 to 0.10.0 are internal GitHub releases). Until 1.0.0 the API may change freely, and an API weakness should be fixed by the better design (library, tests, README, CHANGELOG, site call sites), not documented as a quirk. Names that were never published need no shims: remove the old name and let the strict config throw an unknown-option error. After 1.0.0 config names and the documented API are under semantic versioning, and a breaking change needs a major version.

Triage rule for what can wait until after 1.0: anything that throws today can be allowed later without breaking anyone; accepted behavior and shipped names are frozen. Type definitions (`.d.ts`) come last, once the API has settled.

Settled choices, not oversights: the default palette is `Qualitative.Tableau10` and `Category10` is gone (red-green distinguishability); the library ships only external color schemes (site palettes are registered by the site); there are no rounding or compass-label helpers; the chart never converts units or shifts times, the page does (time zones belong to the axis).

## Versions and releases

- Never bump `package.json`, tag, create a GitHub Release or publish to npm unless Lars asks: those are public. Changes accumulate under CHANGELOG `## [Unreleased]`.
- CHANGELOG: one Changed / Added / Removed / Fixed block per version, each the net change from the version before (no sub-headings for passes within a version).
- An internal release: stamp `[Unreleased]` as `## [x.y.z] - <date>` and open a new `[Unreleased]`; bump `package.json` and both versions in `package-lock.json` (the bundle carries no version, so `dist/` does not change); build and test; commit "Release x.y.z"; an annotated tag whose message is a title line, the "Internal release, not published to npm" paragraph and Changed/Added/Removed/Docs sections (see `git tag -n30 v0.9.0`); push main and the tag; `gh release create vX --verify-tag --notes-from-tag --title "vX - <summary>"`; then check the site's copies with `cmp` and update the version link in the site's `easygraph/index.php`.
- 1.0.0 is the first npm publish, and Lars decides when. Its CHANGELOG starts clean: the 1.0.0 entry describes what the library does, and the file ends with the line "Versions before 1.0.0 predate the first public release and aren't documented here - see the git history if you're curious." Before it: decide the `exports` map (`import`/`require` conditions, room for `types`), `npm pack --dry-run`, an npm login with publish rights; afterwards the site may load the bundle from a CDN instead of its own copy.

## Writing

Plain American English, single hyphens (no em dashes), commit messages that say what the library now does. No co-author lines in commits.
