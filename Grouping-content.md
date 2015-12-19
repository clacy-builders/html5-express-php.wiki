https://developers.whatwg.org/grouping-content.html
## Paragraphs
```php
$article->h1($title)->setClass('title');
$paragraphs = explode("\n\n", $body);
$article->p($paragraphs)->setClass('first');

```

The generated markup:

```html
<article>
    <h1 class="title">Mountains</h1>
    <p class="first">Far far away, behind the word mountains, far from the
    countries Vokalia and Consonantia, there live the blind texts.</p>
    <p>Separated they live in Bookmarksgrove right at the coast of the
    Semantics, a large language ocean.</p>
</article>
```


## Quotations
```php
$article->blockquote('', 'http://quotes.example.org/s/sonnet130.html')
        ->p(str_replace("\n", Html5::c_()->br() . "\n", $sonnet));
```

The generated markup:

```html
<article>
    <blockquote cite="http://quotes.example.org/s/sonnet130.html">
        <p>My mistress' eyes are nothing like the sun,<br>
        Coral is far more red, than her lips red,<br>
        …</p>
    </blockquote>
</article>
```


## Ordered lists
The `ol()` method has the three parameters `$type`, `$start` and `$reversed` in this order.
```php

$items = ['Lorem ipsum dolor sit amet, consectetuer adipiscing elit.',
        'Etiam ultricies nisi vel augue.',
        'Maecenas tempus, tellus eget condimentum rhoncus, sem quam semper
        libero, sit amet adipiscing sem neque sed ipsum.',
        'Aliquam lorem ante, dapibus in, viverra quis, feugiat a, tellus.'];
$values = [null, 8, null, null];

$ol = $article->ol(Html5::TYPE_UPPER_ROMAN, 11, true);
foreach ($items as $i => $item) {
        $ol->li($item, $values[$i]);
}
```

The generated markup:

```html
<article>
    <ol type="I" start="11" reversed>
        <li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li>
        <li value="8">Etiam ultricies nisi vel augue.</li>
        <li>Maecenas tempus, tellus eget condimentum rhoncus, sem quam semper
        libero, sit amet adipiscing sem neque sed ipsum.</li>
        <li>Aliquam lorem ante, dapibus in, viverra quis, feugiat a, tellus.</li>
    </ol>
</article>
```

### Constants for the type attribute
 * `TYPE_DECIMAL`
 * `TYPE_LOWER_ALPHA`
 * `TYPE_UPPER_ALPHA`
 * `TYPE_LOWER_ROMAN`
 * `TYPE_UPPER_ROMAN`

## Unordered lists
```php
$article->ul()->li(['PHP', 'Python', 'Ruby']);
```

The generated markup:

```html
<article>
    <ul>
        <li>PHP</li>
        <li>Python</li>
        <li>Ruby</li>
    </ul>
</article>
```


## Description lists
```php
$dl = $article->dl();
$dl->dt('Authors');
$dl->dd(['John', 'Luke']);
$dl->dt('Editor');
$dl->dd('Frank');
```

The generated markup:

```html
<article>
    <dl>
        <dt>Authors</dt>
        <dd>John</dd>
        <dd>Luke</dd>
        <dt>Editor</dt>
        <dd>Frank</dd>
    </dl>
</article>
```


## Figures
```php
$fig = $article->figure();
$fig->img('obama-reid.jpeg',
        'Obama and Reid sit together smiling in the Oval Office.');
$fig->figcaption('Barrak Obama and Harry Reid. White House press photograph.');
```

The generated markup:

```html
<article>
    <figure>
        <img src="obama-reid.jpeg" alt="Obama and Reid sit together smiling in the Oval Office.">
        <figcaption>Barrak Obama and Harry Reid. White House press photograph.</figcaption>
    </figure>
</article>
```


## More Html5 methods
The following methods don't appear in the examples above:

`hr()`, `pre()`, `main()` and `div()`.