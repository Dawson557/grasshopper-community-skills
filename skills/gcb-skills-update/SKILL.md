---
name: gcb-skills-update
description: "Use when the user asks to update, upgrade or check the version of the Grasshopper's Community Builder skills (the gcb- skills), or when gcb-skills-update-check reports GCB_SKILLS_UPDATE_AVAILABLE."
allowed-tools:
  - Bash
  - Read
---

# Grasshopper's Community Builder: update the skills

The skills are released at https://github.com/Dawson557/grasshopper-community-skills, versioned separately from the plugins. The latest release is always the right one.

1. Find the install:

```bash
GCB_DIR="$HOME/.bricks/skills/grasshopper-community-skills"
[ -d "$GCB_DIR/.git" ] && echo found || echo missing
```

   `missing`: the install is managed by the client. In Claude Code, tell the user to type `/plugin marketplace update grasshopper-community-skills`, then `/reload-plugins`. On claude.ai, download the new zips from the latest release and re-upload them. Stop.

2. Check:

```bash
git -C "$GCB_DIR" fetch -q --tags origin
OLD="$(git -C "$GCB_DIR" describe --tags 2>/dev/null)"
NEW="$(git -C "$GCB_DIR" describe --tags --abbrev=0 origin/main)"
echo "$OLD -> $NEW"
```

   - `fetch` failed: GitHub unreachable. Keep the current version; don't call it up to date.
   - `OLD` equals `NEW`: already current. Done.

3. Upgrade: `git -C "$GCB_DIR" checkout -q "$NEW"`. If git refuses because of local changes, stop and show the error; never discard them.

4. Link any new skills and refresh copied ones (`$HOME/.claude/skills` for Claude Code, `$HOME/.agents/skills` for Codex and others):

```bash
SKILLS_DIR="$HOME/.claude/skills"
export MSYS=winsymlinks:native
for skill in "$GCB_DIR"/skills/gcb-*; do
  target="$SKILLS_DIR/$(basename "$skill")"
  if [ -L "$target" ] || [ ! -e "$target" ]; then ln -sfn "$skill" "$target"; fi
  [ -L "$target" ] || cp -R "$skill/." "$target/"
done
```

5. Summarise `CHANGELOG.md` between the two versions in 3–5 bullets, and tell the user to start a new chat.

Skills older than the site's plugin still work, but where they disagree with the site's `gcb/start-here` ability, the ability wins.
