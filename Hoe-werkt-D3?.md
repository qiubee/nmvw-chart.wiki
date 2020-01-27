# D3 [*](https://www.tutorialspoint.com/d3js/index.htm)

Met d3 is het mogelijk om elementen te maken en attributen door te geven met de data die meegegeven worden. Om bijvoorbeeld een visualisatie te maken is het maken van een svg-element het beste. Hiermee kun je namelijk complexe vormen maken en de data toevoegen door waarden mee te geven aan attributen, zoals de positie, de grootte en de vorm. Ook kun je met d3 interactie toevoegen. Dit werkt hetzelfde als een eventListener, maar in d3 kun je de data meegeven en daarmee interacties/transities maken.

## Selecties

### Element uit DOM selecteren

Met d3 kun je een element in de DOM selecteren. Dit kan met `select()` & `selectAll()`. Je kunt de tag-naam (<>), class-naam (.class) of een ID-naam (#id) meegeven.

Om een `<p>`-element te selecteren:

```javascript
d3.select("p")
```

Om alle `<p>`-elementen te selecteren:

```javascript
d3.selectAll("p")
```

### Elementen toevoegen

Met d3 kun je gemakkelijk HTML toevoegen aan de DOM. Dit kan met `append()`.

Om  een `<span>`-element toe te voegen aan een `<p>`-element:

```javascript
d3.select("p").append("span")
```

### Content meegeven met gemaakte elementen

Met d3 kun je ook content toevoegen aan HTML-elementen die je toe wil voegen aan de DOM. Dit kan met `text()`.

Om bijvoorbeeld *hello world* als content mee te geven met het `<span>`-element en toe te voegen aan een `<p>` element:

```javascript
d3.select("p").append("span").text("hello world")
```

### Attributen element aanpassen

Met d3 is het mogelijk om een attribuut van een HTML-element toe te voegen of aan te passen. Dit kan met `attr()`.

Om een class *new* toe te voegen aan een `<p>`-element:

```javascript
d3.select("p").attr("class", "new")
```

### Stijl van element aanpassen

Met d3 kun je de stijl van het element wijzigen. Dit kan met `style()`.

Om de kleur van de tekst blauw te maken van een `<p>`-element:

```javascript
d3.select("p").style("color", "blue")
```

### Class wijzigen van een element

Met d3 kun je makkelijker een class aanmaken, verwijderen, checken en wisselen van class. Dit kan met `classed()`.

#### Class toevoegen

Om een class toe te voegen moet je twee parameters meegeven: de naam van de class en `true`.

Om een class *newClass* toe te voegen aan een al bestaande class *aHappyClass*:

```javascript
d3.select(".aHappyClass").classed("newClass", true)
```

#### Class verwijderen

Om een class te verwijderen moet je twee parameters meegeven: de naam van de class en `false`.

Om de class *newClass* te verwijderen bij de al bestaande class *aHappyClass*:

```javascript
d3.select(".aHappyClass").classed("newClass", false)
```

#### Checken of class bestaat

Om te kijken of er een class in een element zit geef je alleen de naam van de class mee. Het geeft `true` terug als het bestaat of `false` als het niet bestaat.

Om te checken of class *rainbow* bestaat in een element:

```javascript
d3.select("aHappyClass").classed("rainbow") // = false
```

#### Wisselen van class

Om te wisselen van class (verwijderen als het bestaat, toevoegen als het niet bestaat) doe je het volgende:

```javascript
d3.select("aHappyClass").classed("newClass", !oneBar.classed("newClass"))
```