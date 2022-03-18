
# Asynch Await

We have seen that code written with Async/Await is probably more readable that direct use of Promises.
Let's dig into this in a little more detail. 
Async and Await are "syntactic sugar" around Promises, the fundamental Promise idioms are still being
used but we need to write less code - it's only sugar, but it is very sweet!

The Async/Await model is mostly about simplifying the **then()** chains. We will often create our own promises
and we will usually work with existing code that gives us promises. So let's start with a couple of 
Promise-based functions and a **then()** chain that uses them. We'll then convert this chain to use
aync/await.

```
function doWork() {
    able(10).then( (a) => baker (a.value) )
       .then( (b) => console.log("result ", b) )
       .catch( (e) => console.log("Error", e));
}

doWork();

function able( aIn ){
    if ( aIn <= 0 ){
        return Promise.reject("able needs positive numbers");
    } else {
        return Promise.resolve( { name: "able", value: aIn * 23 });
    }
}

function baker( bIn ){
    let thePromise = new Promise(
        ( resolve, reject ) => 
            
            setTimeout(
                () => {
                    if ( bIn > 100){
                        resolve( { name:"baker", value: bIn % 7 } );
                    } else {
                        reject("baker needs values bigger than 100");
                    }
                }
             , 1000      
       )
    );

  return thePromise;
}
```

Run the code and check that you understand it. Adjust it so that baker() succeeds.
Note that the able() and baker() functions do not themselves use async/await; we
could think of them as legacy code that we shall not modify.

Now convert then **then()** code to use await. Start by replacing

```
function doWork() {
    able(10).then( (a) => baker (a.value) )
       .then( (b) => console.log("result ", b) )
       .catch( (e) => console.log("Error", e));
}
```

with this (broken) code - the idea is good but we will need to fix a couple of details.

```
function doWork() {
    let a = await able(10);
    let b = await baker(a.value);
    console.log("result ", b) ;
}
```

Note the (unhelpful) error that you get when you run this code.
There are two ways to fix this. First, simply annotate the function doWork() 
with the async keyword.

```
async function doWork() {
    let a = await able(10);
    let b = await baker(a.value);
    console.log("result ", b) ;
}
```

So, the basic rule is: if you want to use await, then you must be in a function annotated with **async**.
We have a second issue with the above code - we have yet to add the **catch()** function, but first
a minor curiosity: copy the body of doWork() to the top level and remove the call to doWork().

```
async function doWork() {
    let a = await able(10);
    let b = await baker(a.value);
    console.log("result ", b) ;
}

//doWork();

let a = await able(10);
let b = await baker(a.value);
console.log("result ", b) ;

```

Note that this code runs - await can be used at the top level of a program, effectively there is an implicit async
at this level. This is to support some interesting scenarios when importing modules that export Promises.
If you're curious there are more details [here](https://github.com/tc39/proposal-top-level-await)

# Async Function - More Detail

Before we get back to Error Handling and catch() let's look at async functions in more detail.
Revert your code to its original form, using the doWork() function and 
adjust it so that doWork() returns the value from baker().

```
async function doWork() {
    let a = await able(10);
    let b = await baker(a.value);
    console.log("result ", b) ;
    return b;
}

let workResult = doWork();

console.log("Work result ", workResult) ;
```

Before you run this code, what do you expect to see? 
Now run it. Did you see what you expected? If not explain it.
Our intent is to print out the final "Work result", which
currently does not happen. Fix it.

# Summary

Our conclusion is that **async** Functions Return Promises and these in turn can be **await**ed.
Now back to error handling.

# Error Handling

Adjust the code to make baker() fail.

```
async function doWork() {
    let a = await able(1);
    let b = await baker(a.value);
    console.log("result ", b) ;
    return b;
}

let workResult = doWork();
```

What happens. Think about how you would fix this.

We would adopt some combination of two approaches:

1. Require that the caller of doWork() handle errors
1. Handle problems inside doWork() - ensure that our caller gets a useful result.

# The Caller Handles Errors

As doWork() is returning a promise we can add a catch()

```
let workResult = await doWork().catch( e => console.log("catch after call", e));

console.log("Work result ", workResult) ;

``` 

If you run this you see the error gracefully reported but we still have a problem 
because workResult does not receive a useful value.

A better idiom seems to be two wrap the top level call in a try/catch

```
try {
   let workResult = await doWork();
   console.log("Work result ", workResult) ;
} catch(e) {
     console.log("catch after call", e); 
};
```

In a UI we could display a helpful error message to the user in the catch block.

This gives us an idiom that is plausible at the top level: 

1. The Worker function returns a promise that when resolved gives a result (maybe a primitive value, maybe an object)
and this result may contain additional status information that the Caller will need to interpret.
1. If the Worker's promise rejects we handle those errors in a Catch. The caught error should contain enough information
to allow suitable feedback to a user or logging for serviceability. The Worker can throw Exceptions for any reason
but often this may simple be because an **await**ed function calls, such as baker(), fails. 

We do still have one other issue: what level of Error Handling should happen inside the Worker?

# Error Handling Within an async Function

In this article we are using the term **worker function** to mean a function implementing some logic by "orchestrating"
a sequence of calls to possibly asynchronous function. We orchestrate by patterns such as

* using the results of one call as input to another  
* using the results of one call to decide which calls to make next
* waiting for the results of several parallel calls and then combining those results

A worker function has these key responsibilities:

1. Ensure that responses are complete and consistent - 
it may be reasonable to partially fulfil an order so long as the caller can determine what is fulfilled and what is not.
1. If data is updated the resulting state must be consistent. For example we should not take the payment for an order and 
fail to ship the order.
1. The Worker must conform to any serviceability requirements, for example logging errors when intermediary steps fail.

Fulfilling those responsibilities requires that we can detect and process errors at any **await**ed step. 

In pseudo-code:

    result = await stepOne();
    if ( result is bad ) 
        log information
        any "repair" processing
        add information to worker response so that caller can understand what happened
     else
        use the good result

     return response including status information and details of any error

One approach to handling errors within the worker is to add a catch to the **await**ed call

```
    let b = await baker(a.value).catch( e => console.log("catch after call", e));

    if ( b === undefined ) {
         // recovery processing
    } 

    return b;

```

This approach gives us the serviceability logging and the possibility to take 
different processing paths for success and failure of baker(); We could achieve
the same effect with a try/catch block; make a judgement call as to which approach
is more readable and whether the overhead of try/catch is significant.

We have one further requirement; to return error information to the caller. 
This leads to an interesting idiom, where our async functions return an array
containing any error and the expected response object. 
The node module **await-to.js** supports this idiom.

## Using await-to Within the Worker

Install the module:

```
   npm i await-to-js --save
```

The import the module.

```
import to from 'await-to-js';
// convenience 
let myto = to.default;
```

We need to use the to.default() function. 
I've not found a better way to do that in a module than use the convenience variable **myto**

Our code can now look like this:

```
async function doWork() {
    let err, a, b;

    [err, a] = await myto (able(1) );

    if ( a ) {
        [err, b] = await myto(baker(a.value));
    }

    if (err){
        console.log("FFDC error: ", err)
        // could attempt some alternative processing here
        // or simple propogate the error
        throw err;
    } 
  
    console.log("recovery processing here")
    
    return b;
}

try {
   let workResult = await doWork();
   console.log("Work result ", workResult) ;
} catch(e) {
     console.log("catch after call", e); 
};
```

Note that all methods using await-to return an array, the first element being the error.
It may seem odd to put the error first, but this allows us to return an indefinite number 
of success elements following the error. 
a typical idiom is:

```
    let [err, result ] = await myto( someFunction() );
    if ( err ) {
        // error processing
    } else {
        // add process result
    }

```

There is a school of thought that says that try/catch should not be used for communicating
expected errors and therefore we should instead also use the await-to idiom when invoking the Worker.

## Using await-to In The Caller


```
    async function doWork() {
        let err, a, b;

        [err, a] = await myto (able(1) );

        if ( a ) {
           [err, b] = await myto(baker(a.value));
        }

        if (err){
            console.log("FFDC error: ", err)
            // could attempt some alternative processing here
            // or simply propagate the error
            return [err];
         } 
  
        console.log("recovery processing here")
    
        return [err, b];
    }

    try {
        let [err, workResult] = await doWork();
        if ( err ) {
           console.log("Worker failed ", err) ;
        } else {
           console.log("Work result ", workResult) ;
       }
    } catch(e) {
       console.log("catch after call", e); 
    };
```

Notes:

* The error case returns **[ err ]**; the caller is expecting an array and so we must provide one.
* The caller should check the err case before using the result. This does make the code more verbose
and is somewhat more error-prone; the caller may forget that check.
