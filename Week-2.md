# Week 2

## Maandag 11 november

Vandaag heb ik Express geinstalleerd voor het project om dynamisch de data te halen vanuit de SPARQL API. Hierna heb ik een video tutorial van Express ([Express JS Crash Course](https://www.youtube.com/watch?v=L72fhGm1tfE)) bekeken en heb ik het begin bekeken van de video tutorial van [Working with Data and APIs in JavaScript](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X) om te weten hoe je de data om kan zetten naar verschillende formaten (text, blob, json).

## Dinsdag 12 november

Ik heb in de morgen de wiki geupdate en de readme aangepast. Ook heb ik de tutorial van [Working with Data and APIs in JavaScript](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6YxDKpFzf_2D84p0cyk4T7X) verder bekeken en ben ik begonnen met het ophalen van data met de SPARQL query. Ik heb een Express server aangemaakt met een public map waar ik de html, css en javascript in heb zitten. Ik ben daarna begonnen met het ophalen van de data uit de database van het NMVW. Dit heb ik gedaan door de `fetch()` functie te gebruiken. Ik ben naar de dynamic dashboard repo van [Laurens (Razpudding)](https://github.com/Razpudding/dynamic-dashboard) gegaan en ben naar de code bij de stap [Fetching remote data](https://github.com/Razpudding/dynamic-dashboard/commit/df253364ba9b9c77eef6e34c975b3c8b6077e0d5) gaan kijken over hoe je data op moet halen met SPARQL. Daarmee heb ik de data in json formaat binnen gekregen. Dit heb ik gedaan met de volgende code:

```javascript
fetch(data.url + "?query=" + encodeURIComponent(data.query) + "&format=json")
.then(response => response.json())
.then(json => console.log(json))
.catch(error => console.log(error));
```

Ik heb een object `data` aangemaakt met daarin alle benodigdheden om data op te halen. Ik heb daarin de url van de API, mijn geschreven SPARQL query en de links naar de thesaurus van continenten. Ik wil de continenten ophalen uit de database door ze in de query te zetten.

## Woensdag 13 november

Ik ben verder gegaan met het ophalen van de data en omvormen naar data die d3 kan begrijpen. Ik heb de `fetch()` functie uitgebreid. Ik kreeg eerst een json-object met een header en daarin genest de results en bindings. Ik wilde alleen de resultaten hebben dus heb ik de volgende code gebruikt om dat te krijgen:

```javascript
.then(json => json.results.bindings)
```

Hier maak ik van json een json met alleen de data daarin.

Daarna zag ik in de json bij de waarden labels staan van de SPARQL query. Ik wilde die veranderen naar korte namen en in een andere array zetten. Dat deed ik met de `.map` methode. Ik zag op de [MDN pagina van de map methode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) hoe je dat kon doen. Ik heb toen de volgende code geschreven:

```javascript
.then(data => data.map(item => { // maakt nieuwe array met juiste label voor de waarden
        let cleanData = {};
        cleanData.amount = Number(item.objCount.value);
        cleanData.category = item.type.value;
        cleanData.place = item.placeName.value;
        return cleanData;
    })
)
```

Hiermee kreeg ik een array van objecten met de plaatsnaam, de categorie en het aantal objecten gevonden uit de plaats. Dit is de code die de data ophaalt en omzet in een nieuwe array:

```javascript
fetch(nmvw.apiURL + "?query=" + encodeURIComponent(nmvw.apiQuery) + "&format=json") //
    .then(response => response.json()) // zet data om in JSON formaat
    .then(json => json.results.bindings) // zet JSON om in de waarden van de resultaten
    .then(data => data.map(item => { // maakt nieuwe array met juiste label voor de waarden
        let cleanData = {};
        cleanData.amount = Number(item.objCount.value);
        cleanData.category = item.type.value;
        cleanData.place = item.placeName.value;
        return cleanData;
    }))
    .catch(error => console.error(error));
```

Met het schrijven van deze code had ik veel problemen met de syntax. Ik zag in de tutorial van gisteren dat je een fetch functie ook kan schrijven met async await. Daarom heb ik de fetch functie omgezet naar een async functie. Daarmee kreeg ik de volgende code:

```javascript
async function getData(url, query) {
    const response = await fetch(url+ "?query=" + encodeURIComponent(query) + "&format=json");
    const json = await response.json();
    const data = await json.results.bindings;
    const normalizedData = await data.map(item => {
        let newArr = {};
        newArr.amount = Number(item.objCount.value);
        newArr.category = item.type.value;
        newArr.place = item.placeName.value;
        return newArr;
    });
    console.log(json);
}
```

Door dit te doen werd het voor mij makkelijker om te lezen wat er gebeurde. Ik ga dus hiermee verder voor het opschonen van de data.

Verder heb ik de repo van Deiver ([Loquino](https://github.com/loquino)) gereviewd. En als laatst vandaag heb ik een github-pages branch aangemaakt die de app live zal laten zien, heb ik alles gepusht naar de repo en heb ik de readme geupdate.

## Donderdag 14 november

Ik ben begonnen met het importeren van d3 in het javascript bestand. Ik heb het geprobeerd te importeren maar ik kreeg telkens errors. Ik ben daarom gaan werken zonder server en heb een speciale map aangemaakt waar ik html, css en javascript in zet. In de html zet ik dan een d3 script die opgehaald wordt van d3.org.

Daarna wilde ik de data die ik binnen heb gekregen met de async fetch functie op een kaart neerzetten met d3. Ik ben begonnen om met d3 een map te maken en de data erin te krijgen. Omdat ik d3 niet echt begreep heb ik een [artikel](https://www.tutorialspoint.com/d3js/index.htm) gevonden waar d3 goed wordt uitgelegd. Die heb ik in mijn eigen woorden opgeschreven, zodat ik er later in kan kijken als ik iets niet begrijp. Ik heb daarna alles naar de repo gepusht en de wiki geupdate.