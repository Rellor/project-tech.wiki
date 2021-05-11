# Template research

## Mustache
Deze template engine noemt zichzelf "logic-less" Dat houd in dat er geen if of else statements gebruikt worden met deze template. In plaats daarvan worden er tags gebruikt.

Een file bij Mustache ziet er zo uit:

```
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

## Pug

Mustache is te installeren via npm
`$ npm install mustache --save`


## EJS

## Pug