Hier staat beschreven van wat ik heb gedaan om de data van de antwoorden uit de studentenenquête de lievelingskleur van studenten op te schonen.

## Proces opschonen (deel 1)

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

## Proces opschonen (deel 2)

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