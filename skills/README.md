# Skills

One folder per skill. Each folder holds a `SKILL.md` with frontmatter, plus any scripts or references it needs.

```
skills/
  my-skill/
    SKILL.md
    scripts/
    references/
```

`SKILL.md` frontmatter:

```markdown
---
name: my-skill
description: When the model should use this skill, in one or two sentences.
---
```

To use one, copy or symlink the folder into `~/.claude/skills/` (Claude Code) or the equivalent skills directory for your harness.

## Mine

| Skill | Use for | Inferred from |
| --- | --- | --- |
| [sveltekit-scaffold](sveltekit-scaffold/SKILL.md) | Starting a new web project on my default stack | Dependency-Domino and most SvelteKit repos |
| [verify-web-change](verify-web-change/SKILL.md) | Running a project and checking pages at desktop and phone widths | industry, brain-dump notes on verify skills |
| [typst-in-browser](typst-in-browser/SKILL.md) | Client-side Typst to PDF/SVG with safe escaping | ResumeSmith, CardSmith, ProjectSmith |
| [oss-repo-setup](oss-repo-setup/SKILL.md) | Community files, templates, and attribution/commit CI for public repos | ResumeSmith, CardSmith, ProjectSmith, email-signature-maker |
| [ctf-challenge](ctf-challenge/SKILL.md) | Authoring CTF challenges with a verified solve | kent-hack-it-challenges |
| [video-production](video-production/SKILL.md) | Product and launch videos from real recordings with ffmpeg | AirChess launch video |
| [council](council/SKILL.md) | Three-provider review council; fork of tstack's `council` by t3dotgg (MIT) that allows Gemini via Antigravity | [tstack](https://github.com/t3dotgg/tstack/tree/main/skills/council) |

## Third-party

Skills from other authors are listed with credit in [third-party.md](third-party.md).
