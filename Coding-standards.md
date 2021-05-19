Het is voor developers belangrijk om code duidelijk te kunnen lezen al maakt het voor een computer niet zo veel uit. Daarom zijn er voor developers code standaarden. Hier komen er een paar.

## HTML
Bij het schrijven van HTML is het belangrijk om Semantisch correct code te schrijven. Daarnaast is duidelijkheid in benaming van classes/id van groot belang en kan je een andere developer een hoop helpen door comments neer te zetten en daar te beschrijven wat er gebeurd.

## CSS
Bij CSS moet je letten op volgorde. Het is niet handig om alle id's en classes door elkaar te doen. Probeer een groep te maken van elementen die bij elkaar horen. Ook is het hier net als bij HTML belangrijk om comments neer te zetten zodat andere weten wat iets betekend.

## Javascript
Binnen javascript moet je je houden aan een manier van opschrijven. Een handige en veelgebruikte manier is camelCase. Daarnaast is het gebruik van arrow functions `( => )` handig.

## Benamingen
Let erop bij het benoemen van let of const welke naam je gebruikt. Je wilt namelijk een naam gebruiken die zo duidelijk mogelijk is. Als voorbeeld deze code:
```javascript
const eten = db.collection('brood')
```
Deze benaming zou verwarring op kunnen roepen als er nogmeer etenswaren bijkomen als collection. Daarom is het handig om die regel code te veranderen naar:
```javascript
const broodCollection = db.collection('brood')
```
Hier weet je meteen dat het de collection is van het brood.

Let daarom extra op een benaming zodat je goed overbrengt waar het voor is.