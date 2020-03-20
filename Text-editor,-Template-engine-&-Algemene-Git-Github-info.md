## Gekozen text editor

De redenen waarom ik voor Atom heb gekozen zijn:

* Het is mij aangeraden door meerdere leraren.
* Werkt prettig samen met Github, je kan je account aan Atom koppelene.
* Je kan de text editor helemaal naar je eigen style vormgeven en instellen. Je kan meerdere themes en packages downloaden, zodat de text editor zo prettig mogelijk voor de gebruiker werkt (customizen). Dit kan heel uitgebreid.
* Autocomplete functie om sneller code te schrijven.
* Het is gratis om te gebruiken.
* De developer is Github, waar je veel mee werkt als frontend/backend developer.
* Je kan codes splitten, zodat je in meerdere files tegelijk kan werken, zoals je HTML & je CSS file.

Ik heb ook gekeken naar bijvoorbeeld Sublime, maar dit kan je niet gratis gebruiken (wat voor mij wel belangrijk is als student zijnde). Hiervoor gebruikte ik Brackets, maar dit mochten wij niet meer gebruiken voor Blok tech. Het had even de tijd nodig om Atom onder de knie te hebben, ik was er in het begin heel sceptisch over, maar nu ben ik er helemaal aan gewend en werkt het heel prettig!

**Customizen**

Je kan met Atom dus je hele pagina naar eigen smaak customizen, door allerlei packages en themes te downloaden. Ik heb er een paar gedownload, zoals linter, linter-eslint, atom-file-icons, atom-html-preview en dat is het. Dit vind ik genoeg ook, voor mij werkt het prettig zo!

## Gekozen template engine

Ik heb ervoor gekozen om EJS templating te gebruiken voor backend. 

## Github flow

**1. Maak een branch aan**
Maak een branch aan. In een branch kan je nieuwe ideeen proberen en ontdekken met je code. Dit heeft geen effect op je master branch. In de branch (dus niet de master brancht) kan je dus experimenteren en veranderingen committen. Je merged het pas als het echt klaar is en het nagekeken moet worden door iemand anders, je medestudent bijvoorbeeld. 

Je moet de branche waar je in werkt ook een beschrijving geven, zodat andere ook weten aan welke feature je aan het werken bent.

**2. Committen**
 Indien je iets toevoegd, verwijderd of veranderd, dan commit je dit in in ‘jouw’ branch, dus niet in de master branch. Door vaak te committen kan je je progressie in de feature waaraan je werkt zien. Zo kunnen anderen ook zien wat je hebt gedaan en waarom. In de commit description zet je een uitleg van wat je hebt gedaan en waarom. Elke commit moet elke keer een andere change hebben, zodat als er een bug is, je de verandering terug kan zetten. Blijf dus committen!!

**3. Open a pull request**
Als je een pull request verzend naar je teamgenoten, dan kun je dingen die je wilt discusseren, zoals advies, of als iets niet lukt, naar je teamgenoten sturen. Door het gebruik van Github @mention systeem in je Pull request, kan je feedback vragen aan specifieke personen of aan je team. Je kan ook codes bespreken waar je mee bezig bent, en het daarna mergen naar de Master Branch bv, als iedereen akkoord is.

**4. Discuss and review your code**
Via een pull request kunnen andere specifieke personen of je team daarop reageren. Pull requests zijn geschreven in Markdown taal, je kan er dus ook images, zoals screenshots inzetten en emoji’s en meer.

**5. Deploy**
In Branch kan je dus nog alles aanpassen en bewerken, voordat je het echt merged naar de Master Branch. Daarna kan je ze dus echt mergen in de Master branch.

**6. Merge**
Wanneer je het hebt gemerged in de Master Branch, kan je nog steeds het hele proces zien, hoe het allemaal is gegaan, door alle commits en pull requests.
 
## Commit messages

Deze moeten gestructureerd en consistent zijn, om het goed te kunnen lezen, anders wordt het lastig om te lezen, voor jezelf en voor je teamgenoten. In het begin kan dat lastig zijn, maar het wordt een gewoonte.

Deze kan je gebruiken : `git blame, revert, rebase, log, shortlog`

Maak hier met je groepje afspraken over, zodat de commits consistent zijn. Denk hierbij aan de style (hoofdletters, punten, grammatica, margins, etc), content (wat voor soort info zou de commit message moeten bevatten en wat niet?) en metadata.

**De zeven regels voor een goede Commit Message:**
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how
Info over deze command lines, zijn te vinden op deze website: https://chris.beams.io/posts/git-commit/

## Merge conflicts

Dit gebeurd als twee teamleden bv in dezelfde file aan het werk zijn en beide iets veranderen in die file.

Hulp guide als er iets verkeerd gaat: https://github.com/k88hudson/git-flight-rules/

## Github fork

Fork is niet hetzelfde als een branch. Bij branch, blijf je in dezelfde repository zitten en bij Fork kopieer je de hele repository en heb je niks meer met de eerste te maken als je bv iets aanpast. Ipv dat de repository dan alleen van een ander is, kan je dmv de Fork, het onderdeel maken van jouw eigen account. Mocht de ander deze veranderingen die je zelf hebt gemaakt prettig vinden, dan kan je dat naar de ander sturen met een pull request. Hiermee kan je dus iemand anders zijn repository verbeteren, op je eigen account.
