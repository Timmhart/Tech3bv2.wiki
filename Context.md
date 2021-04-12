## Context

Zodra je je _script_ start wordt er automatisch direct een JavaScript object gemaakt met een top-level omgeving genaamd Global Scope. Functies en variabelen krijgen hun eigen scope zodra je ze tussen _curly brackets_ zet.

```javascript
//global Scope

newScope() => {
//eigen scope
 const dier =  'hond';
}
```

`.this` refereert naar het object dat de huidige functies aanroept. Dit kan lastig zijn, maar om het makkelijker te maken is het handig om te onthouden in welke scope je werkt, zodat je weet met welke objecten je werkt.

```javascript
let dog = {
 sound: ‘woof’
 talk: function() {
 console.log(this.sound)
 }
}
dog.talk()
```

Zodra je een functie aanroept met een :, dan refereert 'this' naar het gene wat aan de linker kant van de ':' staat. In dit geval dus 'praten'.
`.this` wordt dus gebruikt om het object te definiëren die te maken heeft met de huidige functie waar het in wordt gebruikt.

Bron: [medium.com](https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75)