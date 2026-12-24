# Fenom / MODX cheatsheet

## Snippets

```fenom
{'!pdoPage' | snippet : [
  'parents' => $_modx->resource.id,
  'limit' => 7,
  'toPlaceholder' => 'result'
]}
{'result' | placeholder}
{'page.total' | placeholder}
{'page.nav' | placeholder}

{$_modx->runSnippet('!pdoPage', [
  'parents' => $_modx->resource.id,
  'limit' => 7,
  'toPlaceholder' => 'result'
])}

{'!pdoPage' | snippet}
{$_modx->runSnippet('!pdoPage')}
```

## Conditions

```fenom
{set $id = $_modx->resource.id}
{if $id == 1}
  <p>Home</p>
{else}
  <p>Inner</p>
{/if}

{$id == 1 ? '<p>Home</p>' : '<p>Inner</p>'}
```

## Chunks

```fenom
{include 'myChunk'}

{if $_modx->resource.id == 1}
  {include 'chunk-home'}
{else}
  {include 'chunk-inner'}
{/if}

{if $_modx->resource.template in [1, 2, 5]}
  {include 'tpl-special'}
{/if}
```

## TV / MIGX

```fenom
{* TV on another resource *}
{7 | resource : 'tv_name'}

{* MIGX on current resource *}
{set $rows = json_decode($_modx->resource.tv_images, true)}
{foreach $rows as $row}
  {$row.image}
{/foreach}

{* MIGX on arbitrary resource — via snippet or resource modifier + decode *}
{set $rows = json_decode({10 | resource : 'faq'}, true)}
{foreach $rows as $row}
  <h3>{$row.q}</h3>
  <div>{$row.a}</div>
{/foreach}
```

## Images / phpThumbOn

```fenom
{$_pls['tv.img'] | phpthumbon : "w=300&h=200&zc=1"}
{$img | phpthumbon : "w=300&h=200&zc=1"}

{var $image = 'phpThumbOn' | snippet : [
  'input' => $_pls['tv.image'],
  'options' => 'w=250&h=160&zc=1'
]}
```

## Meta / SEO helpers

```fenom
{'' | date : 'Y'}

{$_modx->makeUrl($_modx->resource.id, '', '', 'full')}

{if $_modx->resource.searchable}
  {* index *}
{else}
  {* noindex *}
{/if}

{$_modx->resource.longtitle ?: $_modx->resource.pagetitle} | {$_modx->config.site_name}

{* avoid self-link on homepage logo *}
{if $_modx->resource.id != $_modx->config.site_start}
  <a href="{$_modx->config.site_url}">Logo</a>
{else}
  <span>Logo</span>
{/if}
```

## Dates & phones

```fenom
{$publishedon | date_format:"%d.%m.%Y"}
{$phone | replace : ' ' : '' | replace : '-' : ''}
```

## Auth

```fenom
{if $_modx->isAuthenticated()}
  Hello, {$_modx->user.fullname}!
{else}
  Please log in.
{/if}
```

## FAQ JSON-LD snippet

Create snippet `faqJson` in admin (TV `faq` is MIGX with fields `q` / `a`):

```php
<?php
$migx = $modx->resource->getTVValue('faq');
$rows = json_decode($migx, true);
$questions = [];
foreach (is_array($rows) ? $rows : [] as $row) {
    if (!is_array($row) || !isset($row['q'], $row['a'])) {
        continue;
    }
    $questions[] = [
        '@type' => 'Question',
        'name' => (string) $row['q'],
        'acceptedAnswer' => [
            '@type' => 'Answer',
            'text' => (string) $row['a'],
        ],
    ];
}
return json_encode([
    '@context' => 'https://schema.org',
    '@type' => 'FAQPage',
    'mainEntity' => $questions,
], JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT | JSON_INVALID_UTF8_SUBSTITUTE);
```

Template call:

```fenom
<script type="application/ld+json">
{'!faqJson' | snippet}
</script>
```

Or render FAQ list in Fenom without a snippet:

```fenom
{set $faq = json_decode($_modx->resource.faq, true)}
{foreach $faq as $item}
  <details>
    <summary>{$item.q}</summary>
    <div>{$item.a}</div>
  </details>
{/foreach}
```

## pdoResources + Fenom tpl

```
[[!pdoResources?
  &parents=`0`
  &tpl=`@INLINE <p>{$id} - {$pagetitle}</p>`
]]
```

Or `@FILE` under `pdotools_elements_path` for VCS-friendly chunks.
