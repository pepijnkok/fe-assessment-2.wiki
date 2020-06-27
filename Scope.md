De scope van een variabele wordt bepaald door de locatie van de variabelen verklaring en definieert het deel van het programma waar een bepaalde variabele toegankelijk is.

Scoping regels variëren van taal tot taal. Javascript heeft 2 scopes, de global en de local scope.

Elke variabele die buiten een functie wordt gedeclareerd, behoort tot de global scope en is daarom ook overal in de code toegankelijk. 
Elke functie heeft zijn eigen scope en elke variabele die binnen deze functie wordt gedeclareerd is dus ook alleen toegankelijk vanuit deze functie en alle geneste functies. Omdat de local scope in JavaScript gemaakt wordt door functies, wordt het ook de function scope genoemd. Als  een functie in een andere functie wordt geplaatst, dan wordt er gebruik gemaakt van de nested scope.

```javascript
var test = "I'm global";

function testScope() {
  var test = "I'm local";

  console.log (test);     
}

testScope();           // output: I'm local

console.log(test);     // output: I'm global
```

Bij dit voorbeeld kan je duidelijk zien wanneer een functie global scope is of wanneer deze local scope is.

## Bronnen: 
Gerchev, I. (2014, 2 december). Demystifying JavaScript Variable Scope and Hoisting. Geraadpleegd op 27 juni, van https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/#:~:text=JavaScript%20has%20two%20scopes%20%E2%80%93%20global,function%20and%20any%20nested%20functions.