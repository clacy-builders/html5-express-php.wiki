https://developers.whatwg.org/edits.html

## Inserts and Deletions
```php
$date = '2015-12-08T11:22+02:00';
$url = '/edits/r7';
$text = 'Lorem ipsum dolor sit amet, consectetur adipisici elit, sed
        eiusmod tempor incidunt ut labore et dolore magna aliqua. Ut
        enim ad minim veniam, quis nostrud exercitation ullamco laboris
        nisi ut aliquid ex ea commodi consequat. Quis aute iure
        reprehenderit in voluptate velit esse cillum dolore eu fugiat
        nulla pariatur. Excepteur sint obcaecat cupiditat non proident,
        sunt in culpa qui officia deserunt mollit anim id est laborum.';
$deletions = array(
        ['labor et dolor', 89],
        ['volutate', 342]
);
$inserts = array(
        ['labore et dolore magna aliqua', 165],
        ['voluptate', 474]
);
foreach ($deletions as $deletion) {
        $text = substr_replace($text, Html5::c_()->del($deletion[0], $date, $url),
                $deletion[1], 0);
}
foreach ($inserts as $insert) {
        $text = substr_replace($text, '',
                $insert[1], strlen($insert[0]));
        $text = substr_replace($text, Html5::c_()->ins($insert[0], $date, $url),
                $insert[1], 0);
}
$article->p($text);
```

The generated markup:

```html
<article>
    <p>Lorem ipsum dolor sit amet, consectetur adipisici elit, sed
    eiusmod tempor incidunt ut <del cite="/edits/r7" datetime="2015-12-08T11:22+02:00">labor et dolor</del><ins cite="/edits/r7" datetime="2015-12-08T11:22+02:00">labore et dolore magna aliqua</ins>. Ut
    enim ad minim veniam, quis nostrud exercitation ullamco laboris
    nisi ut aliquid ex ea commodi consequat. Quis aute iure
    reprehenderit in <del cite="/edits/r7" datetime="2015-12-08T11:22+02:00">volutate</del><ins cite="/edits/r7" datetime="2015-12-08T11:22+02:00">voluptate</ins> velit esse cillum dolore eu fugiat
    nulla pariatur. Excepteur sint obcaecat cupiditat non proident,
    sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
</article>
```