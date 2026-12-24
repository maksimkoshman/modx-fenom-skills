# MODX Fenom

[![skills.sh](https://skills.sh/b/maksimkoshman/modx-fenom-skills)](https://skills.sh/maksimkoshman/modx-fenom-skills/modx-fenom)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An Agent Skill for working with MODX Revolution, Fenom templates, and pdoTools. It helps coding agents write MODX templates, chunks, snippets, and TV/MIGX integrations using the project's existing conventions.

## Install

```sh
npx skills add maksimkoshman/modx-fenom-skills
```

Select your coding agent and installation scope. Compatible with agents supporting [Agent Skills](https://agentskills.io/), including Claude Code and Codex.

## Usage

Ask your agent to work on a MODX/Fenom task, for example:

- Convert this MODX chunk from classic tags to Fenom.
- Build a pdoResources template using MIGX and template variables.
- Diagnose why a Fenom placeholder is empty.
- Write a MODX snippet and its Fenom call site.

## What's included

- [SKILL.md](SKILL.md) — core rules and workflow.
- [Fenom syntax](references/fenom-syntax.md) — tag conversion, microMODX, caching, and inheritance.
- [Fenom modifiers](references/fenom-modifiers.md) — built-in and custom modifiers.
- [pdoTools parser](references/pdo-parser.md) — chunk bindings and fastField tags.
- [Examples](references/examples.md) — reusable snippets, templates, and MIGX patterns.

The examples were developed for MODX Revolution 2.8.3-pl with pdoTools and Fenom. Check your project's installed versions and system settings when applying them to other releases.

## Sources

- [pdoTools parser documentation](https://docs.modx.pro/components/pdotools/parser)
- [Fenom in MODX](https://web-revenue.ru/modx-revo/fenom)

## License

[MIT](LICENSE)
