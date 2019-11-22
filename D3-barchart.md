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

