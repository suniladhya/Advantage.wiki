## [Type Script](https://www.devglan.com/angular/typescript-tutorial) [[1]](https://tutorialzine.com/2016/07/learn-typescript-in-30-minutes)

    npm install -g typescript
    tsc -version

    # Will result in separate .js files: main.js worker.js.
    tsc main.ts worker.ts    

    # Compiles all .ts files in the current folder. Does NOT work recursively.
    tsc *.ts

    tsc main.ts --watch (hoat loading)

Typescript is a superset of javascript and it adds optional static typing to javascript.

Typescript is free and open-source programming language developed and maintained by Microsoft.Typescript compiles based on ES5 which is supported by all browsers.

## Interfaces:[DZone](https://dzone.com/articles/how-to-define-an-interface-in-typescript)
* To provide custom datat type
* To provide a structure that can be reused as data type
* Can contain property and unimplemented methods
* Can be implemented to a class
* Can extend a class
* Multiple interfaces can be implemented by interface

## Class:

Class is a logical entity that has variables and functions that are highly related to perform single operation. The difference between a class and an interface is that class can have implementation inside it whereas an interface does not have any implementation inside it. 

* Inheritance goes the same way as OOP Concept
    class Menu {
      // Our properties:
      // By default they are public, but can also be private or protected.
      items: Array<string>;  // The items in the menu, an array of strings.
      pages: number;         // How many pages will the menu be, a number.
    
      // A straightforward constructor. 
      constructor(item_list: Array<string>, total_pages: number) {
        // The this keyword is mandatory.
        this.items = item_list;    
        this.pages = total_pages;
      }
    
      // Methods
      list(): void {
        console.log("Our menu for today:");
        for(var i=0; i<this.items.length; i++) {
          console.log(this.items[i]);
        }
      }
    
    } 
    
    // Create a new instance of the Menu class.
    var sundayMenu = new Menu(["pancakes","waffles","orange juice"], 1);
    
    // Call the list method.
    sundayMenu.list();
## TypeScript Constructor
Constructor is used to instantiate a class.The declaration of a constructor is similar to a method without any return type.Following is the declaration of constructor for class defined above.

    constructor(name : string, age : number, gender : string) {
        this.name = name;
        this.age = age;
        this.gender = gender;
    }
## Access Modifier in Typescript
Access modifier is used to modify the access level of the variables and methods used inside any class.We have 3 different access modifiers in typescript - public, private and protected. By default all the members are public and tht's the reason we were able to initialize class variable from outside the class.

## Static Typing
A very distinctive feature of TypeScript is the support of static typing. This means that you can declare the types of variables, and the compiler will make sure that they aren't assigned the wrong types of values. If type declarations are omitted, they will be inferred automatically from your code.

## TypeScript Supports:
* Modularity
* Generics
* Enum
* Third Party Declaration
* NameSpaces
* Advanced Types and Type Guards
* Writing JSX in TypeScript


