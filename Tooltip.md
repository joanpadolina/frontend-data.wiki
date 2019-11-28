# Wat is een tooltip

Een tooltip make is eigenlijk een proces die veel d3 gebruiker hebben gedaan. Je vindt daarom ook snel een goede tooltip waar bij je een paar aanpassingen kan doen om zo je data terug te krijgen.
Althans ik dacht dat het makkelijk was maar kwam al gauw achter dat er toch iets miss was.. 

Het werkte niet..

Maar! Hoe werkte het wel?

Door de tooltip script te plaatsen in de html. Dit is dan een aparte script die je kan gebruiken in de d3.

![tooltip](https://github.com/joanpadolina/frontend-data/blob/master/wiki%20assets/tooltip.gif)

```js

        // functie voor de tooltip
        // https://bl.ocks.org/d3noob/257c360b3650b9f0a52dd8257d7a2d73

        // tool tip geeft informatie bij mouseover/mouseout
        function toolOn(d) {
            div.transition()
                .duration(200)
                .style('opacity', .9)

            div.html(`${d.values[0].continent} <br><hr> ${d.values[0].value}`)
                .style('left', (d3.event.pageX) + 'px')
                .style('top', (d3.event.pageY - 20) + 'px')

            d3.select(this)
                .transition()
                .duration(300)
                .attr('fill', 'orange')
        }

        // wat er gebeurt als je weer weg gaat met de muis
        function toolOf(d) {
            div.transition()
                .duration(500)
                .style('opacity', 0);

            d3.select(this)
                .transition()
                .duration(500)
        }

    }
```

Eigenlijk gebruik je steeds iemand anders zijn tooltip en zorg je ervoor dat het binnen de huisstijl past van jouw project.