# Progressive Enhancement

Progressive Enhancement is een strategie op webdesign die de nadruk legt op de content van de pagina. De webpagina bestaat uit lagen die van onder (html) naar boven (CSS, javascript) opgebouwd zijn. Het doel van Progressive Enhancement is ervoor zorgen dat elke gebruiker bij je site kan ongeacht de browser of internetconnectie.

Een mooi voorbeeld voor Progressive Enhancement zou een taart kunnen zijn. Je hebt de taartbasis (HTML), de versiering (CSS) en het kaarsje op de taart (Javascript) Je zorgt ervoor dat de taart gewoon te eten is als het alleen de basis is. Dit doe je dus ook met een webpagina. Je zorgt ervoor dat de webpagina ook gewoon te gebruiken is zonder CSS of Javascript. Of met HTML en CSS en zonder javascript. En uiteindelijk met alles bij elkaar.

https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

https://en.wikipedia.org/wiki/Progressive_enhancement#:~:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.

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

Global variables: Dit zijn de variabelen die gebruikt worden door het hele programma. Deze staan dus buiten functies

```javascript
const name = 'Bas';
 
function showName() {
  console.log(name);
} 
```

Local variables: Dit zijn variabelen binnen een functie.

```javascript
function showName() {
  const name = 'Bas';
  console.log(name);
} 
```

## Scope chain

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

https://www.tutorialspoint.com/cprogramming/c_scope_rules.htm#:~:text=A%20scope%20in%20any%20programming,which%20is%20called%20local%20variables.

https://www.codecademy.com/learn/introduction-to-javascript/modules/learn-javascript-scope

https://stackoverflow.com/questions/1484143/scope-chain-in-javascript#:~:text=Scope%20chain%20in%20javascript%20is,browser%20(%20global%20in%20NodeJS%20).&text=The%20scope%20chain%20can%20be,at%20where%20functions%20are%20defined.

# Context

