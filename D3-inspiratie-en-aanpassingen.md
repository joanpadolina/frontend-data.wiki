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
