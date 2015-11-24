# Checkboxes

```php
$label = $fieldset->label();
$label->checkbox('languages[]', 'php')->setDisabled(['java', 'php']);
$label->span('PHP');
```

The generated markup:

```html
<label>
    <input type="checkbox" name="languages[]" value="php" disabled>
    <span>PHP</span>
</label>
```


## Several checkboxes at once.

```php
$fieldset->checkboxes('languages',
        ['cpp', 'java', 'php', 'python'],
        ['C++', 'Java', 'PHP', 'Python'],
        ['php', 'cpp']);
```

The generated markup:

```html
<label>
    <input type="checkbox" name="languages[]" value="cpp" checked>
    <span>C++</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="java">
    <span>Java</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="php" checked>
    <span>PHP</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="python">
    <span>Python</span>
</label>
```


```php
$languages = [
        'cpp' => 'C++',
        'java' => 'Java',
        'php' => 'PHP',
        'python' => 'Python'
];
$fieldset->checkboxes('languages', null, $languages);
```

The generated markup:

```html
<label>
    <input type="checkbox" name="languages[]" value="cpp">
    <span>C++</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="java">
    <span>Java</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="php">
    <span>PHP</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="python">
    <span>Python</span>
</label>
```


```php
$dbRows = [
        ['id' => 1, 'val' => 'cpp', 'label' => 'C++'],
        ['id' => 2, 'val' => 'java', 'label' => 'Java'],
        ['id' => 3, 'val' => 'php', 'label' => 'PHP'],
        ['id' => 4, 'val' => 'python', 'label' => 'Python']];
$fieldset->checkboxes('languages', $dbRows, ['val', 'label'], []);
```

The generated markup:

```html
<label>
    <input type="checkbox" name="languages[]" value="cpp">
    <span>C++</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="java">
    <span>Java</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="php">
    <span>PHP</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="python">
    <span>Python</span>
</label>
```


Furthermore you can
 * mark first checkbox as required
 * mark first checkbox as autofocus
 * disable checkboxes

```php
$fieldset->checkboxes('languages',
        null, $languages, // values, labels
        [], true,         // checked, required
        ['php'], true);   // disabled, autofocus
```

The generated markup:

```html
<label>
    <input type="checkbox" name="languages[]" value="cpp" autofocus required>
    <span>C++</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="java">
    <span>Java</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="php" disabled>
    <span>PHP</span>
</label>
<label>
    <input type="checkbox" name="languages[]" value="python">
    <span>Python</span>
</label>
```


## Checkboxes and the `required` attribute

There aren't many use cases for checkboxes with the `required` attribute.
A common one is to require users to read and agree to the terms of service.

```php
$label = 'I agree to the ' . H5::a('terms of service', '/docs/terms-of-service/');
$form->checkboxes('agree', [null], [$label], [], true);
```

The generated markup:

```html
<label>
    <input type="checkbox" name="agree" required>
    <span>I agree to the <a href="/docs/terms-of-service/">terms of service</a></span>
</label>
```
