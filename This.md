# Objects and "this"


The reference article on [Object prototypes and this](https://corndel.atlassian.net/wiki/spaces/AC/pages/64520243/5+-+Object+Prototypes+and+this) - Note that this article also introduces prototypes and classes, [study those sections next](Prototypes).

This example code explores how the meaning of **this** within a function depends entirely on how the function is invoked,
rather than the context in which the function is declared - functions are not "owned" by objects.

```
myName = "a global";

hello = function(who) {
    console.log("Hello " + who + " I am " + this.myName);
}

// 1). 4 different ways to call in a global context
hello("dave");

globalThis.hello("bill");

hello.call(globalThis, "jan");

var helloGlobal = hello.bind(globalThis, "rachel");
helloGlobal();

// 2). one more; "partial": specificy this now, but provide parameter later

var helloGlobalPartial = hello.bind(globalThis);
helloGlobalPartial("Late Arrival");

// 3). call in context of an object
var xxx = {
    greeter : hello,
    myName : "Mr X"
}

var yyy = {
    greeter : hello,
    myName : "Ms Y",
    thex : xxx
}

xxx.greeter("Arthur");
hello.call(xxx, "Brian");

yyy.greeter("Chris");

// 4). note that last item in nested reference gives the this
yyy.thex.greeter("Derek");

// 5). we can bind y's greeter to x's data!
helloInYBoundToX = yyy.greeter.bind(xxx);
helloInYBoundToX("Ermintrude");

```

## Checklist

* the globalThis variable, portability between node and browser
* **this** depends on calling context
* Using call() to specify a context
* Using bind() to create a callback function with a specified context
* Arrow functions, especially their use as callbacks with **this**

The section on ECMAScript 2015 (ES6) Classes is interesting, but less important than **this** and arrow functions.

The Exercise for this module provides nice opportunities for exploring objects and prototypes. 


