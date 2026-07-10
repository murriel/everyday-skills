# Agents and Skills

This document describes how AI agents can discover, load, and utilize the skills defined in this repository.

## Skill Definition
A "Skill" is a self-contained unit of capability, typically structured as:
- `SKILL.md`: Human-and-machine-readable instructions.
- `scripts/`: Executable helper scripts.
- `resources/`: Static data, templates, or assets.

## Integration Patterns
1. **System Prompt Injection**: Injecting the contents of `SKILL.md` into the agent's system instructions.
2. **Tool Access**: Providing the scripts in `scripts/` as tools the agent can execute.
