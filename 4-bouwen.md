Week 1 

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

Verder moet ik de alle data op mijn vraagaanbod pagina kunnen laten weergeven door gebruik te maken van een loop heb ik nog niet af gekregen


