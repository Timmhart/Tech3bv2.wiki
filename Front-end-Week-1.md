# Chapter 13: Javascript and the browser

Computers communiceren door bits naar elkaar te sturen en beide computers moeten weten wat die bits betekenen. Een netwerk protocol beschrijft een stijl van communicatie, bijvoorbeeld voor het verzenden en ontvangen van emails en het sharen van files.

HTTP (Hypertext Transfer Protocol) is om bijvoorbeeld stukken informatie op te nemen zoals websites en foto’s. Het oproepen kan er zo uitzien: `GET /index.html HTTP/1.1`.

Een Transmission Control Protocol zorgt ervoor dat de ene computer pas begint met luisteren als de andere computer wilt gaan praten en andersom. Om te kunnen luisteren naar verschillende computers zijn er ports. Deze nummers zijn gekoppeld zodat er geluisterd kan worden naar meerdere machines.

Elk document op het web is een URL (Uniform Resource Locator). Het eerste deel van een URL gebruikt het HTTP protocol, of als je een encrypted http heb dan is het https:// en daarna komt het document.

In de HTML kan je scripts aangeroepen met de `<script>` tag. Hier kan je en src in zetten en het zo koppelen met een javascript file.

De button tag die je in de HTML kan zetten heeft ook een onclick attribute. Zo kan je instellen dat er wat gebeurd als je op die button klinkt. Dit kan er zo uit zien: `onclick=”alert(‘’);`

Het kan soms ook gevaarlijk voor je machine zijn om door het internet te browsen. Daarom hebben de browser een limiet aan javascript gehangen.

# Data Structures: Objects and Arrays

### Data sets
Data kan in JavaScript verwerkt worden on arrays. Een array ziet er als volgt uit:

`var listOfNumbers = [1, 3, 5, 11];`

om een van deze getallen te loggen in de console gebruik je de volgende code:

`console.log(listOfNumbers[0]);`

Het eerste getal van een array begint altijd bij 0 dus dmv bovenstaande code komt er in de console het getal '1' te staan.

-----
### Properties

Om de lengte van een array te verkrijgen gebruik je `.length`. 
Bijna alle JavaScript-waarden hebben eigenschappen. De uitzonderingen zijn null en undefined. Als je probeert toegang te krijgen tot een eigenschap op een van deze niet-waarden, krijg je een foutmelding.
De twee belangrijkste manieren om toegang te krijgen tot properties in JavaScript zijn met een . en met [].
Zowel .x als [x] hebben toegang tot een eigenschap op waarde, maar niet noodzakelijk dezelfde eigenschap.

-----
### Methods

`let doh = "Doh";
console.log(typeof doh.toUpperCase);
// → function
console.log(doh.toUpperCase());
// → DOH`
In bovenstaand voorbeeld zie je dat .toUpperCase gebruikt wordt, hier zie je in de console dat de waarde van doh met grote letters wordt beschreven. Dit kan ook andersom met .toLowerCase.

# Chapter 14: The Document Object Model
Als je een web pagina opent in je browser dan pakt de browser de HTML en parsed deze. Het tekent als het ware de pagina op het scherm met de gegeven HTML. HTML structuren bestaan uit tags. Deze open en sluit je vervolgens weer. Er zijn veel tags die verschillende dingen doen. Deze structuur noem je de DOM (Document Object Model). Deze kan je op verschillende manier manipuleren met o.a. JavaScript.

Een tree is opgebouwd uit verschillende nodes en deze nodes kunnen refereren naar andere nodes (children) die weer hun eigen children kunnen hebben a.k.a. nesting... Elke datastructuur die een tree wordt genoemd heeft een root. In de DOM is de document.documentElement de root.

![DOM visualized](https://eloquentjavascript.net/img/html-tree.svg)

De DOM kan gemanipuleerd worden door o.a. JavaScript, hiermee kan je de verschillende nodes (tags) aanspreken die zich in de DOM bevinden. Met CSS kan je het gehele document stylen...