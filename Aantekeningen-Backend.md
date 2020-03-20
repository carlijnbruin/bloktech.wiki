![david-travis-5bYxXawHOQg-unsplash](https://user-images.githubusercontent.com/59669604/77155852-7778bd80-6a9e-11ea-9e66-b0526de197e6.jpg)

# Week 1

(deel van backend aantekeningen staan ook onder Project Tech aantekeningen van deze week)

**Modules**

Soms kan je JavaScript bestand heeeel erg lang worden. Dat is lastig om dan nog bij te houden wat waar gebeurd etc.

Om deze reden kan je dus bv. 1 bestandje maken met een function (dus bv. `sum.js`), 
En in een ander bestandje roep je deze functie op met `console.log(sum(1, 2, 3)) (index.js)`.

Als je deze twee bestandjes dan onderin je body in je HTML zet, krijg je een error. Hij kan niet de sum function vinden, omdat deze niet in het `index.js` bestandje staat, maar in het andere bestandje, ook al staat deze eronder, je krijgt een error.

**Hoe doe je dit dan wel?**

In node zou je kunnen zetten in je `sum.js` : `module.exports = sum`
Hiermee exporteer je de functie sum.

In je `index.js` kan je deze info weer opvragen dmv require. Daar zet je dus in.: `var sum = require(‘./sum.js)`
Hiermee importeer je het bestandje en dan kan je het gebruiken. **(Het pad moet wel goed zijn, heel belangrijk!)**

Checken of het nu wel in je `index.js` bestandje staat, of hij het geimporteerd heeft? Dan kan je in de terminal doen, daarin vul je: `node index.js` en dan geeft hij je een antwoord, in dit geval een 6.

Zo werkt het ook met **NPM packages**. Die moet je ook importeren in je bestand zodat je deze kan gebruiken. Dit bestandje heeft een derde partij aangemaakt. Dan kan je bv zo in je `index.js` zetten: 
`var cc = require(‘camel-case’)`
`console.log(cc(‘some-thing’))`

Deze camel-case heb je niet in een ander bestandje staan, maar komt dus van een derde partij. Je hebt m wel al geinstalleerd met npm install in de terminal. Je vindt alle npm installaties in het mapje `node_modules`, daarin vindt hij dus de camel-case.

Als je wilt kijken of het werkt, zet je weer in je terminal: `node index.js` en dan komt someThing eruit en dan werkt hij dus, want dat is camelCase.

In de les hebben we een modules map aangemaakt, hierin komen dus alle modules te staan! Deze kan je weer oproepen. 

**Maak onderscheid in pakketjes die je zelf hebt geschreven en in die derde partijen hebben gemaakt! Bij NPM installaties hoef je geen pad aan te geven, die weet hij al te vinden. Maak je zelf code aan, dan moet je wel het pad goed aangeven.**

## Stappenplan installeren npm package:

1. download een package op npm.
Om een npm package te installeren in je node_modules, zet je bv neer: npm i https://github.com/jackocnr/intl-tel-input
Die link is de link van de github repository van degene die m heeft gemaakt. Je kan ook enkel de naam erin zetten ipv de link, maar bij mij deed deze het niet, ik kreeg errors.

2. Mapje staat nu in de map node_modules.

<img width="768" alt="Schermafbeelding 2020-02-23 om 23 33 14" src="https://user-images.githubusercontent.com/59669604/75121924-1d502c80-5699-11ea-9da8-1398c0998dbb.png">

Open je index.js bestand in de map ‘week_1’ in een tekst editor.

3. Zet hierin dat je het bestandje uit de map node_modules wil, de camelcase. Heel belangrijk is dat je het goede pad gebruikt. Zie hiervoor de volgende handige slides.

<img width="402" alt="Schermafbeelding 2020-02-23 om 23 35 38" src="https://user-images.githubusercontent.com/59669604/75121935-3b1d9180-5699-11ea-9eef-3510307f2f23.png">

<img width="792" alt="Schermafbeelding 2020-02-23 om 23 32 10" src="https://user-images.githubusercontent.com/59669604/75121940-4c669e00-5699-11ea-90bb-33e0aec4d02a.png">

<img width="797" alt="Schermafbeelding 2020-02-23 om 23 32 01" src="https://user-images.githubusercontent.com/59669604/75121941-4ec8f800-5699-11ea-8a86-ec30cb43480b.png">

4. Nu kan je gaan kijken of het werkt, door vanuit de map week_1 in je terminal, node index.js te typen. Hieruit komt het resultaat naar voren of de npm package echt werkt, om te testen, zoals hieronder beschreven.

<img width="532" alt="Schermafbeelding 2020-02-23 om 23 38 28" src="https://user-images.githubusercontent.com/59669604/75121942-630cf500-5699-11ea-800f-1bbe3a96920c.png">

# Week 2

Met http kan je data heen en weer sturen, van client naar server en andersom.

**Client (request, vraagt iets op)**
**Server (response, geeft iets terug)**

**HTTP trucje**
HTTP trucje, waar de server nou vandaan komt. Bv developer.mozilla.com.
Inspecteren, network, refresh. Dan zie je alle verzoeken die wij doen naar de server.

**200** is een code dat het request oke is vanuit de service. Dit gaan we straks zelf bouwen in onze server. 404 is bv: not found, bestaat niet op de server, error, eigen error bv maken op onze eigen server die we gaan bouwen.

Response is wat de server terugstuurt naar de client, dus de html code bv.

**Verschillende Methods**
**Get** = vraagt data op van de server
**Post / Put** = ik ben de client en ik heb , wil dat de server data in de database zet bv, bv met inloggen/registreren.

**Mime type**
Mime type zegt wat over de data die heen en weer gaat tussen client en server. Bv: ‘tekst/html’ of image/jpeg, of audio/webm, of video/webm, of application/pdf etc etc.
Die stuurt de server naar de client, over wat voor bestand het stuurt.

**Routes**
Wat is de URL? Als de url ‘about’ is, dan doe ik dat, etc. in de index.js staat dat. Check de slides ook even van deze week, staat er duidelijk in.

**Express**
Maakt server bouwen een stuk makkelijker. Static = verzoek die client doet, waarbij de server niet gaat controleren of het mag of niet, dus geen 200 code, geen controle van de server. Zorgt ervoor dat een bestand gelijk beschikbaar is, zonder check. Css moet bv altijd beschikbaar zijn voor de client, dus is handig als deze static is. Moet je even activeren.

Voor static bestanden maak je een static bestandje aan, met alle bestanden die de server zo mag pakken.

Slides: onhome is naam van een functie in een ander bestand. Dit is wat ik ga doen als je navigeert naar ‘/’, dan gaat hij onhome functie eruit pakken. 

**Templating**
Mengt content met html. Content staat bv op database. Hello ‘naam’, dat er dan bij naam de naam van degene uit de database komt. Je persoonlijke informatie van de gebruiker.
Als het gemengd is, dan pas stuur ik t terug naar de client.
Kan enkel als de server alle persoonlijke info in een database heeft. Unieke ID, bv. Als je dan request doet, krijg je response met persoonlijke info terug. HTML met persoonlijke content.

Installeer: template engine npm, maar komt volgende x wel in lab.

Nieuwe map maken dmv `mkdir`,
`Npm init`, vragenlijst doorheen.
`npm install express –save` in die map doen
`index.js` aanmaken in de myapp map

`const express = require('express');`
`const app = express();`
`const port = 3000;`

`app.use('/static', express.static(__dirname + '/static'));`

`app.get('/', (req, res) => {`
  `res.write('<p>Hello World!<p>');`
  `res.end();`
`});`

`app.get('/about', (req, res) => {`
  `res.write('<p>It\'s allllll about me!<p>');`
  `res.end();`
`});`

`app.listen(port, () => console.log(`Running my NodeJS server`))`

Zet dit in je bestand. Run dit bestand in node: `node index.js`

Zet dit in je browser of het werkt: http://localhost:3000/

Nieuwe pagina maken kan je dus met een nieuwe app.get ding en dan bv /about erachter te zetten of iets anders.

**Static file:**
Als je mapje static heb, in myapp, dan kan je daar bv html bestandjes, css, jpg, etc inzetten. Run opnieuw node index.js en vul dan in de browser dit in: http://localhost:3000/static/inlog_keuze.html

**Terminal opnieuw opstarten: ctrl: c**
**Eerder gedane opties: pijltjes.**

**Route parameters**
`app.get('/students/:name', function(req, res){`
  `res.send('My student name is ' +req.params.name);`
`})`

**Handige website om te kijken hoe pug werkt to render dynamic data:**
http://cassandrawilcox.me/serving-dynamic-content-node-js-pug/

**includes feature pug:**
https://pugjs.org/language/includes.html

**mixins feature pug:**
https://pugjs.org/language/mixins.html

**conditionals feature pug:**
https://pugjs.org/language/conditionals.html

## Deel 2

**Callback** is functie die je toegang geeft 

**Template:**
HTML mengen met data. Eigen data zien op je profiel bv, unieke data, meng je samen met de gewone data.

`<%= Propertie van een object %>`

`<% Je kan JavaScript direct gebruiken met HTML. %>`

`<% include head.ejs %>`

Stylesheet in static folder zetten, dus in css: `link rel=”stylesheet”`

# Week 3

`<% Deze regel is JavaScript %>`

Met `post` stuur je iets naar de server toe.

`<Form action=”/add-movie” method=post> `
Deze post wordt doorgestuurd naar add-movie pagina.

`Slug body-parser` downloaden in node, veranderd string in een veilige string, URL-safe.
Body-parser om te kijken wat voor data client stuurt naar server en wat daarmee te doen.
Dit zet je in een app.use

**Xhr w3 is handig client side.**


Werkende code om voor de zekerheid nog even op te slaan:

`const express = require('express');`
`const bodyParser = require('body-parser');`
`const passport = require('passport');`
`const app = express();`
`const port = 3000;`

`app.set('view engine', 'ejs');`
`app.set('views', 'views');`

`app.use('/static', express.static(__dirname + '/static'));`

`app.use(bodyParser.urlencoded({ extended: true }))`

`app.get('/', (req, res) => {`
  `res.write('<p>Hello World!<p>');`
  `res.end();`
`});`

`app.get('/about', (req, res) => {`
  `res.write('<p>It\'s allllll about me!<p>');`
  `res.end();`
`});`

`app.get('/voornaam/:id', function(req, res){`
  `res.send('My name is ' +req.params.id);`
`})`

`//Dit is een route parameter`
`app.get('/achternaam/:id', function(req, res){`
  `res.send('My last name is ' +req.params.id);`
`})`

`app.get('/students/:name', function(req, res){`
  `res.send('My student name is ' +req.params.name);`
`})`





`//Week 3!`

`app.get('/aanmelden', function(req, res){`
  `res.render('aanmelden.ejs');`
`})`

`app.get('/voornaam', function(req, res){`
  `res.render('voornaam.ejs');`
`})`

`app.post('/aanmelden', function(req, res){`
  `console.log(req.body);`
  `res.send('aanmelden gelukt');`
`})`

`app.post('/voornaam', function(req, res){`
  `console.log(req.body);`
  `res.send('voornaam gelukt');`
`})`


`//ejs oefening, template engine`
`app.get('/index', function(req, res){`
  `res.render('index.ejs', {title: 'Hey', message: 'Hello there!'});`
`})`


`/*`
`app.get('*', (req, res) => {`
  `res.status(404).render('not-found.pug', {message: 'This is an error'});`
`})`
`*/`

`app.listen(port,  () => console.log(`Running my NodeJS server`))`

How to store data receiving input on the server.
Daarna: **render**, dus data terugsturen naar de client and add ‘inject the data’ from the user dynamically into the template.
Redirect? Middlewares?

https://www.sitepoint.com/forms-file-uploads-security-node-express/
Zoek hierop even met **cmd + f: Dealing with Forms in Express**

## Deel 2

Backend week 5

**File **

`Install: multer`.
Maakt makkelijk om vanuit client bestand te sturen naar de server. Is voor gebruikers om een file te uploaden.

In mapje static: upload/ map aanmaken.

Bij bestand doe je ook nog een: `enctype=”multipart/form-data`
`Accept=”image/*”` in input file.


Voor de file, in de form html tag: `enctype="multipart/form-data"`

Bovenaan bij require: `const multer = require('multer');`

Daaronder: `const upload = multer({dest: 'static/upload/' })`

In ejs profile bestand kan je bv dit erin zetten:   `<h2><%= voornaam %>, <span>24</span></h2>`
Dat kan omdat hij dan de voornaam uit die array pakt.


## Vragen:
* _locals: [Object: null prototype] {},
Als ik console.log(user) doe, als het formulier helemaal ingevuld is, dan krijg ik dit te zien + alles wat ingevuld is.

* Terugknop doet het nog niet, hoe krijg ik dit voor elkaar?

* `<label>Hi <%= userName %>, wat is je voornaam?` – Werkt niet op de voornaam pagina, hoe kan dat? `userName undefined` staat er.
* Ik mis een img tag in mn html form, ik weet niet zo goed hoe ik verder moet, zodat je de afbeelding ook daadwerkelijk gaat zien.

**O.a. nog doen:**
* Leeftijd uitrekenen en laten zien bij mijn_profiel.
* Locatie toevoegen opzoeken.

# Week 4

**Vraag aan leraar:**
-	Moet ik ook kunnen inloggen?

Antwoord: Nee, omdat ik mij vooral richt op het registreren en een profiel aanmaken. Inloggen zou weer een feature extra zijn.

## Nog te doen:
`Node_modules` in gitignore, even checken of het werkt.
`Npm remove`, dingen verwijderen die je niet meer gebruikt!!
Documentatie toevoegen, `readme.md`, uitleg over wat mn project doen, code voorbeelden, bronnen, etc.

*Mongoose kan je nog proberen voor nettere codes, mocht je tijd overhebben.

## Sessions:
Beetje hetzelfde als cookies. Node’js gebruikt dit om cookies op te slaan vanuit de client. Als je bv iets in je winkelmandje opslaat, en je drukt de browser weg, dan onthoudt hij het.

Bv met useraccounts handig, je hebt account aangemaakt, ok ik creeer sessie, zegt node. Sommige mag je enkel heen als je bent ingelogd. Als je geen session zou hebben zou je altijd opnieuw in moeten loggen. Heeft bepaalde geldigheidsduur, 1 uur, 1 dag, 1 jaar, bv.
Handles sessions through cookies.

**.env**:
`SESSION_SECRET=ilikecats`
Als de client witl verbinden met de server, dan moet hij die secret meegeven, zodat hij weet dat t een betrouwbare bron is.

Bij elke client die verbindt, laat hij een cookie achter. In begin normaal leeg, maar als hij verbind gaat hij erin. `Use.app` erin zetten en dan is t zo ongeveer klaar. Je kan t testen door op netwerk tabje te drukken, dan kan je daar zien dat er een cookie is geplaatst.

Criteria staat op GitHub, Backend week 6, van wat er uiteindelijk in de app moet zitten. Kijk hier alvast even naar voor maandag.

# Deel 2

_Tip: Alle slides downloaden_

## Databases

Alle data opslaan, ipv lokaal opslaan. Dan werkt het ook zonder je terminal.
Server vraagt data op uit data base.

SQL bestaat uit tabellen, tabel films, tabel personen, etc etc. Staan los van elkaar. Als je deze wilt verbinden, kan dat via relaties. Met een id kan je dit verbinden.

NoSQL groepeert alles bij elkaar als 1 schema, wellicht makkelijker.

Wij gaan werken met **MongoDB**. Non rationele database. Als je data op wilt slaan, doe je dat niet in een tabel. Je kan alles op 1 hoop gooien. Makkelijke code schrijven.

**Voordelen:**
- Gebruikt JavaScript syntax.
- Handige methods zitten erop die vergelijkbaar zijn met JavaScript.
- Het is heel snel.

Je kan het downloaden via de website. Je installeert mongodb op je laptop, niet enkel in de terminal. 

`.env` bestandje maak je daarvoor aan, staat voor een environment. Aantal properties zet je daarin. Standaard poort: 27017. Dit bestandje wil je niet op GitHub zetten, dus daar heb je een `.gitignore` bestand aan. Bestanden die je daarin zet, komen niet in de repository te staan. Altijd heel handig.

Package.json staan alle referenties naar alle packages die je hebt gedownload. Node_modules hoef je ook niet op GitHub te zetten, dus kan ook in de ignore map.

MongoDB genereert automatisch een `id`, met `_id`.

- Via de `find` method kan je data ophalen.

- `findOne` is handiger voor mij, om 1 specifieke id te pakken.

- `insertOne`, is om iets in de database te zetten, kan je dat hele object opslaan in je database (handig bij m’n laatste stap). 

Check de website van MongoDB, om te kijken welke methods je nodig hebt voor je feature.

https://www.mongodb.com/products/compass
https://cloud.mongodb.com/v2/5e662785f61f6668bac0c0db#clusters/pathSelector