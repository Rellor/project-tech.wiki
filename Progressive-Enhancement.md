# Progressive Enhancement

Progressive Enhancement is een strategie op webdesign die de nadruk legt op de content van de pagina. De webpagina bestaat uit lagen die van onder (html) naar boven (CSS, javascript) opgebouwd zijn. Het doel van Progressive Enhancement is ervoor zorgen dat elke gebruiker bij je site kan ongeacht de browser of internetconnectie.

Een mooi voorbeeld voor Progressive Enhancement zou een taart kunnen zijn. Je hebt de taartbasis (HTML), de versiering (CSS) en het kaarsje op de taart (Javascript) Je zorgt ervoor dat de taart gewoon te eten is als het alleen de basis is. Dit doe je dus ook met een webpagina. Je zorgt ervoor dat de webpagina ook gewoon te gebruiken is zonder CSS of Javascript. Of met HTML en CSS en zonder javascript. En uiteindelijk met alles bij elkaar.

Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine.<br>
https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. <br>
https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

Wikipedia contributors. (2021, 8 februari). Progressive enhancement. Wikipedia <br>
https://en.wikipedia.org/wiki/Progressive_enhancement#:%7E:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.

## Hoe pas je Progressive Enhancement toe?

1. Het maken van semantisch correcte HTML. Dit kan de gebruiker gebruiken als basis van de website

2. CSS toevoegen aan de webpagina. Dit zorgt ervoor dat de webpagina er wat gelikter uitziet.

3. Javascript toevoegen. Met javascript kan je verschillende interacites maken.

## Hoe ga ik het toepassen?

* Op mijn website ga ik CSS toepassen als styling voor UX. Maar als de CSS weg is zal de pagina nogsteeds te navigeren zijn (alleen iets minder mooi) Verder pas ik javascript toe om de webpagina interactief te maken. Zonder javascript zal het nogsteeds mogelijk zijn om de webpagina te gebruiken. Er zal alleen iets minder mogelijkheid zijn voor interactie

* Als er functies komen die alleen werken met javascript zal ik dit vertellen in de README van het project. Dit valt ook onder het begrip graceful degradation (Het vertellen aan gebruikers welke functies er niet ondersteund worden door bepaalde browsers)

* Bij het gebruiken van images zal ik in de alt een duidelijke beschrijving geven zodat de gebruiker zonder foto ook weet wat er te zien was. 

# Scope

Scope is de locatie waar een variabele kan bestaan. Een variable kan niet gebruikt worden buiten de scope waar die in staat.

Er zijn een paar verschillende scopes:

### Global variables

Dit zijn de variabelen die gebruikt worden door het hele programma. Deze staan dus buiten functies

```javascript
const name = 'Bas';
 
function showName() {
  console.log(name);
} 
```

### Local variables
 
Dit zijn variabelen binnen een functie.

```javascript
function showName() {
  const name = 'Bas';
  console.log(name);
} 
```

### Scope chain

De Scope chain laat zien hoeveel waarde een variable heeft. Zonder deze chain zou Javascript niet kunnen zien welke variable er gebruikt moet worden als er meerdere gedefinieerd zijn.

```javascript
function een() {
    twee();
    function twee() { // Deze functie heeft geen toegang tot functie drie
        drie();
        function drie() { // Deze functie heeft toegang tot alle variablen
                // voer iets uit
        }
    }   
}
een();
```

C - Scope Rules - Tutorialspoint. (z.d.). Tutorialspoint. Geraadpleegd op 17 mei 2021, van <br>
https://www.tutorialspoint.com/cprogramming/c_scope_rules.htm#:%7E:text=A%20scope%20in%20any%20programming,which%20is%20called%20local%20variables.

Scope. (z.d.). Codecademy. Geraadpleegd op 17 mei 2021, van <br>
https://www.codecademy.com/learn/introduction-to-javascript/modules/learn-javascript-scope

Scope Chain in Javascript. (2009, 27 september). Stack Overflow. <br>
https://stackoverflow.com/questions/1484143/scope-chain-in-javascript#:%7E:text=Scope%20chain%20in%20javascript%20is,browser%20(%20global%20in%20NodeJS%20).&text=The%20scope%20chain%20can%20be,at%20where%20functions%20are%20defined.

# Context

Als je het over context hebt kom je al gauw `this` tegen. `this` heeft een waarde die gekoppeld is aan waar het mee is aangeroepen. Als je this globaal zet al het ook globaal dingen pakken dus bijvoorbeeld in de hele window. Als je `this` aan een object koppelt zal het alles pakken binnen het objext.

Omdat we bij Progressive Enhancement ook al bezig zijn geweest met taarten zal ik hiervoor ook een taart voorbeeld geven. Je hebt een hele taart het verschillende lagen. Je vraagt aan je beste vriend welke taart hij zou willen en hij wijst naar de taart en zegt "die wil ik." Dan is het lastig om te snappen welk stuk hij bedoelt. Maar als je specefiek vraagt Welke laag hij wil zou hij duidelijker zijn antwoord kunnen geven.

Een goed voorbeeld van het gebruik van this is:

```javascript
var voorbeeld = {
  nummer: 1,
  func: function() {
    return this.nummer;
  },
};

console.log(voorbeeld.func());
// uitkomst: 1
```

this - JavaScript | MDN. (2021, 5 mei). Developer Mozilla. <br>
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

JavaScript this. (z.d.). W3schools. Geraadpleegd op 17 mei 2021, van <br>
https://www.w3schools.com/js/js_this.asp

# Closure

Javascript variabelen behoren tot de lokale en globale scope. Je kan met closures een globale scope lokaal maken. Dit is dus super handig als je een globaal staande variabele wil gebruiken binnen verschillende functies. 

Een voorbeeld die is gegeven door MDN Web docs gaat zo:

```javascript
function init() {
  var name = 'Mozilla'; // Name is een lokale variabele gemaakt door init
  function displayName() { // displayName() is een closure (binnenste functie)
    alert(name); // De variabele die gemaakt is in de parent functie
  }
  displayName();
}
init();
```
Hier is dus de functie `displayName()` een closure.

JavaScript Function Closures. (z.d.). W3schools. Geraadpleegd op 17 mei 2021, van <br>
https://www.w3schools.com/js/js_function_closures.asp

Closures - JavaScript | MDN. (2021, 27 april). Developer Mozilla. <br>
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

# Hoisting

Kort samengevat is hoisting Javascripts standaard gedrag om ervoor te zorgen dat alle declarations naar ge bovenkant gaan van de scope waar ze in horen.

Dit is een voorbeeld die w3schools geeft voor Hoisting:

```javascript
x = 5; // zet de value 5 op x

elem = document.getElementById("demo"); // Zoek een element
elem.innerHTML = x;                     // Laat x zien in het element

var x; // Verklaar x
```

De keywords `let` en `const` worden door middel van hoisting naar het top van het codeblok gebracht maar nog niet aangeroepen. Het codeblok is zich dus bewust van de variabele maar doet er niks mee totdat het is verklaard. Als je `let` gebruikt voordat het is verklaard krijg je een `ReferenceError`en als je een `const` gebruikt voordat het verklaard is is het een syntax error en zal de code niet werken. Daarom is het het beste als je variabelen verklaard voordat ze aangeroepen worden.

JavaScript Hoisting. (z.d.). W3schools. Geraadpleegd op 17 mei 2021, van <br>
https://www.w3schools.com/js/js_hoisting.asp