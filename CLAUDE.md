# Clean Framework

Semantic CSS + JS component framework (github.com/tomvon/cleanframework, MIT). It is **AI-constraining**: the framework prevents common AI mistakes (CSS shows visual warnings for inline styles, templates carry AI instructions, copy-paste patterns in `AI-README.md`) instead of relying on AI memory.

## AI rules (when building pages WITH the framework)
1. NEVER use inline styles (visual warnings appear). NEVER add custom CSS classes: only Clean Framework semantic classes.
2. NEVER implement theme toggles or mobile menus: built in and automatic.
3. USE the `AI-README.md` copy-paste templates; don't improvise patterns. ONLY modify text content: component structure is locked.
4. READ component template comments (AI-specific constraints). Test in the browser: warnings show when rules are broken.

## Commands
```bash
php -S localhost:8848      # demos
npm run build              # build:css + build:js -> cleanframework.min.css (~115 KB) / .js (~90 KB), committed
npm run build:demos        # needs the php server above
npm test                   # build + sanity checks (must print OK)
npm run create-component   # scaffolds the files below and wires them in
```
CI (`.github/workflows/build.yml`) fails if the committed `cleanframework.min.*` don't match the source.

## Adding a component
1. `components/[name]/[name].css` (plain CSS, native nesting), `[name].js` (if needed), `[name].php` (demo snippet).
2. Add `@import "components/[name]/[name].css";` to `main.css`; init in `main.js` if it has JS; add to the `build-js.js` component list.
3. Document in `COMPONENTS.md`, add to a demo page (form/ui/layout/marketing/admin), update the README component list.

Code standards: semantic class names only (`.modal`, not `.modal-wrapper-container`); no utility classes (`.hidden`, `.text-center`); states as `.component-state` (`.modal-open`, `.dropdown-active`); progressive enhancement, event delegation; ARIA, keyboard navigation, focus management. Before release also check demo consoles for errors.

## Release workflow
When Tom says **"ready for release"**:
1. `git status`, `git diff --stat`, `npm test`.
2. Ask: patch (bug fixes, typos), minor (new components/features/options) or major (breaking: renamed or removed classes), plus a one-line summary. Breaking changes need migration notes in `CHANGELOG.md`.
3. Move `[Unreleased]` items in `CHANGELOG.md` under a new version heading; commit everything.
4. `npm version <patch|minor|major>`: rebuilds bundles, updates the pinned `@vX.Y.Z` CDN links in README.md and AI-README.md, commits and tags.
5. Tell Tom to run `git push --follow-tags` (never push for him). Then create the GitHub release from the tag with the CHANGELOG notes.

Day to day, put every fix or feature in `CHANGELOG.md` `[Unreleased]`.

CDN links: pin a version (`@v3.0.2`) or major (`@3`); never `@latest` (picks up breaking changes); `@branch-name` for testing.

Rollback: `git tag -d vX.X.X`; if pushed, `git push origin :refs/tags/vX.X.X`; `npm version X.X.X --no-git-tag-version`; `git reset --hard HEAD~1` (confirm with Tom first).

> Shared rules for everything in ~/Sites: `~/Sites/CLAUDE.md` (read it first).
