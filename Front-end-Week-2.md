# Chapter 15: Handling events
### Event handlers

Natuurlijk moet het onthouden om naar de wachtrij te kijken, omdat elke tijd tussen het indrukken van de toets en het programma dat de gebeurtenis opmerkt, ervoor zorgt dat de software niet meer reageert. Deze benadering wordt ook wel polling genoemd. De meeste programmeurs vermijden het liever.
Een beter mechanisme is een eventListener:

`window.addEventListener("click", () => {
    console.log("You knocked?");`

Door de addEventListener-methode aan te roepen, wordt het tweede argument geregistreerd dat moet worden aangeroepen wanneer de gebeurtenis die wordt beschreven door het eerste argument optreedt. Event listeners worden alleen aangeroepen als de event plaatsvindt in de context van het object waarop ze zijn geregistreerd. De methode removeEventListener verwijdert een handler. 

### Events and DOM Nodes

Je kan een eventListener ook op bijvoorbeld een button zetten. Dus wanneer de gebruiker op een button klikt, moet er iets gebeuren.

` let button = document.querySelector("button");
  button.addEventListener("click", () => {
    console.log("Button clicked.");
  });`

**belangrijk:** Het onclick-attribuut werkt ongeveer hetzelfde, maar een node kan maar één onclick-attribuut hebben en daarom kan er dus ook maar één handler per node worden geregistreerd. Met addEventlistener kunnen er wel meerdere handlers worden toegevoegd.

removeEventListener verwijdert juist een handler: 

`let button = document.querySelector("button");
  function once() {
    console.log("Done.");
    button.removeEventListener("click", once);
  }
  button.addEventListener("click", once);`

### Event objects

Een event handler functie krijgt een argument toegewezen: het event object. Dit object heeft dan weer extra informatie over het event.

`let button = document.querySelector("button");
  button.addEventListener("mousedown", event => {
    if (event.button == 0) {
      console.log("Left button");
    } else if (event.button == 1) {
      console.log("Middle button");
    } else if (event.button == 2) {
      console.log("Right button");
    }
  });`

De informatie die is opgeslagen in een eventobject verschilt per type event.

### Propagation

Bij de meeste event types zullen de handlers die op nodes met kinderen zitten ook het evenement ontvangen dat op het child zit. Als je op een knop in een paragraaf klikt, dan ziet de event handler van het paragraaf ook dat er op de button wordt geklikt.

Maar als zowel de alinea als de knop een handler hebben, mag de meer specifieke handler als eerste aan de slag. Er wordt gezegd dat de gebeurtenis zich naar buiten voortplant, van het knooppunt waar het gebeurde naar het bovenliggende knooppunt van dat knooppunt en verder naar de root van het document. Eindelijk, nadat alle handlers die op een specifiek knooppunt zijn geregistreerd aan de beurt zijn geweest, krijgen handlers die in het hele venster zijn geregistreerd de kans om op de gebeurtenis te reageren.

`  let para = document.querySelector("p");
  let button = document.querySelector("button");
  para.addEventListener("mousedown", () => {
    console.log("Handler for paragraph.");
  });
  button.addEventListener("mousedown", event => {
    console.log("Handler for button.");
    if (event.button == 2) event.stopPropagation();
  });`

### Default actions

Veel events hebben een default action, bijvoorbeeld wanneer je op een link klikt ga je naar de target van die link. Wanneer je wilt voorkomen dat de default action plaatsvindt, gebruik je preventDefault.

`let link = document.querySelector("a");
  link.addEventListener("click", event => {
    console.log("Nope.");
    event.preventDefault();
  });`

### Key events

Wanneer een toets op het toetsenbord wordt ingedrukt, activeert de browser een "keydown" -gebeurtenis. Wanneer het wordt vrijgegeven, vindt een "keyup" -gebeurtenis plaats.

`window.addEventListener("keydown", event => {
    if (event.key == "v") {
      document.body.style.background = "violet";
    }
  });
  window.addEventListener("keyup", event => {
    if (event.key == "v") {
      document.body.style.background = "";
    }
  });`

### Pointer events

*Mouse clicks: Na 'mouseup' wordt een 'click' gebeurtenis geactiveerd. Of als de muis beweegt word een 'mousemove' event geactiveerd.
*Touch events: 'touchstart', 'touchmove' en 'touchend zijn gebeurtenissen die bij een touchscreen plaatsvinden.
*Scroll events: Wanneer een element als het ware wordt gescrolld, wordt er een 'scroll' event geactiveerd.
*Focus events: Wanneer een element focus krijgt, activeert de browser een "focus" event. Wanneer het de focus verliest, krijgt het element een "blur" event.
*Load events: Wanneer een pagina klaar is met laden, wordt de "load" event geactiveerd op het venster en de objecttekst van het document. De inhoud van <script> -tags worden onmiddellijk uitgevoerd wanneer de tag wordt aangetroffen.
*Events and the event loop: In de context van de event loop, gedragen event handlers zich als andere asynchrone notificaties. Ze zijn gepland wanneer de gebeurtenis plaatsvindt, maar ze moeten wachten tot andere scripts die worden uitgevoerd, zijn voltooid voordat ze de kans krijgen om te worden uitgevoerd.
*Timers: door middel van setTimeout plant een andere functie die later wordt aangeroepen, na een bepaald aantal milliseconden.
*Debouncing: Als je iets niet-triviaal moet doen in een handler, kun je setTimeout gebruiken om ervoor te zorgen dat je het niet te vaak doet. Dit wordt meestal het debouncen van de gebeurtenis genoemd.

- Chapter 18: HTTP and Forms
Een redelijk gecompliceerde website kan makkelijk 10 tot 200 bronnen bevatten. Om ervoor te zorgen dat deze snel wordten opgehaald, zal een browser meerdere GET-verzoeken tegelijk doen, in plaats van één voor één op de antwoorden te wachten.
HTML-pagina's kunnen formulieren bevatten waarmee de gebruiker informatie kan invullen en naar de server kan sturen. Wanneer een formulier gesubmit wordt, betekent dat dat de inhoud van het veld wordt verpakt in een HTTP-verzoek en de browser die zal dan navigeren naar het resultaat van dat verzoek.
Wanneer het method attribute van het form element GET is (of wordt weggelaten), wordt de informatie in het formulier toegevoegd aan het einde van de actie-URL als een querytekenreeks. De browser kan een verzoek indienen bij deze URL:

`GET /example/message.html?name=Jean&message=Yes%3F HTTP/1.1`

Sommige tekens in queryreeksen moeten worden ontsnapt. URL-codering gebruikt een procentteken gevolgd door twee hexadecimale (basis 16) cijfers die de tekencode coderen. In dit geval is 3F, dat in decimale notatie 63 is, de code van een vraagteken. JavaScript biedt de functies encodeURIComponent en decodeURIComponent om dit formaat te coderen en decoderen.
Als we het method-attribuut van het HTML-formulier veranderen in POST, zal het HTTP-verzoek dat wordt gedaan om het formulier in te dienen de POST-methode gebruiken en de querytekenreeks in de body van het verzoek te plaatsen in plaats van deze toe te voegen aan de URL.

POST /example/message.html HTTP/1.1
Content-length: 24
Content-type: application/x-www-form-urlencoded

name=Jean&message=Yes%3F

### Fetch

De interface waarmee browser JavaScript HTTP-verzoeken kan doen, wordt fetch genoemd. Omdat het relatief nieuw is, maakt het handig gebruik van beloftes (wat zeldzaam is voor browserinterfaces).

`fetch("example/data.txt").then(response => {
  console.log(response.status);
  // → 200
  console.log(response.headers.get("Content-Type"));
  // → text/plain
});`

Door fetch aan te roepen, wordt een belofte geretourneerd die wordt omgezet in een Response-object met informatie over de reactie van de server, zoals de statuscode en de headers. De kopteksten zijn verpakt in een kaartachtig object dat de sleutels (de koptekstnamen) als hoofdletterongevoelig behandelt, omdat koptekstnamen niet hoofdlettergevoelig mogen zijn. Dit betekent dat headers.get ("Content-Type") en headers.get ("content-TYPE") dezelfde waarde retourneren.

