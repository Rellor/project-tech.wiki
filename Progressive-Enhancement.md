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
