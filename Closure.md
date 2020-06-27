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

In dit voorbeeld staan 2 functies:
Een outer function genaamd 'outer' die de variabele 'b' heeft, en de inner function teruggeeft.
Een inner function genaamd 'inner' die de variabele 'a' heeft en toegang heeft tot de outer variabele b binnen in de body van de function.

De scope van de variabele b is gelimiteerd tot de outer function en de scope van de variabele a is gelimiteerd tot de inner function.
Dit is een kort en simpel voorbeeld van hoe een Closure binnen in JavaScript werkt.


## Bronnen

Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 27 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4