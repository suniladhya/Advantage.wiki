[[1]](https://www.syncfusion.com/blogs/post/angular-promises-versus-observables.aspx)
Observable is a wrapper around a data source, i.e. some stream of data.
They are used for asynchronous data.

Promise:
<table><tbody><tr><td style="width: 312px;"><strong>Observables</strong></td><td style="width: 312px;"><strong>Promises</strong></td></tr><tr><td style="width: 312px;">Emit multiple values over a period of time.</td><td style="width: 312px;">Emit a single value at a time.</td></tr><tr><td style="width: 312px;">Are lazy: they’re not executed until we subscribe to them using the subscribe() method.</td><td style="width: 312px;">Are not lazy: execute immediately after creation.</td></tr><tr><td style="width: 312px;">Have subscriptions that are cancellable using the unsubscribe() method, which stops the listener from receiving further values.</td><td style="width: 312px;">Are not cancellable.</td></tr><tr><td style="width: 312px;">Provide the map for forEach, filter, reduce, retry, and retryWhen operators.</td><td style="width: 312px;">Don’t provide any operations.</td></tr><tr><td style="width: 312px;">Deliver errors to the subscribers.</td><td style="width: 312px;">Push errors to the child promises.</td></tr></tbody></table>

```JS
 <e-series-collection>
      <e-series [dataSource]='chartData' type='Spline' xName='year' yName='sales'> </e-series>
  </e-series-collection>`
 
export class AppComponent  {
 
  public chartData: Data[];
  constructor(private dataService: DataService) { 
 
  }
  new Promise((resolve, reject) => 
                   {
                    resolve(this.dataService.getData())
                   }
              ).then((value : Data[]) => 
                    this.chartData = value
              ).catch((err) => 
                     this.chartData = null
              );   
}
```
```JS
this.Obs = new Observable((observer) => {
             observer.next(this.dataService.getData(true));
             setInterval(() => {
               observer.next(this.dataService.getData(false));
              }, 1000)
          });

```
