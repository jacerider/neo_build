# Changelog

## Tests, docs and vendored libraries stay out of the class scan

**Classes from a package's tests and docs compiled into every site's stylesheet.** neo_build
points Tailwind at each extension's `src/`, root module files and `templates/`, but a `@source`
inside a gitignored directory (every contrib package) makes Tailwind's automatic detection walk
the whole package. That walk is what reaches components, config and module ymls, which sites
rely on, and it also reached `tests/`, `docs/`, Markdown and vendored scripts such as
neo_alchemist_library's `tailwindcss-browser.js`. Their fixture classes, doc examples and the
whole Tailwind utility catalogue were compiled in, along with invalid rules made from token
strings like `[node:field_a]`.

Every extension now adds `@source not` for `**/tests/**`, `**/docs/**`, `**/*.md`, `lib/**` and
`modules/*/lib/**` (`Preparer::UNSCANNED`), through the new
`NeoBuildCollection::addTailwindSourceExclusion()`. On coss this took about 470 unused rules and
37 KB out of each of the front and back bundles; no class used in config or content was among
them. A theme's own `src/**/lib` helpers are still scanned. Rebuild assets to pick it up.

## Production JavaScript is fully minified

A production build used to ship every `dist/*.js` half-minified. The build runs
Vite in library mode with the `es` format, and for that combination Vite mangles
names and compacts syntax but deliberately keeps whitespace and comments: an ES
library is expected to be bundled again, and minified whitespace would strip
the `@__PURE__` annotations the next bundler tree-shakes with. Nothing bundles
these chunks again — Drupal serves them to the browser as they are — and Vite
offers no option to override it. So every chunk carried its indentation, line
breaks and doc comments, and a library declaring `{ minified: true }` on its
`.ts` entrypoint told Drupal's aggregator to skip a file that was not minified.

**`neoVitePost()` now finishes the job.** It returns a second plugin,
`neo:vite:minify`, whose `renderChunk` is ordered last — after Vite's own
esbuild pass and after the IIFE wrapper — and runs esbuild's full minify over
the chunk. Measured on one scope, its compiled JavaScript fell 28% raw and 17%
gzipped in total, and the `{ minified: true }` flags are now true. Expect less
inside a JS aggregate: Drupal's aggregator already strips whitespace from files
not flagged `minified`, so the gain there is mostly in the flagged ones. The wrapper is unchanged and still decides per chunk, so every chunk still
loads as a classic script.

**`vite.config.ts` needs no change.** `neoVitePost()` returns a list of plugins
now rather than one, and Vite flattens a nested list wherever it accepts a
plugin, so the existing `neoVitePost(neo)` entry picks it up.

**The pass follows Vite's settings.** It runs only when `build.minify` is
`esbuild` (the default), so `build: { minify: false }` turns it off with the
rest of minification for reading a build while debugging. It honours
`build.target` and the `esbuild` options as Vite's pass does, so it never emits
syntax the target rules out. The dev server never renders chunks, so its output
is untouched.

**Names were already mangled, and still are not everywhere.** Vite's pass did
rename identifiers; this adds whitespace, comments and a second syntax pass, so
nothing that depends on a name surviving is newly at risk. A chunk containing a
direct `eval()` keeps the names in scope around it, as it did before: esbuild
cannot rename what the evaluated code might reference. Vite warns about such a
file on every build.

## A retired `base:` section is reported instead of silently dropped

`neo_build` used to accept base-layer Tailwind data two ways: a subscriber
calling `addTailwindBase()`, and a `base:` block in an extension's `neo:` info
section. The first was removed with the base layer itself. **The second
survived it**, and did nothing: prepare dispatched each section by building a
method name and testing it with `method_exists()`, so with the method gone the
test was false, the declaration was discarded, and prepare reported success. An
author who wrote `neo: base:` got no warning, no failure and no styling.

**Prepare now names it.** A `base:` block raises a notice carrying the extension
and the key, and saying where the declarations go instead — **custom properties
into `theme:`, rules into `components:`**. The build still succeeds, and it
still compiles exactly the same bytes: the key emitted nothing whether it was
honoured or dropped, so reporting it costs nothing and changes nothing on any
site. Nothing throws. This package refuses what would emit wrong CSS onto a
live site, and warns about what merely reaches nothing; a `base:` block is the
second kind.

**Only the retired section is reported.** Unknown `neo:` keys — typos, and the
vestigial `group:` — are still ignored without comment.

**`base` is gone from the wire format too.** It no longer appears in the
collection's default Tailwind data or in the `tailwind` object of `neo.json`,
and `tools/neo-tailwind-plugin.ts` has lost its `addBase()` call, the `addBase`
callback parameter, and the `isMain` option that existed only to gate it. That
branch had never executed anywhere: the `@plugin` line is generated and passes
no options, so `isMain` was false on every site, and `addBase({})` is a no-op.
The plugin's `neoPath` option is untouched. Producer and consumer moved
together, so no branch is left reaching for a key that is gone.

**Prepare dispatches the four sections by name.** `theme`, `components`,
`utilities` and `variants` are now four explicit calls rather than a built
method name, and `method_exists()` has left the module. The next collection
method removed breaks a call site instead of quietly ceasing to be called —
which is exactly how `base` outlived the layer it fed.

## Component and utility entries are refused unless they name a selector

Up to **1.0.65**, a `--` key in component data was recognised and forwarded to
`addCssVariable()`, landing in the stylesheet's `@theme` block. **That branch is
gone.** It had to go: a custom property in selector position would otherwise emit
a bare declaration inside `@layer components`, which is not valid CSS. Removing
it was right, and it is also what turned the route into a stack trace — the same
key that used to be quietly rehomed became an uncaught `TypeError` out of
`drush neo:build`, naming a stylesheet class and no key at all.

**The shape is now refused by name.** `TailwindCssGenerator` states one rule for
both sections — the **selector-key rule**: an entry is a **string** key naming a
CSS selector, mapped to an **array** of declarations. Three shapes break it and
each is refused with the section, the key exactly as it arrived, which half of
the rule was broken and the remedy:

- a key that is not a string, which is what a list-shaped contribution yields;
- a string key beginning `--`, which names a custom property rather than a
  selector — move it into a rule's declarations, or into the extension's
  `theme:` section;
- a value that is not an array, such as `'.card' => 'text-center'`.

The check guards **component and utility data alike**: the two loops had the
same signature and the same hole.

**The refusal fails prepare; it does not warn and skip.** A prepare result has no
severity, so a warning would print with the same marker as every other notice and
still be followed by `Prepare Success` — the silent drop this refusal exists to
end, dressed as output. Failing means a scope whose CSS cannot be emitted
correctly produces no `tailwind.neo.css` at all, which is the honest outcome.

**Custom properties inside a rule's declarations are unaffected.** The rule is
about the key position only, and nothing inside the declarations array is
inspected here. A rule mapping a selector to fourteen `--tw-prose-*`
declarations — `neo_color`'s prose contribution under every scheme — renders
exactly as it did.

The message does not name the offending extension: the generators run on the
merged collection, where provenance is gone. The key is a literal string, so
grep for it.

## Info-file Tailwind data is flat, and the conversion machinery is gone

`TailwindStylesheet` used to convert camelCase property names to kebab-case and
turn an array value into a nested rule. **Both are removed.** A property name
now reaches the emitted CSS verbatim, and `convertPropertyName()`,
`processNestedProperties()`, `normalizeNestedSelector()` and the recursion in
`formatRule()` are deleted.

**The removed forms are now refused rather than silently converted.**
`TailwindStylesheet::addRule()` — the one gate every rule passes, info-file data
and build event subscriber data alike — throws on a property name carrying an
uppercase letter (unless it begins `--`, since custom properties are
case-sensitive) and on an array value. Prepare catches that per extension and
**fails**, with a message naming the extension, the selector, the key and the
remedy. It does not warn and continue: a green build that ships form controls
with no styling is the failure this rule exists to prevent.

**Where a rule with a state goes.** Anything needing a nested selector, a state
or a pseudo-element belongs in an **import entrypoint** — a stylesheet declared
by a library flagged `neo: { import: true }` — written as ordinary CSS with real
nesting. Those files are imported after the generated rules, so they can
override them. The old `'@apply …': {}` key form is an array value and is
refused with the rest; write `apply: '@apply …'`.

**A Composer conflict stops the incompatible pairing one step earlier.**
`neo_build` now conflicts with `jacerider/neo_theme` below `1.1`. `neo_theme`
1.1 is the release that moves every one of its info-file `utilities:` blocks
into import entrypoints; paired with an older one, the first prepare on the site
would fail. Sites without `neo_theme` are unaffected.

**Release order matters:** `neo_theme` 1.1.0 first, `neo_build` after. Composer
resolves a package's metadata from its tag, so the conflict only starts
protecting sites at `neo_build`'s next release.

## A library built into one scope now resolves against that scope

The render-time library rewrite used to read the **active theme's**
`dist/manifest.json` whichever scope the library belonged to. A library
compiled into only one scope and rendered in the other missed the lookup, and
the miss was silent: the library kept its declared source path and shipped a
`.ts` or unbuilt `.css` file to the browser. A front-only library on an admin
page is the ordinary way to hit it.

A new `neo_build.manifest_resolver` service now owns the whole chain — derive
the **active scope** for the request, map it to that scope's **dist root**,
hold one manifest per scope for the request, resolve the entrypoint, and report
one it could not resolve. **A library declared in a single scope resolves
against that scope**; a library declared in both still resolves against the
active scope, which is the majority case and is unchanged.

**That is the fix, and it is a behaviour change.** A site whose per-scope
manifests happen to carry the same entrypoints will see nothing different. A
site that was silently serving raw source for a single-scope library will start
serving the built file — which is what it should always have served.

The active scope is derived per request and never written down: the active
theme's machine name if it is a scope id, else `back` if the active theme is the
admin theme, else `front`. The site repository's
`docs/adr/0002-render-time-scope-is-derived-not-persisted.md` records the rule
and why a persisted scope-to-dist-root map was rejected.

**A new warning**, on a new `neo_build` logger channel, names a scope and an
entrypoint when that scope's manifest exists and does not carry it — meaning
prepare has not run since the entrypoint was declared. A scope with no manifest
at all stays deliberately silent: "not built yet" is the ordinary state of every
scope before its first build and of every site during install, and warning there
would emit one message per entrypoint.

## Dev mode refuses without DDEV rather than half-working

`drush neo:build:dev:enable` now **refuses** when
`DDEV_PRIMARY_URL_WITHOUT_PORT` is absent, naming the variable, and writes
nothing when it does: no state flag, no `_neo.lock`, no pre-commit hook. It
exits non-zero, which stops `npm start`. The Vite dev server refuses to start
for the same reason instead of composing `undefined:{port}` as its origin.

Previously the dev server URL was built by concatenating that variable with a
**hard-coded** `:5173`. With the variable unset that produced `":5173/"` — a URL
shaped well enough to be used and wrong enough that every asset 404s.

**No portability off DDEV is offered, deliberately.** `neo_build` requires DDEV
by documented design; there is no `$settings` fallback and no second
environment. What changed is that an unsupported environment now says so at the
one moment a developer is watching, instead of producing a dev mode that
silently serves nothing.

A single `neo_build.dev_server` service now owns the URL, the port and whether
anything is answering. The port comes from `$settings['neo']['port']`, retiring
the `:5173` hardcode that ignored it — so on a site that had moved the port,
both probes reported the server up while every asset URL pointed elsewhere. The
probe is now an HTTP GET for `/@vite/client`, the same request the build CLI
makes, so Drush and the CLI agree that only a real Vite server counts; Drush
used to open a raw TCP socket, where any process on the port qualified.
`drush neo:build:status`'s four verdicts — DEV, STALE, ORPHANED and PROD — are
covered by tests for the first time.

## `$settings['neo']['host']` and `['https']` are gone, and never worked

Both were read and then overwritten one line later — `host` from
`$_SERVER['SERVER_NAME']`, `https` to a hard-coded `TRUE` — so neither could
ever take effect. They flowed into the build collection and out into `neo.json`,
and the Node toolchain read neither: `neo-vite.cjs` builds its origin from
`DDEV_PRIMARY_URL`, and only `port` is ever read back out of `neo.json`. A
developer setting either key spent an afternoon on something that was
overwritten before it was used.

Deleted rather than deprecated: `NeoBuildCollection` loses `getHost()`,
`setHost()`, `getHttps()` and `setHttps()` along with the two constructor
arguments they were set from, and `neo.json` loses both keys. `neo.json` needs
no migration — it is gitignored per site and rewritten by every prepare.
`port` is now the only key `$settings['neo']` carries.

## The static state helpers are deprecated in docblock only

`NeoBuild::getNeoState()`, `setNeoState()` and `unsetNeoState()` remain as thin
wrappers over the same two state keys and keep working. They carry an
`@deprecated` docblock naming the injected replacement: `NeoBuild` now takes the
state service and answers `isDevMode()`, `getScope()`, `setDevMode()` and
`setScope()` through it.

**No runtime deprecation notice is emitted, and no removal release is named.**
A notice would fill logs across every site running this module for a call those
sites cannot fix themselves, and naming a major nobody has scheduled would be a
date this change cannot keep. Removal is a later decision.

`NeoBuild::getViteDevServerUrl()` is **deleted** rather than deprecated: it
returned a URL built from the hard-coded port, so it was already wrong on any
site that had moved it, and there was nothing worth preserving. `preventAlter`
is no longer static, and `NeoBuild` holds no static mutable state at all — which
is what made the render path reachable from a test.

## The build CLI owns its exit status — a build that used to pass may now fail

The build CLI exited 0 whatever happened. Six build steps had their status discarded, the scope
loop was never awaited, and the first scope's queued continuation called `process.exit(0)` before
anything else could report otherwise. A failed compile therefore left a stale `dist/`, printed
`All builds completed successfully`, and exited 0 — so `npm run deploy` in a script, a CI job or a
`ddev exec` wrapper reported success for assets that were never compiled.

Every **fatal step** now has its status read: the dev-mode toggle, prepare, the compile and the
type check. The compile and the type check became separate children rather than one shell command,
so a failure can name which of them failed. The run stops at the **first failing scope**, because a
failure has already rewritten that scope's generated `neo.json` and `neo.tsconfig.json` and the
remaining scopes would build on a known-bad footing. The success line prints only once every scope
has succeeded, and the process exits with the failing step's own status when that is in 1-255, and
1 otherwise.

**This means a build that used to "pass" on your site may now fail. That is the fix, not a
regression** — the failure was always there, and the only thing that changed is that you can see
it. There is deliberately **no opt-out flag**: an escape hatch would preserve exactly the silent
failure this removes. `--force` keeps its existing meaning and still only overrides the dev-server
guards.

The **failure report** names the scope, the step, and whether `dist/` was written. That last part
matters: esbuild strips types without checking them, so the type check is the only type gate the
stack has and it runs after the compile. A type check that fails on a successful compile means the
compiled assets are good and only the types are wrong; reporting them stale would be its own bug.

A **signal exit** is not a failure. Quitting the dev server with Ctrl-C still falls through to the
production rebuild and exits 0, exactly as it always has. A dev server that cannot start — an
occupied port — is a genuine failure, is reported as the dev server failing, and no longer triggers
a full production rebuild nobody asked for.

**Build cleanup** split at the seam that matters. It always unlocks, so a failed build no longer
leaves a checkout that cannot commit: `_neo.lock` and the generated pre-commit hook are removed on
every path. The **compiled-versions stamp** now happens only when the build succeeded. That record
is committed and shared with the team, and a broken build used to write it anyway — telling every
other developer that `dist/` was built from versions it was not. `drush neo-dev-cleanup` gains
`--skip-stamp` for the same split by hand; typed with no option it behaves exactly as before.

The **browser-test guard** stopped reading an unreadable status as a clean one. The Drupal-side
status was read through a helper that returned an empty object when the command *failed*,
indistinguishable from a command that succeeded and reported nothing — so a broken status waved the
run through the guard that exists to stop it. A test run is now refused when the status cannot be
read, naming that as the reason. A status that was read and is simply empty behaves as before.

## The scope set closes — BREAKING for the scope plugin type and the inline event's accessor

The build's scope set had two definitions that had to agree. A YAML plugin type — a manager, a
`neo_build.neo_build_scopes.yml`, a `plugin.manager.neo_build_scope` service and a
`neo_build_scope_info` alter hook — advertised `front` and `back` as discoverable, alterable
data; and then most of the code that actually built anything spelled the same pair as a literal
`['front', 'back']` and never asked the manager at all. The plugin type cost four moving parts
to keep answering a question two consumers asked, while every loop that mattered went around it.

There is one definition now: the `Drupal\neo_build\Scope` enum, carrying each scope's id, label,
description and theme name. Every consumer reads it — the preparer, both Drush commands, the
inline stylesheets, their libraries, and the per-extension scope default. The plugin type is
**gone**.

### BREAKING: the scope plugin type is removed, with no deprecation cycle

Removed outright:

- `Drupal\neo_build\ScopePluginManager`
- `neo_build.neo_build_scopes.yml`, including its commented-out `shared` scope
- the `plugin.manager.neo_build_scope` service
- the `neo_build_scope_info` alter hook

**No deprecation cycle, deliberately.** Across the sites surveyed, no site and
no package ships a second scopes YAML, nothing implements the alter hook, and every declared
`neo: scope:` value is `front` or `back`. A deprecation period costs every one of those sites a
release and buys nothing, so this release note is the notice instead.

The extension point it advertised could not have worked anyway, which is the real argument for
closing the set rather than keeping it open. A scope is not a row of YAML: it needs a theme
whose machine name is the scope's id, a base theme, a primary CSS file carrying
`@import "tailwindcss"`, an inline library so its generated stylesheet reaches a page, and a
settings entry. Shipping YAML supplied none of them. Adding a scope now means adding an enum
case and working through that list — the same work as before, minus the impression that it was
configuration.

**Scope identity is now a stated rule.** A scope's id *is* the machine name of the theme it
compiles into, and `Scope::themeName()` is where that is written down rather than rediscovered.

### BREAKING (PHP): `NeoBuildInlineEvent::getThemeName()` is now `getScope()`

The inline event called a scope a theme name. It worked only because the two strings collide,
and it meant following any inline subscriber required knowing about the collision first.

```php
// Before.
$scope = $event->getThemeName();   // string

// After.
$scope = $event->getScope();       // Drupal\neo_build\Scope
$id = $event->getScope()->value;   // the string, where a string is what you need
```

The event's constructor takes a `Scope` and its public `$themeName` property is now `$scope`.
**There is no deprecated wrapper.** An out-of-tree subscriber that read the old accessor breaks
on upgrade, which is the intent: a wrapper would let it keep working and be discovered by
somebody else, on another site, at some later release. Every in-tree reader moved with the
rename in the same change.

### `drush neo-scopes` no longer prunes by admin theme — a site may start building a scope

The scopes command dropped `front` from its output whenever Drush's negotiated active theme
equalled the configured admin theme, and dropped `back` when no admin theme was set. The build
CLI parses that command to decide what to build, so on a site whose default theme is also its
admin theme the front scope was **unreachable from `npm run deploy`** — while `drush neo front`
prepared it perfectly happily. One such site's front stylesheet was ten months stale against a
back stylesheet three days old.

The pruning is deleted. `neo-scopes` reports every scope, always, and its JSON shape is
unchanged. **On an affected site the next `npm run deploy` will build a scope it has been
silently skipping, and that scope's `dist/` may show a large diff. That is the fix landing, not
a regression.** Both known affected sites have a real front primary file, so the scope is
genuinely buildable there and needs no guard.

`NEO_SCOPE` is gone from the build CLI's Vite invocation. Nothing on either side of the
PHP/Node boundary read it; the scope reaches Vite through `neo.json`, which prepare rewrites per
scope.

### `neo_form`'s settings form offers the scopes, not every installed theme

`neo_form` is the only reader of the inline event's scope outside this package, so it moves with
the rename in the same release. Its settings form enumerated every installed theme, with `front`
and `back` sorted to the top — but the inline generator only ever emits per scope, so every
other entry was inert: a site builder could spend an afternoon styling a theme that would never
receive a byte of it. The form offers one entry per scope now, which also retires the
sort-to-the-top special-casing.

**The stored `themes:` key keeps its name and its schema.** Renaming it to `scopes:` would have
cost a schema change and an upgrade path on every site for a key nothing misreads once the form
is narrowed. **There is no update hook and nothing to migrate** — a stray entry for another
theme is as inert after this change as it was before it.
