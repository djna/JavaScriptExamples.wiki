# Promises

Reference material here: [Asynchronous Work](https://corndel.atlassian.net/wiki/spaces/AC/pages/69795916/7+-+Asynchronous+JavaScript)

These snippets cover the responsibilities of the code creating Promises and the code responding to the outcome of the Promise. We build towards a scenario where responses from some Promises fire additional work and an overall result is assembled.

## Using a Resolved Promise

Simple scenario using a "static" Promise that has already resolved - imagine instead that 
this is the result of a REST call.
Note: several independent pieces of work from the same Promise.

```
let promiseOne = Promise.resolve( { name: "able", value: 98});

promiseOne.then(
    ( result ) => console.log("promiseOne: ", result)
);

promiseOne.then(
    ( goodResult ) => console.log("promiseOne, success: ", goodResult),
    ( rejected ) => console.log("promiseOne, reject: ", rejected)
);

promiseOne.catch( 
    ( caught ) => console.log("promiseOne, caught: ", rejected)
);
```

Modify the code the create a rejected Promise. What happens? Why? Fix it!

### Learning point: 
then() returns a promise, all promises need error handling to deal with rejections.

## Creating a Promise and Resolving It

```
let promiseTwo = makePromise(100);

promiseTwo.then(
    ( result ) => console.log("promiseTwo: ", result)
).catch( 
    ( caught ) => console.log("promiseTwo, caught: ", caught)
);

function makePromise(id){
    let thePromise = new Promise(
          ( resolve, reject ) => {
              // call either resolve or reject            
              resolve( { value: id} );
          }
    );
    return thePromise;
}
```

Extensions:
* Modify the makePromise method to reject the promise.
* What happens is you don't resolve or reject the promise?

### Learning point
Promises have no builtin concept of "timeout", if you are the creator of a Promise you must ensure that
it always resolves or rejects, otherwise it's probably a broken promise.

## Promises started independently

The snippet below represents two pieces of asynchronous work that can run in parallel.
It can be efficient to start them both before considering the result processing.

```
// start the work
let promiseA = makePromise(10);
let promiseB = makePromise(20);

// gather both results
promiseA.then(
    ( aValue ) => {
        promiseB.then(
            // note aValue accessible in closure
            (bValue) => processBoth(aValue, bValue)
         )
    }
).catch( 
    ( caught ) => console.log("promiseTwo, caught: ", caught)
);

function processBoth(a, b){
    console.log( "a = ", a, "b = ", b )
}

function makePromise(waitFor){
    let thePromise = new Promise(
          ( resolve, reject ) => 
              setTimeout(
                  () => resolve( { value: waitFor * 10 } )
               ,waitFor)
          
    );
    return thePromise;
}
```

Although the above works, it is clumsy and tends towards callback-hell as the number of 
promises increases.

The Promise library offers mechanisms to wait for some or all of a set of Promises.

This example shows how Promise.all() allows us to wait for the completion of all
of an array of promises - the results are delivered as an array.

```
let independentPromises = [ 
    makePromise(10), 
    makePromise(20),
    makePromise(45)
]

let promiseAll = Promise.all( independentPromises );

promiseAll.then(
    ( results ) => processMany(results)
).catch( 
    ( caught ) => console.log("promiseTwo, caught: ", caught)
);

function processMany(results){
    let total = 0
    total = results.reduce( 
        ( oldTotal, currentResult) => oldTotal + currentResult.value, total
    )
      
    console.log("Total: " + total);
}

// makePromise() implemented as before
```

Experiment:

1. What happens when one of the promises is rejected?
1. How might Promise.allSettled() help us deal with that case?
1. What does Promise.race() do?

## Chaining Promises - then() responsibilities

## Waiting for Multiple Promises

