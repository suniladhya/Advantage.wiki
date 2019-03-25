## [Type Script](https://www.devglan.com/angular/typescript-tutorial)

    npm install -g typescript
    tsc -version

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

TypeScript Constructor
Constructor is used to instantiate a class.The declaration of a constructor is similar to a method without any return type.Following is the declaration of constructor for class defined above.

    constructor(name : string, age : number, gender : string) {
        this.name = name;
        this.age = age;
        this.gender = gender;
    }
## Access Modifier in Typescript
Access modifier is used to modify the access level of the variables and methods used inside any class.We have 3 different access modifiers in typescript - public, private and protected. By default all the members are public and tht's the reason we were able to initialize class variable from outside the class.

