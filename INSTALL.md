# Installing the Rails Design suite

These are **Claude Code Agent Skills** (`SKILL.md` + `references/` per skill). To
use them, Claude Code must be able to discover them. There are three install paths —
pick the one that matches how you want to scope them.

## Prerequisites

- **Claude Code** installed (`claude` CLI, the desktop/web app, or an IDE extension).
- **git** (to clone).
- The skills *target* a Rails project; to run their verification steps you'll need
  a full-stack (non-API-only) **Rails 8.1.x** app with an asset/CSS pipeline.
- **Recommended companion:** install [`rails-skills`](https://github.com/jcuervo/rails-skills)
  next to these so the cross-links (`../rails-hotwire/`, `../rails-testing/`, …)
  resolve. The links degrade gracefully without it, but the routing is smoother with it.

## Option A — Personal skills (all projects)

Copy (or symlink) the skills into your user-level skills directory so they're
available in every project:

```bash
git clone https://github.com/jcuervo/rails-design.git
cd rails-design

# Copy all 7 design skills into the personal scope:
cp -R design-* ~/.claude/skills/

# …or symlink, so `git pull` keeps them current:
for d in design-*/; do ln -sfn "$PWD/${d%/}" ~/.claude/skills/"${d%/}"; done
```

Each `design-*` directory must land directly under `~/.claude/skills/` (so the path
is `~/.claude/skills/design-foundations/SKILL.md`, etc.). Install `rails-skills` the
same way so `../rails-hotwire/`-style links resolve to siblings.

## Option B — Project skills (one repo, committed to the team)

Vendor the skills into a specific project so your whole team gets them:

```bash
cd your-rails-app
mkdir -p .claude/skills
cp -R /path/to/rails-design/design-* .claude/skills/
git add .claude/skills && git commit -m "Add Rails Design suite"
```

Project-scoped skills live under `<project>/.claude/skills/` and are picked up when
Claude Code runs in that project.

## Option C — Individual skills

You don't need all seven. Copy just the ones you want — each skill is self-contained
except for **relative cross-links** to siblings (e.g. `design-interactions` points at
`../design-accessibility/` and `../rails-hotwire/`). Those links degrade gracefully
(they're guidance, not hard dependencies), but for the smoothest experience install a
skill together with the siblings it routes to — `design-foundations` and
`design-accessibility` are the two most-linked:

```bash
cp -R rails-design/design-foundations rails-design/design-components rails-design/design-accessibility ~/.claude/skills/
```

## Verify the install

```bash
ls ~/.claude/skills/ | grep -E "design-|rails-"     # the design-* (and rails-*) skills are present
```

Then, in Claude Code on a Rails project:

- Type `/design-foundations` (or another skill) to invoke it directly, **or**
- Just describe the task ("set up dark mode", "build an accessible modal", "add a
  responsive navbar") — Claude routes to the matching skill.

## Updating

```bash
cd rails-design && git pull
# If you copied (Option A/B) rather than symlinked, re-copy:
cp -R design-* ~/.claude/skills/
```

## Uninstall

```bash
rm -rf ~/.claude/skills/design-*          # personal scope
# or remove <project>/.claude/skills/design-* for project scope
```
