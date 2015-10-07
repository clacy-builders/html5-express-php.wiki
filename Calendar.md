## Use the Calendar trait

```php
require_once 'vendor/autoload.php';

use \ML_Express\HTML5\Html5;
use \ML_Express\HTML5\Calendar;

class AcmeHtml extends Html5
{
    use Calendar;

    …
}
```

## A calendar for the year 2016

```php
$section->calendar(new DateTime('2016-01-01'), new DateTime('2017-01-01'));
```

or shorter:

```php
$section->calendar('2016-01-01', '2017-01-01');
```
```html
<section class="calendar year-2016">
    <h1>2016</h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7">January</th>
            </tr>
            <tr class="weekdays">
                <th>Mon</th>
                <th>Tue</th>
                <th>Wed</th>
                <th>Thu</th>
                <th>Fri</th>
                <th>Sat</th>
                <th>Sun</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="4"></td>
                <td><time datetime="2016-01-01" class="fri">1</time></td>
                <td><time datetime="2016-01-02" class="sat">2</time></td>
                <td><time datetime="2016-01-03" class="sun">3</time></td>
            </tr>
            <tr>
                <td><time datetime="2016-01-04" class="mon">4</time></td>
                <td><time datetime="2016-01-05" class="tue">5</time></td>
                <td><time datetime="2016-01-06" class="wed">6</time></td>
                <td><time datetime="2016-01-07" class="thu">7</time></td>
                <td><time datetime="2016-01-08" class="fri">8</time></td>
                <td><time datetime="2016-01-09" class="sat">9</time></td>
                <td><time datetime="2016-01-10" class="sun">10</time></td>
            </tr>
            <tr>
                <td><time datetime="2016-01-11" class="mon">11</time></td>

…

```

## Start week with Sunday

```php
$section->calendar('2016-01-01', '2016-02-01', 6);
```

## Start week with Sunday as it is common in the United States

```php
$section->calendar('2016-01-01', '2016-02-01', 'US');
```

## Set locale where applicable

```php
setlocale(LC_TIME, 'fr');
$section->calendar('2016-01-01', '2016-02-01', 'FR');
```
```html
<section class="calendar year-2016">
    <h1>2016</h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7">janvier</th>
            </tr>
            <tr class="weekdays">
                <th>lun.</th>
                <th>mar.</th>
                <th>mer.</th>
                <th>jeu.</th>
                <th>ven.</th>
                <th>sam.</th>
                <th>dim.</th>
            </tr>
        </thead>
        <tbody>

…

```

## Mark holidays and include links

```php
$holidays = array(
        '2016-01-01' => ['classes' => 'holiday', 'title' => 'New Year\'s Day'],
        '2016-01-05' => ['link' => '/2016/01/05', 'classes' => 'posts', 'title' => '01-05-2016']
);
$section->calendar('2016-01-01', '2016-02-01', 'US', $holidays);
```
```html
<section class="calendar year-2016">
    <h1>2016</h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7">January</th>
            </tr>
            <tr class="weekdays">
                <th>Sun</th>
                <th>Mon</th>
                <th>Tue</th>
                <th>Wed</th>
                <th>Thu</th>
                <th>Fri</th>
                <th>Sat</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="5"></td>

…

```

## Shorter weekday abbreviations

```php
$section->calendar('2016-01-01', '2016-02-01', 'US', null, ['M', 'T', 'W', 'T', 'F', 'S', 'S']);
```
```html
<section class="calendar year-2016">
    <h1>2016</h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7">January</th>
            </tr>
            <tr class="weekdays">
                <th>S</th>
                <th>M</th>
                <th>T</th>
                <th>W</th>
                <th>T</th>
                <th>F</th>
                <th>S</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="5"></td>

…

```

## Variant month names

```php
$section->calendar('2016-07-01', '2016-08-01', 'US', null, null,
        ['I', 'II', 'III', 'IV', 'V', 'VI', 'VII', 'VIII', 'IX', 'X', 'XI', 'XII']);
```
```html
<section class="calendar year-2016">
    <h1>2016</h1>
    <table class="month-07">
        <thead>
            <tr class="month">
                <th colspan="7">VII</th>
            </tr>
            <tr class="weekdays">
                <th>Sun</th>
                <th>Mon</th>

…

```

## CSS example
```css
.calendar table {
    display: inline-block;
    margin: 1em;
}
.calendar td, .calendar th {
    width: 2em;
    height: 2em;
    border-width: 0;
}
.calendar td {
    text-align: right;
}
.calendar .holiday, .calendar .posts {
    font-weight: bold;
}
.calendar .sun, .calendar .holiday {
    color: #d02;
}
```

