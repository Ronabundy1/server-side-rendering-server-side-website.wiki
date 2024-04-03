**Week 1 **

Tijdens de workshop van krijn heb ik een begin gemaakt met het vast stellen van mijn routes met behulp van mijn uml diagram:

```
fetch
app.get('/', function (request, response) {
  response.render("index");

});



app.get('/vraagenaanbod', function (request, response) {

    fetchJson( "https://fdnd-agency.directus.app/items/dh_services").then((apiData) => {
        console.log(apiData)
        response.render('vraag-aanbod', {vraagaanbod: apiData.data[0]})
        });
    })

 app.get('/about', function (request, response) {  
  response.render('about')
}
)

app.get('/contact', function (request, response) {
  response.render('contact')
}
)

app.get('/aanmelden', function (request, response) {
  response.render('aanmelden')
}
)
```
Ik heb niet zo vaak met json gewerkt en heb daarom aantekeningen gemaakt wat de code precies doet

* De **'/' pagina**: Laat de startpagina van de website zien.
* De **'/vraagenaanbod'** pagina: Haalt informatie op van een andere website en laat die zien op deze pagina.
* De **'/about' pagina:** Laat informatie zien over de website.
* De **'/contact' pagina:** Laat contactinformatie zien.
* De **'/aanmelden' pagina:** Laat een aanmeldformulier zien.
* Het **'fetch'** stukje haalt informatie op van https://fdnd-agency.directus.app/items/dh_services en laat die dan zien op de '/vraagenaanbod' pagina.

 app.get() = url route bepalen
response.render() rendert een weergave en stuurt deze terug als een reactie.


Week 2
het bouwen van een vraagaanbod pagina en een detailpagina met de data erin ingeladen:

Ik begon met het opzetten van de mapstructuur en het organiseren van bestanden in Visual Studio Code. Voor mijn `app.js` nam ik de code over van een vorig project, waar we tijdens een practicum samen aan hadden gewerkt. Tijdens dat practicum leerden we hoe we een project konden maken met Node.js, Express en EJS voor server-side functionaliteiten.

**app.js**: https://github.com/Ronabundy1/server-side-rendering-server-side-website/blob/main/app.js

#### 2. Structuur van mijn ejs:

Ik verdeelde de structuur van mijn webpagina's in verschillende delen:

##### Navigatie (head.ejs):
In het `head.ejs` bestand plaatste ik de menu's die op elke pagina hetzelfde zijn.


##### routes (app.ejs):
In `app.ejs` regelde ik het halen van gegevens uit de database . Ook definieerde ik alle routes die ik eerder had bedacht.


- **Routing:** Ik zorgde ervoor dat wanneer een gebruiker een specifieke route bezoekt, de juiste pagina wordt getoond. De `get` route haalde de benodigde informatie op, terwijl `'/'` de hoofdpagina linkte.

- **Data Laden voor Vraag-Aanbod Pagina:** In dit deel haalde ik de data op voor de vraag-aanbod pagina.

##### Vraag-Aanbod (vraag-aanbod.ejs):
Op deze pagina moest ik een overzicht van de initiatieven tonen op basis van de ingeladen data. De data die ik in `app.ejs` had geladen met `{vraagaanbod: apiData}` paste ik hier toe.

https://github.com/Ronabundy1/server-side-rendering-server-side-website/blob/main/views/vraag-aanbod.ejs

- **Data Weergeven:** Voor elk item over vraag en aanbod laadde ik de data met behulp van de `forEach` functie. Om dit voor elk artikel afzonderlijk te doen, omringde ik dit met een `article` tag.

https://github.com/Ronabundy1/server-side-rendering-server-side-website/blob/main/views/detail.ejs

#### Conclusie:

Het bouwen van van de vraagaanbod ging op zich best wel goed, ik kwam eerst op een errors tegen maar dat kwam voornamelijk omdat ik eerst de vraag-aanbod en details ejs. in mijn partials had staan. verder heb ik geleerd dat het toevoegen van console statements mij echt heb geholpen met het begrijpen voor de logica van de serverside en debuggen.








