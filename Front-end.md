### **Hoofdstuk 4**

Een Array is een datavolgorde. Hiermee kan je verschillende dingen in een volgorde zetten!
Een Array ziet er zo uit:
var listOfNumbers = [2, 3, 5, 7, 11];
Maar dit zou ook zo eruit kunnen zien:
var ListOfNames = [Bas, Tim, Jan, Kees]

Om dit dan bijv op te kunnen roepen zou je het zo moeten typen:
console.log(listOfNumbers[2]);
hieruit komt dan 5.
Waarom komt er 5 uit de array en niet nummer 3?
Dit komt omdat een Array altijd begint met 0. 
Dus dan telt het zo op: 0 1 2 3 4 5 enz

Om de lengte van een string te krijgen kan je string.length doen'
Voor de lengte van een Array kan je ook array["length"] gebruiken.

er zijn 2 verschillende manieren om een value te laten zien
value.x (hier is de text letterlijk genomen en zal de computer ook echt kijken naar value.x)
value[x] (hier is het allemaal iets minder letterlijk. Je kan hier een property aanroepen of als je iets met een spatie wil aanroepen kan dat hier ook. Zoals value["John Doe"])

als je console.log(typeof ....); doet kan je ziet wat voor een type ding het is (bijv een function)

Je kan ook console.log(doh.toUpperCase()); of toLowerCase gebruiken om de tekst die eruit komt alleen maar upper of lower case te maken

arraynaam.push(Bas); Pusht de naam bas in de array.
arraynaam.pop(Bas); haalt de naam weer weg.

mutability is dat 2 objecten dezelfde data hebben. Als je dan een van de objecten verandert verandert de andere ook mee.

Loop Array: 
for (let entry of JOURNAL) {
  console.log(`${entry.events.length} events.`);
}

### **Hoofdstuk 13**

In 1980 waren computers op verschillende plekken gecombineerd om het internet te maken. De manier hoe die computers op het internet communiceren heet een network protocol. Die zijn er voor mails, het delen van files en zelfs voor het besturen van computers met malware. 

Bijvoorbeeld: de Hypertext Transfer Protocol (HTTP) is gebruikt om genoemde bronnen op te halen. (webpagina’s of foto’s)

Ook heb je Transmission Control Protocol (TCP) Dit betekend dat een computer iets moet zeggen tegen een computer voordat het gaat luisteren. Als we iets willen sturen via het SMTP protocol willen we dat de andere computer luistert op port 25

De luisterende computer kan je de server noemen en de computer die verbind is de client.

Het WWW bestaat uit protocollen die zo gemaakt zijn dat je webpagina’s kan zien. Zo is een link ingedeeld:

http:// (protocol)   eloquentjavascript.net (server)   /13_browser.html (path)

HTML staat voor HYPER TEXT MARKUP LANGUAGE 

Een <script> tag kan je een src geven om een javascript file aan te roepen

Sandboxing is het isoleren van een programma tot de locatie waar het op gemaakt is. Een website kan bijvoorbeeld niet bij je bestanden.

### **Hoofdstuk 14**


De DOM root is document.documentElement.
Verder heb je binnen html een tree. Een tree bestaat uit nodes. Een voorbeeld van zo een node is: document.body. Je kan de html tree zo bekijken. Hierbij worden de dingen zoals een p een leaf genoemd



Nodes hebben een hoop links naar andere nodes. Hier is een voorbeeld dat zo een structuur:




verschillende nav tags:
let link = document.body.getElementsByTagName("a")[0]; Dit haalt de gezochte tag op uit het document.

Daarnaast heb je ook getElementById(“id”) Hiermee haal je een element op op basis van ID

Ook heb je nog getElementByClassName(“class”) En die doet hetzelfde als ID maar dan met classes

Ook heb je insertBefore en appendChild. Hiermee kan je nieuwe elementen toevoegen. Hier is een voorbeeld:



Eerst zijn de P’s geselecteerd en wordt er verteld dat Paragraphs 2 en 0 erbij moeten komen.

Ook is er een argument om een node te vervangen. Hiervoor gebruik je replaceChild

Create textnode zorgt ervoor dat je text kan toevoegen aan bestaande html


De methoden getAttribute en setAttribute zorgen ervoor dat je attributen kan toevoegen en wegnemen van je code. 



Het is ook mogelijk om stijl aan te passen. Om dit te kunnen doen moet je een regel zoals deze gebruiken: element.style.color = "magenta";

Codepen link: https://codepen.io/brellor/pen/RwKYJpz