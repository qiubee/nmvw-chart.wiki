# Week 1

## Maandag 4 november

Ik ben begonnen met het maken van de repository [functional-programming](https://github.com/qiubee/functional-programming). Daarbij heb ik een readme aangemaakt en heb ik daarin de opdracht beschreven. Daarna ben ik begonnen met het creëren van het concept. Ik ben naar de collectie van [Stichting Nationaal Museum van Wereldculturen (NMVW)](https://collectie.wereldculturen.nl/) gegaan om te kijken voor inspiratie voor een datavisualisatie. Ik heb ook gezocht naar de werken van tentoonstellingmaker Rik Herder. Ik heb daarbij een [magazine](https://www.uva.nl/binaries/content/assets/studentensites/fgw/fgw-gedeelde-content/babel/181126-babel-dec---web.pdf) gevonden voor de Faculteit der Geesteswetenschappen van de Universiteit van Amsterdam, waar hij geïnterviewd is over de tentoonstelling *Cool Japan*.

Daarna ben ik naar de d3 gegaan en heb ik de d3 library geïnstalleerd voor het project. Ik ben toen ook naar de website gegaan om naar de documenten van de [d3](https://d3js.org/) library te kijken om te weten te komen wat je er mee kan doen. Wat ik te weten ben gekomen staat in [Geleerd in d3 docs](#geleerd-in-d3-docs).

Na een deel van de docs te hebben gelezen, heb ik het concept gemaakt. Mijn concept is om een kaart te laten zien met bolletjes per werelddeel waar de bolletjes in de vorm zijn van pie charts die de top 3 meest voorkomende categorieën laat zien. De grootte van de bolletjes laten zien hoeveel voorwerpen er binnen het werelddeel in de collectie zitten.

In de middag heeft Laurens een livecode tutorial gegeven over hoe je van een lijst van linkjes een string maakt, daarvan een array maakt en daarvan weer een lijst van linkjes maakt. Wat ik daarvan heb geleerd is hoe je met `.slice` een string met linkjes aan elkaar kunt losmaken. Door `.slice("\n")` te doen, heb je een string verdeelt die op een nieuwe lijn verder gaat. Door `.join` te gebruiken maak je er weer een string van. Ook heb ik geleerd hoe je met kleine functies code kan hergebruiken.

### Geleerd in d3 docs

Hieronder staat wat je met d3 kunt doen.

#### Elementen selecteren in d3

In plaats van een loop te schrijven om alle elementen te selecteren waarvan je bijvoorbeeld de kleur wil veranderen kun je met d3 het element selecteren met `selectAll`. In het volgende voorbeeld is te zien dat je met één regel alle `<p>` elementen de kleur naar blauw zet.

```javascript
d3.selectAll("p").style("color", "blue");
```

Ook kun je één element selecteren.

```javascript
d3.select("body").style("background-color", "black");
```

[(meer informatie over selecteren van elementen)](https://github.com/d3/d3-selection)

#### Dynamische eigenschappen

Stijl, attributen en andere eigenschappen kunnen worden gespecificeerd als functies van data in D3. Dit betekent dat je met functies stijlen, attributen en andere eigenschappen kan veranderen. Een voorbeeld dat ze laten zien is hoe je de kleur van de tekst willekeurig kan veranderen.

```javascript
d3.selectAll("p").style("color", function() {
    return "hsl(" + Math.random() * 360 + ",100%,50%)"
});
```

[(meer informatie over seleaanaanaancteren van elementen)](https://github.com/d3/d3-selection)

## Dinsdag 5 november

Ik heb de wiki aangemaakt in mijn repository. Daarin heb ik een inhoudspagina, procespagina en het conceptpagina aangemaakt. In de conceptpagina heb ik mijn concept beschreven en de schets die ik gister had gemaakt erin gezet. Verder heb ik in de readme mijn concept beschreven.

Ik heb SPARQL queries gemaakt om data op te halen van de collectie. Ik stuitte daar op een paar problemen. Met het ophalen van het werelddeel kwamen er heel weinig resultaten naar boven. Ik had een regel ingevoerd dat het alle objecten bij elkaar optelt, maar dat aantal was verdacht laag. Het blijkt dat objecten onder de term van het werelddeel niet worden meegenomen in het totale aantal objecten.

Ook bij de categorieën was er een probleem, namelijk dat er meerdere bewoordingen zijn per categorie en daardoor het aantal objecten over meerdere termen verdeeld zijn. Wat ik nu als oplossing heb bedacht is door per werelddeel een query op te stellen met daarin alle objecten verdeeld over de plaatsen, dat in JavaScript per werelddeel bij elkaar toe te voegen, daarna een andere query op te stellen waarbij per plaats en per categorie het aantal objecten wordt opgeteld en dan met JavaScript de categorieën met dezelfde naam maar anders geschreven, bijvoorbeeld met hoofdletter in het begin, per categorie bij elkaar op te tellen. Zo wil ik per werelddeel het aantal objecten hebben en per werelddeel de categorieën met de meeste objecten.

Uiteindelijk wil ik deze query:

```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?obj ?objLabel (COUNT(?obj) AS ?objCount) WHERE {
  ?sub edm:isRelatedTo ?obj .
  ?obj skos:prefLabel ?objLabel .
} 
GROUP BY ?obj ?objLabel 
ORDER BY DESC(?objCount)
```

samenvoegen met:

```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?placeName ?type (COUNT(?obj) AS ?objAmount)  WHERE {
    # <hier de link uit thesaurus van werelddeel>
    skos:narrower* ?place .
    ?obj dc:type ?type ;
         dct:spatial ?place .
    ?place skos:prefLabel ?placeName .
}
ORDER BY DESC(?objAmount)
```

Verder heb ik feedback gevraagd aan Rik Herder. Ik heb mijn concept aan Rik uitgelegd. Zijn feedback over het concept is dat het interactief of statisch kan zijn. Je kunt het interactief te maken door op de cirkeldiagrammen te drukken en dan maximaal in te zoomen op het land. Ook zei hij dat een top 3 van categorieën misschien te weinig is en het daarom beter zou zijn om een top 5 te maken. Hierdoor voorkom je dat de categorieën/objecten op elkaar lijken. Verder zou de grootte van de cirkeldiagram ook weg kunnen, maar de grootte laat ook zien hoeveel objecten er in de collectie zitten bij het continent.

TODO voor Vrijdag:

* Survey gebruiken van studenten en daarvan data opschonen voor data cleaning patroon
* SPARQL query testen beschrijven
* Beschrijven code experimenten
* Reflectie (eigen uitleg) functional programming schrijven

## Woensdag 6 november

Aan het begin van de dag ben ik begonnen met het opschonen van de data uit de enqeute onder studenten. De data die ik wil opschonen is de lievelingskleur van studenten. Er zijn namelijk op verschillende manieren HEX codes geschreven: met hoofdletters, zonder hoofdletters, zonder een hash-teken of er is een woord geschreven om de lievelingskleur te beschrijven. Ik wil dit met een functie opschonen.

Ik ben de hele dag bezig geweest met het opschonen van de data uit de enquete. Wat ik heb gedaan heb ik bijgehouden in [Proces data opschonen (deel 1)](https://github.com/qiubee/functional-programming/wiki/Proces-data-opschonen-(studentenenqu%C3%AAte)#proces-opschonen-deel-1).

## Donderdag 7 november

Vandaag ben ik verder gegaan met de functie die de data van de hexcodes opschoond. Hoe ik verder ben gegaan is te zien in [Proces data opschonen (deel 2)](https://github.com/qiubee/functional-programming/wiki/Proces-data-opschonen-(studentenenqu%C3%AAte)#proces-opschonen-deel-2).

## Vrijdag 8 november

Vandaag heb ik de functie eindelijk compleet. De functie kan een lijst van antwoorden veranderen in gestandaardiseerde hex codes. De functie geeft een lijst van goede hexcodes terug of een lege string als het niet kan worden vervormd naar hex codes. De functie is te zien op de github-pagina van functional-programming als [clean-hex-data.js](https://github.com/qiubee/functional-programming/blob/master/clean-hex-data.js). Hoe ik de functie werkend heb gemaakt is te bekijken in [Proces data opschonen (deel 3)](https://github.com/qiubee/functional-programming/wiki/Proces-data-opschonen-(studentenenqu%C3%AAte)#proces-opschonen-deel-3).

Tijdens het maken van de functie om data op te schonen, heb ik zelf ook andere functie geschreven die karakters in een string kopieert. De functie is te zien in de map *modules* van de github-pagina van functional-programming als [multiply-characters-in-string.js](https://github.com/qiubee/functional-programming/blob/master/modules/multiply-characters-in-string.js).Hoe ik die functie heb gemaakt is te bekijken in [Nieuwe functie: verdubbelen karakters]().