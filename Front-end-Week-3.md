# Chapter 5: Higher Order functions
Een te groot programma (script) is niet handig om te hebben. Het kan langer gaan laden, sneller kapot gaan zonder dat je snel erachter kan komen wat er nou fout is van je 1000+ regels code en het is veel minder overzichtelijk voor de programmeur die er aan werkt en vooral voor de andere programmeurs.

## Abstracting repetition

Abstracting repetition in de vorm van nummers

`function repeatLog(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }
}`

maar met repeat kan je ook een soort for loop maken

`let labels = [];
repeat(5, i => {
  labels.push(`Unit ${i + 1}`);
});`

`console.log(labels);
// → ["Unit 1", "Unit 2", "Unit 3", "Unit 4", "Unit 5"]`

## Map
De map method vervormt een array door een functie aan te roepen naar alle elementen en bouwt dan een nieuwe array met de values die het terug geeft.

Voorbeeld:

`function map(array, transform) {
  let mapped = [];
  for (let element of array) {
    mapped.push(transform(element));
  }
  return mapped;
}`

`let rtlScripts = SCRIPTS.filter(s => s.direction == "rtl");
console.log(map(rtlScripts, s => s.name));
// → ["Adlam", "Arabic", "Imperial Aramaic", …]`

De bewerking van de higher-order die dit patroon vertegenwoordigt, wordt _reduce_ (soms ook fold genoemd ) genoemd. Het bouwt een waarde op door herhaaldelijk een enkel element uit de array te nemen en dit te combineren met de huidige waarde. 

De _some methode_ is een andere functie van een hogere orde. Het heeft een testfunctie nodig en vertelt u of die functie true retourneert voor een van de elementen in de array.
In JavaScript-strings worden gecodeerd als een reeks van 16-bits getallen. Dit worden _code units_ genoemd .

De _charCodeAtmethode_ van JavaScript geeft u een code-eenheid, geen volledige tekencode. De codePointAt later toegevoegde methode geeft wel een volledig Unicode-teken. We zouden dat dus kunnen gebruiken om karakters uit een string te halen. 