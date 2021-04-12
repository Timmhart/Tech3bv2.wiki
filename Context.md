## Context

Zodra je je _script_ start wordt er automatisch direct een JavaScript object gemaakt met een top-level omgeving genaamd Global Scope. Functies en variabelen krijgen hun eigen scope zodra je ze tussen _curly brackets_ zet.

```javascript
//global Scope

newScope() => {
//eigen scope
 const dier =  'hond';
}
```