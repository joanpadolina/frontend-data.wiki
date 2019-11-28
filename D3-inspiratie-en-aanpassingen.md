# Introductie

Om te beginnen aan de barchart waar ik de landen en categorie kan zien heb ik een aantal voorbeelden opgezocht en dit grondig bekeken.

Mijn inspiratie bronnen komen van de volgende visualisaties vandaan:


![Imgur](https://i.imgur.com/tOrMN8P.png)
[inspiratie1](https://observablehq.com/@d3/grouped-bar-chart)

![Imgur](https://i.imgur.com/C8ZvZF7.png)
[inspiratie2](https://bl.ocks.org/bricedev/0d95074b6d83a77dc3ad)

Ik kon in één oogopslag zien dat het een goede visualisatie zijn omdat je de contrasten ziet per groep. Ook is er een handige legenda die eigenlijk een `must` is bij zulke vergelijking. 


## De Code
(what is mine and what is stolen)

In de ReadMe zijn er een aantal voorbeelden gegeven wat ik gedaan heb om het werkend te krijgen. 
Waar ik vooral lang mee zat is data plaatsen in de x en y waardes.

```js
      .attr("x", d => x1(d.key))
      .attr("y", d => y(d.value))
```

Dit is best wel basic in d3 en moest mijn data te zien krijgen op de barchart. Het licht heel erg aan de opzet van de data en hoe het wellicht genest is. Een goede tip is altijd console.log bij twijfel. Goed aanroepen en vooral uitteken wat je precies wil bereiken.

Enige code waar ik bij geen aanpassing heb gedaan is het groeperen van landen per category. 
Dit is bijna rechtstreeks uit mijn inspiratie met mijn aangepaste data.

```js
    let groupBar = () => {
        rectEnter.transition()
            .duration(500)
            .delay((d, i) => {
                return i * 10;
            })
            .attr('class', 'group-bar')
            .attr('x', d => x1(d.continent))
            .attr('y', (d) => y(d.totalValue))
            .attr('witdh', x0.bandwidth())
            .attr('height', d => height - y(d.totalValue))
            .attr('fill', d => z(d.continent))
        rectEnter.exit().remove()
    }
```

Dit stuk code is eigenlijk ook niet anders te schrijven en de aanpassing zou alleen de benaming zijn van de data en de assen.

Tijdens het volgens van de code ben ik erachter gekomen dat `bandwidth()` handig is voor het automatisch breedte toepassen per categorie. Je hoeft dan niet te spelen met de width zelf maar geef het totale breedte die verdeeld is tussen de content. 

## Legenda

Een legenda maken spreekt voor zich, je maakt uit de date die hebt nieuwe rectangles en geef het waar in de svg. Dit zal al in de voorbeeld waar ik aan werken en hoefde alleen de benaming en stijlen te veranderen.

```js
   let continentLegend = (data) => {
        let legend = g.append("g")
            .attr("font-family", "sans-serif")
            .attr("font-size", 10)
            .attr("text-anchor", "end")
            .selectAll("g")
            .data(data)
            .enter()
            .append("g")
            .attr("transform", (d, i) => {
                return "translate(0," + i * 25 + ")";
            });

        legend.append("rect")
            .attr("x", width - 19)
            .attr("width", 10)
            .attr("height", 19)
            .attr("fill", z);

        legend.append("text")
            .attr("x", width - 24)
            .attr("y", 9.5)
            .attr("dy", "0.32em")
            .attr('fill', 'darkgray')
            .text(d => {
                return d;
            });
```
Hier wordt er dus een nieuwe groep aangemaakt met de bij behorende data. Ik heb een paar aanpassingen gemaakt door mijn kleuren toe toevoegen en de de width naar mijn wensen te veranderen.


## Axis maken
Ook de Axis zijn al klaar gemaakt en in mijn data weergegeven. Omdat d3 zelf axis heeft kan je het aanroepen met `d3.axisleft` (bottom, top etc.) Enige waarde die hier aan meegeeft is de waar van de Y as. en dat verschil per persoon. Het moet wel duidelijk voor jezelf zijn. Ik heb al mijn assen `x0 x1 y` genoemd. `x0` is een vaste waarde ik aan de xas meegeef en de `x1` is welke data over de deze as komt te zitten.

```js

    //Axis voor de chart
    let drawAxis = () => {
        g.append('g')
            .attr('class', 'xaxis')
            .attr('transform', 'translate(0,' + height + ')')
            .call(d3.axisBottom(x0))

        g.append('g')
            .attr('class', 'yaxis')
            .call(d3.axisLeft(y))
            .append('text')
            .attr('x', 2)
            .attr('y', y(y.ticks().pop()) + 0.5)
            .attr('dy', '1.32em')
            .attr('fill', '#000')
            .attr('font-weight', 'bold')
            .attr('text-anchor', 'start')
            .attr('transform', 'rotate(90)translate(140, 60)')
            .text('aantal verzameld')
    }

```


## Wat heb ik veranderd of toegevoegd?

Ik ben na deze visualisatie vooral aan de slag geweest om per continent de data te weergeven en zo een interactie mee kan uitvoeren. Dit ligt voor aan de functie `updateBar()`.
Ik heb de basis opstelling gemaakt met de hand van de inspiraties en heb ik vooral voor elkaar gekregen om eigen data te renderen en dit met een stukje animatie. 

### Reflectie

Het was een moeilijke opzet vooral omdat niet precies wordt uitgelegd wat er gebeurt per regel. Dit heb ik toch zelf een beetje stap voor stap moeten breken van elkaar en gekeken hoe de werking en connectie zit tussen de groepen. Waar ik tegenaan heb gelopen is het updaten van de nieuwe barchart. Omdat mijn eerste opzet een groepering is moest ik een andere data.nest maken om het wel te anders te laten zien dan de huidige. 
