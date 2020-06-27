##  Progressive Enhancement
 
Niet elke website werkt in elke browser of op elk device. Dit zorgt ervoor dat sommige website's onbruikbaar kunnen worden door de grote hoeveelheid errors in oudere browsers of devices. 

Progressive Enhancement (PE) is het principe om te beginnen met een solide basis en er vervolgens verbeteringen aan toe te voegen als je weet dat bepaalde gebruikers deze verbeterde ervaring aankunnen. Hierdoor blijft de solide basis altijd bruikbaar en voor de nieuwere browsers en devices zal er een betere ervaring beschikbaar zijn.

PE verschilt heel erg van Graceful Degradation (GD) doordat GD de weg van complexiteit naar eenvoudigheid is. PE is de weg van eenvoudigheid naar complexiteit. PE wordt als een betere methode beschouwd dan GD omdat het in de solide basis al een groter aantal potentiële problemen te behandelen heeft en gelijk kan oplossen.

![image](https://user-images.githubusercontent.com/59015908/85931127-53f5b800-b8c2-11ea-9f09-3eff4bcc44f9.png)
In deze afbeelding is het principe mooi uitgebeeld. De HTMl is de solide basis, hierna komt de css als een mooi laagje over de website heen. En tenslotte komt de javascript als de finishing touch.


Ik heb hier onderzoek naar gedaan en ik kwam er al snel achter dat veel website niet werken zonder javascript, hier zijn enkele voorbeelden:

![Screenshot 2020-06-27 at 22 20 40](https://user-images.githubusercontent.com/59015908/85931499-1e060300-b8c5-11ea-85a8-c40b2f5224fd.png)
Youtube is onbruikbaar zonder javascript omdat je geen enkele video meer kan zien of op kan klikken.

![Screenshot 2020-06-27 at 22 21 04](https://user-images.githubusercontent.com/59015908/85931500-21998a00-b8c5-11ea-9d92-6e43c6769e93.png)
En bij Twitch blijft de pagina oneindig laden en kom je er dus zonder javascript niet meer in.


![Screenshot 2020-06-27 at 22 26 50](https://user-images.githubusercontent.com/59015908/85931544-8228c700-b8c5-11ea-9672-84976092a53e.png)
Ik heb ook een goed voorbeeld gevonden waar de website nog prima werkte zonder javascript.
Bij deze website kon je alle content nog bekijken en lezen. Er stond alleen een melding bovenin het scherm dat de website met javascript aan beter werkt en je de beste ervaring van de website dan krijgt.

Hierna heb ik zelf ook gekeken wat voor opties er mogelijk zijn om allemaal voor features te maken.
Ik kwam dit voorbeeld tegen en ik vond het gelijk heel duidelijk.

![](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/b6ae8154-8848-43b2-b036-2dcf9aa68c61/navigation-2.png)

Bij deze eerste afbeelding ontbreekt er javascript en kan je met een input veld de volgorde aangeven.

![](https://cloud.netlifyusercontent.com/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/e7c971e6-8df6-4646-8076-4ae635cb3f48/navigation-3.png)

Bij de tweede afbeelding is er javascript toegevoegd en kan er gebruik worden gemaakt van een mooie drag-and-drop om de volgorde te bepalen.

## Eigen idee

Ik heb hierdoor zelf veel inspiratie gekregen en dit tot mijn eigen idee uitgewerkt.

HTML
Dit is de solide basis die altijd beschikbaar zou zijn. Het zijn steden in de wereld die je een eigen rating kan geven van 0 tot en met 10.
Naast een afbeelding van de stad staat er ook een stukje informatie over deze stad en kan je door middel van een dropdown een cijfer aan deze stad geven.
![Screenshot 2020-06-27 at 23 14 58](https://user-images.githubusercontent.com/59015908/85932384-07af7580-b8cc-11ea-8d77-6638da4878b5.png)

CSS
Als er CSS wordt toegevoegd ziet het geheel er mooier uit en wordt er gebruik gemaakt van knoppen en de opties die alleen beschikbaar zijn met javascript niet meer te zien op de pagina.
![Screenshot 2020-06-27 at 23 15 21](https://user-images.githubusercontent.com/59015908/85932392-1433ce00-b8cc-11ea-93c5-4df99772a0bb.png)

JavaScript
Als er tenslotte ook nog javascript beschikbaar is dan kan er gebruik worden gemaakt van de '+' en '-' knop waarmee je de rating kan aanpassen. Ook zal de informatie over de stad in een dropdown staan en kan je er zelf voor kiezen als je dit wilt lezen.
![Screenshot 2020-06-27 at 23 15 48](https://user-images.githubusercontent.com/59015908/85932400-24e44400-b8cc-11ea-8cf4-078a7ccc8963.png)

## Bronnen: 
- Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care

- Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/ 

- Youtube.(z.d.). Geraadpleegd op 27 juni 2020 van https://www.youtube.com/?hl=nl&gl=NL

- Google.(z.d.). Geraadpleegd op 27 juni 2020 van https://www.google.nl/

- Hearthpwn.(z.d.). Geraadpleegd op 27 juni 2020 van https://www.hearthpwn.com/