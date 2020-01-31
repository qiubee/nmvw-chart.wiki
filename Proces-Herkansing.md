# Herkansing

Eerst heb ik d3 toegevoegd in html. Het probleem dat het eerst niet in wilde laden was omdat het `type` attribuut niet correct was. Die had ik niet meegegeven en daarom wilde het niet inladen. Nu ik dat heb toegevoegd werkt d3 nu wel.

Toen heb ik het data-ophaal-patroon gemaakt. Hoe ik dit heb gedaan is te zien in [Proces data opschonen: collectie NMVW](https://github.com/qiubee/functional-programming/wiki/Proces-data-opschonen-(collectie-NMWV)).

Daarna ben ik de visualisatie gaan maken. Ik ben van visualisatievorm verandert, omdat een kaart met cirkeldiagrammen niet duidelijk de verschillen laat zien. Ik heb gezocht naar visualisatievormen die beter verschillen kan laten zien en met veel data omkan. Ik ben uitgekomen op een lollipop-chart, omdat deze vorm veel data aankan (dat heb ik nodig omdat ik veel categorieen heb) en verschillen kan laten zien. Ik heb de visualisatie gemaakt door het voorbeeld van een lollipop-chart te gebruiken: https://www.d3-graph-gallery.com/graph/lollipop_horizontal.html.

Voor de interactie heb ik dit voorbeeld gebruikt: https://vizhub.com/Razpudding/c635efa650a3433f830c7fb656d9c138?edit=files&file=index.js

## Visualiseren

Ik heb eerste de variabelen aangemaakt van het svg, x-as en y-as. Ik heb in de html al een `<div>` staan en daar wil ik de visualisatie in zetten. Voor de x-as wil ik het aantal objecten (hoeveelheid) laten zien dus heb ik `scaleLinear` gebruikt. Die gebruikt een lineare schaal en dat betekent dat het vanaf 0 gaat tot aan het gegeven eindaantal. Het berekend ook intervals tussen nul en het gegeven eindaantal.

Voor de y-as heb ik `scaleBand` gebruikt. Hiermee kun je elke categorie meegeven en het geeft het de ruimtes mee (padding) tussen elke categorie als het geplaatst wordt op de y-as.
```
const svg = d3
        .select("div")
        .append("svg")

const x = d3.scaleLinear()
        .domain([0, 13000)])
        .range([0, 400]);

const y = d3.scaleBand()
        .range([0, 700])
        .domain(data.map(function(d) { return d.Country; }))
        .padding(1);

```

Daarna ben ik voor de y-as de data gaan veranderen in de data die ik heb:
```
const y = d3.scaleBand()
        .range([0, 700])
        .domain(data.map(function(d) { return d.key; }))
        .padding(1);
```

Ook heb ik variabelen toegevoegt zoals de breedte, de hoogte en marges. Dit zodat ik een vaste hoogte en breedte heb van de visualisatie. Met marges kan ik de ruimte in de visualisatie creëren en zorgt het ervoor dat de grafiek niet afgesneden wordt.
```
const height = 400;
const width = 600;
const margin = {top: 50, left: 50};
```

Daarna ben ik de assen gaan toevoegen. Voor elke as heb ik een groep aangemaakt, zodat ik het later kan makkelijker kan selecteren. Voor de x-as roteer ik de getallen 45 graden zodat het makkelijker is om te lezen.
```
svg.append("g")
        .attr("transform", "translate(0," + height + ")")
        .call(d3.axisBottom(x))
        .selectAll("text")
            .attr("transform", "translate(-10, 2) rotate(-45)")
            .style("text-anchor", "end");

svg.append("g")
        .call(d3.axisLeft(y));
```

Daarna ben ik de lijnen gaan toevoegen. Om een lijn te maken heb je 4 coördinaten nodig, elk voor iedere hoek.
```
svg.selectAll()
        .data(data)
        .enter()
        .append("line")
        .attr("x1", function(d) { return x(d.objects); })
        .attr("x2", x(0))
        .attr("y1", function(d) { return y(d.key); })
        .attr("y2", function(d) { return y(d.key); })
        .attr("stroke", "black");
```

Als laatst ben ik de cirkels gaan toevoegen. De positie is de x en y as van de cirkel en die zijn berekend met de `scaleLinear` en `scaleBand` variabelen.
```
svg.selectAll("circles")
        .data(data)
        .enter()
        .append("circle")
        .attr("cx", function(d) { return x(d.objects); })
        .attr("cy", function(d) { return y(d.key); })
        .attr("r", 3.5)
        .attr("stroke", "black");
```

Dit heb ik allemaal in de functie `plotData()` gezet en ziet er nu zo uit:
```
function plotData(data) {
    const height = 400;
    const width = 600;
    const margin = {top: 50, left: 50};
    const max = d3.max(data.map(function (d) { return d.objects;}));

    const svg = d3
        .select("div")
        .append("svg")
        .attr("height", height + margin.top)
        .attr("width", width + margin.left)
        .append("g")
        .attr("transform", "translate(" + margin.left + ",0)");

    const x = d3.scaleLinear()
        .domain([0, (max + (max / 100 * 10))])
        .range([0, width]);

    const y = d3.scaleBand()
        .range([0, height])
        .domain(data.map(function(d) { return d.key; }))
        .padding(1);
    
    svg.append("g")
        .attr("transform", "translate(0," + height + ")")
        .call(d3.axisBottom(x))
        .selectAll("text")
            .attr("transform", "translate(-10, 2) rotate(-45)")
            .style("text-anchor", "end");

    svg.append("g")
        .call(d3.axisLeft(y));
    
    // lijnen toevoegen
    svg.selectAll()
        .data(data)
        .enter()
        .append("line")
        .attr("x1", function(d) { return x(d.objects); })
        .attr("x2", x(0))
        .attr("y1", function(d) { return y(d.key); })
        .attr("y2", function(d) { return y(d.key); })
        .attr("stroke", "black");

    // cirkels toevoegen
    svg.selectAll("circles")
        .data(data)
        .enter()
        .append("circle")
        .attr("cx", function(d) { return x(d.objects); })
        .attr("cy", function(d) { return y(d.key); })
        .attr("r", 3.5)
        .attr("stroke", "black");

}
```

De grafiek kwam er zo uit te zien:
![Website met eerste statische visualisatie](https://github.com/qiubee/functional-programming/blob/master/images/static-lollipop-chart.png)

Alleen het totaal aantal objecten per continent werd met elkaar vergeleken, terwijl ik de categorieën van een continent wilde laten zien. Ik heb daarom de data verandert, zodat het alleen de categorieen krijgt. Daarom heb ik het volgende bovenaan in de functie toegevoegd:
```
data = data[0].categories;
```

Toen waren de continenten weg en werden de categorieën getoond:
![Website met tweede statische visualisatie](https://github.com/qiubee/functional-programming/blob/master/images/static-lollipop-chart%20(2).png)

Ik wilde eigenlijk alle continenten laten zien, en ik wist dat het mogelijk was om met een dropdown menu de data te filteren door dit voorbeeld: https://vizhub.com/Razpudding/c635efa650a3433f830c7fb656d9c138. Ik ben dus daarna interactie gaan toevoegen, zodat alle continenten te zien waren. Hoe ik dat heb gedaan en hoe ik de visualisatie compleet heb gemaakt is te zien in [**Interactie**](https://github.com/qiubee/functional-programming/wiki/Proces-Herkansing/#interactie).

## Interactie

Toen ik de visualisatie had gemaakt had ik alleen nog een statische visualisatie van het continent Azië (de tweede statische visualisatie). Toen ik keek in het [voorbeeld](https://vizhub.com/Razpudding/c635efa650a3433f830c7fb656d9c138) zag ik dat er een formulier was aangemaakt met daarin de opties de keys van de data. Ik heb daarom een functie `addForm()` gemaakt die een formulier toevoegt. De functie geef ik de data mee, zodat ik de namen van de continenten kan toevoegen. 

### `addForm()` functie
Ik heb eerst een formulier aangemaakt in de `<div>` en een label toegevoegd:

```
const form = d3.select("div")
        .append("form");

    form.append("label")
        .attr("for", "select-continent")
        .text("Kies een werelddeel");
```

Daarna ben ik `<select>` gaan toevoegen, zodat ik een dropdown menu krijg. En er moest ook nog `<option>` bij, anders werkte het niet:
```
const select = form.append("select")
        .attr("name", "continents")
        .attr("id", "select-continent");

select.selectAll("option")
        .data(data)
        .enter()
        .append("option")
        .attr("value", function (d) {
            return d;
        })
        .text(function (d) {
            return d;
        });
```

Toen ik keek in de browser waren de namen niet juist. Ik zag telkens **[object Object]** voor elke optie. Ik heb daarom gekeken hoe dat kwam en zag dat ik de namen van de continenten uit de data moest halen. Ik heb daarom de `map()` methode uitgevoerd op de data en de namen teruggegeven uit de functie en meegegeven aan een nieuwe variabele `values`:
```
const values = data.map(function (d) {
        return d.key;
    });
```

Deze variabele heb ik meegegeven als data bij de opties:
```
select.selectAll("option")
        .data(values)
        .enter()
        .append("option")
        .attr("value", function (d) {
            return d;
        })
        .text(function (d) {
            return d;
        });
```

Dit werkte wel en kreeg uiteindelijk dit te zien in de browser:
![Website met eerste interactieve visualisatie](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart.png)

Het probleem alleen was dat het nog niet interactief was. Als je op een ander continent klikte, gebeurde er niks. Daarom keek ik weer in het voorbeeld en zag dat er een onchange eventListener was op het `<select>` element die een functie activeerde als er een andere waarde werd gekozen. Ik heb daarom een nieuwe functie `updateChart()` toegevoegd die ik nog moet schrijven:
```
const select = form.append("select")
        .attr("name", "continents")
        .attr("id", "select-continent")
        .on("change", function (d) {
            updateChart.call(this, data, d);
        });
```

Hier wordt met `.on("change")` een functie aangeroepen. Omdat ik wil weten welk element is geselecteerd, moet ik `this` meegeven aan de functie die wordt aangeroepen. Door na de functie `.call` te gebruiken, kan ik `this` meegeven aan de functie. Daarna ben ik de `updateChart()` functie gaan schrijven.

### `updateChart()` functie
Ik heb de code in de `plotChart()` functie gekopieert en in de `updateChart()` functie neergezet. Toen ik de functie uitvoerde voegde het dezelfde grafiek toe. Dat wilde ik niet. Ik heb daarom de `svg` variabele gewijzigd en heb `d3.select()` gebruikt om de al bestaande svg te selecteren:
```
const svg = d3.select("div svg g");
```

Ik heb daarna gekeken of ik het geselecteerde continent kon krijgen. Eerst heb ik gekeken of `this` de juiste waarde geeft. Ik heb het gelogt en daar kwam `<select>` uit. Toen ik naar het voorbeeld keek, zag ik dat de gekozen waarde bewaard werd in `this.value`. Toen ik dit logde in de console zag ik de juiste naam van het continent die geselecteerd was. Ik heb daarom een nieuwe variabele `selected` aangemaakt en daar de waarde ingezet:
```
const selected = this.value;
```

Toen moest ik ook de juiste data filteren als je een continent had geselecteerd. Dit heb ik gedaan door over de data heen te gaan en geloopt over de key die overeen kwam met het geselecteerde continent. Als het `true` was dan voegde het de data daarvan toe aan een nieuwe variabele `selectedData`. Dit kan ik later toevoegen aan de grafiek. De code ziet er zo uit:
```
let selectedData;
data.map(function (d) {
    if (selected === d.key) {
        selectedData = d.categories;
        return;
    }
});
```

Toen ben ik gaan kijken hoe je de lijnen en cirkels kunt updaten. Ik heb naar het voorbeeld gekeken en zag dat er `join()` was gebruikt. Toen ik dit opzocht zag ik dat het kijkt of het `enter`, `update` of `exit` moet uitvoeren. Als de array van `update` en `exit` leeg zijn, voert het de `enter` uit. Anders kijkt het of er data leeg is en voert het `exit` uit en wordt het element verwijdert. Met `update` blijft de positie hetzelfde maar wordt de waarde verandert en rekent het de nieuwe waarde uit. Met `join()` worden er gekeken naar alle *states* en voert het de functie uit die erbij hoort. Ik heb daarom dit gebruikt en het zo gewijzigd dat het voor de lollipop chart werkt. Na steeds te proberen is dit het `enter`-`update`-`exit`-patroon geworden:
```
svg.selectAll(".line")
        .data(selectedData)
        .join(
            // lijnen toevoegen
            function (enter) { 
                enter.append("line")
                    .attr("class", "line")
                    .attr("x1", function (d) { return x(d.objects); })
                    .attr("x2", x(0))
                    .attr("y1", function (d) { return y(d.key); })
                    .attr("y2", function (d) { return y(d.key); });
        },  // positie en lengte updaten
            function (update) {
                update
                    .attr("x1", function (d) { return x(d.objects); })
                    .attr("x2", x(0))
                    .attr("y1", function (d) { return y(d.key); })
                    .attr("y2", function (d) { return y(d.key); });
        },  // lege elementen verwijderen
            function (exit) { exit.remove(); }
        );

    svg.selectAll(".circle")
        .data(selectedData)
        .join(
            // cirkels toevoegen
            function (enter) { 
                enter.append("circle")
                    .attr("class", "circle")
                    .attr("cx", function (d) { return x(d.objects) + 5; })
                    .attr("cy", function (d) { return y(d.key); })
                    .attr("r", 4);

        },  // positie updaten
            function (update) { 
                update
                    .attr("cx", function (d) { return x(d.objects) + 2.5; })
                    .attr("cy", function (d) { return y(d.key); });
        },  // lege elementen verwijderen
            function (exit) { exit.remove(); }
        );
```

Hierna ben ik code van de `plotChart()` functie stap voor stap gaan verwijderen totdat het niet meer werkte. Uiteindelijk was dit over van de functie:
```
const height = 450;
const width = 600;
const margin = {top: 70, left: 310};

const svg = d3
        .select("div")
        .append("svg")
        .attr("height", height + margin.top)
        .attr("width", width + margin.left)
        .append("g")
        .attr("transform", "translate(" + margin.left + ",0)");
```

Ik kan dus in de `plotChart()` de functie `updateChart()` neerzetten en de hoogte en breedte meegeven. Toen ik dat had gedaan werkte het, maar alleen als je een continent selecteerd uit de dropdown. Als je een ander continent selecteerde, zagen de grafieken er zo uit:

#### *Azië*
![Website met tweede interactieve visualisatie (Azië)](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(2).png)

#### *Oceanië*
![Website met tweede interactieve visualisatie (Oceanië)](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(2.1).png)

Het is duidelijk te zien dat de waarden van de x-as niet meeschalen. Dit komt omdat ik bij de x-as de `domain()` een vaste waarde heb gegeven. Om de maximale waarde te berekenen heb ik `d3.max()` gebruikt. Daarbij moest ik de hoogste waarde van de objecten meegeven. Dit heb ik gedaan met `selectedData.map()`. In de variabele `selectedData` zitten alle categorieen opgeslagen met daarbij de objecten. Ik heb daarbij de objecten meegegeven aan de functie. Uiteindelijk heb ik de maximale waarde in een eigen variabele `max` gezet en meegegeven aan de `domain()`. Dit is de code:
```
const max = d3.max(selectedData.map(function (d) { return d.objects; }));
```

De x-variabele ziet er nu zo uit:
```
const x = d3.scaleLinear()
        .domain([0, max])
        .range([0, width]);
```

Toen zag ik dat de cirkel werd afgesneden, dus heb ik bij de maximale waarde 10% erbij gedaan. Hopelijk zodat het binnen de grafiek blijft. Dus uiteindelijk is de x-variabele zo:
```
const x = d3.scaleLinear()
        .domain([0, (max + (max / 100 * 10))])
        .range([0, width]);
```

**Nu werkte het wel!!:**
#### *Azië*
![Website met derde interactieve visualisatie (Azië)](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(3).png)

#### *Oceanië*
![Website met derde interactieve visualisatie (Oceanië)](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(3.1).png)

Daarna moest het nog werken als de grafiek de eerste keer werd ingeladen. Om dat te doen zag ik in het voorbeeld dat je de variabele waar `this.value` in zat kon checken of `this` bestaat. Met `? :` kun je kijken of een waarde die je geeft `true` of `false` is. Als het `true` is geeft het de waarde terug achter `?`, maar als het `false` is geeft het de waarde terug achter `:`. Dit heb ik gebruikt met `this`. Als `this` bestaat geef dan de waarde van het dropdown menu, maar als het `false` is, dus als er nog niets is geselecteerd, dan geef dan de string `"Azië"` terug. Zo moet het bij de eerste keer uitvoeren de data van Azië meegeven. En dit werkte gelukkig :smile:.

Als laatst heb ik de labels toegevoegt naast de assen d.m.v. `text()` en transform. De y-as heb ik als label *Categorie* gegeven en de x-as heb ik als label *Aantal objecten* gegeven:
![Website met vierde interactieve visualisatie (labels toegevoegd)](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(4).png)

## Puntjes op de i

Nu ik de visualisatie heb, ben ik de visualisatie gaan stijlen en heb ik transities toegevoegd. De uiteindelijke interactieve visualisatie ziet er nu zo uit:
![Website met uiteindelijke interactieve visualisatie](https://github.com/qiubee/functional-programming/blob/master/images/interactive-lollipop-chart%20(result).png)

En voor een live demo klik **[hier](https://qiubee.github.io/functional-programming/)**.