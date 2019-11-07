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

Ik ben de hele dag bezig geweest met het opschonen van de data uit de enquete. Wat ik heb gedaan heb ik bijgehouden in [Proces data opschonen (deel 1)](#proces-opschonen-1).

### Proces data opschonen - *Lievelingskleur* (deel 1)

Hier staat het eerste deel beschreven van wat ik heb gedaan om de data van de antwoorden van lievelingskleur van studenten op te schonen.

#### Proces opschonen 1

Eerst heb ik de kolom gekopieerd en geplakt in de console. Daar wilde ik een string van maken door `""` om de data te zetten maar daar kreeg ik de volgende error: `SyntaxError: "" string literal contains an unescaped line break`. Om dit op te lossen heb ik het accent grave teken gebruikt om het om te zetten in een string en in een variabele `string` gezet. Daarna ben ik het gaan scheiden op de newline. Hier heb ik `.split` gebruikt. Dat deed ik zo:

```javascript
const arrayOfIndividualHexCodes = string.split("\n");
```

Hiermee kreeg ik een array met antwoorden. Met deze array ben ik begonnen met het schrijven van een functie om de data op te schonen. De functie heb ik *checkForCorrectHexCode* genoemd, omdat ik wil checken of het de correcte hex code heeft. Ik heb eerst een `for of` loop gemaakt om door de array te gaan.

```javascript
function checkForCorrectHexCode(arrayOfHexCodes) {
    for (let hexCode of arrayOfHexCodes) {
        console.log("reading array");
        console.log("current item is: ", hexCode);
    }
}
```

Met `console.log` heb ik gekeken of het werkte. En het werkte! Daarna wilde ik weten of er een #-teken in de string zit. Dit deed ik door een if-statement te schrijven.

```javascript
function checkForCorrectHexCode(arrayOfHexCodes) {
    for (let hexCode of arrayOfHexCodes) {
        if (hexCode.indexOf("#")) {
            console.log(hexCode, " has an # character");
        }
    }
}
```

Hiermee was iets mis. In plaats van de strings te tonen die een #-teken hadden, toonde het de strings die dat niet hadden. Ik heb gekeken wat het voor uitkomst geeft en het blijkt dat het de plaats van het #-teken geeft. `-1` als er geen #-teken in zit, en anders geeft het een cijfer boven 0 als het er wel in zit. Daarom heb ik de `if-statement verandert om de strings te krijgen die wel een #-teken hebben.

```javascript
function checkForCorrectHexCode(arrayOfHexCodes) {
    for (let hexCode of arrayOfHexCodes) {
        if (hexCode.indexOf("#") !== -1) {
            console.log(hexCode, " has an # character");
        }
    }
}
```

Nu het wel werkte, wilde ik weten of het #-teken ook het eerste karakter is van de string. Dit deed ik met een ander if-statement.

```javascript
function checkForCorrectHexCode(arrayOfHexCodes) {
    for (let hexCode of arrayOfHexCodes) {
        if (hexCode.indexOf("#") !== -1) {
            console.log(hexCode, " has an # character");
            if (hexCode[0] === "#") {
                console.log("Found # on first character");
            }
        }
    }
}
```

Ik wilde weten hoeveel van de antwoorden het waren van het geheel. Daarom heb ik twee variabelen toegevoegd die de antwoorden laat zien waarbij er een #-teken is en waarbij er in het begin een #-teken is.

```javascript
function checkForCorrectHexCode(arrayOfHexCodes) {
    let totalInputs = arrayOfHexCodes.length - 1;
    let amountOfAnswersWithHashSymbol = 0
    let amountOfRightBeginCharacters = 0;
    for (let hexCode of arrayOfHexCodes) {
        if (hexCode.indexOf("#") !== -1) {
            amountOfAnswersWithHashSymbol += 1;
            if (hexCode[0] === "#") {
                amountOfRightBeginCharacters += 1;
            }
        }
    }
    return "There are a total of " + totalInputs + " answers:\n" + amountOfAnswersWithHashSymbol + " of them have a # character\n" + amountOfRightBeginCharacters + " of them begin with a # character";
}
```

Nu wilde ik weten welke antwoorden er geen #-teken hadden en 3 of 6 tekens hadden. Dit omdat hexcodes 6 of 3 tekens hebben. Om dit te checken heb ik weer een if-statement geschreven.

```javascript
if (hexCode.indexOf("#") === -1 && (hexCode.length === 3 || hexCode.length === 6)) {};
```

Bij hexcodes met 3 tekens blijkt het origineel met 6 tekens te zijn ingekort. Een voorbeeld is de hexcode #FFFFFF, dit kan worden verkort tot #FFF wat allebei wit betekent. Deze verkorte hexcodes wil ik voluit in 6 tekens hebben om alles gelijk te houden. Hiervoor maakte ik het volgende if-statement.

```javascript
if (hexCode.length === 3) {
    let newHexCode = "";
    console.log("before: ", hexCode);
    for (let i = 0; i < hexCode.length; i++) {
        newHexCode = newHexCode + hexCode[i].repeat(2);
    }
    console.log("after: ", hexCode);
}
```

In dit statement heb ik een loop gemaakt die over de string heen gaat, de code per karakter verdubbelt en in een nieuwe variabele *newHexCode* zet. Om iets in een string te verdubbelen heb ik de `repeat()` methode gebruikt. Hiermee herhaal je de waarde die je meegeeft. Om te checken of het werkt heb ik het gelogt naar de console. In de console te hebben gekeken werd FFF omgezet naar FFFFFF.

Daarna wilde ik dat er bij antwoorden van 3 of 6 tekens er een #-teken wordt toegevoegd. Dit deed ik door een #-teken aan de variabele toe te voegen. Uiteindelijk werd dit het volledige if-statement:

```javascript
if (hexCode.indexOf("#") === -1 && (hexCode.length === 3 || hexCode.length === 6)) {
    if (hexCode.length === 3) {
        let newHexCode = "";
        for (let i = 0; i < hexCode.length; i++) {
            newHexCode = newHexCode + hexCode[i].repeat(2);
        }
        hexCode = "#" + hexCode;
    }
};
```

Als laatst vandaag heb ik de overige antwoorden gelogt naar de console.

```javascript
else {
    console.log("overige antwoorden zijn:\n", hexcode)
}
```

Hiermee is de volledige functie als volgt opgebouwd:

```javascript
function checkForCorrectHexCode(listOfHexCodes) {
    let totalInputs = listOfHexCodes.length - 1;
    let amountOfAnswersWithHashSymbol = 0;
    let amountOfRightBeginCharacters = 0;
    for (let hexCode of listOfHexCodes) {
        if (hexCode.indexOf("#") !== -1) {
            amountOfAnswersWithHashSymbol += 1;
            if (hexCode[0] === "#") {
                amountOfRightBeginCharacters += 1;
            }
        }
        if (hexCode.indexOf("#") === -1 && (hexCode.length === 3 || hexCode.length === 6)) {
            if (hexCode.length === 3) {
                let newHexCode = "";
                for (let i = 0; i < hexCode.length; i++) {
                    newHexCode = newHexCode + hexCode[i].repeat(2);
                }
                hexCode = newHexCode;
            }
            hexCode = "#" + hexCode;
        } else {
            console.log("overige antwoorden zijn:\n", hexCode);
        }
    }
    return "There are a total of " + totalInputs + " answers:\n" + amountOfAnswersWithHashSymbol + " of them have a # character\n" + amountOfRightBeginCharacters + " of them begin with a # character";
}
```

## Donderdag 7 november

Vandaag ben ik verder gegaan met de functie die de data van de hexcodes opschoond. Hoe ik verder ben gegaan is te zien in [Proces data opschonen (deel 2)](#proces-opschonen-2).

### Proces data opschonen - *Lievelingskleur* (deel 2)

Hier staat het tweede deel beschreven van wat ik heb gedaan om de data van de antwoorden van lievelingskleur van studenten op te schonen.

#### Proces opschonen 2

Na weer naar de data te hebben gekeken, zag ik dat er spaties zijn gebruikt in de antwoorden. Om dat weg te halen gebruikte ik de methode `trim()`. Die methode haalt alle spaties in een string weg.

```javascript
hexCode = hexCode.trim();
```

Na de presentatie van gisteren over het opschonen van de SPARQL data zag ik dat het beter was om letters in een string gelijk te maken. Hier werd mee bedoeld dat een string met kleine en hoofdletters kan worden vervormd door er alleen kleine letters of alleen hoofletters van te maken. Dit kan door de methode `toUpperCase()` of `toLowerCase()` te gebruiken. Ik koos ervoor om `toUpperCase()` te gebruiken, omdat dit het makkelijker maakte om de codes te lezen.

```javascript
hexCode = hexCode.toUpperCase();
```

Daarna zag ik dat sommige antwoorden geen hexcodes hadden maar woorden. Daarom wilde ik die eruit filteren. Ik ontdekte dat if-statements ook korter kan maken door *regular expressions* te gebruiken, ookwel *regex* genoemd. Met de `test()` methode kijkt het naar de expressie en geeft `true` of `false` terug. Zo heb ik het volgende if-statement gemaakt:

```javascript
if (hexCode.indexOf("#") === -1 && /^[a-z]+$/i.test(hexCode) === true) {}
```

Met alleen de antwoorden met letters eruit te hebben gefilterd, wilde ik woorden overzetten naar een hexcode. Dit heb ik gedaan door de `includes()` methode te gebruiken.

```javascript
if (hexCode.indexOf("#") === -1 && /^[a-z]+$/i.test(hexCode) === true) {
    if (hexCode.includes("BLAUW") || hexCode.includes("BLUE")) {
        hexCode = "#0000FF";
    } else if (hexCode.includes("ROOD") || hexCode.includes("RED")) {
        hexCode = "#FF0000";
    } else if (hexCode.includes("GEEL") || hexCode.includes("YELLOW")) {
        hexCode = "#FFFF00";
    } else if (hexCode.includes("GRIJS") || hexCode.includes("GREY")) {
        hexCode = "#808080";
    }
}
```

Maar omdat ik ontdekte dat je dit korter kan maken door *regular expressions* te gebruiken, heb het zo omgeschreven:

```javascript
if (/BLAUW|BLUE/.test(hexCode)) {
    hexCode = "#0000FF";
} else if (/ROOD|RED/.test(hexCode)) {
    hexCode = "#FF0000";
} else if (/GEEL|YELLOW/.test(hexCode)) {
    hexCode = "#FFFF00";
} else if (/BLAUW|BLUE/.test(hexCode) {
        hexCode = "#808080";
    }
```

Omdat er veel kleine spellingsfouten kunnen voorkomen, heb ik de *regexs* complexer gemaakt om die ook om te kunnen vormen naar hexcodes:

```javascript
if (/BL[AOU][AOU]W|BL(?=EU|UE)/.test(hexCode)) {
    hexCode = "#0000FF";
} else if (/RO{1,5}D|RE{1,5}D$/.test(hexCode)) {
    hexCode = "#FF0000";
} else if (/GE{1,5}L|YEL{1,4}O{1,4}W$/.test(hexCode)) {
    hexCode = "#FFFF00";
} else if (/GR?(IJ|EI|JI)S$|GRE{1,4}Y$/.test(hexCode)) {
    hexCode = "#808080";
}
```

Daarna heb ik een if-statement gemaakt die kijkt naar de antwoorden die wel een #-teken hebben en (bijna) correct zijn. Hier heb ik ook regexs gebruikt.

```javascript
if (/^#[A-F0-9]/.test(hexCode) && (hexCode.length === 4 || hexCode.length === 7)) {};
```

Dit statement kijkt of er aan het begin van de string een #-teken staat, of de code letters A tot F en/of cijfers 0 tot 9 heeft, en of de code 4 of 7 karakters heeft. Als het 7 karakters hebben, heeft het een correcte code. Om de goede code op te slaan wil ik een nieuwe array teruggeven met de juiste code op de juiste plek. Om dat te doen heb ik een lege array aangemaakt `let ListOfCorrectCode = []` en met de methode `push()` wil ik het in de nieuwe array zetten. Daarmee heb ik het if-statement verandert:

```javascript
if (/^#[A-F0-9]/.test(hexCode) && (hexCode.length === 4 || hexCode.length === 7)) {
    if (hexCode.length === 7) {
        listOfCorrectCodes.push(hexCode);
    }
}
```

Er blijken ook verkorte codes te zijn met een #-teken. Die codes hebben een lengte van 4. Om die voluit te schrijven heb ik het volgende if-statement gemaakt:

```javascript
else if (hexCode.length === 4) {
    let newHexCode = "";
    console.log("before: ", hexCode);
    for (let i = 1; i < hexCode.length; i++) {
        newHexCode = newHexCode + hexCode[i].repeat(2);
    }
    hexCode = "#" + newHexCode;
    console.log("after: ", hexCode);
    listOfCorrectCodes.push(hexCode);
}
```

Hier maak ik een nieuwe lege string, ga ik loopen door de code en vanaf na het #-teken de karakters verdubbelt. Die zet ik in de lege string en na de loop maak ik van de originele code de nieuwe code. Die zet ik in de nieuwe array.

Ik heb de functie verandert die een nieuwe array maakt met de juiste hexcodes. De functie logt de oude array en nieuwe array naar de console.

```javascript
function checkForCorrectHexCode(listOfHexCodes) {
    let listOfCorrectCodes = [];
    for (let hexCode of listOfHexCodes) {
        hexCode = hexCode.trim().toUpperCase();

        if (/^#[A-F0-9]/.test(hexCode) && (hexCode.length === 4 || hexCode.length === 7)) {
            if (hexCode.length === 7) {
                listOfCorrectCodes.push(hexCode);
            } else if (hexCode.length === 4) {
                let newHexCode = "";
                console.log("before: ", hexCode);
                for (let i = 1; i < hexCode.length; i++) {
                    newHexCode = newHexCode + hexCode[i].repeat(2);
                }
                hexCode = "#" + newHexCode;
                console.log("after: ", hexCode);
                listOfCorrectCodes.push(hexCode);
            }
        } else if (hexCode.indexOf("#") === -1 && /^[a-z]+$/i.test(hexCode) === true) {
            if (/BL[AOU][AOU]W|BL(?=EU|UE)/.test(hexCode)) {
                hexCode = "#0000FF";
                listOfCorrectCodes.push(hexCode);
            } else if (/RO{1,5}D|RE{1,5}D$/.test(hexCode)) {
                hexCode = "#FF0000";
                listOfCorrectCodes.push(hexCode);
            } else if (/GE{1,5}L|YEL{1,4}O{1,4}W$/.test(hexCode)) {
                hexCode = "#FFFF00";
                listOfCorrectCodes.push(hexCode);
            } else if (/GR?(IJ|EI|JI)S$|GRE{1,4}Y$/.test(hexCode)) {
                hexCode = "#808080";
                listOfCorrectCodes.push(hexCode);
            }
            hexCode = "";
            listOfCorrectCodes.push(hexCode);

        } else if (hexCode.indexOf("#") === -1 && (hexCode.length === 3 || hexCode.length === 6)) {
            if (hexCode.length === 3) {
                let newHexCode = "";
                console.log("before: ", hexCode);
                for (let i = 0; i < hexCode.length; i++) {
                    newHexCode = newHexCode + hexCode[i].repeat(2);
                }
                hexCode = newHexCode;
                console.log("after: ", hexCode);
            }
            hexCode = "#" + hexCode;
            listOfCorrectCodes.push(hexCode);
        } else {
            console.log("overig:\n", hexCode);
        }
    }
    console.log("Old list:\n", listOfHexCodes, "\n\nNew list:\n", listOfCorrectCodes);
}
```
