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
