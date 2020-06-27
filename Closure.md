een Closure in JavaScript geeft je toegang tot de outer function’s scope van een inner function. De functie heeft dan toegang tot drie scopes, dit zijn de global scope, de scope van de omsluitende functie en zijn eigen functie scope die variabele definieert tussen de curly brackets. In JavaScript worden closures telkens gemaakt op het moment dat er een nieuwe functie wordt aangemaakt.

```javascript
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

Here we have two functions:
an outer function outer which has a variable b, and returns the inner function
an inner function inner which has its variable called a, and accesses an outer variable b, within its function body
The scope of variable b is limited to the outer function, and the scope of variable a is limited to the inner function.
Let us now invoke the outer() function, and store the result of the outer() function in a variable X. Let us then invoke the outer() function a second time and store it in variable Y.

## Bronnen

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 27 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4