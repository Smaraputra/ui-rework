# UI Rework

Rework an existing interface without the old design silently steering the new one.

![validate](https://github.com/Smaraputra/ui-rework/actions/workflows/validate.yml/badge.svg)

## Why

Ask an agent for a rework while it can see the old UI and you get a restyle: the skeleton survives (structure, section order, copy rhythm, class names) under new paint, because in-context code anchors generation harder than instructions do. This skill removes the anchor structurally: audit and build run in separated contexts, nothing carries over without a recorded decision, and a resemblance gate has to pass before the rework counts as done.

## What it does

- Separates the work into Phase A (audit, may see the old UI) and Phase B (clean-room build, may not), with explicit rules about what crosses between them.
- Captures a mechanical baseline before demolition: skeleton outlines, copy corpora and screenshots per route at three viewports, so the gate is a diff, not an opinion.
- Sorts dependencies into substrate and appearance layers, because an untouched component library reinstates a pre-designed skeleton the same way the old UI would.
- Runs a two-axis resemblance gate before shipping: measured skeleton and copy diffs against the old UI, plus a diff against every library default used, with a blind judge asked "restyle or rework?".
- Keeps a decision ledger: every survival of an old pattern cites a keep-ID, and every unadapted component is treated as a design decision nobody made.
- Covers live-product cutover (parallel routes, gradual traffic shift) and the rationalizations that break the separation, collected from baseline testing.

## When it kicks in

- "Modernize this dashboard completely, it looks dated."
- "We're replacing the old marketing site with a new product. Rebuild the UI."
- "Redesign the app shell, the current design is a liability."
- "New brand, new build. The old frontend goes away."

## Install

With the skills CLI (sends anonymous telemetry unless `DISABLE_TELEMETRY=1` is set):

```bash
npx skills add Smaraputra/ui-rework        # this project
npx skills add Smaraputra/ui-rework -g     # all projects
```

With Claude Code, as a plugin:

```text
/plugin marketplace add Smaraputra/agent-skills
/plugin install ui-rework@smaraputra-skills
```

Manually, copy `skills/ui-rework/` into `~/.claude/skills/`, `~/.agents/skills/`, or a project's `.agents/skills/` directory.

## Requirements

None beyond an agent that reads Agent Skills. Phase A wants scripted browser automation for the baseline capture, and the blind-judge step wants a fresh subagent or a second model.

## What's inside

```text
skills/ui-rework/
  SKILL.md    the full process: scope gate, audit, clean-room build,
              component-source rules, resemblance gate, cutover
```

## Works well with

- [anti-slop-checklist](https://github.com/Smaraputra/anti-slop-checklist): the gate stack this skill hands off to.
- [site-teardown](https://github.com/Smaraputra/site-teardown): sourcing fresh domain references for the new direction.

## License

MIT
