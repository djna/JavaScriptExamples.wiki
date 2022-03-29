# Promises

Reference material here: [Asynchronous Work](https://corndel.atlassian.net/wiki/spaces/AC/pages/69795916/7+-+Asynchronous+JavaScript)

[Presentation here](https://github.com/djna/JavaPresentations/blob/main/Ongoing/JavaScript/OngoingJS-7-FurtherJavaScript-Promises.pptx).

If the concepts explored below are already familiar you can practice using the techniques in this [Select a Quote Exercise](PromisesExercise)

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
* What happens if you don't resolve or reject the promise?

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
1. Experiment with Promise.allSettled(); how can code in then() distinguish between resolved and rejected promises?
1. What does Promise.race() do? How could you use Promise.race to implement a timeout for a promise.

As an extension: how could you you wait for, say, 3 of 5 promises to resolve?

## Chaining Promises - dependent work

It is quite common to need the result from one piece of asynchronous work as input for the next.

Each resolved promise delivers its result to the then() callback. The code snippet shows that
the then() code can either:

1. Create a new promise, perhaps using the received result
1. or, simply return a value (this can be a primitive or an object). In this case the Promise library
create a new promise containing the return value, and so we can create a chain of then() calls.

Make sure you understand this snippet

```
let firstStep =  makePromise(10);

firstStep.then(
    ( firstResult ) =>  { return makePromise(firstResult.value); }
).then(
    (secondResult) => { 
        console.log("chain result: ",secondResult);
        return secondResult;
    }
).then(
    (chainResult) => console.log("chain result 2: ", chainResult)
).catch( 
    ( caught ) => console.log("promise chain failed, caught: ", caught)
);

function makePromise(waitFor){
    let thePromise = new Promise(
          ( resolve, reject ) => {
              if ( waitFor > 500 ){
                   reject("not valid");
              }

              setTimeout(
                  () => resolve( { value: waitFor * 10 } )
               ,waitFor);
              }
          
    );
    return thePromise;
}

```

Extensions:

What happens if any of the promises in the chain are rejected? 
Experiment with adding a rejection handler callback in the then

```
.then(
    (result) => console.log("result: ", result),
    (reason) => console.log("rejection: ", reason),
)
```

## Chaining Promises - then() responsibilities

Add another then() into the chain

```
.then(
    (nextChainResult) => console.log("chain result 3: ", nextChainResult)
)
```

why does this not show anything useful? Hint: what does console.log() return?

## this and Model

The previous examples have passed data down the chain of promises and then() functions. 
Another approach is to maintain a data "Model"; each promise/then updates a shared model.
We exploit arrow functions so that any then() function is called with **this** referencing
an object where the mode can be maintained. 

```

let worker = {
    first: null,
    second: null,

    doWork: function (startWith) {
        let firstStep = this.makePromise(startWith);

        firstStep.then(
            (firstResult) => {
                this.recordFirstResult(firstResult);
                // we can still pass data down the chain
                return this.makePromise(firstResult.value);
            }
        ).then(
            (chainResult) => {
                this.second = chainResult;
            }
        ).then(
            () => this.showStatus()
            
        ).catch(
            (caught) => console.log("promise chain failed, caught: ", caught)
        );
    },

    recordFirstResult: function (result){
        this.first = result;
    },

    showStatus: function(){
        console.log("Status first: ", this.first, ", second: ", this.second);
    },

    makePromise: function (waitFor) {
        let thePromise = new Promise(
            (resolve, reject) => {
                if (waitFor > 500) {
                    reject("not valid");
                }

                setTimeout(
                    () => resolve({ value: waitFor * 10 })
                    , waitFor);
            }

        );
        return thePromise;
    }
}

worker.doWork(7);

```

# Promise/then and Asynch/Await

That core of the previous example is this comparatively simple worker function.
We claim that the intended sequence of processing is relatively clear.

```
doWork: function (startWith) {
        let firstStep = this.makePromise(startWith);

        firstStep.then(
            (firstResult) => {
                this.recordFirstResult(firstResult);
                return this.makePromise(firstResult.value);
            }
        ).then(
            (chainResult) => {
                this.second = chainResult;
            }
        ).then(
            () => this.showStatus()
            
        ).catch(
            (caught) => console.log("promise chain failed, caught: ", caught)
        );
    },

```

However, we can do better! 
Using an async function and await we can remove the then() callbacks
and reduce our code to a clear expression of our intent.


```
 doWork: async function (startWith) {
        
        let firstResult = await this.makePromise(startWith);
        this.recordFirstResult(firstResult);

        let secondResult = await this.makePromise(firstResult.value);
        this.second = secondResult;

        this.showStatus();    
    },

  // error handling moved to caller
  worker.doWork(7).catch(
    (error) => console.log("doWork failed: ", error)
  );

```

The next article in this series digs into Async/Await. 

[This MDN article](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await)
 explains the async/await programming model




