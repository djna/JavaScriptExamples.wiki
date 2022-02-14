# Types and Coercion

Reference: [Types and Type Coercion](https://corndel.atlassian.net/wiki/spaces/AC/pages/64585792/3+-+Types+and+Type+Coercion)

Study the code below. 

The function whatIs display information about its parameter. Predict the output in each case. 

Create a node application and run the code. Compare what happens with your expectation.
Refer to the article to explain any surprises.

```
function whatIs( theName, something) {
    let theType = typeof something;
    console.log(theName + " has type "  + theType + " and value " + something);
}

let x;
whatIs( "declared x", x );

x = 2;
whatIs( "numeric x", x );

let y = 4;
whatIs( "defined y", y);

x += y;
whatIs( "added y to x ", x );

y = "5";
whatIs( "redefined y", y);

x += y ;
whatIs( "added another y to x ", x );

o = { 
    myValue : 75, 
    valueOf: function () { 
        return this.myValue; 
    } 
};

x = 5;
x = 5 + o;
whatIs( "added an object to numeric x ", x );

whatIs( "whatis", whatIs );

``` 

## Checklist

* What are the 8 JavaScript types?
* Why is JavaScript described a dynamically typed language
* What happens when you create an arithmetic expression involving two different types?
* What is the difference between == and ===?

## Exercise

Attempt the exercise in the reference material.
