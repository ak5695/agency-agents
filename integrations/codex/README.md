# Codex Integration

The Agency can be exported as Codex-compatible skills.

## Generate files

```bash
./scripts/convert.sh --tool codex
```

This produces files like:

```text
integrations/codex/<agent-slug>/SKILL.md
```

## Layout

Each agent is exported into its own Codex skill directory:

```text
integrations/codex/frontend-developer/SKILL.md
integrations/codex/reality-checker/SKILL.md
integrations/codex/growth-hacker/SKILL.md
```

## Manual Installation

Codex setup can vary by environment, so this first integration only ships the
generated skill artifacts.

Copy the desired directories from `integrations/codex/` into your Codex skills
location manually.

## Notes

- This integration is additive and does not modify the source agent files.
- The original Markdown agent definitions remain the single source of truth.
- A later follow-up can add automated install support once the preferred Codex
  install target is agreed.
