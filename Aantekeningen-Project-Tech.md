![david-travis-5bYxXawHOQg-unsplash](https://user-images.githubusercontent.com/59669604/77155852-7778bd80-6a9e-11ea-9e66-b0526de197e6.jpg)

# Week 2

**Command line** in de terminal (CLI), interacten met je computer, commando’s intypen.
Bash is de meest gebruikte command language.

Bekijk voor deze commands de slides.

`Mkdir` is om een map aan te maken. Daarachter kan je de naam bv zetten.
Voorbeeld: `Mkdir my_project`

`Rm  -f my_project`, daarmee kan je bv een directory (mapje verwijderen). -f is om een mapje te verwijderen. 

`Pwd` daarmee kan je zien in welk mapje te zien, net zoals ls.
`Cd ..` daarmee kan je een mapje weer omhoog gaan.
`Cd ../php`, daarmee ga je naar mapje php die boven het mapje my_project zit. Daarmee maak je een pad naar een map of file. Uit de map gaan en in de map php gaan.

`Mkdir public`, daarin kan je alle html zetten bv.
`Mkdir src`, daarin kan je de client en server inzetten.
Met touch maak je een lege file aan in de directory.
Bv. `touch styles.css`

## GIT
Als je iets veranderd in je code en t werkt bv niet meer, dan kan je je eerdere codes terugzien in je GIT. Ook handig om samen mee te werken.

`Git init` zet je in de hoofdfolder.
`Git status` Geeft overzicht van je files die al getracked zijn en die nog niet getracked worden. Nog niet getracked? Dan doe je `git add package.json` als je alleen die package bv wilt tracken. Als je dan weer git status doet, dan staat die package erin.
Wil je alles tracken? `Git add .`

`Touch .gitignore`  is een hidden file, die maak je aan in de route van je project bv, dus `my_project folder`. Je kan m openen in atom. Speciale file, daar kan je mapjes inzetten die node automatisch negeert. Dan zet je in die map in atom bv. `src/server` en dan negeert hij het server bestand in de src. Daarin kan je dus alle files en mapjes inzetten, die je wilt dat node negeert. Dan komt ie dus niet in je status ding te staan van git.

**Vertrouwde informatie**, ww bijv. die zou je niet in git zetten. Die zet je in een `.emv` file, die je ook ignored in `.gitignore`, gewoon op je laptop zelf in atom, kan je bv `MONGO_DB_PASSWORD=secret` in het file zetten.

Wil je alles tracken in fit?

`Git log`, geeft je overzicht van alle logs die je hebt gedaan in t verleden. `Git add .` dan tracked hij alle directories en files daarin, die je later altijd terug kan kijken.
`Git commit – m “naampje die je zelf wilt”`

`Git diff public/index.html`, geeft aan wat je hebt veranderd in het file.

Nieuwe change ook tracken met git:
`Git add public/index.html`
Tevreden met aanpassing? Maak een tweede commit: `git commit -m “Add tekst”`.
Nu zie je de twee commits die je hebt opgeslagen in git, met je aanpassingen.

**Dit allemaal leeft nu alleen op je eigen computer.**

Samenwerken met andere mensen? Dat is handig via Github.

Voor project kan je meerdere branches aanmaken, kopie project, op het moment dat je een kopie maakt.
`Git branch`, dan zie je master. Nieuwe feature toevoegen? Ga je niet in master branche doen, kan live gaan namelijk.
`Git checkout -b feature/some-new-thing` (om een nieuwe branche aan te maken, om oefeningen in te doen. Die nieuwe features kan je dus bv in deze branch doen, het is dus een kopie van de echte master branch). Daarin kan je allerlei dingen committen. Tevreden met feature? Helemaal af? Dan wil je het naar je master branch krijgen. Staat het erin? Die feature branch kan je dan weggooien, want t staat dan in de master branch.
Om te werken aan een snapchot aan je project, of om bugs op te lossen bv, want die master moet schoon blijven, dan maak je een nieuwe branch aan. Helemaal klaar? Uploaden tot de echte master.

Je github repository is een remote. Staat op de server, niet op je laptop. Wil je je eigen werk op je laptop op github zetten om te delen? Doe je met dit:
`Git push origin master` origin is de naam van je github repository, dus die naam van je repository moet daarin staan, en master de branch die je wilt pushen naar je remote.

## Job story
Wanneer ik opzoek ga naar een date, wil ik mij kunnen registreren op een datingssite en een profiel aanmaken, zodat ik in in contact kan komen met andere singles en zij met mij.

## Homework
Github code van step a en b:
Y2FybGlqbmJydWluCg==

# Week 3

**Vragen voor de les:**
* Hoe doet mijn CSS bestandje het? Het gaat ergens verkeerd met routing.
* Waar komt mijn frontend JavaScript bestandje?

**Linters:**
- JH lint
- JS lint
- ES Lint – is heel goed.

**Kan als:**
- Een extensie in je editor, kan je installeren
- Een npm script in je package.json, kan je installeren

Fout zie je dan gelijk in je editor. Bv als je een semicolon mist, als je dat instelt. Moet je dan zelf aanpassen.

**.editerconfig** is een andere tool die helpt bij code standaarden. Dit doet achter de schermen al dingen voor je. Enkel gebruiken voor format dingen voor je files, bv, hoeveel spaces je wilt gebruiken in je javascript, bv 4 spaces ipv een tab. Zodat iedereen dezelfde formatting gebruikt en het er allemaal consistent uitziet als je bv. in een groepje samen werkt.

Is een .editerconfig bestand.
`End_of_line = lf`		bv.
Geen whitespaces bv. 

**Extensions**

Je kan je editor aanpassen, kleuren bv, een theme. Styling dus. To support your develop workflow.

**Requirements list**
* Job story finetunen en indelen in hele specifieke kleine functionaliteiten (subtaken);
Wat is nou het belangrijkste om daadwerkelijk te gaan maken? MoSCow method, rangschikking, dingen die ik echt wil hebben (musthaves), dingen die leuk zijn maar niet direct heel belangrijk (nice to haves), dingen die niet relevant zijn, misschien later ().

Dit is een onderdeel van je research.

_Cmd \ = in je editor comments aan en uit zetten._

**Huiswerk:**
* Requirement list
* Linter in project en wellicht extensions (customizen, hoeft niet perse). Onderzoek doen naar linters.
* Alles op wiki zetten, wiki updaten. Issue uploaden (vergeet niet klas erbij te zetten).
* Rules section op ES lint website, is handig om naar te kijken. Best practices.