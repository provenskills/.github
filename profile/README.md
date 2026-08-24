# provenskills

**Battle-tested Agent Skills, distilled from production.**

Every skill published here was extracted from a real, running pipeline — not written speculatively. The landmines are documented because we actually hit them; the reference numbers are real measurements. That's the bar: if it hasn't survived production, it doesn't ship.

## Skills

| Skill | What your agent learns |
|---|---|
| [runpod-gpu-ops](https://github.com/provenskills/runpod-gpu-ops) | Operating RunPod GPU pods reliably: network-lottery screening, PEP 668, deleted-but-open disk traps, billing-safe teardown |
| [media-qc](https://github.com/provenskills/media-qc) | Systematic QC of AI-generated video & images: frame extraction, artifact checklists, platform-boundary flagging, actionable retake verdicts |

## Install

Each skill is a standard [Agent Skill](https://agentskills.io): clone the repo into `~/.claude/skills/` (Claude Code) or point any SKILL.md-compatible runtime at it. See each repo's README.

More skills are on the way. Watch this org.
