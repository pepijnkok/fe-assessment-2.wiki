## Context

Context is altijd de waarde van het keyword 'this'. Dit is een verwijzing naar het object dat 'eigenaar' is van de momenteel uitgevoerde code of de functie waarnaar op dat moment wordt gekeken. De waarde van 'this' hangt dus ook af vanaf waar je het gebruikt in de code. Als je globaal 'this' gebruikt komt de waarde 'window' terug omdat dit het globale object is.

```javascript
console.log(this)
```

![Screenshot 2020-06-28 at 01 54 52](https://user-images.githubusercontent.com/59015908/85934433-6e3f8e00-b8e2-11ea-8cc9-2dad9d418bd6.png)

Als je 'this' in een ander object gebruikt i.p.v. het globale object window ziet het er uit als het volgende stukje code:

```javascript
function Pepijn(){
console.log(this)
}

new Pepijn();
```

![Screenshot 2020-06-28 at 02 04 51](https://user-images.githubusercontent.com/59015908/85934525-c1fea700-b8e3-11ea-9f80-7af418389d49.png)

Zoals je nu in de console ziet is dat Pepijn een object is. Je kan 'this' dus op verschillende manieren toepassen en gebruiken in verschillende contexten.



## Bronnen
Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786