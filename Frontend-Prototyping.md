## Prototypes in JavaScript:

Zonder prototypes:
<img width="642" alt="Schermafbeelding 2020-03-20 om 12 22 02" src="https://user-images.githubusercontent.com/59669604/77159333-6bdcc500-6aa5-11ea-9dcc-959beb7fb124.png">

Met prototypes:
<img width="639" alt="Schermafbeelding 2020-03-20 om 12 22 43" src="https://user-images.githubusercontent.com/59669604/77159373-844cdf80-6aa5-11ea-8f6b-a53a4e4b1b9e.png">

Prototypes kan je op meerdere plaatsen gebruiken, zoals te zien is bij het tweede voorbeeld met een prototype. Automatisch zet hij dan bij de age 15 neer, zoals bij het prototype daarboven is aangegeven, door dit aan elkaar te koppelen middels de variabele + age.

<img width="640" alt="Schermafbeelding 2020-03-20 om 12 23 39" src="https://user-images.githubusercontent.com/59669604/77159435-a6466200-6aa5-11ea-92f4-329990ad35ab.png">

Dit prototype kan je ook weer aanpassen, bv doormiddel van dit:

<img width="639" alt="Schermafbeelding 2020-03-20 om 12 24 25" src="https://user-images.githubusercontent.com/59669604/77159501-c1b16d00-6aa5-11ea-8f96-83b3c0950bf7.png">

Het wordt gebruikt voor 2 redenen:
- om properties en methods te vinden van een object. Je hoeft maar functie te maken die gebruikt kan worden voor alle objecten.
- to implement inheritance in JavaScript.

D.m.v. __proto__ kan je ook linken naar het prototype, vanuit een andere variabele bv.
Bron: https://www.tutorialsteacher.com/javascript/prototype-in-javascript

Verandering in het object prototype is dus zichtbaar voor alle objecten door prorotype chaining, tenzij de eigenschappen en methode’s onderworpen door deze veranderingen worden overschreden verderop de prototype chain. Dit voorziet een vrij krachtig althans potentieel gevaarlijk mechanisme om het gedrag van een object te overschrijden of aan te vullen. Er zijn meerdere methode’s die je kan gebruiken, deze zijn ook allemaal te lezen op onderstaande website.

Bron: goede website voor uitleg: https://developer.mozilla.org/nl/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype
