**Force Re-Index**

Calling the following line anywhere within your code (Controller, Template, Snippet,...) will force the `site()->index()` to be crawled again. It will not remove any entries from the AutoID-Index (a SQLite file in the plugins cache folder) just add new entries.

```php
\Bnomei\AutoID::index(true);
```

You could also use the [Janitor Plugin](https://github.com/bnomei/kirby3-janitor) job called `reindexAutoID` and trigger the re-index from a button in the panel.