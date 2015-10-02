```php
$section->calendar(new DateTime('2016-01-01'), new DateTime('2017-01-01'));
```

```php
$section->calendar('2016-01-01', '2016-02-01');
```

```html
<section class="calendar">
	<table>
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
				<td><time datetime="2016-01-01">1</time></td>
				<td><time datetime="2016-01-02">2</time></td>
				<td><time datetime="2016-01-03">3</time></td>
			</tr>
			<tr>
				<td><time datetime="2016-01-04">4</time></td>
				<td><time datetime="2016-01-05">5</time></td>
				<td><time datetime="2016-01-06">6</time></td>
				<td><time datetime="2016-01-07">7</time></td>
				<td><time datetime="2016-01-08">8</time></td>
				<td><time datetime="2016-01-09">9</time></td>
				<td><time datetime="2016-01-10">10</time></td>
			</tr>
			<tr>
				<td><time datetime="2016-01-11">11</time></td>
				<td><time datetime="2016-01-12">12</time></td>
				<td><time datetime="2016-01-13">13</time></td>
				<td><time datetime="2016-01-14">14</time></td>
				<td><time datetime="2016-01-15">15</time></td>
				<td><time datetime="2016-01-16">16</time></td>
				<td><time datetime="2016-01-17">17</time></td>
			</tr>
			<tr>
				<td><time datetime="2016-01-18">18</time></td>
				<td><time datetime="2016-01-19">19</time></td>
				<td><time datetime="2016-01-20">20</time></td>
				<td><time datetime="2016-01-21">21</time></td>
				<td><time datetime="2016-01-22">22</time></td>
				<td><time datetime="2016-01-23">23</time></td>
				<td><time datetime="2016-01-24">24</time></td>
			</tr>
			<tr>
				<td><time datetime="2016-01-25">25</time></td>
				<td><time datetime="2016-01-26">26</time></td>
				<td><time datetime="2016-01-27">27</time></td>
				<td><time datetime="2016-01-28">28</time></td>
				<td><time datetime="2016-01-29">29</time></td>
				<td><time datetime="2016-01-30">30</time></td>
				<td><time datetime="2016-01-31">31</time></td>
			</tr>
		</tbody>
	</table>
</section>
```

```php
$section->calendar('2016-01-01', '2016-02-01', 'US');
```

```php
$section->calendar('2016-01-01', '2016-02-01', 6);
```

