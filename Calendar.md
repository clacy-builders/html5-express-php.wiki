# Calendars

## Insert the `Calendar` trait

```php
require_once 'vendor/autoload.php';

use \ML_Express\HTML5\Html5;
use \ML_Express\HTML5\Extensions\Calendar;
use \ML_Express\Calendar\Calendar as Cal;

class AcmeHtml extends Html5
{
    use Calendar;

    …
}
```


## A calendar for the year 2016

```php
$section->calendar(Cal::span('2016-01-01', '2016-12-31'));
```


or shorter:

```php
$section->calendar(Cal::year(2016));
```

The generated markup:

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
                <td class="fri"><time datetime="2016-01-01">1</time></td>
                <td class="sat"><time datetime="2016-01-02">2</time></td>
                <td class="sun"><time datetime="2016-01-03">3</time></td>
            </tr>
            <tr>
                <td class="mon"><time datetime="2016-01-04">4</time></td>
                <td class="tue"><time datetime="2016-01-05">5</time></td>
                <td class="wed"><time datetime="2016-01-06">6</time></td>
                <td class="thu"><time datetime="2016-01-07">7</time></td>
                <td class="fri"><time datetime="2016-01-08">8</time></td>
                <td class="sat"><time datetime="2016-01-09">9</time></td>
                <td class="sun"><time datetime="2016-01-10">10</time></td>
            </tr>
            <tr>
                <td class="mon"><time datetime="2016-01-11">11</time></td>

…

```


## A calendar for the current year

```php
$section->calendar(Cal::year());
```


## A calendar for March 2016

```php
$section->calendar(Cal::month(3, 2016));
```


## A calendar for the current month

```php
$section->calendar(Cal::month());
```


## A calendar for the last three months

Assuming that current month is March, following example prepares a calendar for the months
January, February and March.

```php
$section->calendar(Cal::months(-3));
```


## A calendar for the next three months

Assuming that current month is March, following example prepares a calendar for the months
March, April and May.

```php
$section->calendar(Cal::months(3));
```


## Start week with Sunday

```php
$section->calendar(Cal::month(1, 2016)->setFirstWeekday(6));
```


## Start week with Sunday as it is common in the United States

```php
$section->calendar(Cal::month(1, 2016)->setFirstWeekday('US'));
```


## Set locale where applicable

```php
setlocale(LC_TIME, 'fr');
$section->calendar(Cal::month(1, 2016)->setFirstWeekday('FR'));
```

The generated markup:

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

The `Day` class is required

```php
use \ML_Express\Calendar\Day;

setlocale(LC_TIME, 'de');
$section->calendar(Cal::months(2, 1, 2016)
        ->setFirstWeekday('DE')
        ->addEntries([
                (new Day('2016-01-01'))->setTitle('Neujahr'),
                (new Day('2016-01-06'))->setTitle('Heilige Drei Könige')],
                'holiday')
        ->addEntries(
                (new Day('2016-01-09'))->setTitle('About PHP')->setLink('/php'),
                'post'));
```

The generated markup:

```html
<section class="calendar year-2016">
    <h1><time>2016</time></h1>
    <table class="month-01">
        <thead>
            <tr class="month">
                <th colspan="7"><time datetime="2016-01">Januar</time></th>
            </tr>
            <tr class="weekdays">
                <th>Mo</th>
                <th>Di</th>
                <th>Mi</th>
                <th>Do</th>
                <th>Fr</th>
                <th>Sa</th>
                <th>So</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td colspan="4"></td>
                <td class="fri holiday"><time datetime="2016-01-01" title="Neujahr">1</time></td>
                <td class="sat"><time datetime="2016-01-02">2</time></td>
                <td class="sun"><time datetime="2016-01-03">3</time></td>
            </tr>
            <tr>
                <td class="mon"><time datetime="2016-01-04">4</time></td>
                <td class="tue"><time datetime="2016-01-05">5</time></td>
                <td class="wed holiday"><time datetime="2016-01-06" title="Heilige Drei Könige">6</time></td>
                <td class="thu"><time datetime="2016-01-07">7</time></td>
                <td class="fri"><time datetime="2016-01-08">8</time></td>
                <td class="sat post"><a href="/php"><time datetime="2016-01-09" title="About PHP">9</time></a></td>

…

```


## Variant weekday names

### An array of length seven starting with monday.

```php
$section->calendar(Cal::month(1, 2016)
        ->setFirstWeekday('US')
        ->setWeekdayFormat(['M', 'T', 'W', 'T', 'F', 'S', 'S']));
```

The generated markup:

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


### A format string containing `%A` for full names.

```php
$section->calendar(Cal::month(1, 2016)
        ->setFirstWeekday('US')
        ->setWeekdayFormat('%A'));
```

The generated markup:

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
$section->calendar(Cal::months(2, 7, 2016)
        ->setFirstWeekday('US')
        ->setMonthFormat('%b %Y')
        ->setYearFormat(''));
```

The generated markup:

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
$section->calendar(Cal::months(2, 7, 2016), 'Wk')->setClass('iso');
```

The generated markup:

```html
<section class="calendar year-2016 iso">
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
                <td class="week"><time datetime="2016-W26">26</time></td>
                <td colspan="4"></td>
                <td class="fri"><time datetime="2016-07-01">1</time></td>
                <td class="sat"><time datetime="2016-07-02">2</time></td>
                <td class="sun"><time datetime="2016-07-03">3</time></td>
            </tr>
            <tr>
                <td class="week"><time datetime="2016-W27">27</time></td>
                <td class="mon"><time datetime="2016-07-04">4</time></td>
                <td class="tue"><time datetime="2016-07-05">5</time></td>
                <td class="wed"><time datetime="2016-07-06">6</time></td>
                <td class="thu"><time datetime="2016-07-07">7</time></td>
                <td class="fri"><time datetime="2016-07-08">8</time></td>
                <td class="sat"><time datetime="2016-07-09">9</time></td>
                <td class="sun"><time datetime="2016-07-10">10</time></td>

…

```


## CSS example
```css

.calendar {
    max-width: 39em;
    margin: 0 auto; background: #e5eaef;
}
.calendar.iso {
    max-width: 44em;
}
.calendar h1 {
    width: 100%;
    text-align: center;
}
.calendar table {
    display: block;
    float: left;
    height: 16em;
    margin: 1em; background: #e0e5ea;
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
.calendar:after, .calendar:before {
    content: '';
    display: table;
    clear: both;
}
```