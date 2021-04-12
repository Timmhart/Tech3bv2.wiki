## Hoisting


In JavaScript kan een variabele worden gedeclareerd nadat deze is gebruikt.
Met andere woorden, een variabele kan worden gebruikt voordat deze is gedeclareerd.
Voorbeeld 1 geeft hetzelfde resultaat als voorbeeld 2:

Voorbeeld 1:

```javascript
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

Voorbeeld 2:

```javascript
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

Bron: [W3schools](https://www.w3schools.com/js/js_hoisting.asp)