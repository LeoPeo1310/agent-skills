# agent-skills

Battle-tested, sanitized `SKILL.md` files and templates for AI agents, taken from real homelab, engineering and everyday agent workflows. No proprietary fluff: each skill describes one workflow that actually runs in production here, with the rules, checks and failure cases that made it reliable.

Every skill is generic. Paths, device names and private categories are replaced by `<PLACEHOLDER>` values, so you fill in your own setup once and then use the skill as is.

## How to use a skill

The skills work with Grok Bot, Cursor, Claude Code, or any other agent that reads `SKILL.md` files.

1. Copy the skill folder (for example `skills/verified-archive-filing/`) into the skills directory your agent uses.
2. Trigger the skill by name or by asking for the task it describes.
3. If the skill uses local paths, its **First-Run Setup** stops before touching any file and asks you once for your own destinations and preferences. The agent saves your answers, and every later run works without questions.

Always let the agent load the skill fresh before each run instead of relying on memory, so later rule updates take effect immediately.

## Skills

| Skill | Version | Description |
| --- | --- | --- |
| [`skills/verified-archive-filing/SKILL.md`](skills/verified-archive-filing/SKILL.md) | `1.0.0` | File finished work into a 3-tier archive (24/7 primary, optional cloud copy, optional local backup) without overwriting, with SHA-256 verification and safe workspace cleanup. |
| [`skills/car-dossier-template/SKILL.md`](skills/car-dossier-template/SKILL.md) | `1.0.0` | Build and maintain a versioned, source-backed Markdown vehicle dossier from phone photos, with private owner chapters separated from buyer-facing chapters for a clean resale export (includes blank `TEMPLATE.md` and synthetic `EXAMPLE_DOSSIER.md`). |

## Versioning & Contributing

Each skill uses [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`) in its YAML frontmatter (`version:`) and keeps a short changelog at the bottom of `SKILL.md`. Issues, edge-case reports and pull requests are welcome — keep all skills generic and free of personal paths or credentials.

## License

[MIT](LICENSE). You may use, modify and redistribute the skills, including commercially, as long as the copyright and license notice stay included.

## Disclaimer

These skills are provided as is, without warranty. They move, copy and, under strict conditions, delete files. Read a skill before you let an agent run it, test it on non-critical data first, and keep your own backups. You are responsible for what your agent does with your files.
