# Data uit Sparql en in Json

Dit is een herhaal proces die al van pas is gekomen. Hierbij gebruik ik de code die Laurens speciaal voor zijn studenten heeft gemaakt. Zo is ons leven een stuk langer!

De SparQl was niet moeilijk om te krijgen aangezien het al bestaat en Ivo dit heeft gemaakt. Super handig dus.
``` js
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>
    
    SELECT ?type ?continentLabel(COUNT(?cho) AS ?choCount) WHERE {
      VALUES ?type { "Foto" "foto" "Negatief" "negatief" "Glasnegatief" "glasnegatief" "Dia" "dia" "Kleurendia" "kleurendia" "Lichtbeeld" "lichtbeeld"}
      ?cho dc:type ?type ;
            dc:title ?title .
       FILTER langMatches(lang(?title), "ned")
    <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?continent .
    ?continent skos:prefLabel ?continentLabel .
    ?continent skos:narrower* ?place .
    ?cho dct:spatial ?place .
    } GROUP BY ?type ?continentLabel
    ORDER BY DESC(?choCount)
```

Het enige wat ik aan de code toegevoegd heb is de aantal (choCount) en de landen die hierbij horen. Dit is belangrijk voor mijn datavisualisatie omdat ik uiteindelijk de landen met elkaar wilt vergelijken.

Om deze data te lezen is de code dus al gemaakt en heb ik alleen mijn resultaten duidelijk gemaakt. 

```js
function fotoPerCategoryFetch() {
    fetch(url + "?query=" + encodeURIComponent(query) + "&format=json") //omzetten naar json en geschikt maken voor de het ophalen uit browser
        .then(data => data.json())
        .then(json => {
            const resultsQuery = json.results.bindings
                .map(result => {

                    return {
                        category: result.type.value.toLowerCase(),
                        continent: result.continentLabel.value,
                        value: Number(result.choCount.value)

                    }
                })

            createVisual(resultsQuery)
        })

}
fotoPerCategoryFetch()
```


Wat ik hier aangeef is de het teruggeven van bepaalde data in zijn nieuwe waardes. `category, continent, value`.
Als dit allemaal lukt ziet de console.log er zo uit:

![json](https://github.com/joanpadolina/frontend-data/blob/master/wiki%20assets/data-json.png)

### Nu kan ik mijn data gebruiken voor het maken van een D3 visualisatie!

# [Ga verder naar D3 basis](https://github.com/joanpadolina/frontend-data/wiki/D3-barchart)