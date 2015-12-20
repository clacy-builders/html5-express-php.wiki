# Text-level semantics
https://developers.whatwg.org/text-level-semantics.html

Some of the following examples, require a class `H5` derived from `Html5`.

## Quotations and titles of works: The `q` and `cite` elements
```php
$examples->p('The W3C page ' . H5::c_()->cite('About W3C') .
        ' says the W3C\'s mission is
        ' . H5::c_()->q('To lead the World Wide Web to its full
        potential by developing protocols and guidelines that ensure
        long-term growth for the Web', 'http://www.w3.org/Consortium/') .
        '. I disagree with this mission.');
```

The generated markup:

```html
<p>The W3C page <cite>About W3C</cite> says the W3C's mission is
<q cite="http://www.w3.org/Consortium/">To lead the World Wide Web to its full
potential by developing protocols and guidelines that ensure
long-term growth for the Web</q>. I disagree with this mission.</p>
```


## Abbreviations
```php
print "Organic food in Ireland is certified by the\n" . H5::c_()
        ->abbr('IOFGA', 'Irish Organic Farmers and Growers Association') . ".";
```

The generated markup:

```html
Organic food in Ireland is certified by the
<abbr title="Irish Organic Farmers and Growers Association">IOFGA</abbr>.
```


## Ruby annotations: The `ruby`, `rt` and `rp` elements
```php
$examples->ruby('編集者')->setLang('ja')->l_()->rt('editor')->setLang('en');
```

The generated markup:

```html
<ruby lang="ja">編集者<rt lang="en">editor</rt></ruby>
```


Another example:
```php
$ruby = $examples->ruby();
$ruby->t_('♥')->rp(': ');
$ruby->rt('Heart'); $ruby->rp(', ');
$ruby->rt('Cœur')->setLang('fr'); $ruby->rp('.');

$ruby->t_('☘')->rp(': ');
$ruby->rt('Shamrock'); $ruby->rp(', ');
$ruby->rt('Trèfle')->setLang('fr'); $ruby->rp('.');

$ruby->t_('✶')->rp(': ');
$ruby->rt('Star'); $ruby->rp(', ');
$ruby->rt('Étoile')->setLang('fr'); $ruby->rp('.');
```

The generated markup:

```html
<ruby>
    ♥
    <rp>: </rp>
    <rt>Heart</rt>
    <rp>, </rp>
    <rt lang="fr">Cœur</rt>
    <rp>.</rp>
    ☘
    <rp>: </rp>
    <rt>Shamrock</rt>
    <rp>, </rp>
    <rt lang="fr">Trèfle</rt>
    <rp>.</rp>
    ✶
    <rp>: </rp>
    <rt>Star</rt>
    <rp>, </rp>
    <rt lang="fr">Étoile</rt>
    <rp>.</rp>
</ruby>
```


## The `data` element
```php
$dbRows = [
        [1830, 8, 'Eight', 93, '19+74 hexes (93 total)'],
        [1856, 11, 'Eleven', 99, '12+87 hexes (99 total)'],
        [1870, 10, 'Ten', 149, '4+145 hexes (149 total)']
];
$table = $examples->table()->setSortable();
$table->thead()->trow(['Game', 'Corporations', 'Map Size'], null, true);
$tbody = $table->tbody();
foreach ($dbRows as $i => $row) {
    $tr = $tbody->tr();
    $tr->td($row[0]);
    $tr->td()->inLine()->data($row[2], $row[1]);
    $tr->td()->inLine()->data($row[4], $row[3]);
}
```

The generated markup:

```html
<table sortable>
    <thead>
        <tr>
            <th>Game</th>
            <th>Corporations</th>
            <th>Map Size</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1830</td>
            <td><data value="8">Eight</data></td>
            <td><data value="93">19+74 hexes (93 total)</data></td>
        </tr>
        <tr>
            <td>1856</td>
            <td><data value="11">Eleven</data></td>
            <td><data value="99">12+87 hexes (99 total)</data></td>
        </tr>
        <tr>
            <td>1870</td>
            <td><data value="10">Ten</data></td>
            <td><data value="149">4+145 hexes (149 total)</data></td>
        </tr>
    </tbody>
</table>
```


## The `time` element
```php
$examples->p('Our first date was ')->time('a Saturday', '2006-09-23')->plt_('.');
```

The generated markup:

```html
<p>Our first date was <time datetime="2006-09-23">a Saturday</time>.</p>
```


## The `code` element
```php
$examples->p('The ')
        ->code('code')->plt_(' element represents a fragment of computer code.');
```

The generated markup:

```html
<p>The <code>code</code> element represents a fragment of computer code.</p>
```

### Codeblocks
```php
$examples->codeblock('var i:integer;
begin
    i := 1;
end.')->setClass('language-pascal');
```

The generated markup:

```html
<pre><code class="language-pascal">var i:integer;
begin
    i := 1;
end.</code></pre>
```


## Variables: The `v()` method appends `var` elements
```php
print str_replace('%n', H5::c_()->v('n'),
        'If there are %n fruit in the bowl, at least %n÷2 will be ripe.');
```

The generated markup:

```html
If there are <var>n</var> fruit in the bowl, at least <var>n</var>÷2 will be ripe.
```


## The `mark` element
```php
$text = 'I also have some kitten\'s who are visiting me
        these days. They\'re really cute. I think they like my garden!
        Maybe I should adopt a kitten.';
$examples->p(str_replace('kitten', H5::c_()->mark('kitten'), $text));
```

The generated markup:

```html
<p>I also have some <mark>kitten</mark>'s who are visiting me
these days. They're really cute. I think they like my garden!
Maybe I should adopt a <mark>kitten</mark>.</p>
```


## Text directionality: The `bdi` and `bdo` elements
### The `bdi` element
```php
$stats = array(
        ['user' => 'jcranmer', 'posts' => 12],
        ['user' => 'hober', 'posts' => 5],
        ['user' => 'إيان', 'posts' => 3]
);
$ul = $examples->ul();
foreach ($stats as $stats) {
    $ul->li('User ')->bdi($stats['user'])->plt_(': ' . $stats['posts'] . ' posts.');
}
```

The generated markup:

```html
<ul>
    <li>User <bdi>jcranmer</bdi>: 12 posts.</li>
    <li>User <bdi>hober</bdi>: 5 posts.</li>
    <li>User <bdi>إيان</bdi>: 3 posts.</li>
</ul>
```


### The `bdo` element
```php
print "The proposal is to write English, but in reverse order.\n";
print '"Juice" would become "' . H5::c_()->bdo('Juice', H5::DIR_RTL) . '"';
```

The generated markup:

```html
The proposal is to write English, but in reverse order.
"Juice" would become "<bdo dir="rtl">Juice</bdo>"
```

### Constants for the `dir` attribute:
 * `DIR_LTR`
 * `DIR_RTL`
 * `DIR_AUTO`

## More `Html5` methods
The following methods don't appear in the examples above:

`em()`, `strong()`, `small()`, `s()`, `dfn()`, `samp()`, `kbd()`, `sub()`, `sup()`, `i()`, `b()`,
`u()`, `span()`, `br()`, `wbr()`.