---
name: modx-fenom
description: >-
  Writes and edits MODX Revolution templates, chunks, and snippets using Fenom
  and pdoTools. Use when working with Fenom syntax, pdoTools parser, MODX chunks,
  snippets, TV/MIGX fields, @INLINE/@FILE templates, or Fenom .tpl files.
license: MIT
---

# MODX Revolution + Fenom (pdoTools)

## Compatibility and project conventions

- These patterns were developed for MODX Revolution 2.8.3-pl with Fenom and pdoTools. Check the installed versions and system settings before applying them to other versions.
- Follow the project’s existing snippet workflow. For snippets managed in the MODX manager, provide PHP code to paste into the manager; for file-backed snippets, follow the repository conventions.
- Prefer Fenom over classic `[[...]]` tags in new template/chunk code.

Sources distilled into this skill:
- [pdoTools parser](https://docs.modx.pro/components/pdotools/parser)
- [Fenom in MODX](https://web-revenue.ru/modx-revo/fenom)

## When to apply

Read this skill when the task involves:

- Fenom tags `{...}`, `{if}`, `{foreach}`, `{include}`, modifiers `|`
- pdoTools / pdoResources / pdoPage / microMODX (`$_modx`)
- Chunks (`@INLINE`, `@FILE`, `@TEMPLATE`), TV, MIGX JSON
- Converting MODX tags `[[*]]` / `[[+]]` / `[[~]]` / `[[$]]` / `[[!]]` to Fenom

## Core rules

1. **Fenom is single-pass** — placeholders exist only after the snippet that sets them has run. Order of calls matters; use `toPlaceholder` + `| placeholder` when needed.
2. **`{$_modx}`** is the safe microMODX API. Prefer it over enabling dangerous settings.
3. **Do not enable** `pdotools_fenom_php` or `pdotools_fenom_modx` unless the user explicitly requires raw PHP / `$modx` in templates.
4. **Curly braces in JS/CSS** break Fenom. Use `{ignore}...{/ignore}`, spaces around `{` `}`, or register scripts via `| jsToBottom : true`.
5. Placeholders with `.` or `-` are not valid Fenom vars — use `{$_pls['tv-name']}` or `{$_modx->getPlaceholder('key')}`.
6. Snippet name with `!` = uncached (same meaning as MODX `[[!snippet]]`).

## Quick syntax map

| MODX | Fenom |
| --- | --- |
| `[[+id]]` | `{$id}` |
| ``[[+id:default=`test`]]`` | `{$id ?: 'test'}` |
| `[[*pagetitle]]` | `{$_modx->resource.pagetitle}` or `{'pagetitle' \| resource}` |
| `[[*tv_name]]` | `{$_modx->resource.tv_name}` |
| `[[$chunk]]` | `{include 'chunk'}` or `{'chunk' \| chunk}` |
| `[[!snippet]]` | `{'!snippet' \| snippet}` or `{$_modx->runSnippet('!snippet')}` |
| `[[++setting]]` | `{$_modx->config.setting}` or `{'setting' \| option}` |
| `[[~15]]` | `{$_modx->makeUrl(15)}` or `{15 \| url}` |
| `[[%lex]]` | `{$_modx->lexicon('lex')}` |
| `[[+page.nav]]` | `{'page.nav' \| placeholder}` |

Do not confuse **chunk variables** from a snippet (`{$pagetitle}`) with **global placeholders** (`{'page.nav' | placeholder}`).

## Everyday patterns

```fenom
{* resource / config *}
{$_modx->resource.id}
{$_modx->resource.pagetitle}
{$_modx->makeUrl($_modx->resource.id, '', '', 'full')}
{$_modx->config.site_name}

{* snippet *}
{'!pdoPage' | snippet : [
  'parents' => $_modx->resource.id,
  'limit' => 7,
  'toPlaceholder' => 'result'
]}
{'result' | placeholder}
{'page.nav' | placeholder}

{* chunk *}
{include 'myChunk'}

{* condition *}
{set $id = $_modx->resource.id}
{if $id == 1}
  Home
{else}
  Inner
{/if}

{* MIGX TV on current resource *}
{set $rows = json_decode($_modx->resource.faq, true)}
{foreach $rows as $row}
  {$row.q}
{/foreach}
```

## Snippets

Snippets return a string. For a manager-managed snippet, provide the PHP code and the Fenom call site. For a worked example of converting a MIGX FAQ TV to JSON-LD, see [examples.md](references/examples.md#faq-json-ld-snippet).

## System settings (awareness only)

| Setting | Role |
| --- | --- |
| `pdotools_fenom_default` | Fenom in pdoTools chunks (on by default) |
| `pdotools_fenom_parser` | Fenom for full pages/templates |
| `pdotools_fenom_php` | PHP in templates — **dangerous** |
| `pdotools_fenom_modx` | `{$modx}` / `{$pdoTools}` — **dangerous** |
| `pdotools_fenom_options` | Fenom options JSON |
| `pdotools_fenom_cache` | Compiled template cache |
| `pdotools_elements_path` | Root for `@FILE` chunks |

## Agent workflow

1. Match existing project Fenom style (modifier form vs `$_modx->` methods).
2. For new UI in chunks/templates — write Fenom, not classic MODX tags.
3. For new business logic, follow the project’s snippet workflow and provide the Fenom call site.
4. If JS braces are present — wrap with `{ignore}` or use registration modifiers.
5. For deep syntax / modifiers / parser bindings — open the reference files below.

## References

- [fenom-syntax.md](references/fenom-syntax.md) — syntax, `$_modx`, `$_pls`, caching, auth, extends
- [fenom-modifiers.md](references/fenom-modifiers.md) — built-in, PCRE, custom modifiers
- [pdo-parser.md](references/pdo-parser.md) — `@INLINE` / `@FILE` / `@TEMPLATE`, getChunk, fastField
- [examples.md](references/examples.md) — cheatsheet and worked examples
