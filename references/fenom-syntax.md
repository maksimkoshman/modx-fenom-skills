# Fenom syntax (MODX / pdoTools)

## Settings that control Fenom

- `pdotools_fenom_default` — Fenom for pdoTools chunks (default on)
- `pdotools_fenom_parser` — Fenom for full site pages/templates
- `pdotools_fenom_php` — PHP functions in templates (**dangerous**)
- `pdotools_fenom_modx` — inject `{$modx}` / `{$pdoTools}` (**dangerous**)
- `pdotools_fenom_options` — JSON options, e.g. `{"auto_escape":true}`
- `pdotools_fenom_cache` — cache compiled templates (off by default)

Default: Fenom only in pdoTools chunks — safe and fast.

## Tag conversion

| MODX | Fenom | Short form |
| --- | --- | --- |
| `[[+id]]` | `{$id}` | — |
| `[[*pagetitle]]` | `{$_modx->resource.pagetitle}` | `{'pagetitle' \| resource}` |
| `[[*tv_name]]` | `{$_modx->resource.tv_name}` | `{'tv.tv_name' \| resource}` |
| `[[$chunk]]` | `{$_modx->getChunk('chunk')}` | `{include 'chunk'}` / `{'chunk' \| chunk}` |
| `[[!snip]]` | `{$_modx->runSnippet('!snip')}` | `{'!snip' \| snippet}` |
| `[[++key]]` | `{$_modx->config.key}` | `{'key' \| option}` |
| `[[%lex]]` | `{$_modx->lexicon('lex')}` | `{'lex' \| lexicon}` |
| `[[~15]]` | `{$_modx->makeUrl(15)}` | `{15 \| url}` |
| `[[+pl]]` | `{$_modx->getPlaceholder('pl')}` | `{'pl' \| placeholder}` |

Defaults / conditions:

```fenom
{$id ?: 'test'}
{$id == '' ? 'test' : $pagetitle}
```

## `{$_modx}` objects

```fenom
{$_modx->config.site_name}
{$_modx->config['site_url']}

{$_modx->user.id}
{$_modx->user.fullname}

{$_modx->context.key}

{$_modx->resource.id}
{$_modx->resource.pagetitle}
{$_modx->makeUrl($_modx->resource.id)}

{$_modx->lexicon->load('ms2gallery:default')}
{$_modx->lexicon('ms2gallery_err_gallery_exists')}
```

### Auth / permissions

```fenom
{$_modx->isAuthenticated()}
{$_modx->hasSessionContext('web')}
{$_modx->hasPermission('load')}
```

### Chunks & snippets

```fenom
{$_modx->runSnippet('!pdoPage@PropertySet', [
  'parents' => 0,
  'element' => 'pdoResources',
])}

{$_modx->getChunk('MyChunk@PropertySet')}
{$_modx->parseChunk('MyChunk', ['pl1' => 'a', 'pl2' => 'b'])}
{$_modx->getChunk('@INLINE Site: {$_modx->config.site_name}')}
```

Prefix snippet name with `!` for uncached calls.

### Placeholders & client assets

```fenom
{$_modx->setPlaceholder('key', 'value')}
{$_modx->getPlaceholder('key')}

{$_modx->regClientCss('/assets/css/style.css')}
{$_modx->regClientScript('/assets/js/script.js')}

{$_modx->sendForward(10)}
{$_modx->sendRedirect('https://example.com')}
```

### getResources without a snippet

```fenom
{var $resources = $_modx->getResources(
  ['published' => 1, 'deleted' => 0],
  ['sortby' => 'id', 'sortdir' => 'ASC', 'limit' => 50]
)}
{foreach $resources as $resource}
  {$_modx->getChunk('@INLINE <p>{$id} {$pagetitle}</p>', $resource)}
{/foreach}
```

### Perf info

```fenom
{$_modx->getInfo()}
{$_modx->getInfo('totalTime')}
{if $_modx->hasSessionContext('mgr')}
  {$_modx->getInfo()}
{/if}
```

## `{$_pls}` — dotted / dashed names

```fenom
{$_pls['tag.subtag']}
{var $tv_name = $_pls['tv-name']}
{$tv_name}

{$_modx->getPlaceholder('tag.sub_tag')}
```

Invalid Fenom variable names fail compilation (see system log).

## Single-pass rendering

Fenom is **not** recursive like modParser. Run producers before consumers:

```fenom
{'!pdoPage' | snippet : [
  'element' => 'mSearch2',
  'toPlaceholder' => 'searchResults'
]}
{'!mSearchForm' | snippet}
{'searchResults' | placeholder}

{var $date = 'dateAgo' | snippet : ['input' => '2016-09-10 12:55:35']}
{$date}
```

## Manual cache via cacheManager

```fenom
{if !$snippet = $_modx->cacheManager->get('cache_key')}
  {set $snippet = $_modx->runSnippet('!pdoResources', [
    'parents' => 0,
    'tpl' => '@INLINE {$id} - {$pagetitle}',
  ])}
  {set $null = $_modx->cacheManager->set('cache_key', $snippet, 1800)}
{/if}
{$snippet}
```

Assign `set` result to `$null` so `true` is not printed. Cache files: `/core/cache/default/`.

## System accessors (`$.`)

- `$.get`, `$.post`, `$.cookie`, `$.session`, `$.server`, `$.request`, `$.files`, `$.env`, `$.globals`
- `$.tpl.name`, `$.version`, `$.const.PHP_EOL`

Prefer `{$_modx}` for MODX data; use `$.` sparingly.

## Operators (common)

- Arithmetic: `+ - * / %`
- Logic: `|| && ! and or`
- Compare: `> >= < <= == != !==`
- Concat: `$a ~ $b`
- Ternary: `$a ? $b : $c`, `$a ?: $c`
- Existence: `$var?`, `$var!`
- Membership: `in`, `not in`

## Template inheritance

```fenom
{* layout.tpl *}
<!DOCTYPE html>
<html>
<head>{block 'head'}{/block}</head>
<body>
  {include 'header'}
  {block 'content'}{/block}
  {include 'footer'}
</body>
</html>

{* page *}
{extends 'file:layout'}
{block 'head'}
  <title>{$_modx->resource.pagetitle}</title>
{/block}
{block 'content'}
  {$_modx->resource.content}
{/block}
```

`file:` loads from `pdotools_elements_path`. `include` resolves chunks by name (DB or file).

## JS / curly brace conflicts

Symptoms: white screen, 500, log like `Unexpected token 'm' ... near '{(m'`.

Fixes:

1. Spaces: `function(){ //code }` → keep space after `{`
2. Ignore block:

```fenom
{ignore}
  function(){ /* code */ }
{/ignore}
```

3. Register script:

```fenom
{'<script>...</script>' | jsToBottom : true}
```

4. Prefer cached `[[*content]]` for heavy JS blobs if `{ignore}` fails with file elements.

Inside `{ignore}`, Fenom does not run.

## Disable pdoParser

Set `parser_class` to `modParser`. Restore pdoParser class name to re-enable.
