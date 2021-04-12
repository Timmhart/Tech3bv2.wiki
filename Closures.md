## Closures

A closure is the combination of a function bundled together (enclosed) with references to its surrounding state (the lexical environment). In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

Een _closure_ is de combinatie van een _function_ die is gebundeld (enclosed) met verwijzingen naar de omringende toestand (the lexical environment). Met andere woorden, een _closure_ geeft toegang tot de reikwijdte van een uiterlijke _function_ vanuit een innerlijke _function_. In JavaScript worden _closures_ gemaakt elke keer dat een _function_ wordt gemaakt, tijdens het maken van een _function_.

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