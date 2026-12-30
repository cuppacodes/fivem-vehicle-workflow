# fivem-vehicle-workflow

Add-on vehicles for FiveM / GTA V Enhanced, built the way Rockstar builds theirs: LOD split, lamp IDs, glass, gauges, extras, mod kits and generic mod parts, the resource files and metas, limits and a symptom table, plus CodeWalker.Core tools that dump vanilla vehicles and kits to check against.

It is packaged as a [Claude Code](https://claude.com/claude-code) skill: [SKILL.md](SKILL.md) is the main sheet with the details in [references/](references), and
they read fine as a plain guide too.

## Install

```bash
git clone https://github.com/cuppacodes/fivem-vehicle-workflow ~/.claude/skills/fivem-vehicle-workflow
```

The skill folder must be named `fivem-vehicle-workflow`.

## Companion skills

For sound effects and FiveM audio setup see [sound-design](https://github.com/cuppacodes/sound-design).

These skills point at each other by name; install the ones you need:

- [blender](https://github.com/cuppacodes/blender-skill)
- [fivem-prop-workflow](https://github.com/cuppacodes/fivem-prop-workflow)
- [fivem-mlo-workflow](https://github.com/cuppacodes/fivem-mlo-workflow)

Rockstar's way is the default: check a vanilla asset instead of guessing. Keep game dumps out of repos (they are
Rockstar's data).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
