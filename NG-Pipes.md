In your component's template you can use multiple arguments by separating them with colons:
```JS
{{ myData | myPipe: 'arg1':'arg2':'arg3'... }}
```
From your code it will look like this:
```JS
new MyPipe().transform(myData, arg1, arg2, arg3)
```
And in your transform function inside your pipe you can use the arguments like this:
```JS
export class MyPipe implements PipeTransform { 
    // specify every argument individually   
    transform(value: any, arg1: any, arg2: any, arg3: any): any { }
    // or use a rest parameter
    transform(value: any, ...args: any[]): any { }
}
```