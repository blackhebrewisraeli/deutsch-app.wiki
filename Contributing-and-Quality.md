# Contributing & Quality

Bug reports, accessibility findings, architecture questions, and focused pull
requests are all welcome.

> **Read [`AGENTS.md`](https://github.com/blackhebrewisraeli/deutsch-app/blob/main/AGENTS.md)
> first.** It is the single source of truth for this project's conventions and
> product boundaries, it is tracked in git, and it wins over this page.

## How work lands

1. **One branch per change**, from an up-to-date `main`. Never commit directly
   to `main` — branch protection rejects it anyway.
2. **`npm test`, `npm run lint`, and `npm run format:check` must all pass**
   before a change is done.
3. **Never bypass the pre-commit hook.** `--no-verify` is forbidden. The hook
   runs `lint-staged` plus the full test suite; a green commit *is* the passing
   signal.
4. Stay inside the stated scope. Flag an out-of-scope bug with a `// BUG:`
   comment rather than fixing it silently.

## Testing philosophy

The project favours **invariants over happy-path demos**.

- Merge functions are tested independently of the sync orchestrator.
- RLS tests attack the real database as anonymous users, owners, and non-owners.
- AI request validation and per-route quota contracts are tested server-side.
- Accessibility is checked in both source structure and rendered UI.

Vitest runs with `globals: false`, so every test file imports
`{ describe, it, expect, vi }` from `'vitest'` explicitly. Tests are co-located
with their sources as `*.test.js(x)`.

### Lessons about tests that lie

These are all real, and each one cost a debugging session.

**Prove a test can fail.** A test that passed from the moment it was written has
proven nothing. Two separate probes once went green against broken code, each
short-circuited by a *different* defect. Stage the red first.

**Five tests failing at one shared gate is one proven assertion, not five.**
Make each test earn its own red.

**Ask what the fixture would need to contain in order to fail.** Four bugs
survived a session because the fixture could not express the failure. Enrich the
fixture and re-run *before* writing the assertion.

**An audit must assert its own coverage.** Zero findings and zero things
inspected print identically. Print the denominator, run both controls — and when
a control does not fire, suspect the control.

**A guard sees only what it was offered.** An audit scoped to "what did we
drop?" is structurally blind to "what were we never offered?"

**React 18 dropped the unmount warning.** A "no setState after unmount" test
that asserts on `console.error` passes with the guard deleted. Assert a
superseded late resolution instead.

**Test the shipping flag combination.** React runs `autoFocus` during commit,
*before* effects, so an effect can capture the wrong opener. The combination
that actually ships had no test; `describe.each` the flags.

**CI can be green by accident.** A contrast gate passed for weeks while
auditing the wrong screen, because CI lacks the Supabase environment a developer
has.

## Code conventions

**Styling is inline only**, using tokens from `src/lib/theme.js` (`COLORS`,
`RADIUS`, `SHADOW`, `BUTTON`, `CARD`). Hardcoded colors, radii, and shadows are
rejected by a source test. UI primitives live in `src/components/ui/`.

**Typography:** Fraunces for display, Plus Jakarta Sans for body prose,
JetBrains Mono for UI labels, and **Noto Sans Mono for IPA**. Do not change fonts
without the owner's say-so. The IPA face is vendored as an exact-character
subset of the phonetic strings in the German content. After adding a new IPA
character, run `npm run vendor:fonts`; `fontCoverage.test.js` checks the actual
glyph map and names any missing character.

**Grid tracks are always `minmax(0, 1fr)`**, never a bare `1fr`.

**The engine is language-blind.** No German in `src/lib/*` or
`src/components/*`; German lives in `src/packs/de/`. The `card.de` field name is
a recorded exception — do not file it as a violation.

**Storage keys are not namespaced per language** and must not be renamed or
migrated.

## Accessibility

Accessibility is treated as a regression surface, not a footer promise.

- A Playwright CI audit checks rendered contrast across themes, tabs, viewports,
  modals, and drawers.
- A shared focus-trap hook keeps keyboard navigation inside active dialogs and
  restores focus to the opener. The three header chips are non-modal and must
  **not** be trapped — a guard test enforces that.
- Source tests reject nested buttons and hardcoded component colors.
- Icon-only controls require accessible names.
- Interactive rows use native semantic controls with visible focus states.

Two findings worth carrying forward:

**Nested native `<button>` beats `role` + `tabIndex` + `onKeyDown`.** Fourteen
league rows were `<li onClick>` — completely dead to Tab — while 1,600 tests
stayed green.

**Selection-follows-focus can strand a control.** Merging the XP badge and CEFR
chip into one `StatusChip` made B1 unreachable by keyboard, through 1,570
passing tests.

## Verifying UI in a real browser

Some classes of bug are invisible to jsdom:

- **Flex overflow that never scrolls.** `minWidth: 0` on flex children means
  overflow renders as text-on-text and never widens the container, so no
  `scrollWidth` assertion can catch it. Check each child's right edge against
  its own button's, in a real browser.
- **Drills leaking their own answer.** `CardFace` prints what the drill is
  asking for. This shipped green through unit tests twice. Enumerate every field
  `CardFace` renders, use `conceal`, and write the negative assertion.
- **`window.innerWidth` grows with the overflow** — use
  `scrollWidth - clientWidth`.

## Where designs are written down

Per-mission specs and implementation plans live in
[`docs/superpowers/`](https://github.com/blackhebrewisraeli/deutsch-app/tree/main/docs/superpowers),
tracked in git so they are reviewable next to the code. They are dated records,
not living documents: when a spec and the code disagree, the code is the truth.

**Verify the premise before starting.** The stated scope of a task in this
repository has turned out to be wrong eleven times running — twice in specs
written for it. Check the claim against the code, measure any number, and treat
a plan's own gate firing as the premise failing rather than as a nuisance.
