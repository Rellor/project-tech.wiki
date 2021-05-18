Als je je app online wil zetten moet je een app vinden waar je dat op kan doen. Ik zou zelf [Heroku](heroku.com) aanraden omdat je daarmee gemakkelijk en gratis je app kan uploaden.

### Hoe upload je op Heroku?

Eerst maak je een account aan.

Kies ervoor om een nieuwe app te maken en volg de stappen. Ik kies er zelf voor om te connecten met github.

Als je klaar bent is de kans groot dat je app nog niet werkt. Dit kwam bij mij door 2 dingen.
1. Mijn port moest veranderd worden van `const port = 6969` naar `const port = process.env.PORT || 6969`
2. In heroku moet je naar `settings > Reveal Config Vars` gaan en die knop aanklikken. Wanneer je dat doet krijg je invoervelden te zien waar `KEY` en `VALUE` op staan. Bij KEY moet je van je `.env` bestand de linker naam invoeren (bijvoorbeeld DB_USER) en bij VALUE moet je de value van die key invoeren (wat er komt na de =)

Naast Heroku zijn er nog een aantal andere plekken waar je je app kan deployen. Het verschil tussen Heroku en de apps hieronder is dat Heroku wel wat gelimiteerd is maar voor altijd gratis werkt. De apps hieronder hebben een gratis plan die tijdelijk loopt.

[Digital Ocean](https://www.digitalocean.com/) <br>
[AWS](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-free-tier.html) <br>
[Google Cloud](https://cloud.google.com/free/docs/gcp-free-tier) <br>
[Microsoft Azure](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/) 

Express Tutorial Part 7: Deploying to production - Learn web development | MDN. (2021, 3 mei). MDN. <br>
https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/deployment