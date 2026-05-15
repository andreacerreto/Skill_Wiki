---
name: llm-neutral-skill-ingestion
description: Normalize imported Agent Skills into model-neutral instructions that can be used by multiple LLM agents without depending on one vendor, runtime, plugin, or tool vocabulary.
---

# LLM Neutral Skill Ingestion

Use this during every Skill Wiki ingestion before creating or updating the curated `skills/<slug>.md` note.

## Goal

Transform a raw skill into a portable, model-neutral capability description that can be understood by Claude, Codex, Kimi, DeepSeek, ChatGPT, and other LLM agents.

## Required Normalization

1. Preserve the original raw file unchanged in `raw-skills/<slug>/<slug>.md`.
2. Extract the underlying capability, not the brand-specific invocation style.
3. Replace model-specific or product-specific assumptions with neutral wording.
4. Separate required capabilities from example tools.
5. Record when a tool, plugin, connector, MCP server, CLI, account, credential, or hosted service is only an implementation option.
6. Preserve hard safety constraints, permission requirements, destructive-operation warnings, data-handling rules, and verification expectations.
7. Convert vendor-specific trigger wording into general trigger wording.
8. Avoid instructions that require one model family, prompt syntax, marketplace, app connector, or hidden runtime unless the raw skill explicitly requires it.

## Neutralization Rules

- Say "use an available browser automation tool" instead of requiring a named browser plugin, unless that plugin is the skill itself.
- Say "use the repository's available shell/runtime" instead of assuming a specific agent shell.
- Say "request user approval before external side effects" instead of assuming one approval UI.
- Say "credential or connection required" instead of asking the user to paste secrets.
- Keep product names when they are the target service, for example Sentry, GitHub, Figma, or Virustotal.
- Keep exact commands only when they are part of the skill's real operation; otherwise describe them as examples.
- Mark missing inputs as `not specified` instead of inventing compatibility, tools, risks, or prerequisites.

## Output For The Curated Skill

The curated note must make clear:

- what the skill does;
- when to use it;
- when not to use it;
- model-neutral inputs and outputs;
- required tools or services, if actually required;
- optional tools or examples, if not required;
- risks and side effects;
- source raw file.

## Quality Gate

Before finishing ingestion, check:

- A non-Codex model can understand the skill without Codex-only terminology.
- A non-Claude model can understand the skill without Claude-only terminology.
- Tool names are treated as capabilities unless the specific tool is required.
- The raw file remains available for provenance.
- The curated note does not claim capabilities absent from the raw file.
