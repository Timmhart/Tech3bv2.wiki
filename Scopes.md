## Wat zijn scopes?

Een scope van een variabel wordt bepaald door de locatie van de variabel. JavaScript heeft 2 scopes; GLOBAL en LOCAL scopes.

Een variable die gedeclareerd wordt buiten de functie wordt gezien als een globale scope en deze is overal toegankelijk. Elke functie heeft zijn eigen scope, dus als je in een bepaalde functie een variabele zou declareren dat zou betekenen dat het een Local scope variabel is.

```javascript
var locales = {
  europe: function() {          // The Europe continent's local scope
    var myFriend = "Monique";

    var france = function() {   // France country's local scope
      var paris = function() {  // The Paris city's local scope
        console.log(myFriend);  // output: Monique
      };

      paris();
    };

    france();
  }
};

locales.europe();
```

```javascript
function testScope(n) {
  if (true) {
    const greeting = 'Hello';
    let name = n;
    console.log(greeting + " " + name); // output: Hello [name]
  }
  console.log(greeting + " " + name); // output: ReferenceError: greeting is not defined
}

testScope('David');
```

```javascript
var test = "I'm global";

function testScope() {
  var test = "I'm local";

  console.log (test);     
}

testScope();           // output: I'm local

console.log(test);     // output: I'm global
```


Bron: [Sitepoint](https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/#:~:text=JavaScript%20has%20two%20scopes%20%E2%80%93%20global,function%20and%20any%20nested%20functions.)