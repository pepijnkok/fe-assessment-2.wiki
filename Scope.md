De scope van een variabele wordt bepaald door de locatie van de variabelen verklaring en definieert het deel van het programma waar een bepaalde variabele toegankelijk is.

Scoping regels variëren van taal tot taal. Javascript heeft 2 scopes, de global en de local scope.

Elke variabele die buiten een functie wordt gedeclareerd, behoort tot de global scope en is daarom ook overal in de code toegankelijk. 
Elke functie heeft zijn eigen bereik en elke variabele die binnen die functie wordt gedeclareerd, is alleen toegankelijk vanuit die functie en alle geneste functies. Omdat lokaal bereik in JavaScript wordt gemaakt door functies, wordt het ook functiebereik genoemd. Als we een functie in een andere functie plaatsen, maken we een genest bereik.

```javascript
var test = "I'm global";

function testScope() {
  var test = "I'm local";

  console.log (test);     
}

testScope();           // output: I'm local

console.log(test);     // output: I'm global
```