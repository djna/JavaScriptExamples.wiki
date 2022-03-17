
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




