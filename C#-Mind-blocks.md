[var vs Dynamic](https://www.c-sharpcorner.com/UploadFile/b1df45/var-vs-dynamic-keywords-in-C-Sharp/)

[Multithreadind](https://dotnettutorials.net/lesson/multithreading-interview-questions-answers/)

[FirstOrDefault vs. SingleOrDefault](https://www.c-sharpcorner.com/blogs/singleordefault-vs-firstordefault-in-linq)

<table class="math-table">
<tbody><tr>
<th style="background-color: #c6ebd9">ref keyword</th>
<th style="background-color: #c6ebd9">out keyword</th>
</tr>
</tbody><tbody>
<tr>
<td> Parameters should initialize before it pass to ref. while calling Method </td>
<td> No initialize parameters before it pass to out. while calling Method</td>
</tr>
<tr>
<td>Not necessary to initialize the value of ref before returning.</td>
<td>Necessary to initialize the value of a parameter before returning.</td>
</tr>
<tr>
<td>The passing of value through ref parameter is useful when the called method also need to change the value of passed parameter.</td>
<td>The declaring of parameter through out parameter is useful when a method return multiple values.</td>
</tr>
<tr>
<td>When ref keyword is used the data may pass in bi-directional. </td>
<td>When out keyword is used the data only passed in unidirectional.</td>
</tr>
</tbody>
</table>