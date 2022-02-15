# Select a Quote

Our scenario is that a business needs to place an order for some work.
The business asks for quotations from suppliers for that piece of work. 
Some suppliers will provide a quotation, some will refuse.
The business the selects one of the supplied quotations and places the order. 

We have provided a skeleton of the implementation, assuming that you are in some suitable
working directory, and you want to work in a subdirectory called quoteme

```
 git clone https://github.com/djna/JavaScriptExamples.git --single-branch -b QuoteMeStart quoteme
 cd quoteme
 ls
```

This should show

```
QuoteMe.mjs	package.json	services
```

You can then open this folder in VS Code. 

Study the skeleton, note the use of modules. The main application is in the QuoteMe.msj modules
and it makes use of service modules in the services sub directory.

The application can be launched with

```
node QuoteMe.mjs
```

And currently will not do very much, however there are comments explaining what you need to change.
The major implementation is in orderProcess.mjs, this is where you manage the asynchronous activities.

## Task

Your task is to complete the code so that the business process is seen to run from end-to-end.
If we had more time we would create a UI to see the process, for this exercise will simply log some messages to console.
