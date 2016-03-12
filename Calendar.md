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
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">January</time></th>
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
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">janvier</time></th>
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
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">January</time></th>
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
                <td><time datetime="2016-01-01" title="New Year's Day" class="fri holiday">1</time></td>
                <td><time datetime="2016-01-02" class="sat">2</time></td>
            </tr>
            <tr>
                <td><time datetime="2016-01-03" class="sun">3</time></td>
                <td><time datetime="2016-01-04" class="mon">4</time></td>
                <td><a href="/2016/01/05"><time datetime="2016-01-05" title="01-05-2016" class="tue posts">5</time></a></td>
                <td><time datetime="2016-01-06" class="wed">6</time></td>
                <td><time datetime="2016-01-07" class="thu">7</time></td>
                <td><time datetime="2016-01-08" class="fri">8</time></td>
                <td><time datetime="2016-01-09" class="sat">9</time></td>

…

```

## Variant weekday names

An array of length seven starting with monday.

```php
$section->calendar('2016-01-01', '2016-02-01', 'US', null, ['M', 'T', 'W', 'T', 'F', 'S', 'S']);
```
```html
<section class="calendar year-2016">
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">January</time></th>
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

A format string containing `%A` for full names.

```php
$section->calendar('2016-01-01', '2016-02-01', 'US', null, '%A');
```
```html
<section class="calendar year-2016">
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">January</time></th>
            </tr>
            <tr class="weekdays">
                <th>Sunday</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="5"></td>

…

```

## Variant month names

You may use `%b`, `%B` or `%m`, also in combination with `%Y` or `%y`.

```php
$section->calendar('2016-07-01', '2016-08-01', 'US', null, null, '%b %Y', '');
```
```html
<section class="calendar year-2016">
    <table class="month-07">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-07">Jul 2016</time></th>
            </tr>
            <tr class="weekdays">
                <th>Sun</th>
                <th>Mon</th>
                <th>Tue</th>

…

```

## Display ISO 8601 week numbers

```php
$section->calendar('2016-07-01', '2016-08-01', 0, null, null, null, null, null, 'Wk');
```
```html
<section class="calendar year-2016">
    <h1><time>2016</time></h1>
    <table class="month-07">
        <thead>
            <tr class="month">
                <th colspan="8"><time datetime="2016-07">July</time></th>
            </tr>
            <tr class="weekdays">
                <th class="week">Wk</th>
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
                <td><time datetime="2016-W26" class="week">26</time></td>
                <td colspan="4"></td>
                <td><time datetime="2016-07-01" class="fri">1</time></td>
                <td><time datetime="2016-07-02" class="sat">2</time></td>
                <td><time datetime="2016-07-03" class="sun">3</time></td>
            </tr>
            <tr>
                <td><time datetime="2016-W27" class="week">27</time></td>
                <td><time datetime="2016-07-04" class="mon">4</time></td>
                <td><time datetime="2016-07-05" class="tue">5</time></td>
                <td><time datetime="2016-07-06" class="wed">6</time></td>
                <td><time datetime="2016-07-07" class="thu">7</time></td>
                <td><time datetime="2016-07-08" class="fri">8</time></td>
                <td><time datetime="2016-07-09" class="sat">9</time></td>
                <td><time datetime="2016-07-10" class="sun">10</time></td>

…

```

## CSS example
```css
.calendar {
    max-width: 39em;
    margin: 0 auto;
}
.calendar h1 {
    width: 100%;
    text-align: center;
}
.calendar table {
    display: block;
    float: left;
    height: 16em;
    margin: 1em;
}
.calendar thead, .calendar tbody {
    display: block;
}
.calendar tr {
    display: block;
    height: 2em;
}
.calendar td, .calendar th {
    display: block;
    float: left;
    width: 2.5em;
    height: 2em;
    margin: 0;
    padding: 0;
    text-align: center;
    line-height: 2em;
}
.calendar [colspan="2"] {
    width: 5em;
}
.calendar [colspan="3"] {
    width: 7.5em;
}
.calendar [colspan="4"] {
    width: 10em;
}
.calendar [colspan="5"] {
    width: 12.5em;
}
.calendar [colspan="6"] {
    width: 15em;
}
.calendar [colspan="7"] {
    width: 17.5em;
}
.calendar [colspan="8"] {
    width: 20em;
}
.calendar .holiday, .calendar .posts {
    font-weight: bold;
}
.calendar .sun, .calendar .holiday {
    color: #d02;
}
.calendar .week {
    color: #999;
}
.calendar:after {
    content: '';
    display: table;
    clear: both;
}
```