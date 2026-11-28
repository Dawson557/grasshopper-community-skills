---
name: bce-skills-update
description: "Use when the user asks to update, upgrade or check the version of the Bricks Community skills (the bce- skills), or when bce-skills-update-check reports BCE_SKILLS_UPDATE_AVAILABLE. The package has been renamed: this skill moves the install to grasshopper-community-skills."
allowed-tools:
  - Bash
  - Read
---

# Bricks Community skills: this package has moved

The Bricks Community plugins are now **Grasshopper Community Builder for Bricks** (core 2.0.0). The skills moved with them: the package is **Grasshopper Community Skills**, released at https://github.com/Dawson557/grasshopper-community-skills, and every skill is `gcb-*` (`gcb-start-here`, `gcb-course-templates`, …) with `{gcb_*}` tags and `gcb/*` abilities. This `bce-skills` 0.5.0 is the last release of the old package; there is nothing newer to fetch here. Updating means installing the new package and removing this one.

Tell the user that before you start, then:

1. Install the new package (plain Markdown; nothing from the repo is executed):

```bash
GCB_DIR="$HOME/.bricks/skills/grasshopper-community-skills"
[ -d "$GCB_DIR/.git" ] || git clone -q https://github.com/Dawson557/grasshopper-community-skills.git "$GCB_DIR"
git -C "$GCB_DIR" fetch -q --tags origin
git -C "$GCB_DIR" checkout -q "$(git -C "$GCB_DIR" describe --tags --abbrev=0 origin/main)"

SKILLS_DIR="$HOME/.claude/skills"   # Claude Code. Codex and others: "$HOME/.agents/skills"
mkdir -p "$SKILLS_DIR"
export MSYS=winsymlinks:native
for skill in "$GCB_DIR"/skills/gcb-*; do
  target="$SKILLS_DIR/$(basename "$skill")"
  if [ -L "$target" ] || [ ! -e "$target" ]; then ln -sfn "$skill" "$target"; fi
  [ -L "$target" ] || cp -R "$skill/." "$target/"
done
```

   If `git clone` fails, GitHub is unreachable. Stop; keep the `bce-` skills for now and say so.

2. Remove the old skills, only once step 1 succeeded. Each `bce-*` entry in the skills directory is a symlink into the old clone or a copied folder; remove it if its `SKILL.md` names a `bce-` skill, and nothing else:

```bash
for old in "$SKILLS_DIR"/bce-*; do
  [ -e "$old" ] || [ -L "$old" ] || continue
  if [ -L "$old" ]; then rm -f "$old"
  elif [ -d "$old" ] && grep -q '^name: bce-' "$old/SKILL.md" 2>/dev/null; then rm -rf "$old"
  fi
done
BCE_DIR="$HOME/.bricks/skills/bricks-community-skills"
if [ -d "$BCE_DIR/.git" ] && [ -z "$(git -C "$BCE_DIR" status --porcelain)" ]; then rm -rf "$BCE_DIR"; fi
```

   If the old clone has local changes, leave it and tell the user where it is; never discard their work.

3. Client-managed installs (no `$HOME/.bricks/skills/bricks-community-skills` checkout): the user types these themselves, an agent can't run slash commands. In Claude Code: `/plugin uninstall bricks-community@bricks-community-skills`, `/plugin marketplace remove bricks-community-skills`, then `/plugin marketplace add Dawson557/grasshopper-community-skills` and `/plugin install grasshopper-community@grasshopper-community-skills`, then `/reload-plugins`. On claude.ai: delete the uploaded `bce-` skills under **Settings → Capabilities → Skills** and upload the `gcb-` zips from the new package's latest release.

4. Tell the user to start a new chat. From then on `gcb-start-here` is the entry point, and the site's `gcb/start-here` ability wins where a skill disagrees with it.

A site still on Bricks Community Extension 1.x keeps working with this package; install the new one only once the site runs Grasshopper Community Builder 2.0.0 or newer.
