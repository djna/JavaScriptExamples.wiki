# Scopes and Closures

The reference article on [Scopes and Closures](https://corndel.atlassian.net/wiki/spaces/AC/pages/64159803/4+-+Scopes+and+Closures)

## Var and Let

Make sure you understand the difference between var and let.
Which should you use?

```
var a;
console.log('The value of a is ' + a); 

console.log('The value of b is ' + b); 
var b;
 
let x;
console.log('The value of x is ' + x); 

console.log('The value of y is ' + y); 
let y;
```

## Scopes

This is intended to be "obvious" code, no tricks.

The key point is that there are independent scopes using
variables with the same name, hence these variables are independent.

Use a debugger to verify this.

```
let result = doWork(76);

console.log("result is " + result);

result = doWork(2);

console.log("result is " + result);

function doWork(workWith) {
 
    let x = 1 + workWith;
    if (x < 5) {
        x = doMoreWork(x);
    }  
    return x;  
}

function doMoreWork(workWith) {;
    let x = workWith * 5
    return x;
}

```

## Closures

This example builds on the previous one and exploits the concept of closures.

Set two breakpoints as indicated in the comments. 
When the breakpoints trigger examine the variables that are visible.
You should see the closure on the second breakpoint.

```
let result = doWork(76);

console.log("result is " + result);


result = doWork(2); // breakpoint here 

console.log("result is " + result);

function doWork(workWith) {
 
    let x = 1 + workWith;
    if (x < 5) {
          setTimeout( function() { 
            x = doMoreWork(x);   // breakpoint here
            console.log("We did more work " + x);
            return x;
           }, 5000);
    }
    
    return x;
    
}

function doMoreWork(workWith) {;
    let x = workWith * 5
    return x;
}

```

## Checklist

* var and hoisting
* let and const in block scope
* const applied to primitives, objects and arrays
* closures - variables used in callbacks

The article includes a section on Immediately Invoked Function Expressions (IIFEs). 
historically, IIFEs were widely used, but modern JavaScript makes less use of them.
You should be aware that IIFEs exist so that you can understand legacy code but don't spend too much time on the details.

Exercises 1 and 2 are important; it's worth spending some time here.

