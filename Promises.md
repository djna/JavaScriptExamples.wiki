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

### Learning point: then() returns a promise, all promises need error handling to deal with rejections.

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

Modify the code to reject the promise.


## Chaining Promises - then() responsibilities

## Waiting for Multiple Promises

