[var vs Dynamic](https://www.c-sharpcorner.com/UploadFile/b1df45/var-vs-dynamic-keywords-in-C-Sharp/)
| [Multithreadind](https://dotnettutorials.net/lesson/multithreading-interview-questions-answers/)
| [FirstOrDefault vs. SingleOrDefault](https://www.c-sharpcorner.com/blogs/singleordefault-vs-firstordefault-in-linq)
| [Abstract Class](http://csharp-video-tutorials.blogspot.com/2013/09/part-3-why-and-when-should-we-use.html)
| [IEnumerable & IQueryable](https://www.c-sharpcorner.com/UploadFile/a20beb/ienumerable-vs-iqueryable-in-linq/)
| [MVC Routing](https://stackoverflow.com/questions/25134587/how-does-iis-server-identify-that-request-is-mvc-request)
| [SQL Locks](https://www.sqlshack.com/locking-sql-server/)
## Interface
Interface is like a class but has no implementation. It only contains definitions of events, methods and properties.
* Standardisation of vocabulary (uniformity across projects even when multiple developer work in parallel)
* Decoupling

## Update Lock and Exclusive [Lock](https://www.sqlshack.com/locking-sql-server/)

When Exclusive Lock is on any processes no other lock can be placed on that row or table. Every other process have to wait till Exclusive Lock is complete its tasks.

Update Lock is kind of Exclusive Lock except it can be placed on the row which already have Shared Lock on it. Update Lock reads the data of row which has Shared Lock, as soon as Update Lock is ready to change the data it converts itself to Exclusive Lock.

## Thread Pool
The cost of instantiating a managed thread is higher than reusing a free thread. In .NET, a thread pool is helpful to reuse the free threads. A thread pool is a collection of background threads.created by a system and are available to perform any task when required.

When a program requires an extra thread, it is more efficient to use available free threads from a thread pool because it can save the cost of creating a thread. 
And when a thread completes its execution, it can go back to the threadpool so other programs can reuse the same thread again.

NET has implemented its own definition of thread pool through the ThreadPool class. It has a method, QueueUserWorkItem, which helps to queue the execution of available threads in a thread pool.

## Events
An Event declaration adds a layer of abstraction and protection on the delegate instance. This protection prevents clients of the delegate from resetting the delegate and its invocation list and only allows adding or removing targets from the invocation list.
## IEnumerable & IQueryable
* IEnumerable and IQueryable are used for data manipulation in LINQ from the database and collections.
### Differences
* IEnumerable
  * IEnumerable exists in the System.Collections namespace.
  * IEnumerable is suitable for querying data from in-memory collections like List, Array and so on.
  * While querying data from the database, IEnumerable executes "select query" on the server-side, loads data in-memory on the client-side and then filters the data. 
  * IEnumerable is beneficial for LINQ to Object and LINQ to XML queries.
* IQueryable
  * IQueryable exists in the System.Linq Namespace.
  * IQueryable is suitable for querying data from out-memory (like remote database, service) collections.
  * While querying data from a database, IQueryable executes a "select query" on server-side with all filters.
  * IQueryable is beneficial for LINQ to SQL queries.

_ "While querying data from a database, IQueryable executes a "select query" on server-side with all filters." , and "While querying data from the database, IEnumerable executes "select query" on the server-side, loads data in-memory on the client-side " here server side still refers DATABASE and client side refers IN MEMORY(execution our CSHARP code)_

_Performance Wise, use IQuerable for remote data sources and IEnumerable for In memory collections _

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
When ever any operation is performed, A set of tasks are performed sequentially.

when tasks are independent of each other, than we can take advantage of ASYNC. 

## Worker Thread..Thread.join()..Asynchronous Operation
**Note:**_Asynchronous implementation is very easy with tasks, and async & await keywords._
[1](http://csharp-video-tutorials.blogspot.com/2016/11/c-wait-for-thread-to-finish-without.html) 
```C#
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

https://stackoverflow.com/questions/55984/what-is-the-difference-between-const-and-readonly-in-c

Apart from the apparent difference of

having to declare the value at the time of a definition for a const VS readonly values can be computed dynamically but need to be assigned before the constructor exits.. after that it is frozen.
const's are implicitly static. You use a ClassName.ConstantName notation to access them.
There is a subtle difference. Consider a class defined in AssemblyA.
```C#
public class Const_V_Readonly
{
  public const int I_CONST_VALUE = 2;
  public readonly int I_RO_VALUE;
  public Const_V_Readonly()
  {
     I_RO_VALUE = 3;
  }
}
```