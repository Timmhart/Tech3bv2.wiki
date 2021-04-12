## Closures

Een _closure_ is de combinatie van een _function_ die is gebundeld (enclosed) met verwijzingen naar de omringende toestand (the lexical environment). Met andere woorden, een _closure_ geeft toegang tot de reikwijdte van een uiterlijke _function_ vanuit een innerlijke _function_. In JavaScript worden _closures_ gemaakt elke keer dat een _function_ wordt gemaakt, tijdens het maken van een _function_.

Binnen een function kunnen dus meerdere functions aangemaakt worden en aangeroepen.

```javascript
function init() {
  var name = 'Mozilla'; // name is a local variable created by init
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

```javascript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

Bron: [Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)