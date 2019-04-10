[var vs Dynamic](https://www.c-sharpcorner.com/UploadFile/b1df45/var-vs-dynamic-keywords-in-C-Sharp/)
| [Multithreadind](https://dotnettutorials.net/lesson/multithreading-interview-questions-answers/)
| [FirstOrDefault vs. SingleOrDefault](https://www.c-sharpcorner.com/blogs/singleordefault-vs-firstordefault-in-linq)
| [Abstract Class](http://csharp-video-tutorials.blogspot.com/2013/09/part-3-why-and-when-should-we-use.html)
## Abstract class
An abstract class, when want to move the common functionality of 2 or more related classes into a base class and when, we don't want that base class to be instantiated. 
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

## Async and Await
Async and await Keyword are used to create Asynchronous Methods.

* Async Keyword identifies a method as Asynchronous Method.
* Await Specifies the Suspension point.

Await keyword signals that the async method can't continue until the awaited process is complete.

**Note:** _The absence of await key word doesn't cause a compiler Error_

```
private int Count(){
 int count = 100;
 Thread.sleep(5000);
 return count;
}

private async void btn_click(object sender,EventArgs e){
 Task<int> task = new Task(Count);
 Task.Start();
 lbl.Text = "Processing File... Please Wait.";
 int count  = await task;
 lbl.Text = count.ToString() + "Character..";
}
```
## Worker Thread..Thread.join()..Asynchronous Operation
**Note:**_Asynchronous implementation is very easy with tasks, and async & await keywords._
[1](http://csharp-video-tutorials.blogspot.com/2016/11/c-wait-for-thread-to-finish-without.html) 
```
int characterCount = 0;

private void btnProcessFile_Click(object sender, EventArgs e)
{
    Thread thread = new Thread(() =>
    {
        characterCount = CountCharacters();
        // Action delegate points to SetLabelTextProperty method
        // Signature of SetLabelTextProperty() method should match
        // with the signature of Action delegate
        Action action = new Action(SetLabelTextProperty);
        this.BeginInvoke(action);
    });
    thread.Start();

    lblCount.Text = "Processing file. Please wait...";
}

private void SetLabelTextProperty()
{
    lblCount.Text = characterCount.ToString() + " characters in file";
}
```

