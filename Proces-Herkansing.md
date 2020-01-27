# Herkansing

Eerst heb ik d3 toegevoegd in html. Het probleem dat het eerst niet in wilde laden was omdat het `type` attribuut niet correct was. Die had ik niet meegegeven en daarom wilde het niet inladen. Nu ik dat heb toegevoegd werkt d3 nu wel.

Toen heb ik het data-opschoon-patroon toegevoegd van frontend-data repo die ik al had gemaakt. 

## Data ophalen

Ik haal eerst de data op van de SPARQL-API met een functie die de url en de query als parameters heeft. Dan zet ik het om in een json-object. Daarna wil ik de resultaten hebben uit het object en die geef ik terug als de functie wordt uitgevoerd. Omdat de duur van het ophalen van het bestand varieert, heb ik er een async await functie van gemaakt. Hiermee wacht het eerst totdat de `fetch`-functie is uitgevoerd en is uitgelezen, om daarna verder te gaan. De uiteindelijke functie is zo geworden: 

```
async function getData(url, query) {
    const response = await fetch(url + "?query=" + encodeURIComponent(query) + "&format=json");
    const json = await response.json();
    const data = json.results.bindings;
    return data;
}
```

## Data transformeren

Daarna wil ik de data transformeren, zodat ik alleen de data heb die ik wil gebruiken voor de visualisatie. Dit heb ik gedaan door een functie te schrijven die andere functies aanroept. 

### Data filteren

De eerste functie die het aanroept is de filterData functie. Deze functie maakt een nieuw object van de data die als parameter meegegeven wordt. Het kijkt of er in de data het volgende in de data voorkomt:
 * Naam van continent
 * Naam van land
 * coordinaten
 * categorie
 * Aantal objecten

Dit doe ik door de `hasOwnProperty` methode te gebruiken. Die kijkt of er een meegegeven naam voorkomt in het object. Dit is een voorbeeld of er een continent in de data voorkomt: 
```
if (item.hasOwnProperty("continent") === true) {
            filtered.continent = item.continent.value;
        }
```
Als het voorkomt, voegt het de waarde toe aan het nieuwe object. Deze nieuwe objecten zullen als een nieuw geheel object worden teruggeven. Hiermee blijft er een object over die alleen de data heeft die relevant is. De uiteindelijke functie is zo geworden:
```
function filterData(data) {
    data = data.map(item => {
        let filtered = {};
        if (item.hasOwnProperty("continent") === true) {
            filtered.continent = item.continent.value;
        }
        if (item.hasOwnProperty("countryName") === true) {
            filtered.country = item.countryName.value;
        }
        if (item.hasOwnProperty("lat") === true) {
            filtered.lat = Number(item.lat.value);
        }
        if (item.hasOwnProperty("long") === true) {
            filtered.long = Number(item.long.value);
        }
        if (item.hasOwnProperty("category") === true) {
            filtered.category = item.category.value;
        }
        if (item.hasOwnProperty("objCount") === true) {
            filtered.objects = Number(item.objCount.value);
        }
        return filtered;
    });
    return data;
}
```

Na de gefilterde data te hebben, waren de namen van de landen nog in het Engels. Die wilde ik vertalen naar het Nederlands en daarvoor had ik al een module geschreven en die heb ik gebruikt om dat om te zetten. Daarna wilde ik de data groeperen per continent en per categorie. Dit heb ik gedaan door een groepeer-functie te schrijven.

### Data groeperen

In de groepeer-functie maak ik gebruik van `d3.nest()`. Door een `key()` methode te gebruiken, kun je bepalen waarop je de data wil groeperen. Ik heb dit eerst gedaan voor de continenten en daarna voor de landen. Dit door in de anonieme functie in de `key()` methode de key te bepalen. De uitendelijke code van de groepering is als volgt tot stand gekomen:
```
data = d3.nest()
        // groepeer per continent
        .key(function (d) {
            return d.continent; 
        })
        // groepeer per land
        .key(function (d) {
            return d.country;
        })
        .entries(data);
```
