---
name: ui-rework
description: "Use when an existing interface needs a full UI/UX rework, redesign, revamp, or overhaul, when a new build must replace an old product's UI, or when a vague request like \"modernize this completely\" implies one. Not for polish or single-screen iteration, and not for greenfield UI with no predecessor."
license: MIT
metadata:
  author: "Smaraputra"
  version: "1.0.0"
---

# UI Rework (clean-room)

## Overview

A full rework replaces a design; a restyle repaints it. An agent that can see the old UI reliably keeps its skeleton (information architecture, section order, copy, class names, interaction code) while changing the paint, because in-context code anchors generation and instructions alone do not override it. This skill prevents that structurally: audit and build run in separated contexts, nothing survives without a recorded decision, and a resemblance gate must pass before the rework counts as done.

Violating the letter of the separation is violating its spirit. "I will just peek at the old markup" is the failure mode itself, not a shortcut.

The same anchoring applies to component libraries. A pre-designed block is authored skeleton, so installing it untouched swaps the old design for someone else's rather than deriving one. Step 3b sorts dependencies by whether they carry a look.

## When to use / when not

Use: full rework, redesign, revamp, or overhaul of an existing UI; a new build replacing an old product; vague modernize-this requests (run the scope gate first). Not: polish, audits, or iteration on a design that stays (use a critique or polish skill such as the third-party `impeccable`, if available); single screens inside a kept design (normal loop); greenfield with no predecessor (derive the direction from the project's own brief and fresh domain references).

## Step 1: the scope gate

Never rework an unexamined premise, and never silently refuse one either. Establish, by asking the user (or, when asking is impossible, by stating the assumption at the top of the brief and proceeding):

1. Why is this being reworked; what does the current design fail to do?
2. Which scope: refresh (new skin, same structure), redesign (new visual system and re-derived IA), or rebuild (new IA, possibly new stack)?

"Full rework" means redesign or rebuild. If inspection shows a deliberate, working design and the goal is vague, surface that tension and get the goal confirmed; restyling silently and refusing silently are both wrong.

## Step 2: Phase A, the audit (may see the old UI)

Work in the old code freely. Commit and tag the old version as a git baseline, capture the baseline mechanically, then produce the audit set.

### Capture before anything is demolished

The resemblance gate needs comparable data from both sides, and once the old UI is gone it cannot be re-captured. One extractor, run against the old UI now and against the new UI at the gate, is what makes Step 4 a diff rather than an opinion. Per route, at three viewports (phone, tablet, desktop):

- Skeleton: landmark counts (header, nav, main, aside, footer), the h1 to h3 outline in order, nav link text, and section, form, and table counts.
- Copy: the visible-text corpus, so verbatim overlap is measured rather than eyeballed.
- Screenshots, for the blind judge.

Use plain scripted browser automation kept outside the project's build tooling, run against a seeded state that produces real data rather than empty states. Store the output where Phase B is forbidden to read.

Record the run recipe next to the captures: ports, services, migrations, environment, and how the seed was produced. The gate re-runs the same extractor against the same seeded state, possibly weeks later and on a demolished codebase, and cannot do it if the recipe lived only in a terminal history.

### The audit set

| Artifact | What it is | Who may read it |
| --- | --- | --- |
| `REWORK-BRIEF.md` | The audit record: product truth, inventories, keep-list, condemned lists, evidence | Phase A, the gate runner, the human |
| Design prompt | A sealed, self-contained derivation brief: product truth, audience, fixed constraints, named bans, no markup or screenshots | The clean-room design context |
| Demolition manifest | Per-file disposition: DEMOLISH, REPLACE, KEEP, TESTS | The Phase B orchestrator, by list |
| Routes map | Every current route with disposition (keep-slug, re-derive, cut, new) and SEO keep flags | Phase B |
| Contract index | Which modules hold each area's data and API contracts, for extraction on demand | The extraction agent |
| Baseline captures | Skeleton outlines, copy corpora, screenshots | The gate runner only |

The brief and the design prompt are two documents, not one. The brief is long and correctly full of named old patterns. What enters a clean-room build context is the design prompt: everything needed to derive a direction, nothing describing how the old one looked. Conflating them is the most common leak.

### What `REWORK-BRIEF.md` contains

- Product truth: audience, jobs, flows, register.
- Content inventory: keep, rewrite, or cut, per page and section, each a recorded decision. Copy is content to re-set, never layout to inherit.
- Behavior inventory: what interactions must exist, described as behavior, not as the code that implements them today.
- Data and API contracts the new UI must consume.
- Stack inventory: framework, CSS approach, and every component library in use, with version and how deeply it was customized. A library the old UI leaned on is a skeleton carrier, because its default theme and block compositions will reinstate the old design if reused untouched. Name it so Step 3b can decide about it deliberately.
- Keep-list, every entry carrying an ID (KEEP-01, KEEP-02) so the gate can cite it. Nothing survives by default, and an empty keep-list is valid. Names without values is a distinct and useful keep type: keeping design-token custom-property names, component export paths, and prop surfaces while condemning every value behind them.
- Condemned list: old patterns banned by name (the old nav pattern, eyebrow labels, numbered section indices, the card grid). This list may name library defaults too: untouched shadcn New York, the spotlight hero, the bento grid, the gradient-mesh background. Vague bans do not bind, so name them concretely. Bans are identifiers, not descriptions to imitate, and the new direction is never derived by negating them point by point, because an inverted old design still has the old design's shape.
- Evidence, not verdicts: metrics and pain points, so the build phase judges for itself.

The brief must not contain old markup, class names, CSS values, screenshots of the old UI, or praise of the old design. Condemned entries naming a pattern are the one sanctioned exception.

## Step 3: Phase B, the clean-room build

Build in a context that has never seen the old UI. Concretely: a fresh session, or a subagent whose prompt contains only the design prompt plus hard project constraints (stack, deploy target, dependency allowlist).

- Build new files or a parallel route or version. Never edit old components in place; a git baseline makes in-place editing safe, not un-anchored.
- When the rework happens inside one repo, execute demolition from the manifest: remove DEMOLISH paths by list, without opening file contents. Check the manifest's carve-outs first, since route handlers and API files often sit inside a demolish glob and must be named as survivors.
- Banned paths, absolute: the baseline captures, the gate artifacts, any sibling checkout or worktree holding the old app, and git history of demolished paths (`git show`, `git log -p`, `git checkout` against them). The old code being recoverable from git is not permission to recover it. After the baseline commit, only the extraction agent and the gate runner touch old-UI material.
- Required reading is a real category. The approved new direction (its tokens, its showcase render, its DESIGN.md) is not old-UI material, and build agents should build toward it.
- If wiring is needed, a separate extraction agent returns data contracts and logic only, never markup, class names, styles, or screenshots.
- Do not reuse the old interaction layer untouched: its class names and breakpoints force the old markup back into the new design. Re-implement behavior from the brief's behavior inventory, or record keeping it as an explicit decision and accept its constraints knowingly.
- Re-derive the design direction from the project's own brief and 2-5 fresh, real references from the product's domain. The old design is never a reference.
- Design the IA from the brief's jobs and content decisions. Landing near the old IA is allowed only as a recorded decision with a reason.

## Step 3b: component sources (substrate vs. appearance)

Dependencies are not neutral with respect to this skill's goal. Sort every one into a layer before installing anything. This step judges whether a dependency carries a look. Whether it is safe and licensed to adopt at all (license, maintenance, security, canonical name) is the `adopt-or-build` skill's job, so run that too for anything new.

| Layer | Carries a look? | Examples | Rule |
| --- | --- | --- | --- |
| Primitives and behavior | No | Radix UI, Base UI, React Aria, TanStack Table/Form/Query | Free to use. Accessibility and interaction semantics are not design. |
| Styling substrate | No | Tailwind CSS (v4 `@theme` tokens), CSS modules, vanilla CSS | Free to use. A utility vocabulary is not a design. |
| Pre-designed appearance | Heavily | shadcn/ui default theme and blocks, Magic UI, Aceternity UI, React Bits (free and Pro), Tailark, Origin UI, Cult UI, Animate UI, 21st.dev, shadcnblocks | Allowed only downstream of a derived direction, and only re-themed. Never as the direction. |

The layer-three failure is the mirror of the old-UI anchor. A hero lifted from a library's demo has exactly as much authored skeleton as the one you just condemned, so you have moved the resemblance, not removed it. This is also the single most legible tell of generated UI, which is what the anti-slop gate exists to catch.

**Ordering rule, non-negotiable:**

1. Derive the direction first, from the project's own brief and fresh domain references. No library's marketing site or demo page is a reference.
2. Encode it as tokens before bringing in a single component: a Tailwind `@theme` block, a shadcn preset (`init --preset` or `apply --preset`), or a `registry:theme` item carrying `cssVars`.
3. Then bring components in and adapt them on landing. Anything arriving with hardcoded color, radius, shadow, font, or timing gets rewritten in the same commit that adds it. These are copy-in sources: the CLI (`npx shadcn@latest add @namespace/item`) lands plain editable source in the repo, and hand-vendoring from the published source is equally valid when the CLI is unavailable or sandbox-blocked. Adapting the component is the requirement, the install mechanism is not.
4. Record each source in the brief's decision ledger: which package, which items, and why it carries the direction rather than dictating it. An unadapted component is an unrecorded design decision.

Notes:

- Libraries that publish an agent skill may be loaded into the clean-room build context. shadcn's installs through the project's package runner (`npx skills add shadcn/ui`, `pnpm dlx skills add shadcn/ui`), and React Bits Pro serves a SKILL.md from its own registry at `/api/r/starter/skill`. Library documentation is not old-UI material, and the dependency allowlist is a hard project constraint like the stack.
- Do not select by GitHub stars. Popularity buys maintenance, accessibility review, and agent familiarity, never distinctiveness, and the most-adopted look is the most-recognized one.
- Prefer breadth of primitives over breadth of blocks. A registry of thousands of blocks is thousands of pre-made skeletons.
- Do not pin versions, star counts, or component counts into this file. Check the registry directory and the repos at build time, because this layer of the ecosystem churns fast.
- For a multi-screen fan-out, fix the component-to-screen map before the agents start: which items each screen may use, which are banned on which surface, and the guardrails (reduced-motion end state, no animation-caused layout shift, JS budget). Each agent receives its row, not the whole toolkit.

## Step 4: the resemblance gate (before the normal gate stack)

Run it in a context that did not build the screens. Two axes, both must pass.

**Axis 1, resemblance to the old UI.**

1. Re-run the Phase A extractor against the new UI at the same viewports and the same seeded state. Same extractor on both sides, or the diff proves nothing.
2. Skeleton diff: landmark counts, heading outline, nav links, section, form and table counts, plus navigation pattern, hero composition, section order, grid, and signature components. Every unchanged signal is a survival, and every survival must cite a keep-decision by ID.
3. Copy diff: measured verbatim overlap against the baseline corpus. Product truth, functional labels, and metadata contracts may survive by ID. A verbatim prose run of roughly eight words or more with no ID behind it is a fail.
4. Blind judge: give the old and new screenshots to a fresh subagent or a different model with no conversation context and ask "restyle or rework?" without revealing the desired answer. Never mention this protocol, the keep-decisions or the desired answer in the prompt.

**Axis 2, resemblance to the library defaults.**

5. Screenshot the demo or landing page of every layer-three source used. Diff the same way: composition, section rhythm, effect vocabulary.
6. Blind judge, same protocol: "custom design or library demo?"
7. Grep the diff for hardcoded library color, radius, font, and easing values. Survivors fail on the same terms as surviving old class names, because they are design decisions nobody made.

Write the result up: the diffs, the judge's verdict verbatim, and the ID behind every survival. Fail on either axis and the surviving items go on the condemned list, with those parts rebuilt in the clean room. Pass and the normal gates run (design review, motion review, anti-slop-checklist, accessibility scan, real-runtime verification), closing with a single final gate report. If the third-party `antislop` plugin is available, its Delivery Gate is that report.

## Cutover for live products

Parallel route or feature flag with gradual traffic shift (strangler style). Keep the old version reachable until the new one has survived real traffic. Big bang is acceptable only for small static sites.

Inside one codebase, the names-without-values keep-contract is what makes phasing possible. Hold the token custom-property names, export paths, and prop surfaces steady while replacing every value behind them, and screens not yet rebuilt keep compiling and shipping while the rework lands screen by screen.

## Rationalizations observed in baseline testing

| Excuse | Reality |
| --- | --- |
| "The complaint was about design, not content" | Copy carried the old rhythm and section skeleton back in. Re-set copy; keep any of it only by recorded decision. |
| "Anchor links and shared URLs keep working" | URL compatibility is a keep-decision to record, and redirects exist. It does not justify inheriting the IA. |
| "The JS is design-agnostic, reuse it byte for byte" | Its class names and breakpoints forced the entire old markup skeleton into the "new" design. |
| "The old version is preserved in git, nothing is lost" | The baseline commit is required, but it licenses nothing; build parallel, not in place. |
| "I will just check `git log -p` to see how the old nav worked" | That is the old markup read through a different door. History of demolished paths is banned for build agents, and the behavior inventory is where that answer is supposed to live. |
| "We are deleting the old UI anyway, capture can wait" | After demolition the old side cannot be re-captured and the gate loses its substrate. Capture before the first `git rm`. |
| "Time is tight, reuse whatever you can" | Reuse contracts and content decisions, not bones. The clean room is the deliverable, not overhead. |
| "shadcn is unstyled, it cannot anchor anything" | The primitives are unstyled; the default theme, block layouts, and demo compositions are not. Untouched defaults are a design someone else derived. |
| "Installing a current library is the modernization" | It changes the era of the paint. The gate asks whether the skeleton changed. |
| "It has 90k stars, it must be the right call" | Stars measure adoption, not fit. High adoption means high recognition means the result reads as templated. |
| "The old UI was already on this library, so keeping it is free" | Keeping it reinstates its defaults, and its defaults were half the old design. Keep it only re-themed and only as a recorded decision. |
| "The CLI was blocked, so the component landed as-is" | Blocked tooling changes the install mechanism, not the requirement. Vendor the source by hand and adapt it to the tokens in the same commit. |

## Red flags: stop and restart the phase

- Opening any old UI file during Phase B.
- Reading git history of demolished paths, or any sibling checkout of the old app.
- Pasting an old screenshot into the build context "for reference".
- Starting demolition or the build before the baseline capture exists.
- New CSS written against old class names.
- A keep-list that says "everything else", or a survival justified as "kept intentionally" with no ID behind it.
- The resemblance gate run by the same context that built the screens.
- Installing components before the token layer exists.
- A library demo or template page open in the build context as a layout reference.
- Any hardcoded library color, radius, font, or easing surviving into the final commit.
