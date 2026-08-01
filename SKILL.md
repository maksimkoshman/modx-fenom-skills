---
name: modx-fenom
description: >-
  Writes and edits MODX Revolution templates, chunks, and snippets using Fenom
  and pdoTools. Use when working with Fenom syntax, pdoTools parser, MODX chunks,
  snippets, TV/MIGX fields, @INLINE/@FILE templates, or this project's Fenom .tpl files.
---

# MODX Revolution + Fenom (pdoTools)

## Project context

- Stack: **MODX Revolution 2.8.3-pl**, templating via **Fenom** (pdoTools).
- Local copy of the site lives in this workspace.
- **Snippets** are created in the MODX admin and invoked from templates/chunks — do not invent on-disk snippet PHP unless the user asks. Provide snippet code for the user to paste into the manager when needed.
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
| `[[+id:default=`test`]]` | `{$id ?: 'test'}` |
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

## Snippets (admin)

Snippets return a string. Typical pattern for MIGX → JSON-LD (from project):

```php
<?php
$migx = $modx->resource->getTVValue('faq');
$arr = json_decode($migx, true);
$qaJson = '';
foreach ($arr as $v) {
    $question = str_replace('"', '', $v['q']);
    $answer = str_replace('"', '', $v['a']);
    $qaJson .= '{
    "@type": "Question",
    "name": "'.$question.'",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "'.$answer.'"
    }},';
}
$qaJson = mb_substr($qaJson, 0, -1);
return $qaJson;
```

Call from Fenom: `{'!faqJson' | snippet}` or `{$_modx->runSnippet('!faqJson')}`.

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
3. For new business logic — give PHP snippet code for the manager + Fenom call site.
4. If JS braces are present — wrap with `{ignore}` or use registration modifiers.
5. For deep syntax / modifiers / parser bindings — open the reference files below.

## References

- [fenom-syntax.md](fenom-syntax.md) — syntax, `$_modx`, `$_pls`, caching, auth, extends
- [fenom-modifiers.md](fenom-modifiers.md) — built-in, PCRE, custom modifiers
- [pdo-parser.md](pdo-parser.md) — `@INLINE` / `@FILE` / `@TEMPLATE`, getChunk, fastField
- [examples.md](examples.md) — cheatsheet + project patterns
