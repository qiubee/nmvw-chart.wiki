# Herkansing

Eerst heb ik d3 toegevoegd in html. Het probleem dat het eerst niet in wilde laden was omdat het `type` attribuut niet correct was. Die had ik niet meegegeven en daarom wilde het niet inladen. Nu ik dat heb toegevoegd werkt d3 nu wel.

Toen heb ik het data-opschoon-patroon toegevoegd van frontend-data repo die ik al had gemaakt. 

Ik haal eerst de data op van de SPARQL-API met een functie die de url en de query als parameters heeft. Dan zet ik het om in een json-object. Daarna wil ik de resultaten hebben uit het object en die geef ik terug als de functie wordt uitgevoerd. Omdat de duur van het ophalen van het bestand varieert, heb ik er een async await functie van gemaakt. Hiermee wacht het eerst totdat de `fetch`-functie is uitgevoerd en is uitgelezen, om daarna verder te gaan. De uiteindelijke functie is zo geworden: 

```
async function getData(url, query) {
    const response = await fetch(url + "?query=" + encodeURIComponent(query) + "&format=json");
    const json = await response.json();
    const data = json.results.bindings;
    return data;
}
```

Daarna wil ik de data filteren, zodat ik alleen de data heb die ik wil gebruiken. Dit heb ik gedaan door 