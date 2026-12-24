# pdoTools parser

pdoParser replaces (or supplements) MODX `modParser`. Controlled by system settings `parser_class` and `parser_class_path` (absent in stock MODX).

## When it runs

1. **Chunk render via pdoTools** — always, for any snippet using pdoTools (`getChunk` / `parseChunk`), regardless of system parser settings.
2. **Full page render** — only if pdoParser is set as the system parser.

pdoParser handles simple tags (`[[+id]]`, `[[~15]]`) faster than modParser. Conditions/filters still fall back to modParser when needed.

## Chunk methods

```php
getChunk(string $chunkName, array $properties, bool $fastMode = false)
parseChunk(string $name, array $properties, string $prefix = '[[+', string $suffix = ']]')
```

- `getChunk` — full processing; may call modParser if tags remain. `fastMode=true` strips leftover placeholders (use only when intentional).
- `parseChunk` — placeholder replace only; fastest path.

Loading goes through `_loadChunk`, which supports @BINDINGS below.

## Chunk name bindings

### Database chunk (default)

```
[[!pdoResources? &tpl=`MyChunk`]]
[[!pdoResources? &tpl=`MyChunk@MyPropertySet`]]
```

### `@INLINE` / `@CODE`

Body inline in the call. **Critical:** classic `[[+...]]` inside INLINE is parsed **before** the snippet runs, so values leak from earlier placeholders.

```
{* BAD — outer parser eats [[+id]] *}
&tpl=`@INLINE <p>[[+id]] - [[+pagetitle]]</p>`

{* GOOD — use {{+}} or Fenom {$id} *}
&tpl=`@INLINE <p>{{+id}} - {{+pagetitle:default=`title`}}</p>`
&tpl=`@INLINE <p>{$id} - {$pagetitle}</p>`
```

pdoTools converts `{{+...}}` → `[[+...]]` when loading. Snippet/filter calls inside INLINE with `[[...]]` will not work; use `{{+}}` or Fenom.

### `@FILE`

File under `pdotools_elements_path` (or `&elementsPath`). Only `.html` / `.tpl`.

```
[[!pdoResources?
  &tpl=`@FILE resources/mychunk.tpl`
  &elementsPath=`/core/elements`
]]
```

Loads `/core/elements/resources/mychunk.tpl` from site root.

### `@TEMPLATE`

Wrap output in a `modTemplate` (optionally with property set):

```
[[!pdoResources? &tpl=`@TEMPLATE Base Template`]]
[[!pdoResources? &tpl=`@TEMPLATE`]]  {* uses each row's template field *}
[[!pdoResources? &tpl=`@TEMPLATE Base Template@MyPropertySet`]]
```

## fastField tags (pdoParser)

Prefix `#` — resource id or superglobal name:

```
[[#15.pagetitle]]
[[#20.content]]
[[#15.date]]              {* TV *}
[[#21.price]]             {* miniShop2 field *}
[[#12.properties.somefield]]
[[#15.size.1]]

[[#POST.key]]
[[#GET.key]]
[[#SESSION.key]]
[[#COOKIE.key]]
[[#SERVER.key]]
[[#REQUEST.key]]
[[#FILES.key]]

[[#GET]]                  {* dump whole array *}
[[#[[++site_start]].pagetitle]]
```

Fenom equivalent: `{15 | resource : 'pagetitle'}`.

## Fenom + pdoTools relationship

- Fenom arrived in pdoTools 2.0+.
- Mixed Fenom + classic MODX tags in one chunk is allowed; pure Fenom skips modParser.
- See [fenom-syntax.md](fenom-syntax.md) for settings and syntax.
- See [SKILL.md](../SKILL.md) for the agent workflow.

## Disable

Set `parser_class` = `modParser`. Put pdoParser class name back to re-enable.
