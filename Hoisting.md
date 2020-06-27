## Hoisting

JavaScript voert veel dingen achter de schermen uit, en een daarvan wordt hoisting genoemd. Hoisting is een 'verborgen' gedrag en dus niet zichtbaar voor de meeste mensen, dit kan voor veel verwarring zorgen als je dit niet weet. De beste manier om na te denken over het gedrag van JavaScript-variabelen is om ze altijd te visualiseren als bestaande uit twee delen: een verklaring en een opdracht:


```javascript
var state;             // variable declaration
state = "ready";       // variable definition (assignment)

var state = "ready";   // declaration plus definition
```

In de bovenstaande code wordt eerst de variabel gedeclareerd en hierna wordt de waarde "ready" eraan toegevoegd. In de laatste coderegel zie je dat deze twee stappen gecombineerd kunnen worden tot 1 regel. JavaScript behandelt dit alsnog als twee afzonderlijke instructies, net zoals als in de eerste twee regels van het voorbeeld.


Elke variabele die binnen een bereik wordt gedeclareerd, die behoort tot dat bereik. Maar ongeacht waar variabelen binnen een bepaald bereik worden gedeclareerd, worden alle declaraties van de variabelen naar de top van hun bereik verplaatst (globaal of lokaal). Dit wordt hoisting (hijsen) genoemd, omdat de declaraties van variabelen naar de bovenkant van de scope worden gehesen. 


```javascript
console.log(state);   // output: undefined
var state = "ready";
```
Uit dit voorbeeld stukje code komt nu undefined omdat alleen de variabele gedeclareerd wordt achter de schermen door de hoisting van JavaScript maar dit zie je zelf niet.

```javascript
var state;           // moved to the top
console.log(state);   
state = "ready";     // left in place
```
Dit is dus hoe de code door javascript wordt gelezen.
De variabele state wordt als eerst gelezen door de hoisting van JavaScript.


## Bronnen: 
Gerchev, I. (2014, 2 december). Demystifying JavaScript Variable Scope and Hoisting. Geraadpleegd van https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/#:~:text=JavaScript%20has%20two%20scopes%20%E2%80%93%20global,function%20and%20any%20nested%20functions.