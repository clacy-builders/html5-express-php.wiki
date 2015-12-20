# Embedded content
## Image maps
https://developers.whatwg.org/the-map-element.html
```php
$map = $examples->p('Please select a shape:')
        ->img('shapes.png', 'Four shapes are available: a red hollow box, a green ' .
                'circle, a blue triangle, and a yellow four-pointed star.')
        ->setUseMap('shapes')
        ->getParent()->map('shapes');
$map->comment('the hole in the red box:');
$map->rect([50, 50, 100, 100]);
$map->rect([25, 25, 125, 125], 'red.html', 'Red box');
$map->circle([200, 75, 50], 'green.html', 'Green circle');
$map->poly([325, 25, 262, 125, 388, 125], 'blue.html', 'Blue triangle');
$map->poly('450,25,435,60,400,75,435,90,450,125,465,90,500,75,465,60',
        'yellow.html', 'Yellow star');
```

The generated markup:

```html
<p>
    Please select a shape:
    <img src="shapes.png" alt="Four shapes are available: a red hollow box, a green circle, a blue triangle, and a yellow four-pointed star." usemap="#shapes">
    <map name="shapes">
        <!-- the hole in the red box: -->
        <area shape="rect" coords="50,50,100,100">
        <area shape="rect" coords="25,25,125,125" href="red.html" alt="Red box">
        <area shape="circle" coords="200,75,50" href="green.html" alt="Green circle">
        <area shape="poly" coords="325,25,262,125,388,125" href="blue.html" alt="Blue triangle">
        <area shape="poly" coords="450,25,435,60,400,75,435,90,450,125,465,90,500,75,465,60" href="yellow.html" alt="Yellow star">
    </map>
</p>
```


### The `area` element
The `Html5` methods for the area element `rect()`, `circle()` and `poly()` have 9 arguments:
```php
$examples->circle(
        [200, 75, 50], '/docs/paul_mustermann.pdf',     // coords, href
        'Paul Mustermann', Html5::TARGET_BLANK,         // alt, target
        'application/pdf', 'Paul Mustermann.pdf',       // type , download
        [Html5::REL_NOFOLLOW, Html5::REL_AUTHOR], 'de', // rel, hreflang
        '/stats.php')->addQuery(['id' => 125], 'ping'); // ping
```

The generated markup:

```html
<area shape="circle" coords="200,75,50" href="/docs/paul_mustermann.pdf" alt="Paul Mustermann" target="_blank" type="application/pdf" download="Paul Mustermann.pdf" rel="nofollow author" hreflang="de" ping="/stats.php?id=125">
```
