<img width="1280" alt="Schermafbeelding 2020-03-20 om 11 53 09" src="https://user-images.githubusercontent.com/59669604/77157322-67aea880-6aa1-11ea-88c6-99df61057919.png">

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