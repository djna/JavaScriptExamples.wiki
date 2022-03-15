
# Objects, Prototypes and Classes

The reference article on [Object prototypes and this](https://corndel.atlassian.net/wiki/spaces/AC/pages/64520243/5+-+Object+Prototypes+and+this) also explores Objects, Prototypes and Classes.

JavaScript can treat any function as a constructor, we simply invoke it with the **new** keyword. 
However, this is most useful when the functions conform to certain patterns that exploit what **new** is doing.

Our objectives when calling new are:
1. Create an specific object with its own data items
1. Have that object share behaviour (methods) with other objects of the same "class". 
In more sophisticated cases we may wish to enable inheritance patterns, so that some objects extend or modify selected behaviours, let's start just by conforming to DRY, and enable objects to simply share some common functions.

```
    let Person = function (name) {
         this.name = name;
    }

    Person.prototype.greet = function () {
        console.log(`hello, my name is ${this.name}!`);
    }
  
    let dave = new Person("dave");
    dave.greet();

    let jon = new Person("jon");
    jon.greet();

    Person.prototype.farewell = function () {
        console.log(`Goodbye from ${this.name}!`);
    }

    dave.farewell();

    
```

## Checklist

* Using new to invoke function acting as constructor
* Setting attributes of constructed object
* Using function's Prototype to specify "methods" for constructed objects, which can be done **after** objects are created!
* ECMAScript class syntax


The section on ECMAScript 2015 (ES6) Classes shows a nicer syntax for setting up Objects with Prototypes. 
Before you use this capability, first ensure that you have understood using **new** with a function and how 
its prototype affects the created object.
The Zoo Exercise for this module provides nice opportunities for exploring objects and prototypes. 