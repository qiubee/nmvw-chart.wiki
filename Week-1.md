# Week 1

## Maandag 4 november

Ik ben begonnen met het maken van de repository [functional-programming](https://github.com/qiubee/functional-programming). Daarbij heb ik een readme aangemaakt en heb ik daarin de opdracht beschreven. Daarna ben ik begonnen met het creëren van het concept. Ik ben naar de collectie van [Stichting Nationaal Museum van Wereldculturen (NMVW)](https://collectie.wereldculturen.nl/) gegaan om te kijken voor inspiratie voor een datavisualisatie. Ik heb ook gezocht naar de werken van tentoonstellingmaker Rik Herder. Ik heb daarbij een [magazine](https://www.uva.nl/binaries/content/assets/studentensites/fgw/fgw-gedeelde-content/babel/181126-babel-dec---web.pdf) gevonden voor de Faculteit der Geesteswetenschappen van de Universiteit van Amsterdam, waar hij geïnterviewd is over de tentoonstelling *Cool Japan*.

Daarna ben ik naar de d3 gegaan en heb ik de d3 library geïnstalleerd voor het project. Ik ben toen ook naar de website gegaan om naar de documenten van de [d3](https://d3js.org/) library te kijken om te weten te komen wat je er mee kan doen. Wat ik te weten ben gekomen staat in [Geleerd in d3 docs](#geleerd-in-d3-docs).

Na een deel van de docs te hebben gelezen, heb ik het concept gemaakt. Mijn concept is om een kaart te laten zien met bolletjes per werelddeel waar de bolletjes in de vorm zijn van pie charts die de top 3 meest voorkomende categorieën laat zien. De grootte van de bolletjes laten zien hoeveel voorwerpen er binnen het werelddeel in de collectie zitten.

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