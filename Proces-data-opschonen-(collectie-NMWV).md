# Proces data opschonen

Hier staat beschreven wat ik heb gedaan om de opgehaalde data van de collectie van het NMVW op te schonen en te kunnen verwerken.


## Data ophalen

Ik haal eerst de data op van de SPARQL-API met een functie die de url en de query als parameters heeft. Dan zet ik het om in een json-object. Daarna wil ik de resultaten hebben uit het object en die geef ik terug als de functie wordt uitgevoerd. Omdat de duur van het ophalen van het bestand varieert, heb ik er een async await functie van gemaakt. Hiermee wacht het eerst totdat de `fetch`-functie is uitgevoerd en is uitgelezen, om daarna verder te gaan. De uiteindelijke functie is zo geworden: 

```
async function getData(url, query) {
    const response = await fetch(url + "?query=" + encodeURIComponent(query) + "&format=json");
    const json = await response.json();
    const data = json.results.bindings;
    return data;
}
```

## Data transformeren

Daarna wil ik de data transformeren, zodat ik alleen de data heb die ik wil gebruiken voor de visualisatie. Dit heb ik gedaan door een functie te schrijven die andere functies aanroept. 

### Data filteren

De eerste functie die het aanroept is de filterData functie. Deze functie maakt een nieuw object van de data die als parameter meegegeven wordt. Het kijkt of er in de data het volgende in de data voorkomt:
 * Naam van continent
 * Naam van land
 * Coördinaten
 * Categorie
 * Aantal objecten

Dit doe ik door de `hasOwnProperty` methode te gebruiken. Die kijkt of er een meegegeven naam voorkomt in het object. Dit is een voorbeeld of er een continent in de data voorkomt: 
```
if (item.hasOwnProperty("continent") === true) {
            filtered.continent = item.continent.value;
        }
```
Als het voorkomt, voegt het de waarde toe aan het nieuwe object. Deze nieuwe objecten zullen als een nieuw geheel object worden teruggeven. Hiermee blijft er een object over die alleen de data heeft die relevant is. De uiteindelijke functie is zo geworden:
```
function filterData(data) {
    data = data.map(item => {
        let filtered = {};
        if (item.hasOwnProperty("continent") === true) {
            filtered.continent = item.continent.value;
        }
        if (item.hasOwnProperty("countryName") === true) {
            filtered.country = item.countryName.value;
        }
        if (item.hasOwnProperty("lat") === true) {
            filtered.lat = Number(item.lat.value);
        }
        if (item.hasOwnProperty("long") === true) {
            filtered.long = Number(item.long.value);
        }
        if (item.hasOwnProperty("category") === true) {
            filtered.category = item.category.value;
        }
        if (item.hasOwnProperty("objCount") === true) {
            filtered.objects = Number(item.objCount.value);
        }
        return filtered;
    });
    return data;
}
```

Na de gefilterde data te hebben, waren de namen van de landen nog in het Engels. Die wilde ik vertalen naar het Nederlands en daarvoor had ik al een module geschreven en die heb ik gebruikt om dat om te zetten. Daarna wilde ik de data groeperen per continent en per categorie. Dit heb ik gedaan door een groepeer-functie te schrijven.

### Data groeperen

In de groepeer-functie maak ik gebruik van d3.nest(). Door een key() methode te gebruiken, kun je bepalen waarop je de data wil groeperen. Ik heb dit eerst gedaan voor de continenten en daarna voor de landen. Dit door in de anonieme functie in de key() methode de key te bepalen. De uitendelijke code van de groepering is als volgt tot stand gekomen:
```
data = d3.nest()
        // groepeer per continent
        .key(function (d) {
            return d.continent; 
        })
        // groepeer per land
        .key(function (d) {
            return d.country;
        })
        .entries(data);
```

Hiermee heb ik alle informatie per continent en daarbinnen alle informatie per land. Om ook alle categorieen per land te krijgen, ben ik over alle objecten gegaan met de `forEach` methode in elk continent. 
```
data.forEach(function (continent) {
    });
```

Daarna heb ik een `for` loop gedaan voor alle waarden en heb ik een lege array gemaakt waarin alle categorieen in komen. 
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            let listOfCategories = [];;
        }
    });
```

Daarna heb ik weer een `for of` loop gedaan die voor elk land alle categorien in een nieuw object zet. In het nieuwe object `categorie` komt de naam van de categorie en het aantal objecten te staan. Die voeg ik toe aan de lege array.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            let listOfCategories = [];
            for (let items of country.values) {
                let category = { category: items.category, objects: items.objects };
                listOfCategories.push(category);
            }
        }
    });
```

Als het over alle waarden gegaan is, wordt er een nieuwe key "categories" aangemaakt voor elk land en wordt de array daaraan toegevoegd.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            let listOfCategories = [];
            for (let items of country.values) {
                let category = { category: items.category, objects: items.objects };
                listOfCategories.push(category);
            }
            country.categories = listOfCategories;
        }
    });
```

Dit heb ik ook gedaan voor elk continent, maar dan op een andere manier. Eerst heb ik, net zoals bij de landen, de `forEach` methode gebruikt.
```
data.forEach(function (continent) {
    });
```

Daarna heb ik een `for of` loop gedaan.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
        }
    });
```

Hiermee kreeg ik alle landen. Daarna ben ik over alle waarden van elk land gegaan, weer met een `for of` loop.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            for (let category of country.categories) {
            }
        }
    });
```

Hiermee kon ik elke categorie krijgen. Om de categorieen ook in elk continent te krijgen, moest ik alle categorieen bij elkaar zetten. Dit heb ik gedaan door weer een lege array te maken waar alle categorieen in komen te zitten. Om de categorieen in de lege array te zetten heb ik elke categorie in de lege array gepusht.
```
data.forEach(function (continent) {
        let categories = [];
        for (let country of continent.values) {
            for (let category of country.categories) {
                categories.push(category);
            }
        }
    });
```

In de array "categories" staan nu alle categorieen. Maar omdat er bij meerdere categorieen zijn die vaker dan 1 keer voorkomen, wil ik die groeperen zodat ik later het aantal objecten per categorie kan berekenen. Dit heb ik gedaan met weer de d3.nest() methode. De key is de naam van de categorie, zodat het de categorie met dezelfde naam groepeert. Dit doet het voor elk continent.
```
categories = d3.nest()
            .key(function (d) {
                return d.category;
            })
            .entries(categories);
```

Daarna maak ik een nieuwe key "categories" aan voor elk continent en voeg de array toe.
```
continent.categories = categories;
```

Uiteindelijk is dit de complete code voor het groeperen van de categorieen per continent:
```
data.forEach(function (continent) {
        let categories = [];
        for (let country of continent.values) {
            for (let category of country.categories) {
                categories.push(category);
            }
        }

        categories = d3.nest()
            .key(function (d) {
                return d.category;
            })
            .entries(categories);

        continent.categories = categories;
    });
```

#### Complete functie 

Na alles gegroepeert te hebben, return ik de getransformeerde data. Uiteindelijk is dit de complete groepeer-functie:
```
function groupData(data) {
    data = d3.nest()
        // groepeer per continent
        .key(function (d) {
            return d.continent; 
        })
        // groepeer per land
        .key(function (d) {
            return d.country;
        })
        .entries(data);

    // groepeer categorieen per land
    data.forEach(function (continent) {
        for (let country of continent.values) {
            let listOfCategories = [];
            for (let items of country.values) {
                let category = { category: items.category, objects: items.objects };
                listOfCategories.push(category);
            }
            country.categories = listOfCategories;
        }
    });

    // groepeer categorieen per continent
    data.forEach(function (continent) {
        let categories = [];
        for (let country of continent.values) {
            for (let category of country.categories) {
                categories.push(category);
            }
        }

        categories = d3.nest()
            .key(function (d) {
                return d.category;
            })
            .entries(categories);

        continent.categories = categories;
    });

    return data;
}
```

### Berekeningen maken

Om te kunnen visualiseren hoeveel objecten er in elke categorie zit, moest ik berekenen hoeveel objecten er waren. Hiervoor heb ik een calculateData-functie gemaakt.

#### Totaal aantal landen per continent

Eerst ben ik makkelijk begonnen. Ik wilde eerst het aantal landen per continent hebben, omdat het aantal landen per continent behoorlijk verschilt. Ik heb de `forEach` methode gebruikt om elk continent het aantal landen te berekenen. Ik heb een nieuwe key "countries" aangemaakt en omdat ik alle landen al had gegroepeerd kon ik de lengte van de array pakken en die als waarde meegeven.
```
 data.forEach(function (continent) {
        continent.countries = continent.values.length;
    });
```

#### Totaal objecten per land

Toen wilde ik weten hoeveel objecten er in elk land zijn gevonden. Dit heb ik weer gedaan met `forEach`.
```
data.forEach(function (continent) {
    });
```

Daarna heb ik twee `for of` loops gebruikt om te loopen over elk land en over elke categorie van de gegroepeerde categorieen.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            for (let info of country.values) {
            }
        }
    });
```

Daarna moest ik iets verzinnen om het aantal bij elkaar op te tellen. Ik heb uiteindelijk bedacht om een variabele aan te maken waar ik telkens het aantal objecten aan toevoeg.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            let objects = 0;
            for (let info of country.values) {
                objects += info.objects;
            }
        }
    });
```

Als laatst voeg ik het totale aantal toe aan elk land door een nieuwe key aan te maken en het totaal objecten eraan mee te geven.
```
data.forEach(function (continent) {
        for (let country of continent.values) {
            let objects = 0;
            for (let info of country.values) {
                objects += info.objects;
            }
            country.objects = objects;
        }
    });
```

#### Totaal objecten per continent

Nu ik voor alle landen het totaal heb berekend, kan ik nu ook het totaal objecten van het continent berekenen. Ik doe hiervoor hetzelfde als bij het berekenen van het toaal van de landen maar dan met een `for of` loop minder.
```
data.forEach(function (continent) {
        let objects = 0;
        for (let country of continent.values) {
            objects += country.objects;
        }
        continent.objects = objects;
    });
```

#### Totaal objecten per categorie per continent

Als laatst wilde ik het totaal aantal objecten per categorie per continent. Dit heb ik gedaan door dezelfde manier te gebruiken als bij het optellen van objecten van de landen. Alleen heb ik dit keer niet geloopt over de waarden van het continent maar over de gegroepeerde categorieen. Bij elke categorie heb ik geloopt over de waarden en heb ik bij de categorie weer een nieuwe key "objects" toegevoegt met daarbij het totaal aantal opgetelde objecten. Hieruit is de volgende code uitgekomen:
```
data.forEach(function (continent) {
        for (let category of continent.categories) {
            let objects = 0;
            for (let info of category.values) {
                objects += info.objects;
            }
            category.objects = objects;
        }
    });
```

#### Complete functie 

Na alle berekeningen te hebben uitgevoerd word de data teruggegeven als de functie wordt aangeroepen. Uiteindelijk is dit de complete functie:
```
function calculateData(data) {

    // tel alle landen van continent
    data.forEach(function (continent) {
        continent.countries = continent.values.length;
    });

    // tel alle objecten van land
    data.forEach(function (continent) {
        for (let country of continent.values) {
            let objects = 0;
            for (let info of country.values) {
                objects += info.objects;
            }
            country.objects = objects;
        }
    });

    // tel alle objecten van continent
    data.forEach(function (continent) {
        let objects = 0;
        for (let country of continent.values) {
            objects += country.objects;
        }
        continent.objects = objects;
    });

    // tel alle objecten per categorie per continent
    data.forEach(function (continent) {
        for (let category of continent.categories) {
            let objects = 0;
            for (let info of category.values) {
                objects += info.objects;
            }
            category.objects = objects;
        }
    });

    return data;
}
```