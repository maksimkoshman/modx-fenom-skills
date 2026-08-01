# Fenom modifiers (pdoTools)

Any MODX snippet-filter that accepts `$input` and optional `$options` works as a Fenom modifier. Chain with `|`. Unknown modifiers leave the value unchanged and log an error.

```fenom
{$createdon | date_format:"%Y-%m-%d %H:%M:%S" | dateago}
{$content | jevix}
```

## Built-in modifiers

### Dates

| Modifier | Notes |
| --- | --- |
| `date_format` | `strftime`; empty input → now. `{'2015-01-10 12:45' \| date_format : '%d.%m.%Y'}` |
| `date` | PHP `date`. `{'' \| date : 'Y'}` → current year |
| `fuzzydate` | Today/yesterday lexicon, else `strftime` |

### Strings

| Modifier | Synonyms | Notes |
| --- | --- | --- |
| `escape` | `e` | Modes: `html`, `url`, `js` |
| `unescape` | | Inverse of escape |
| `truncate` | `ellipsis` | Length, suffix, optional hard cut |
| `strip` | | Trim; `true` collapses inner spaces |
| `length` | `len`, `strlen` | String or array length |
| `replace` | | Search/replace string |
| `ereplace` | | Regex replace |
| `split` | | Split to array (default `,`) |
| `esplit` | | Split by regex |
| `join` | | Join array |
| `lower` | `low`, `lcase`, `lowercase`, `strtolower` | |
| `upper` | `up`, `ucase`, `uppercase`, `strtoupper` | |
| `ucwords` | | |
| `ucfirst` | | |
| `limit` | | Cut to N chars |
| `notags` | `striptags`, `stripTags`, `strip_tags` | Strip HTML |
| `stripmodxtags` | | Strip `[[...]]` |
| `esc` | `tag` | Escape HTML + MODX tags |
| `htmlent` | `htmlentities` | |
| `nl2br` | | |
| `reverse` | `strrev` | |
| `wordwrap` / `wordwrapcut` | | Insert `<br />` |
| `cdata` | | Wrap in CDATA |

### Checks / membership

```fenom
{if $key | in : 'У меня 10 яблок'}...{/if}
{$key | in : [1, 3, 42] ? 'yes' : 'no'}
{if $array | iterable}{foreach $array as $k => $v}...{/foreach}{/if}
{if $color | match : '*gr[ae]y'}...{/if}
{if $color | ematch : '/^(.*?)gr[ae]y$/i'}...{/if}
```

### Numbers / encode

| Modifier | Synonyms |
| --- | --- |
| `number` | `number_format` |
| `md5`, `sha1`, `crc32` | |
| `urlencode`, `urldecode`, `rawurldecode` | |
| `base64_encode`, `base64_decode` | |
| `json_encode` | `toJSON` |
| `json_decode` | `fromJSON` |
| `http_build_query` | |
| `print_r` | Pass `true` to return string |
| `var_dump` | `dump` |

### MODX-specific

```fenom
{6 | declension : 'яблоко|яблока|яблок'}
{3 | declension : 'яблоко|яблока|яблок' : true}

{1 | ismember : 'Administrator'}
{'' | isloggedin : 'web'}
{'' | isnotloggedin : 'web'}

{10 | url}
{10 | url : ['scheme' => 'full'] : ['param' => 'value']}

{'action_err_nfs' | lexicon : ['id' => 25] : 'en'}

{1 | user : 'fullname'}
{1 | resource : 'longtitle'}
{1 | resource : 'my_tv'}
{1 | resource | print}

{'Новое имя' | setOption : 'site_name'}
{'site_name' | option}

{'My text' | setPlaceholder : 'my_text'}
{'my_text' | placeholder}
```

### Client registration

Requires `<head>` / `<body>` in the page:

- `cssToHead`, `htmlToHead`, `htmlToBottom`
- `jsToHead`, `jsToBottom` — pass `true` to register inline code

```fenom
{'<script>alert();</script>' | jsToBottom : true}
```

### fastField via modifier

```fenom
{15 | resource : 'pagetitle'}
```

## PCRE modifiers

| Modifier | Role |
| --- | --- |
| `preg_quote` | Escape regex specials |
| `preg_match` | Match test (usable in `{if}`) |
| `preg_get` | First match |
| `preg_get_all` | All matches |
| `preg_grep` | Filter array by pattern |
| `preg_replace` | Replace |
| `preg_filter` | Replace; only matched values |
| `preg_split` | Split by regex |

```fenom
{if 'email@mail.ru'|preg_match : '/^.+@.+\\.\\w+$/'}email{/if}
{'http://site.name'|preg_replace : '~^https?://~': ''}
{'I love MODX' | preg_split : '/ /' | print_r : true}
```

Also available as Fenom aliases: `ereplace`, `ematch`, `esplit` (see strings above).

## Custom modifier (snippet-filter)

Create snippet in admin; signature `$input`, `$options`; return string:

```php
<?php
if (empty($options)) {
    $options = 10;
}
$rand = md5(rand());
return $input . ' ' . substr($rand, 0, $options);
```

```fenom
{'any text' | randomize : 5}
```

Also works as classic MODX filter: `[[!*pagetitle:randomize=`5`]]`.

## Custom Fenom modifier via plugin

Event `pdoToolsOnFenomInit` (pdoTools ≥ 2.6.0):

```php
<?php
/** @var modX $modx */
/** @var Fenom $fenom */
switch ($modx->event->name) {
    case 'pdoToolsOnFenomInit':
        $fenom->addModifier('ignore', function ($input) {
            return '{ignore}' . $input . '{/ignore}';
        });
        break;
}
```

```fenom
<div data-attr='{'{"0":{"items":1}}' | ignore}'>
```

## Collecting output into a variable

```fenom
{set $array = [1,2,3,4]}
{set $output}
  {foreach $array as $item}{$item}{/foreach}
{/set}
{$output}
```
