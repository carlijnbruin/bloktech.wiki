![maxwell-nelson-taiuG8CPKAQ-unsplash](https://user-images.githubusercontent.com/59669604/77156413-9deb2880-6a9f-11ea-97d2-852a69fe7a9c.jpg)

**JavaScript**
* Gebruik altijd parentheses in blokken {} en altijd een semicolon om af te sluiten;
* Gebruik bij comparison operators zoveel mogelijk `===` (3 stuks) om errors te vermijden.
* Gebruik geen `var` meer, maar `const` en `let`, en dan het liefst `const`, waar mogelijk.
* Breek de code op in meerdere lines, dus typ niet alles achter elkaar op 1 lijn.

**CSS**
* Vermijd `display:none` in je CSS code.

* Geef altijd een waarde mee, bijvoorbeeld:

`//yes`
`p{`
`margin: 0px;`
`}`

`//no`
`p{`
`margin: 0;`
`}`
* Zet kleuren in je CSS in lowercase, bijvoorbeeld:

`//yes`
`p{`
`color: ffffff`
`}`

`//no`
`p{`
`color: FFFFFF`
`}`

**HTML**
* Gebruik semantische mark-up.
* Gebruik zo min mogelijk classes en id's in je html code, enkel als het echt niet anders kan. Gebruik bv nth-of-type(), last-child, etc.
* Als je een form maakt, gebruik dan waar nodig een `<fieldset> </fieldset>` met daarin een `<legend> </legend>`, om formulier onderdelen te onderscheiden.


**Algemeen**
* Downloadt ESlint, zoals in mijn wiki onder Linting is beschreven.
* Gebruik 1 of indien nodig voor de leesbaarheid 2 enters, tussen stukken code. 
* Gebruik geen whitespaces in de de namen van je files en bestanden. Gebruik daarvoor bijvoorbeeld een underscore _.
* Plaats de volgende files in je .gitignore file: node_modules/ .DS_Store .env.
* Gebruik EJS als template.
* Hou CSS, JS en HTML gescheiden van elkaar. Zeer belangrijk!
* Gebruik waar nodig comments, schrijf ze kort, maar krachtig en update ze als je iets veranderd in je code. Om onderdelen goed te onderscheiden van elkaar, kan je ook een blok met comments gebruiken, zoals (zonder de enters ertussen:

`/***********************/`

`/********* GET *********/                         //Request a resource, server die stuurt data naar de client`

`/***********************/`

* Gebruik telkens 1 tab, om te nesten, niet meer.
* Gebruik altijd 'single quotes'.

Als je hele team dezelfde linters / code standards gebruikt, dan is de geschreven code altijd consistent en ziet het er netjes uit. Hierdoor kunnen je teamgenoten en ook andere developers de code goed inzien en begrijpen.
