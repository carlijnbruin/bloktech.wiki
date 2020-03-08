# Aantekeningen week 4 Backend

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

