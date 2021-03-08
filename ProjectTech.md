# Project Tech Wiki

## Week1

### Theorie & Terminal

Ik had eerder dit jaar met Blok web gedeeltelijk gewerkt met Github, dus ik wist bijvoorbeeld hoe de readme werkt en uploaden naar github. Ik had nog niet eerder met Git gewerkt en de Terminal. 
De tutorial van de terminal was een leuke quiz en ik heb zelf wat research gedaan naar de commands en de bijbehorende theorie doorgenomen. Het ging in het begin nog vrij stroef maar ik krijg de commands nu wel in mn hoofd ( de basiscommands dan ).

De code die ik verkreeg van de tutorial opdracht: **VGltbWhhcnQK**


### Job stories

* Wanneer ik de app voor het eerst open, wil ik een account aan kunnen maken, zodat ik de app kan gebruiken.

* Wanneer ik een match vind, wil ik een gesprek kunnen starten, zodat ik in contact kan komen met mijn match.

* Wanneer ik een persoon vind die ik interessant vind, wil ik de persoon kunnen liken, zodat ik een match kan vinden.

* Wanneer ik een persoon minder interessant vind, wil ik de persoon "skippen", zodat ik naar de volgende persoon kan.

* Wanneer ik ingelogd ben, wil ik mijn profiel kunnen instellen, zodat anderen mijn interesses kunnen zien.


**Gekozen job story:** Wanneer ik een persoon vind die ik interessant vind, wil ik de persoon kunnen liken, zodat ik een match kan vinden.

### Requirement list

* stappenplan
* Liken
* "ignoren" (niet liken)
* De gebruiker moet alle stappen voltooien
* Favorieten
* Plek hebben waar de matches staan om te chatten
* interface moet aantrekkelijk zijn voor de gebruiker

## Concept

Mijn concept is een app voor gamers die dezelfde interesse hebben in een specifieke game (Warzone) om zo later samen te kunnen spelen. De app connect met het spel om de gegevens te verkrijgen van de spelers. Deze gegevens worden gebruikte om mogelijke "Matches" te krijgen. Er worden geen persoonlijke gegevens geplaatst in de app, de foto die erbij voorbijkomt is hun favorieten character in-game. Hierbij wordt hun k/d, avg score per game en wins getoond. Op basis hiervan kunnen mensen elkaar liken of niet liken om, wanneer ze een match zijn, samen te kunnen spelen.

![Inlog scherm schets](https://github.com/Timmhart/Tech3bv2/blob/main/images/inlog.png) 
![Home](https://github.com/Timmhart/Tech3bv2/blob/main/images/home.png)
![liked](https://github.com/Timmhart/Tech3bv2/blob/main/images/liked.png)
![eliminated](https://github.com/Timmhart/Tech3bv2/blob/main/images/eliminated.png)
![Squad up](https://github.com/Timmhart/Tech3bv2/blob/main/images/squad.png)


## Week2

### Docs

In week 2 zijn we aan de slag gegaan met markdown. Dit wordt altijd gebruikt om de readMe te schrijven voor je github repository. 
Hiervoor hebben we gekeken naar het filmpje van [Wes Bos](https://www.youtube.com/watch?v=Je5w18nn-e8&list=PLu8EoSxDXHP7v7K5nZSMo9XWidbJ_Bns3) om markdown beter te begrijpen. Klik [hier](https://github.com/Timmhart/Tech3bv2) om mijn readMe bestand te bekijken.

### Git it

Allereerst heb ik de git tutorial gemaakt van [Katacoda's interactive tutorial](https://www.katacoda.com/courses/git). Hier worden alle belangrijke commands uitgelegd d.m.v. een aantrekkelijke live tutorial. 
Verder hebben we gekeken naar een repository van [hemanth](https://github.com/git-tips/tips) waar veel tips en tricks op staan voor git.
Als laatste hebben we het artikel van [Chris Beams](https://chris.beams.io/posts/git-commit/) gelezen. In dit artikel staan bijna alle commands met voorbeelden uitgelegd. 
Belangrijk met het committen van je werk is dat je een uitleg erbij geeft van wat je hebt aangepast of verwijderd. dit doe je in drie stappen:
1. `$ git add .`
2. `$ git commit -m "(hier vul je in wat je hebt veranderd.)"`
3. `$ git push`

### Building

Met deze opdracht gaan we verder aan het project. De bedoeling is om je wireframes om te zetten in statische HTML bestanden en om deze te verfraaien met CSS code. 

## Week3

### Local

Ik gebruikte om te coderen voorheen altijd Atom, puur omdat ik hier aan gewend ben geraakt en het een fijne editor vond. Tot ik met blok Tech begon en Sonja aanraadde om VSCode te gebruiken, ik heb dit toen geïnstalleerd en hiermee gaan spelen. In het begin was het erg wennen, maar ben erachter gekomen dat dit veel fijner en efficiënter werkt.
Ik heb dmv de bron https://code.visualstudio.com/docs/getstarted/settings gekeken naar de settings van VSCode, maar dit werd mij nog niet heel duidelijk wat alles doet en kan. De settings heb ik nu nog standaard gehouden. Ik hou van een donkere interface dus ik heb de darkmode aan staan. Qua extensions moet ik nog meer onderzoek naar doen om uit te vogelen welke handig kunnen zijn. Ik denk dat dit door de jaren heen vanzelf zich uitbreidt. 

### Linting

Toen ik nog Atom gebruikte had ik een package geïnstalleerd van Atom zelf die dit eigenlijk voor mij deed: "Atom Beautify". Hartstikke handig programma. Nou heb ik gemerkt nu ik VSCode gebruik dat dit niet geïnstalleerd staat en ik wist eigenlijk niet zonder research waar ik zoiets kon vinden. 
Gelukkig bestaat de, soms wat vervelende, man van Coding train die althans wel hele goeie tutorials heeft. 
Voor mijn project heb ik het npm package eslint geïnstalleerd op de volgende manier:

`$ npm install eslint --save-dev`

Op deze manier installeer ik dit pakket binnen mijn project en wordt dit pakket gebruikt totdat ik ermee klaar ben. Eslint wordt dan niet "mee verzonden". Vergelijkbaar als Nodemon. Beiden zijn devDependencies.
Verder om eslint p5js goed te keuren heb ik de package gedownload om mijn eslint te extenden. Hiervoor gebruikte ik:

`$ npm install --save-dev eslint-config-p5js`

En bij het bestand wat eslint heeft aangemaakt moest ik bij extends de volgende code toevoegen:

`{
    "extends": [
        "p5js"
        "p5js/sound"
    ]
}`

Hierdoor herkent eslint p5js code.
Als formatter heb ik js.beautify geinstalleerd binnen VSCode. Om beautify te gebruiken binnen VSCode kan ik de shortcut Shift + Option + F gebruiken.

## Week4


