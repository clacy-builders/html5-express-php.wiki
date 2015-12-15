Description of the a element:

https://developers.whatwg.org/text-level-semantics.html

A basic example for creating links with the `a()` method:

```php
$section->a('example', 'https://example.com');
```

The generated markup:

```html
<a href="https://example.com">example</a>
```


## Query strings

`addQuery()` inserts a query string, by default into the `href` attribute.

```php
$section->a('Popular PHP repositories on GitHub', 'https://github.com/search')
        ->addQuery([
                'q' => 'php', 'type' => 'Repositories',
                'l' => 'PHP', 's' => 'stars', 'o' => 'desc'
        ]);
```

The generated markup:

```html
<a href="https://github.com/search?q=php&type=Repositories&l=PHP&s=stars&o=desc">Popular PHP repositories on GitHub</a>
```

<a href="https://github.com/search?q=php&amp;type=Repositories&amp;l=PHP&amp;s=stars&amp;o=desc">Popular PHP repositories on GitHub</a>

`addQuery()` is not limited to elements having a `href` attribute, you can specify a different
attribute name.

## More attributes

```php
$section
        ->a('Paul Mustermann', '/docs/paul_mustermann.pdf',
                Html5::TARGET_BLANK,                         // target
                [Html5::REL_NOFOLLOW, Html5::REL_AUTHOR],    // rel
                'application/pdf', 'de',                     // type, hreflang
                '/stats.php', 'Paul Mustermann.pdf')         // ping, download)
        ->addQuery(['id' => 125], 'ping')
        ->setPing('example.com/i3/ping');
```

The generated markup:

```html
<a href="/docs/paul_mustermann.pdf" rel="nofollow author" type="application/pdf" hreflang="de" download="Paul Mustermann.pdf" target="_blank" ping="/stats.php?id=125 example.com/i3/ping">Paul Mustermann</a>
```


### Constants for the `target` attribute

 * `TARGET_BLANK`
 * `TARGET_SELF`
 * `TARGET_PARENT`
 * `TARGET_TOP`

### Constants for the `rel` attribute

 * `REL_ALTERNATE`
 * `REL_AUTHOR`
 * `REL_BOOKMARK`
 * `REL_EXTERNAL`
 * `REL_HELP`
 * `REL_LICENSE`
 * `REL_NEXT`
 * `REL_NOFOLLOW`
 * `REL_NOREFERRER`
 * `REL_NOOPENER`
 * `REL_PREFETCH`
 * `REL_PREV`
 * `REL_SEARCH`
 * `REL_SIDEBAR`
 * `REL_TAG`

This link types are described at:

https://developers.whatwg.org/links.html#linkTypes

## Links inside continous text

```php
$section->p('Follow this ' .
        Html5::c_()->a('link', 'https://example.com') . '!');
```

The generated markup:

```html
<p>Follow this <a href="https://example.com">link</a>!</p>
```

