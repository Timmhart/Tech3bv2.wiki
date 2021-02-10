# Data Structures: Objects and Arrays

### Data sets
Data kan in JavaScript verwerkt worden on arrays. Een array ziet er als volgt uit:

var listOfNumbers = [1, 3, 5, 11]; 

om een van deze getallen te loggen in de console gebruik je de volgende code:

console.log(listOfNumbers[0]);

Het eerste getal van een array begint altijd bij 0 dus dmv bovenstaande code komt er in de console het getal '1' te staan.

-----
### Properties

Om de lengte van een array te verkrijgen gebruik je .length. 
Bijna alle JavaScript-waarden hebben eigenschappen. De uitzonderingen zijn null en undefined. Als je probeert toegang te krijgen tot een eigenschap op een van deze niet-waarden, krijg je een foutmelding.
De twee belangrijkste manieren om toegang te krijgen tot properties in JavaScript zijn met een . en met [].
Zowel .x als [x] hebben toegang tot een eigenschap op waarde, maar niet noodzakelijk dezelfde eigenschap.

-----
### Methods

let doh = "Doh";
console.log(typeof doh.toUpperCase);
// → function
console.log(doh.toUpperCase());
// → DOH
In bovenstaand voorbeeld zie je dat .toUpperCase gebruikt wordt, hier zie je in de console dat de waarde van doh met grote letters wordt beschreven. Dit kan ook andersom met .toLowerCase.



