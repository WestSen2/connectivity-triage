# Attribution

## Upstream work

- **Skill:** `connectivity-triage`
- **Author:** Seth Hobson
- **Repository:** `wshobson/agents`
- **Pinned source:** https://github.com/wshobson/agents/tree/c96b5f6552dba32e4492307493ee613581430715/plugins/incident-response/skills/connectivity-triage
- **Exact commit:** `c96b5f6552dba32e4492307493ee613581430715`
- **License:** MIT License
- **Copyright notice:** Copyright (c) 2024 Seth Hobson

The complete upstream MIT license text is preserved in `LICENSE`.

## Changes in this standalone Kimi port

This is a modified standalone Kimi port by WestSen2. The upstream material was changed and repackaged as follows:

- Generated Kimi plugin metadata and English/Chinese interface localization.
- Adapted `SKILL.md` for standalone Kimi use and removed links to unrelated source-repository skills.
- Added an explicit macOS platform gate and clarified finite execution bounds for every diagnostic.
- Preserved the read-only, non-destructive diagnostic scope and the distinction between observation, inference, and unknown evidence.
- Copied `references/details.md` and the upstream MIT license from the exact commit above.
- Added this attribution and a README with portable skill-placement instructions.

No upstream source files were modified.
