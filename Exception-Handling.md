Why?
To Prevent the abnormal abnormal termination of Program execution.

Solution: Excetion Handling
Implementation : Try catch block

Use Case 1: Memory management even in the case of Exception
solution: Finally block

Nested Try catch block: Try catch bock inside the try block.
The exception is raised and handled in the inner catch block. And the outer catch block is not hit.
But the Outer Finally block Executes.

If the inner catch is not able to handle, than the outer Catch will handle the Exception.

```C#
try
{
     productArray[0] = productOne;
     productArray[1] = productTwo;
     productArray[2] = productThree;
     productArray[3] = productFour;
     try
     {
          Console.WriteLine("ProductID\tProductName\tPrice\t\tQuantityAvailable");
          Console.WriteLine("-----------------------------------------------------------------");
          for (int i = 0; i < productArray.Length; i++)
          {
               Console.WriteLine("{0, -10}\t{1}\t{2}\t\t{3}",
                     productArray[i].ProductId,
                     productArray[i].ProductName,
                     productArray[i].Price,
                     productArray[i].QuantityAvailable
                     );
          }
      }
      catch (NullReferenceException exObjOne)
      {
           Console.WriteLine("\nNo further details available...");
           Console.WriteLine("\nError message: " + exObjOne.Message);
           Console.WriteLine("Stack trace: " + exObjOne.StackTrace);
      }
      Console.WriteLine("-----------------------------------------------------------------");
}          
catch (Exception exObjTwo)
{
     Console.WriteLine("\nOuter catch block = No space to store the product details...");
}
finally
{
     Console.WriteLine("\nSize of the array = " + productArray.Length);
}        
```

The above is same as having a Method call

```C#
try
{
     productArray[0] = productOne;
     productArray[1] = productTwo;
     productArray[2] = productThree;
     productArray[3] = productFour;

     Execute();
 
     Console.WriteLine("-----------------------------------------------------------------");
}          
catch (Exception exObjTwo)
{
     Console.WriteLine("\nOuter catch block = No space to store the product details...");
}
finally
{
     Console.WriteLine("\nSize of the array = " + productArray.Length);
}        

Execute(){
    try
     {
          Console.WriteLine("ProductID\tProductName\tPrice\t\tQuantityAvailable");
          Console.WriteLine("-----------------------------------------------------------------");
          for (int i = 0; i < productArray.Length; i++)
          {
               Console.WriteLine("{0, -10}\t{1}\t{2}\t\t{3}",
                     productArray[i].ProductId,
                     productArray[i].ProductName,
                     productArray[i].Price,
                     productArray[i].QuantityAvailable
                     );
          }
      }
      catch (NullReferenceException exObjOne)
      {
           Console.WriteLine("\nNo further details available...");
           Console.WriteLine("\nError message: " + exObjOne.Message);
           Console.WriteLine("Stack trace: " + exObjOne.StackTrace);
      }
 
}
```
 
User Defined Exception

Throw and Throw ex




Multiple exception Handlers in Web API