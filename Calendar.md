# The `Calendar` trait

```php
$section->calendar(new DateTime('2016-01-01'), new DateTime('2017-01-01'));
```
```html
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
<table>
	<thead>
		<tr class="month">
			<th colspan="7">February</th>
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
			<td><time datetime="2016-02-01">1</time></td>
			<td><time datetime="2016-02-02">2</time></td>
			<td><time datetime="2016-02-03">3</time></td>
			<td><time datetime="2016-02-04">4</time></td>
			<td><time datetime="2016-02-05">5</time></td>
			<td><time datetime="2016-02-06">6</time></td>
			<td><time datetime="2016-02-07">7</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-08">8</time></td>
			<td><time datetime="2016-02-09">9</time></td>
			<td><time datetime="2016-02-10">10</time></td>
			<td><time datetime="2016-02-11">11</time></td>
			<td><time datetime="2016-02-12">12</time></td>
			<td><time datetime="2016-02-13">13</time></td>
			<td><time datetime="2016-02-14">14</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-15">15</time></td>
			<td><time datetime="2016-02-16">16</time></td>
			<td><time datetime="2016-02-17">17</time></td>
			<td><time datetime="2016-02-18">18</time></td>
			<td><time datetime="2016-02-19">19</time></td>
			<td><time datetime="2016-02-20">20</time></td>
			<td><time datetime="2016-02-21">21</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-22">22</time></td>
			<td><time datetime="2016-02-23">23</time></td>
			<td><time datetime="2016-02-24">24</time></td>
			<td><time datetime="2016-02-25">25</time></td>
			<td><time datetime="2016-02-26">26</time></td>
			<td><time datetime="2016-02-27">27</time></td>
			<td><time datetime="2016-02-28">28</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-29">29</time></td>
			<td colspan="6"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">March</th>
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
			<td></td>
			<td><time datetime="2016-03-01">1</time></td>
			<td><time datetime="2016-03-02">2</time></td>
			<td><time datetime="2016-03-03">3</time></td>
			<td><time datetime="2016-03-04">4</time></td>
			<td><time datetime="2016-03-05">5</time></td>
			<td><time datetime="2016-03-06">6</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-07">7</time></td>
			<td><time datetime="2016-03-08">8</time></td>
			<td><time datetime="2016-03-09">9</time></td>
			<td><time datetime="2016-03-10">10</time></td>
			<td><time datetime="2016-03-11">11</time></td>
			<td><time datetime="2016-03-12">12</time></td>
			<td><time datetime="2016-03-13">13</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-14">14</time></td>
			<td><time datetime="2016-03-15">15</time></td>
			<td><time datetime="2016-03-16">16</time></td>
			<td><time datetime="2016-03-17">17</time></td>
			<td><time datetime="2016-03-18">18</time></td>
			<td><time datetime="2016-03-19">19</time></td>
			<td><time datetime="2016-03-20">20</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-21">21</time></td>
			<td><time datetime="2016-03-22">22</time></td>
			<td><time datetime="2016-03-23">23</time></td>
			<td><time datetime="2016-03-24">24</time></td>
			<td><time datetime="2016-03-25">25</time></td>
			<td><time datetime="2016-03-26">26</time></td>
			<td><time datetime="2016-03-27">27</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-28">28</time></td>
			<td><time datetime="2016-03-29">29</time></td>
			<td><time datetime="2016-03-30">30</time></td>
			<td><time datetime="2016-03-31">31</time></td>
			<td colspan="3"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">April</th>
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
			<td><time datetime="2016-04-01">1</time></td>
			<td><time datetime="2016-04-02">2</time></td>
			<td><time datetime="2016-04-03">3</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-04">4</time></td>
			<td><time datetime="2016-04-05">5</time></td>
			<td><time datetime="2016-04-06">6</time></td>
			<td><time datetime="2016-04-07">7</time></td>
			<td><time datetime="2016-04-08">8</time></td>
			<td><time datetime="2016-04-09">9</time></td>
			<td><time datetime="2016-04-10">10</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-11">11</time></td>
			<td><time datetime="2016-04-12">12</time></td>
			<td><time datetime="2016-04-13">13</time></td>
			<td><time datetime="2016-04-14">14</time></td>
			<td><time datetime="2016-04-15">15</time></td>
			<td><time datetime="2016-04-16">16</time></td>
			<td><time datetime="2016-04-17">17</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-18">18</time></td>
			<td><time datetime="2016-04-19">19</time></td>
			<td><time datetime="2016-04-20">20</time></td>
			<td><time datetime="2016-04-21">21</time></td>
			<td><time datetime="2016-04-22">22</time></td>
			<td><time datetime="2016-04-23">23</time></td>
			<td><time datetime="2016-04-24">24</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-25">25</time></td>
			<td><time datetime="2016-04-26">26</time></td>
			<td><time datetime="2016-04-27">27</time></td>
			<td><time datetime="2016-04-28">28</time></td>
			<td><time datetime="2016-04-29">29</time></td>
			<td><time datetime="2016-04-30">30</time></td>
			<td></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">May</th>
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
			<td colspan="6"></td>
			<td><time datetime="2016-05-01">1</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-02">2</time></td>
			<td><time datetime="2016-05-03">3</time></td>
			<td><time datetime="2016-05-04">4</time></td>
			<td><time datetime="2016-05-05">5</time></td>
			<td><time datetime="2016-05-06">6</time></td>
			<td><time datetime="2016-05-07">7</time></td>
			<td><time datetime="2016-05-08">8</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-09">9</time></td>
			<td><time datetime="2016-05-10">10</time></td>
			<td><time datetime="2016-05-11">11</time></td>
			<td><time datetime="2016-05-12">12</time></td>
			<td><time datetime="2016-05-13">13</time></td>
			<td><time datetime="2016-05-14">14</time></td>
			<td><time datetime="2016-05-15">15</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-16">16</time></td>
			<td><time datetime="2016-05-17">17</time></td>
			<td><time datetime="2016-05-18">18</time></td>
			<td><time datetime="2016-05-19">19</time></td>
			<td><time datetime="2016-05-20">20</time></td>
			<td><time datetime="2016-05-21">21</time></td>
			<td><time datetime="2016-05-22">22</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-23">23</time></td>
			<td><time datetime="2016-05-24">24</time></td>
			<td><time datetime="2016-05-25">25</time></td>
			<td><time datetime="2016-05-26">26</time></td>
			<td><time datetime="2016-05-27">27</time></td>
			<td><time datetime="2016-05-28">28</time></td>
			<td><time datetime="2016-05-29">29</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-30">30</time></td>
			<td><time datetime="2016-05-31">31</time></td>
			<td colspan="5"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">June</th>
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
			<td colspan="2"></td>
			<td><time datetime="2016-06-01">1</time></td>
			<td><time datetime="2016-06-02">2</time></td>
			<td><time datetime="2016-06-03">3</time></td>
			<td><time datetime="2016-06-04">4</time></td>
			<td><time datetime="2016-06-05">5</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-06">6</time></td>
			<td><time datetime="2016-06-07">7</time></td>
			<td><time datetime="2016-06-08">8</time></td>
			<td><time datetime="2016-06-09">9</time></td>
			<td><time datetime="2016-06-10">10</time></td>
			<td><time datetime="2016-06-11">11</time></td>
			<td><time datetime="2016-06-12">12</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-13">13</time></td>
			<td><time datetime="2016-06-14">14</time></td>
			<td><time datetime="2016-06-15">15</time></td>
			<td><time datetime="2016-06-16">16</time></td>
			<td><time datetime="2016-06-17">17</time></td>
			<td><time datetime="2016-06-18">18</time></td>
			<td><time datetime="2016-06-19">19</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-20">20</time></td>
			<td><time datetime="2016-06-21">21</time></td>
			<td><time datetime="2016-06-22">22</time></td>
			<td><time datetime="2016-06-23">23</time></td>
			<td><time datetime="2016-06-24">24</time></td>
			<td><time datetime="2016-06-25">25</time></td>
			<td><time datetime="2016-06-26">26</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-27">27</time></td>
			<td><time datetime="2016-06-28">28</time></td>
			<td><time datetime="2016-06-29">29</time></td>
			<td><time datetime="2016-06-30">30</time></td>
			<td colspan="3"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">July</th>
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
			<td><time datetime="2016-07-01">1</time></td>
			<td><time datetime="2016-07-02">2</time></td>
			<td><time datetime="2016-07-03">3</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-04">4</time></td>
			<td><time datetime="2016-07-05">5</time></td>
			<td><time datetime="2016-07-06">6</time></td>
			<td><time datetime="2016-07-07">7</time></td>
			<td><time datetime="2016-07-08">8</time></td>
			<td><time datetime="2016-07-09">9</time></td>
			<td><time datetime="2016-07-10">10</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-11">11</time></td>
			<td><time datetime="2016-07-12">12</time></td>
			<td><time datetime="2016-07-13">13</time></td>
			<td><time datetime="2016-07-14">14</time></td>
			<td><time datetime="2016-07-15">15</time></td>
			<td><time datetime="2016-07-16">16</time></td>
			<td><time datetime="2016-07-17">17</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-18">18</time></td>
			<td><time datetime="2016-07-19">19</time></td>
			<td><time datetime="2016-07-20">20</time></td>
			<td><time datetime="2016-07-21">21</time></td>
			<td><time datetime="2016-07-22">22</time></td>
			<td><time datetime="2016-07-23">23</time></td>
			<td><time datetime="2016-07-24">24</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-25">25</time></td>
			<td><time datetime="2016-07-26">26</time></td>
			<td><time datetime="2016-07-27">27</time></td>
			<td><time datetime="2016-07-28">28</time></td>
			<td><time datetime="2016-07-29">29</time></td>
			<td><time datetime="2016-07-30">30</time></td>
			<td><time datetime="2016-07-31">31</time></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">August</th>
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
			<td><time datetime="2016-08-01">1</time></td>
			<td><time datetime="2016-08-02">2</time></td>
			<td><time datetime="2016-08-03">3</time></td>
			<td><time datetime="2016-08-04">4</time></td>
			<td><time datetime="2016-08-05">5</time></td>
			<td><time datetime="2016-08-06">6</time></td>
			<td><time datetime="2016-08-07">7</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-08">8</time></td>
			<td><time datetime="2016-08-09">9</time></td>
			<td><time datetime="2016-08-10">10</time></td>
			<td><time datetime="2016-08-11">11</time></td>
			<td><time datetime="2016-08-12">12</time></td>
			<td><time datetime="2016-08-13">13</time></td>
			<td><time datetime="2016-08-14">14</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-15">15</time></td>
			<td><time datetime="2016-08-16">16</time></td>
			<td><time datetime="2016-08-17">17</time></td>
			<td><time datetime="2016-08-18">18</time></td>
			<td><time datetime="2016-08-19">19</time></td>
			<td><time datetime="2016-08-20">20</time></td>
			<td><time datetime="2016-08-21">21</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-22">22</time></td>
			<td><time datetime="2016-08-23">23</time></td>
			<td><time datetime="2016-08-24">24</time></td>
			<td><time datetime="2016-08-25">25</time></td>
			<td><time datetime="2016-08-26">26</time></td>
			<td><time datetime="2016-08-27">27</time></td>
			<td><time datetime="2016-08-28">28</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-29">29</time></td>
			<td><time datetime="2016-08-30">30</time></td>
			<td><time datetime="2016-08-31">31</time></td>
			<td colspan="4"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">September</th>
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
			<td colspan="3"></td>
			<td><time datetime="2016-09-01">1</time></td>
			<td><time datetime="2016-09-02">2</time></td>
			<td><time datetime="2016-09-03">3</time></td>
			<td><time datetime="2016-09-04">4</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-05">5</time></td>
			<td><time datetime="2016-09-06">6</time></td>
			<td><time datetime="2016-09-07">7</time></td>
			<td><time datetime="2016-09-08">8</time></td>
			<td><time datetime="2016-09-09">9</time></td>
			<td><time datetime="2016-09-10">10</time></td>
			<td><time datetime="2016-09-11">11</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-12">12</time></td>
			<td><time datetime="2016-09-13">13</time></td>
			<td><time datetime="2016-09-14">14</time></td>
			<td><time datetime="2016-09-15">15</time></td>
			<td><time datetime="2016-09-16">16</time></td>
			<td><time datetime="2016-09-17">17</time></td>
			<td><time datetime="2016-09-18">18</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-19">19</time></td>
			<td><time datetime="2016-09-20">20</time></td>
			<td><time datetime="2016-09-21">21</time></td>
			<td><time datetime="2016-09-22">22</time></td>
			<td><time datetime="2016-09-23">23</time></td>
			<td><time datetime="2016-09-24">24</time></td>
			<td><time datetime="2016-09-25">25</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-26">26</time></td>
			<td><time datetime="2016-09-27">27</time></td>
			<td><time datetime="2016-09-28">28</time></td>
			<td><time datetime="2016-09-29">29</time></td>
			<td><time datetime="2016-09-30">30</time></td>
			<td colspan="2"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">October</th>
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
			<td colspan="5"></td>
			<td><time datetime="2016-10-01">1</time></td>
			<td><time datetime="2016-10-02">2</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-03">3</time></td>
			<td><time datetime="2016-10-04">4</time></td>
			<td><time datetime="2016-10-05">5</time></td>
			<td><time datetime="2016-10-06">6</time></td>
			<td><time datetime="2016-10-07">7</time></td>
			<td><time datetime="2016-10-08">8</time></td>
			<td><time datetime="2016-10-09">9</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-10">10</time></td>
			<td><time datetime="2016-10-11">11</time></td>
			<td><time datetime="2016-10-12">12</time></td>
			<td><time datetime="2016-10-13">13</time></td>
			<td><time datetime="2016-10-14">14</time></td>
			<td><time datetime="2016-10-15">15</time></td>
			<td><time datetime="2016-10-16">16</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-17">17</time></td>
			<td><time datetime="2016-10-18">18</time></td>
			<td><time datetime="2016-10-19">19</time></td>
			<td><time datetime="2016-10-20">20</time></td>
			<td><time datetime="2016-10-21">21</time></td>
			<td><time datetime="2016-10-22">22</time></td>
			<td><time datetime="2016-10-23">23</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-24">24</time></td>
			<td><time datetime="2016-10-25">25</time></td>
			<td><time datetime="2016-10-26">26</time></td>
			<td><time datetime="2016-10-27">27</time></td>
			<td><time datetime="2016-10-28">28</time></td>
			<td><time datetime="2016-10-29">29</time></td>
			<td><time datetime="2016-10-30">30</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-31">31</time></td>
			<td colspan="6"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">November</th>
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
			<td></td>
			<td><time datetime="2016-11-01">1</time></td>
			<td><time datetime="2016-11-02">2</time></td>
			<td><time datetime="2016-11-03">3</time></td>
			<td><time datetime="2016-11-04">4</time></td>
			<td><time datetime="2016-11-05">5</time></td>
			<td><time datetime="2016-11-06">6</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-07">7</time></td>
			<td><time datetime="2016-11-08">8</time></td>
			<td><time datetime="2016-11-09">9</time></td>
			<td><time datetime="2016-11-10">10</time></td>
			<td><time datetime="2016-11-11">11</time></td>
			<td><time datetime="2016-11-12">12</time></td>
			<td><time datetime="2016-11-13">13</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-14">14</time></td>
			<td><time datetime="2016-11-15">15</time></td>
			<td><time datetime="2016-11-16">16</time></td>
			<td><time datetime="2016-11-17">17</time></td>
			<td><time datetime="2016-11-18">18</time></td>
			<td><time datetime="2016-11-19">19</time></td>
			<td><time datetime="2016-11-20">20</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-21">21</time></td>
			<td><time datetime="2016-11-22">22</time></td>
			<td><time datetime="2016-11-23">23</time></td>
			<td><time datetime="2016-11-24">24</time></td>
			<td><time datetime="2016-11-25">25</time></td>
			<td><time datetime="2016-11-26">26</time></td>
			<td><time datetime="2016-11-27">27</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-28">28</time></td>
			<td><time datetime="2016-11-29">29</time></td>
			<td><time datetime="2016-11-30">30</time></td>
			<td colspan="4"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">December</th>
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
			<td colspan="3"></td>
			<td><time datetime="2016-12-01">1</time></td>
			<td><time datetime="2016-12-02">2</time></td>
			<td><time datetime="2016-12-03">3</time></td>
			<td><time datetime="2016-12-04">4</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-05">5</time></td>
			<td><time datetime="2016-12-06">6</time></td>
			<td><time datetime="2016-12-07">7</time></td>
			<td><time datetime="2016-12-08">8</time></td>
			<td><time datetime="2016-12-09">9</time></td>
			<td><time datetime="2016-12-10">10</time></td>
			<td><time datetime="2016-12-11">11</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-12">12</time></td>
			<td><time datetime="2016-12-13">13</time></td>
			<td><time datetime="2016-12-14">14</time></td>
			<td><time datetime="2016-12-15">15</time></td>
			<td><time datetime="2016-12-16">16</time></td>
			<td><time datetime="2016-12-17">17</time></td>
			<td><time datetime="2016-12-18">18</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-19">19</time></td>
			<td><time datetime="2016-12-20">20</time></td>
			<td><time datetime="2016-12-21">21</time></td>
			<td><time datetime="2016-12-22">22</time></td>
			<td><time datetime="2016-12-23">23</time></td>
			<td><time datetime="2016-12-24">24</time></td>
			<td><time datetime="2016-12-25">25</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-26">26</time></td>
			<td><time datetime="2016-12-27">27</time></td>
			<td><time datetime="2016-12-28">28</time></td>
			<td><time datetime="2016-12-29">29</time></td>
			<td><time datetime="2016-12-30">30</time></td>
			<td><time datetime="2016-12-31">31</time></td>
			<td></td>
		</tr>
	</tbody>
</table>
```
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
<table>
	<thead>
		<tr class="month">
			<th colspan="7">February</th>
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
			<td><time datetime="2016-02-01">1</time></td>
			<td><time datetime="2016-02-02">2</time></td>
			<td><time datetime="2016-02-03">3</time></td>
			<td><time datetime="2016-02-04">4</time></td>
			<td><time datetime="2016-02-05">5</time></td>
			<td><time datetime="2016-02-06">6</time></td>
			<td><time datetime="2016-02-07">7</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-08">8</time></td>
			<td><time datetime="2016-02-09">9</time></td>
			<td><time datetime="2016-02-10">10</time></td>
			<td><time datetime="2016-02-11">11</time></td>
			<td><time datetime="2016-02-12">12</time></td>
			<td><time datetime="2016-02-13">13</time></td>
			<td><time datetime="2016-02-14">14</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-15">15</time></td>
			<td><time datetime="2016-02-16">16</time></td>
			<td><time datetime="2016-02-17">17</time></td>
			<td><time datetime="2016-02-18">18</time></td>
			<td><time datetime="2016-02-19">19</time></td>
			<td><time datetime="2016-02-20">20</time></td>
			<td><time datetime="2016-02-21">21</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-22">22</time></td>
			<td><time datetime="2016-02-23">23</time></td>
			<td><time datetime="2016-02-24">24</time></td>
			<td><time datetime="2016-02-25">25</time></td>
			<td><time datetime="2016-02-26">26</time></td>
			<td><time datetime="2016-02-27">27</time></td>
			<td><time datetime="2016-02-28">28</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-02-29">29</time></td>
			<td colspan="6"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">March</th>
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
			<td></td>
			<td><time datetime="2016-03-01">1</time></td>
			<td><time datetime="2016-03-02">2</time></td>
			<td><time datetime="2016-03-03">3</time></td>
			<td><time datetime="2016-03-04">4</time></td>
			<td><time datetime="2016-03-05">5</time></td>
			<td><time datetime="2016-03-06">6</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-07">7</time></td>
			<td><time datetime="2016-03-08">8</time></td>
			<td><time datetime="2016-03-09">9</time></td>
			<td><time datetime="2016-03-10">10</time></td>
			<td><time datetime="2016-03-11">11</time></td>
			<td><time datetime="2016-03-12">12</time></td>
			<td><time datetime="2016-03-13">13</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-14">14</time></td>
			<td><time datetime="2016-03-15">15</time></td>
			<td><time datetime="2016-03-16">16</time></td>
			<td><time datetime="2016-03-17">17</time></td>
			<td><time datetime="2016-03-18">18</time></td>
			<td><time datetime="2016-03-19">19</time></td>
			<td><time datetime="2016-03-20">20</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-21">21</time></td>
			<td><time datetime="2016-03-22">22</time></td>
			<td><time datetime="2016-03-23">23</time></td>
			<td><time datetime="2016-03-24">24</time></td>
			<td><time datetime="2016-03-25">25</time></td>
			<td><time datetime="2016-03-26">26</time></td>
			<td><time datetime="2016-03-27">27</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-03-28">28</time></td>
			<td><time datetime="2016-03-29">29</time></td>
			<td><time datetime="2016-03-30">30</time></td>
			<td><time datetime="2016-03-31">31</time></td>
			<td colspan="3"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">April</th>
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
			<td><time datetime="2016-04-01">1</time></td>
			<td><time datetime="2016-04-02">2</time></td>
			<td><time datetime="2016-04-03">3</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-04">4</time></td>
			<td><time datetime="2016-04-05">5</time></td>
			<td><time datetime="2016-04-06">6</time></td>
			<td><time datetime="2016-04-07">7</time></td>
			<td><time datetime="2016-04-08">8</time></td>
			<td><time datetime="2016-04-09">9</time></td>
			<td><time datetime="2016-04-10">10</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-11">11</time></td>
			<td><time datetime="2016-04-12">12</time></td>
			<td><time datetime="2016-04-13">13</time></td>
			<td><time datetime="2016-04-14">14</time></td>
			<td><time datetime="2016-04-15">15</time></td>
			<td><time datetime="2016-04-16">16</time></td>
			<td><time datetime="2016-04-17">17</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-18">18</time></td>
			<td><time datetime="2016-04-19">19</time></td>
			<td><time datetime="2016-04-20">20</time></td>
			<td><time datetime="2016-04-21">21</time></td>
			<td><time datetime="2016-04-22">22</time></td>
			<td><time datetime="2016-04-23">23</time></td>
			<td><time datetime="2016-04-24">24</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-04-25">25</time></td>
			<td><time datetime="2016-04-26">26</time></td>
			<td><time datetime="2016-04-27">27</time></td>
			<td><time datetime="2016-04-28">28</time></td>
			<td><time datetime="2016-04-29">29</time></td>
			<td><time datetime="2016-04-30">30</time></td>
			<td></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">May</th>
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
			<td colspan="6"></td>
			<td><time datetime="2016-05-01">1</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-02">2</time></td>
			<td><time datetime="2016-05-03">3</time></td>
			<td><time datetime="2016-05-04">4</time></td>
			<td><time datetime="2016-05-05">5</time></td>
			<td><time datetime="2016-05-06">6</time></td>
			<td><time datetime="2016-05-07">7</time></td>
			<td><time datetime="2016-05-08">8</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-09">9</time></td>
			<td><time datetime="2016-05-10">10</time></td>
			<td><time datetime="2016-05-11">11</time></td>
			<td><time datetime="2016-05-12">12</time></td>
			<td><time datetime="2016-05-13">13</time></td>
			<td><time datetime="2016-05-14">14</time></td>
			<td><time datetime="2016-05-15">15</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-16">16</time></td>
			<td><time datetime="2016-05-17">17</time></td>
			<td><time datetime="2016-05-18">18</time></td>
			<td><time datetime="2016-05-19">19</time></td>
			<td><time datetime="2016-05-20">20</time></td>
			<td><time datetime="2016-05-21">21</time></td>
			<td><time datetime="2016-05-22">22</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-23">23</time></td>
			<td><time datetime="2016-05-24">24</time></td>
			<td><time datetime="2016-05-25">25</time></td>
			<td><time datetime="2016-05-26">26</time></td>
			<td><time datetime="2016-05-27">27</time></td>
			<td><time datetime="2016-05-28">28</time></td>
			<td><time datetime="2016-05-29">29</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-05-30">30</time></td>
			<td><time datetime="2016-05-31">31</time></td>
			<td colspan="5"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">June</th>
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
			<td colspan="2"></td>
			<td><time datetime="2016-06-01">1</time></td>
			<td><time datetime="2016-06-02">2</time></td>
			<td><time datetime="2016-06-03">3</time></td>
			<td><time datetime="2016-06-04">4</time></td>
			<td><time datetime="2016-06-05">5</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-06">6</time></td>
			<td><time datetime="2016-06-07">7</time></td>
			<td><time datetime="2016-06-08">8</time></td>
			<td><time datetime="2016-06-09">9</time></td>
			<td><time datetime="2016-06-10">10</time></td>
			<td><time datetime="2016-06-11">11</time></td>
			<td><time datetime="2016-06-12">12</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-13">13</time></td>
			<td><time datetime="2016-06-14">14</time></td>
			<td><time datetime="2016-06-15">15</time></td>
			<td><time datetime="2016-06-16">16</time></td>
			<td><time datetime="2016-06-17">17</time></td>
			<td><time datetime="2016-06-18">18</time></td>
			<td><time datetime="2016-06-19">19</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-20">20</time></td>
			<td><time datetime="2016-06-21">21</time></td>
			<td><time datetime="2016-06-22">22</time></td>
			<td><time datetime="2016-06-23">23</time></td>
			<td><time datetime="2016-06-24">24</time></td>
			<td><time datetime="2016-06-25">25</time></td>
			<td><time datetime="2016-06-26">26</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-06-27">27</time></td>
			<td><time datetime="2016-06-28">28</time></td>
			<td><time datetime="2016-06-29">29</time></td>
			<td><time datetime="2016-06-30">30</time></td>
			<td colspan="3"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">July</th>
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
			<td><time datetime="2016-07-01">1</time></td>
			<td><time datetime="2016-07-02">2</time></td>
			<td><time datetime="2016-07-03">3</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-04">4</time></td>
			<td><time datetime="2016-07-05">5</time></td>
			<td><time datetime="2016-07-06">6</time></td>
			<td><time datetime="2016-07-07">7</time></td>
			<td><time datetime="2016-07-08">8</time></td>
			<td><time datetime="2016-07-09">9</time></td>
			<td><time datetime="2016-07-10">10</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-11">11</time></td>
			<td><time datetime="2016-07-12">12</time></td>
			<td><time datetime="2016-07-13">13</time></td>
			<td><time datetime="2016-07-14">14</time></td>
			<td><time datetime="2016-07-15">15</time></td>
			<td><time datetime="2016-07-16">16</time></td>
			<td><time datetime="2016-07-17">17</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-18">18</time></td>
			<td><time datetime="2016-07-19">19</time></td>
			<td><time datetime="2016-07-20">20</time></td>
			<td><time datetime="2016-07-21">21</time></td>
			<td><time datetime="2016-07-22">22</time></td>
			<td><time datetime="2016-07-23">23</time></td>
			<td><time datetime="2016-07-24">24</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-07-25">25</time></td>
			<td><time datetime="2016-07-26">26</time></td>
			<td><time datetime="2016-07-27">27</time></td>
			<td><time datetime="2016-07-28">28</time></td>
			<td><time datetime="2016-07-29">29</time></td>
			<td><time datetime="2016-07-30">30</time></td>
			<td><time datetime="2016-07-31">31</time></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">August</th>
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
			<td><time datetime="2016-08-01">1</time></td>
			<td><time datetime="2016-08-02">2</time></td>
			<td><time datetime="2016-08-03">3</time></td>
			<td><time datetime="2016-08-04">4</time></td>
			<td><time datetime="2016-08-05">5</time></td>
			<td><time datetime="2016-08-06">6</time></td>
			<td><time datetime="2016-08-07">7</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-08">8</time></td>
			<td><time datetime="2016-08-09">9</time></td>
			<td><time datetime="2016-08-10">10</time></td>
			<td><time datetime="2016-08-11">11</time></td>
			<td><time datetime="2016-08-12">12</time></td>
			<td><time datetime="2016-08-13">13</time></td>
			<td><time datetime="2016-08-14">14</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-15">15</time></td>
			<td><time datetime="2016-08-16">16</time></td>
			<td><time datetime="2016-08-17">17</time></td>
			<td><time datetime="2016-08-18">18</time></td>
			<td><time datetime="2016-08-19">19</time></td>
			<td><time datetime="2016-08-20">20</time></td>
			<td><time datetime="2016-08-21">21</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-22">22</time></td>
			<td><time datetime="2016-08-23">23</time></td>
			<td><time datetime="2016-08-24">24</time></td>
			<td><time datetime="2016-08-25">25</time></td>
			<td><time datetime="2016-08-26">26</time></td>
			<td><time datetime="2016-08-27">27</time></td>
			<td><time datetime="2016-08-28">28</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-08-29">29</time></td>
			<td><time datetime="2016-08-30">30</time></td>
			<td><time datetime="2016-08-31">31</time></td>
			<td colspan="4"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">September</th>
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
			<td colspan="3"></td>
			<td><time datetime="2016-09-01">1</time></td>
			<td><time datetime="2016-09-02">2</time></td>
			<td><time datetime="2016-09-03">3</time></td>
			<td><time datetime="2016-09-04">4</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-05">5</time></td>
			<td><time datetime="2016-09-06">6</time></td>
			<td><time datetime="2016-09-07">7</time></td>
			<td><time datetime="2016-09-08">8</time></td>
			<td><time datetime="2016-09-09">9</time></td>
			<td><time datetime="2016-09-10">10</time></td>
			<td><time datetime="2016-09-11">11</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-12">12</time></td>
			<td><time datetime="2016-09-13">13</time></td>
			<td><time datetime="2016-09-14">14</time></td>
			<td><time datetime="2016-09-15">15</time></td>
			<td><time datetime="2016-09-16">16</time></td>
			<td><time datetime="2016-09-17">17</time></td>
			<td><time datetime="2016-09-18">18</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-19">19</time></td>
			<td><time datetime="2016-09-20">20</time></td>
			<td><time datetime="2016-09-21">21</time></td>
			<td><time datetime="2016-09-22">22</time></td>
			<td><time datetime="2016-09-23">23</time></td>
			<td><time datetime="2016-09-24">24</time></td>
			<td><time datetime="2016-09-25">25</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-09-26">26</time></td>
			<td><time datetime="2016-09-27">27</time></td>
			<td><time datetime="2016-09-28">28</time></td>
			<td><time datetime="2016-09-29">29</time></td>
			<td><time datetime="2016-09-30">30</time></td>
			<td colspan="2"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">October</th>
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
			<td colspan="5"></td>
			<td><time datetime="2016-10-01">1</time></td>
			<td><time datetime="2016-10-02">2</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-03">3</time></td>
			<td><time datetime="2016-10-04">4</time></td>
			<td><time datetime="2016-10-05">5</time></td>
			<td><time datetime="2016-10-06">6</time></td>
			<td><time datetime="2016-10-07">7</time></td>
			<td><time datetime="2016-10-08">8</time></td>
			<td><time datetime="2016-10-09">9</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-10">10</time></td>
			<td><time datetime="2016-10-11">11</time></td>
			<td><time datetime="2016-10-12">12</time></td>
			<td><time datetime="2016-10-13">13</time></td>
			<td><time datetime="2016-10-14">14</time></td>
			<td><time datetime="2016-10-15">15</time></td>
			<td><time datetime="2016-10-16">16</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-17">17</time></td>
			<td><time datetime="2016-10-18">18</time></td>
			<td><time datetime="2016-10-19">19</time></td>
			<td><time datetime="2016-10-20">20</time></td>
			<td><time datetime="2016-10-21">21</time></td>
			<td><time datetime="2016-10-22">22</time></td>
			<td><time datetime="2016-10-23">23</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-24">24</time></td>
			<td><time datetime="2016-10-25">25</time></td>
			<td><time datetime="2016-10-26">26</time></td>
			<td><time datetime="2016-10-27">27</time></td>
			<td><time datetime="2016-10-28">28</time></td>
			<td><time datetime="2016-10-29">29</time></td>
			<td><time datetime="2016-10-30">30</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-10-31">31</time></td>
			<td colspan="6"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">November</th>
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
			<td></td>
			<td><time datetime="2016-11-01">1</time></td>
			<td><time datetime="2016-11-02">2</time></td>
			<td><time datetime="2016-11-03">3</time></td>
			<td><time datetime="2016-11-04">4</time></td>
			<td><time datetime="2016-11-05">5</time></td>
			<td><time datetime="2016-11-06">6</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-07">7</time></td>
			<td><time datetime="2016-11-08">8</time></td>
			<td><time datetime="2016-11-09">9</time></td>
			<td><time datetime="2016-11-10">10</time></td>
			<td><time datetime="2016-11-11">11</time></td>
			<td><time datetime="2016-11-12">12</time></td>
			<td><time datetime="2016-11-13">13</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-14">14</time></td>
			<td><time datetime="2016-11-15">15</time></td>
			<td><time datetime="2016-11-16">16</time></td>
			<td><time datetime="2016-11-17">17</time></td>
			<td><time datetime="2016-11-18">18</time></td>
			<td><time datetime="2016-11-19">19</time></td>
			<td><time datetime="2016-11-20">20</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-21">21</time></td>
			<td><time datetime="2016-11-22">22</time></td>
			<td><time datetime="2016-11-23">23</time></td>
			<td><time datetime="2016-11-24">24</time></td>
			<td><time datetime="2016-11-25">25</time></td>
			<td><time datetime="2016-11-26">26</time></td>
			<td><time datetime="2016-11-27">27</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-11-28">28</time></td>
			<td><time datetime="2016-11-29">29</time></td>
			<td><time datetime="2016-11-30">30</time></td>
			<td colspan="4"></td>
		</tr>
	</tbody>
</table>
<table>
	<thead>
		<tr class="month">
			<th colspan="7">December</th>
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
			<td colspan="3"></td>
			<td><time datetime="2016-12-01">1</time></td>
			<td><time datetime="2016-12-02">2</time></td>
			<td><time datetime="2016-12-03">3</time></td>
			<td><time datetime="2016-12-04">4</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-05">5</time></td>
			<td><time datetime="2016-12-06">6</time></td>
			<td><time datetime="2016-12-07">7</time></td>
			<td><time datetime="2016-12-08">8</time></td>
			<td><time datetime="2016-12-09">9</time></td>
			<td><time datetime="2016-12-10">10</time></td>
			<td><time datetime="2016-12-11">11</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-12">12</time></td>
			<td><time datetime="2016-12-13">13</time></td>
			<td><time datetime="2016-12-14">14</time></td>
			<td><time datetime="2016-12-15">15</time></td>
			<td><time datetime="2016-12-16">16</time></td>
			<td><time datetime="2016-12-17">17</time></td>
			<td><time datetime="2016-12-18">18</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-19">19</time></td>
			<td><time datetime="2016-12-20">20</time></td>
			<td><time datetime="2016-12-21">21</time></td>
			<td><time datetime="2016-12-22">22</time></td>
			<td><time datetime="2016-12-23">23</time></td>
			<td><time datetime="2016-12-24">24</time></td>
			<td><time datetime="2016-12-25">25</time></td>
		</tr>
		<tr>
			<td><time datetime="2016-12-26">26</time></td>
			<td><time datetime="2016-12-27">27</time></td>
			<td><time datetime="2016-12-28">28</time></td>
			<td><time datetime="2016-12-29">29</time></td>
			<td><time datetime="2016-12-30">30</time></td>
			<td><time datetime="2016-12-31">31</time></td>
			<td></td>
		</tr>
	</tbody>
</table>

```php
$section->calendar('2016-01-01', '2017-01-01');
```

```php
$section->calendar('2016-01-01', '2017-01-01', 'US');
```

```php
$section->calendar('2016-01-01', '2017-01-01', 6);
```

