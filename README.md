# Connectivity Triage

A standalone Kimi plugin for diagnosing active macOS connectivity failures with bounded, read-only checks. It separates local-link/LAN, DNS, upstream-path, and remote-service/application fault domains without changing network settings.

## Use

Invoke `/skill:connectivity-triage`, or ask Kimi to diagnose a Mac connectivity problem without changing settings. Provide the affected application or process, destination, timing, and any known-good comparison when available.

The workflow uses only the smallest useful set of finite diagnostics. A single command never proves a root cause. Results distinguish observations, inferences, and unknowns, and include one primary fault-domain assessment with qualitative confidence.

## Skill placement

For per-user skill placement, copy `skills/connectivity-triage/` to `~/.kimi-code/skills/connectivity-triage/`.

For a project-local setup, copy the same directory to `.kimi-code/skills/connectivity-triage/` under the project when project skills are enabled in your Kimi configuration.

For a portable setup, keep `SKILL.md` and `references/` together in any readable skill directory. If your launcher defines `KIMI_SKILL_DIR`, point it at that directory and refer to the detailed guide as `${KIMI_SKILL_DIR}/references/details.md`. Do not replace this with a hardcoded checkout path.

## Requirements and limits

- macOS only. Other platforms are reported as unsupported rather than probed with incompatible commands.
- Uses existing macOS diagnostics such as `ping`, `scutil`, `dig`, `traceroute`, `nettop`, and `curl` when available and relevant.
- `networkQuality` is optional and must remain a single finite run when used.
- No package installation, network reconfiguration, service restart, firewall or VPN change, DNS flush, or state-changing remote request.
- HTTP timing is limited to a known safe read-only HTTP(S) endpoint with explicit connection and total timeouts.

## Included material

- `skills/connectivity-triage/SKILL.md`: decision flow, evidence rules, safety limits, and result format.
- `skills/connectivity-triage/references/details.md`: command interpretation, ambiguity handling, intermittent failures, and worked examples.
- `locales/zh-CN.json`: fully translated Chinese interface copy and prompts.

## License and attribution

Copyright (c) 2024 Seth Hobson. Licensed under the MIT License. See `LICENSE` and `ATTRIBUTION.md` for the exact upstream commit and the changes made for this standalone Kimi port.
