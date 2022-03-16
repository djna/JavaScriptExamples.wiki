
# Objects, Prototypes and Classes

The reference article on [Object prototypes and this](https://corndel.atlassian.net/wiki/spaces/AC/pages/64520243/5+-+Object+Prototypes+and+this) also explores Object-Orientation and Classes.

JavaScript has a powerful mechanism for creating sets of objects that share behaviour. 
There are several different creation patterns. We will look at using **new** and then compare with Object.create().

# Constructor functions and "new"

JavaScript can treat any function as a constructor, we simply invoke it with the **new** keyword. 
However, this is most useful when the functions conform to certain patterns that exploit what **new** is doing.

Our objectives when calling new are:
1. Create an object with its own data items, these can be initialised with values taken from the arbitrary arguments to the constructor function.
1. Have that object share behaviour (methods) with other objects of the same "class". 
In more sophisticated cases we may wish to enable inheritance patterns, so that some objects extend or modify selected behaviours, let's start just by conforming to DRY, and enable objects to share some common functions.

Run the following code by creating a JavaScript file in VS Code and run in node.

```
    let Person = function (name) {
         this.name = name;
    }

    Person.prototype.getName = function () {
        return this.name;
    }
    Person.prototype.greet = function () {
       console.log(`hello, my name is ${this.getName()}!`);
    }
  
    let dave = new Person("dave");
    dave.greet(); 

    let jon = new Person("jon");
    jon.greet();  // set breakpoint and observe [[Prototype]] 
```



Observe:

* The constructor function takes a single parameter and we use that to initialise the object. 
When we invoke **new** an object is created and is used as the context for the constructor function
hence **this** refers to the object we are in the act of creating.

* We add the getName() and greet() methods to the Person function's prototype, this prototype being
used for all the created object's prototypes. Use the debugger to examine the prototypes.

The key idea here is that the same function definitions is reused across all constructed 
Person objects - we don't copy the function definitions, we refer to them.

# Dynamic Extension Exploiting Shared Protoypes

Extend the above example with this code.

```
    Person.prototype.farewell = function () {
        console.log(`Goodbye from ${this.getName()}!`);
    }

    dave.farewell(); // set breakpoint and observe [[Prototype]]
    jon.farewell();
 
```

We have added capabilities to objects that have already been created. 

# Over-riding The Shared Prototype

A common requirement is to create specialised Objects using enhanced versions of selected Object methods.
A business example: Gold Customers have a more sophisticated bonus calculation.

The JavaScript prototype mechanism allows us to over-ride the hierarchy of prototypes.

Add these lines of code to the end of your program.

```
    dave.getName = function () {
        return this.name.toUpperCase();
    }

    dave.farewell();  // compare with ...

    jon.farewell();   // this


```

Observe that the **dave** and **jon** objects now have different behaviour. 
Which behaviour would you expect if we created another new Person() object?

# Object.create()

Suppose that we want to create another object sharing the newly modified **dave**, effectively "inherit" 
from Dave rather than from Person().
JavaScript provides an Object.create() method. There are several ways to use this method, we will focus
on deriving a new object from an existing object.

Add these lines of code

```
    // create object with the same prototype as dave 
    let youngDave = Object.create(dave);
    youngDave.name = "youngDave";

    youngDave.farewell();

```

In general, we can use Object.create() with any prototype

```
    let youngJon = Object.create(Person.prototype);
    youngJon.myName = "youngJon";

    youngJon.farewell();

```

So the difference from using **new** is that we don't have automatic invocation of a constructor function, 
we establish an object with a specified prototype, and then need to initialise its attributes. 
We could reasonably define an initialisation method that would perform this initialisation.


```
    dave.init = function (name, age) {
        this.initPerson(name);
        this.age = age;
    }

    let youngDave = Object.create(dave);
    youngDave.init("youngDave", 64);

    youngDave.farewell();
```

The Zoo Exercise for this module provides nice opportunities for exploring object creation and prototypes. 

## Checklist

* Using new to invoke function acting as constructor
* Setting attributes of constructed object
* Using function's Prototype to specify "methods" for constructed objects, which can be done **after** objects are created!
* Using Object.create() with a separate init() function.


The section on ECMAScript 2015 (ES6) Classes shows a nicer syntax for setting up Objects with Prototypes. 
Before you use this capability, first ensure that you have understood the **new** and **Object.create()** material.
