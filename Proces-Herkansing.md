# Herkansing

Eerst heb ik d3 toegevoegd in html. Het probleem dat het eerst niet in wilde laden was omdat het `type` attribuut niet correct was. Die had ik niet meegegeven en daarom wilde het niet inladen. Nu ik dat heb toegevoegd werkt d3 nu wel.

Toen heb ik het data-ophaal-patroon gemaakt. Hoe ik dit heb gedaan is te zien in [Proces data opschonen: collectie NMVW](https://github.com/qiubee/functional-programming/wiki/Proces-data-opschonen-(collectie-NMWV)).

Daarna ben ik de visualisatie gaan maken. Dit heb ik gedaan door het voorbeeld van een lollipop-chart te gebruiken: https://www.d3-graph-gallery.com/graph/lollipop_horizontal.html.

Voor de interactie heb ik dit voorbeeld gebruikt: https://vizhub.com/Razpudding/c635efa650a3433f830c7fb656d9c138?edit=files&file=index.js

## Visualiseren

Ik heb eerste de variabelen aangemaakt van het svg, x-as en y-as:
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

Daarna ben ik de data gaan veranderen in de data die ik heb:
```
const y = d3.scaleBand()
        .range([0, 700])
        .domain(data.map(function(d) { return d.key; }))
        .padding(1);
```
Ook heb ik variabelen toegevoegt zoals de breedte, de hoogte en marges:
```
const height = 400;
const width = 600;
const margin = {top: 50, left: 50};
```

Dit zodat de grafiek niet afgesneden wordt. Daarna ben ik de assen gaan toevoegen:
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

Daarna ben ik de lijnen gaan toevoegen:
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

Als laatst ben ik de cirkels gaan toevoegen:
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

De grafiek kwam er zo uit:
![Website met eerste statische visualisatie](https://github.com/qiubee/functional-programming/blob/static/images/static-lollipop-chart.png)

Alleen het totaal objecten per continent werd met elkaar vergeleken, terwijl ik de categorieen van een continent wilde laten zien.

## Interactie

Toen ik de visualisatie had gemaakt had ik alleen