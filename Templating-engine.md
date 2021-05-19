# Template research

## Mustache
Deze template engine noemt zichzelf "logic-less" Dat houd in dat er geen if of else statements gebruikt worden met deze template. In plaats daarvan worden er tags gebruikt.

Een file bij Mustache ziet er zo uit:

```javascript
-Data
$ cat data.yml
---
names: [ {name: chris}, {name: mark}, {name: scott} ]
---

-Template
$ cat template.mustache
{{#names}}
  Hi {{name}}!
{{/names}}

-Uitkomst
$ cat data.yml template.mustache | mustache
Hi chris!
Hi mark!
Hi scott!
```

Mustache is te installeren via npm
`$ npm install mustache --save`

Verdere informatie is te vinden op https://mustache.github.io/

## EJS
EJS is een templateing engine die ervoor zorgt dat je gemakkelijk met javascript kan werken. Het is fijn om mee te werken en ik kan het aanraden. Dit is namelijk ook meteen de engine die ik gebruik voor mijn project.

De installatie via npm gaat als volgd `$ npm install ejs`

Een voorbeeld die gegeven is van EJS is
```javascript
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

npm: ejs. (2021, 6 februari). Npm. <br> https://www.npmjs.com/package/ejs

EJS -- Embedded JavaScript templates. (z.d.). EJS. Geraadpleegd op 19 mei 2021, van <br> https://ejs.co/