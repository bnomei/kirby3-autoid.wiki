The `modified()` helper lets you retrieve the modified timestamp from the AutoID database without requiring the file to be checked on disk. It even works for Collections of Pages/Files that have Objects with and without an `autoid`.

```php
// string
$modified = modified($autoid); // null or int
// array of strings
$modified = modified([$autoid1, $autoid2, $autoid3]); // null or int
```

Kirby will retrieve the modified timestamp for all files in a collection in reading them from the disk, but the `modified()` helper is still a nice way to get the max value easily. 
```php
// collection object
$modified = modified(site()->pages()->index()); // null or int
```

> If available this helper is used in the [Lapse plugin](https://github.com/bnomei/kirby3-lapse) to make it blazing fast.