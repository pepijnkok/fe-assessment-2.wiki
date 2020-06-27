JavaScript voert veel dingen achter de schermen uit, en een daarvan wordt hoisting genoemd. Hoisting is een 'verborgen' gedrag en dus niet zichtbaar voor de meeste mensen, dit kan voor veel verwarring zorgen als je dit niet weet. De beste manier om na te denken over het gedrag van JavaScript-variabelen is om ze altijd te visualiseren als bestaande uit twee delen: een verklaring en een opdracht:


```javascript
var state;             // variable declaration
state = "ready";       // variable definition (assignment)

var state = "ready";   // declaration plus definition
```

In de bovenstaande code wordt eerst de variabel gedeclareerd en hierna wordt de waarde "ready" eraan toegevoegd. In de laatste coderegel zie je dat deze twee stappen gecombineerd kunnen worden tot 1 regel. Javascript behandelt dit alsnog als twee afzonderlijke instructies, net zoals als in de eerste twee regels van het voorbeeld.


We weten al dat elke variabele die binnen een bereik wordt gedeclareerd, tot dat bereik behoort. Maar wat we nog niet weten, is dat ongeacht waar variabelen binnen een bepaald bereik worden gedeclareerd, alle declaraties van variabelen naar de top van hun bereik worden verplaatst (globaal of lokaal). Dit wordt hijsen genoemd, omdat de declaraties van variabelen naar de bovenkant van de scope worden gehesen. Merk op dat hijsen alleen de aangifte verplaatst. Alle opdrachten blijven staan. Laten we een voorbeeld bekijken:

```javascript
console.log(state);   // output: undefined
var state = "ready";
```

```javascript
var state;           // moved to the top
console.log(state);   
state = "ready";     // left in place
```







## Bronnen: 
Gerchev, I. (2014, 2 december). Demystifying JavaScript Variable Scope and Hoisting. Geraadpleegd op 27 juni, van https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/#:~:text=JavaScript%20has%20two%20scopes%20%E2%80%93%20global,function%20and%20any%20nested%20functions.