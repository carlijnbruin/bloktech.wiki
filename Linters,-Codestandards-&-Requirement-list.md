## Linters

**Wat is linting?**

Lint is een programma die je kan gebruiken in je Tekst Editor, in mijn geval in **Atom**, om je code consistent te maken en om errors op te sporen. Het checkt dus je code op programmatic errors, bugs, stylistic errors en suspicious constructs. Als je bijvoorbeeld een semicolon ; mist, zie je dat gelijk. Je ziet dan waar de error zit en moet dit dan zelf aanpassen.

_Bron: https://en.wikipedia.org/wiki/Lint_(software)_

**Soorten linters:**

Je hebt meerdere soorten linters, voorbeelden zijn:
- JH lint
- JS lint
**- ES Lint**

Deze laatste, ES lint wordt sterk aangeraden. Deze ga ik ook installeren. Je kan het als een extensie in je editor intstalleren, wat ik ga doen, of als een npm script in je `package.json`.

`.editerconfig` is een andere tool die helpt bij code standaarden. Dit doet achter de schermen al dingen voor je. Enkel gebruiken voor format dingen voor je files, bv, hoeveel spaces je wilt gebruiken in je javascript, bv 4 spaces ipv een tab. Zodat iedereen dezelfde formatting gebruikt en het er allemaal consistent uitziet als je bv. in een groepje samen werkt.

Is een `.editerconfig` bestand.
`End_of_line = lf `		bv.
Geen whitespaces bv. 

_Bron die ik heb gebruikt om de es-linter te installeren:_
_https://hackernoon.com/what-is-eslint-how-do-i-set-it-up-on-atom-70f270f57296_
 
**Stappenplan:**
1. `npm install eslint --save-dev`

2. `npx eslint --init`

3.  Vul de gevraagde gegevens in en het komt in je .eslintrc.js file, in mijn geval komt dit erin:

```module.exports = {
	'env': {
		'es6': true,
		'node': true
	},
	'extends': 'eslint:recommended',
	'globals': {
		'Atomics': 'readonly',
		'SharedArrayBuffer': 'readonly'
	},
	'parserOptions': {
		'ecmaVersion': 2018,
		'sourceType': 'module'
	},
	'rules': {
		'indent': [
			'error',
			'tab'
		],
		'linebreak-style': [
			'error',
			'unix'
		],
		'quotes': [
			'error',
			'single'
		],
		'semi': [
			'error',
			'always'
		]
	}
};
```

Hierin kan je nog veel meer rules zetten, op deze site staan veel best practices? : https://eslint.org/docs/rules/

## Andere codestandards die ik gebruik:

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
* Downloadt ESlint, zoals hierboven is beschreven.
* Gebruik 1 of indien nodig voor de leesbaarheid 2 enters, tussen stukken code. 
* Gebruik geen whitespaces in de de namen van je files en bestanden. Gebruik daarvoor bijvoorbeeld een underscore _.
* Plaats de volgende files in je .gitignore file: node_modules/ .DS_Store .env.
* Gebruik EJS als template.
* Hou CSS, JS en HTML gescheiden van elkaar. Zeer belangrijk!
* Gebruik waar nodig comments, schrijf ze kort, maar krachtig en update ze als je iets veranderd in je code. Om onderdelen goed te onderscheiden van elkaar, kan je ook een blok met comments gebruiken, zoals:
`/***********************/`
`/********* GET *********/                         //Request a resource, server die stuurt data naar de client`
`/***********************/`
* Gebruik telkens 1 tab, om te nesten, niet meer.
* Gebruik altijd 'single quotes'.

Als je hele team dezelfde linters / code standards gebruikt, dan is de geschreven code altijd consistent en ziet het er netjes uit. Hierdoor kunnen je teamgenoten en ook andere developers de code goed inzien en begrijpen.

## Requirement list

**Job story:**
Wanneer ik opzoek ga naar een date, wil ik mij kunnen registreren op een datingssite en een profiel aanmaken, zodat ik in contact kan komen met andere singles en zij met mij.

**Moscow method** (Van must-have small functionalities, naar won’t have)

**Must-haves:**
* Gebruikersnaam en wachtwoord aanmaken;
* Email toevoegen;
* Form validaties.

**Should have:**
* Voornaam toevoegen;
* Leeftijd toevoegen;
* Gender toevoegen;
* Afbeelding toevoegen.

**Could have:**
* Provincie toevoegen;
* Biografie toevoegen;
* Progressie balk in de applicatie maken, zodat de gebruiker visueel in kan zien hoe ver hij/zij is met het invullen van de gegevens om een profiel aan te maken (frontend JavaScript).

**Won't have**
* Filters, de single waar de gebruiker naar opzoek is, toevoegen, bij het aanmaken van een profiel (kan ook later);
* Het croppen of het toevoegen van filters bij profielfoto's.
