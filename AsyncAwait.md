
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


