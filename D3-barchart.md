# Introductie

Voor mijn D3.js heb ik een barchar gemaakt en hiermee wil ik interactie voeren. 

## De opzet
Ik heb uit de barchart voorbeeld van laurens gewerkt en hieruit voortgebouwd
De html bevat een SVG element en in mijn index.js heb ik vast waardes gegeven hoe groot het gaat worden.

```js
// selecteer de svg in de html bestand
    const svg = d3.select('svg');

// geef de vast margin - width - height
    const margin = 100;
    const width = 1000 - 2 * margin;
    const height = 700 - 2 * margin;

```

Vervolgens maak ik een nieuwe `chart` waarbij ik de svg een group meegeeft een hierin gebeuren allerlei soorten magische dingen. Maar op dit moment heb ik alleen mijn vaste grote aan de svg gekoppeld.

```js
    const chart = svg.append('g')
        .attr('transform', `translate(${margin}, ${margin})`);
```

`d3.scaleBand()` is een functie binnen D3 zelf. Hiermee kijk je naar de lengte van jouw data. Hierin ga je dus mappen. Aangezien de Y-as (yScale) de hoogte nodig heeft kan ik met de xScale mijn resultaten tevoorschijn halen.

```js
    //y-as schaal
    const yScale = d3.scaleLinear()
        .range([height, 0])
		.domain([0, 100040])

		
    //x-as schaal
    const xScale = d3.scaleBand()
        .range([0, width])
        .domain(results.map((i) => i.category))
        .padding(0.2)

    const makeYLines = () => d3.axisLeft()
		.scale(yScale)
```

`d3.scaleOrdinal` 

Hier geeft je verschillende values die je terug kan vragen en gebruiken. In dit project gebruik is het om door een kleurpalete tegaan en dit door geven met de waardes van continenten. 
Dit is vooral handig als je verschillende categorieën hebt.

```js
d3.scaleOrdinal()
        .domain(continentList)
        .range(["#29A567", "#586BA4", "#ED4D6E", "#AED9E0", "#FECCBA"])
```

## Het maken van een groep

Dit project gebruikt hoofdgroep met daarin zes groepen en in de zes groepen zijn de continenten die ik ophaal. 

![groep](https://i.imgur.com/93aXb7r.png)

In dit voorbeeld hierboven heb ik uitgetekend hoe de eerste opzet van D3 is. De groepen zijn in elkaar genest.

```js

    // één grote groep aan maken
    let category = g.append('g')
        .selectAll('g')
        .data(nestedCategory)

    // binnen de grote groep 5 subgroepen
    let categoryEnter = category
        .enter()
        .append('g')
        .attr('transform', d => {
            return `translate(${x0(d.category)},0)`
        })
        .attr('class', 'category')

    // rechthoeken en de data
    let rect = categoryEnter.selectAll('rect')
        .data(d => d.values)

    let rectEnter = rect
        .enter()
        .append('rect')
        .attr('class', 'bar')
        .attr('y', height)
        .attr('width', x0.bandwidth())
        .attr('height', 0)
```

Groep in een groep.

Wat ik hier doe is data binden met de juiste groep. Eerste groep (de hoofdgroep) is dus al mijn geneste data en verder in de groep voeg ik een andere data waarde aan.

## dit is vooral handing als je iets vergelijkt die bij hetzelfde categorie moeten horen.

De volgende stap zou nu daadwerkelijk de data gebruiken om de `rect` te laten zien in de SVG die in het html zit.

# [Volgende process het maken van de chart](https://github.com/joanpadolina/frontend-data/wiki/D3-inspiratie-en-aanpassingen)

Uit inspiratie en hier de aanpassingen weergegeven.
