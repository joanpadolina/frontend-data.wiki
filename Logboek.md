# Introductie

Hier plaats ik dagelijkse bijzonderheden die mij opvallen en vooral mijn valkuilen. 

## Maandag

Vandaag was de kick-of voor de laatste twee weken waarbij wij een interactie/animatie maken voor de gasten en voor de NMVW. Ik ben vandaag vooral aan de slag geweest met de data van vorige week (het veranderen van de term codes in de query). 

### Modules

Omdat al mijn javascript op 1 bestand zaten heb ik deze ook opgedeeld in modules. Hiervoor had ik Webpack en loader nodig om het te comprimeren en te bouwen. 
Daarna duurde het wel even totdat het werkte. Maar dit heb ik nu op kunnen delen. Waar het mis  ging is dat ik niet alles in een `export default` heb geplaatst en de import niet mee werkte

Belangerijk aan modules is dus:

``` js
//import de modules

import query from "./sparQLquerie.js"
import termcodes from "./termcodesarray.js"
```

``` js
// functions in export

export default function newSparQLQueries(query) {
//codes
}
```

```js
// een object in de export

export default [
 {},
 {}
]
```

## Dinsdag

Voor vandaag wilde ik mijn concept zover mogelijk af hebben of in ieder geval niet meer er mee bezig zijn. Ik heb al meer moeite met het opzetten van een project dat ik conceptueel vastloopt omdat voor mezelf denk dit niet te kunnen maken.  

Vandaag is er wat uitleg over de animatie van D3 door Danny. Volgende hoogtepunten uit mijn notities zijn:
* interactie af vuren als de data veranderd.
* `tooltip` is voor animatie en eventlisteners
* hover kan je ook in css maar ook in D3
* attr in D3 class toevoegen en dynamisch conditional, class toevoegen 
* voorbeeld: .attr ("fill", "green")
* d, i, g, nodes (data, index, groep)
* this = DOM element
* .on("mouseenter", onenter) // nadat de muis het element betreedt doe dan de functie onenter
`(onenter() { d3.select(this).attr("class", active)`
* State voor het bijhouden van wat er uitgevoerd is
* sort on frequency (a) (b)
d3.ascending
* `ticks` formats voor de assen // je veranderd dus de hele as niet per element
* `brush` area

## Woensdag

Vandaag heb ik mijn data (foto types) in een bar chart gezet. Ik heb daarna de chart gestyled met verschillende elementen in de d3. 
![barchart](https://github.com/joanpadolina/frontend-data/blob/master/wiki%20assets/before-barchart.png)
Waar ik tegenaan gaat lopen is de manier hoe ik dit wil filteren. De data staat er al gelukkig maar hoe kan ik een leuk en betekenisvolle interactie maken met mijn collectie?

## Donderdag

Laures is begonnen met een college met een barchart en hoe je het beste manier D3.nest kan gebruiken.
```js

    let nestedCategory = d3.nest()
        .key(d => d.category)
        .key(d => d.continent)
        .rollup(v => {
            return d3.sum(v, d => d.value)
        })
        .entries(data)

```

D3 nest heeft twee belangrijke dingen nodig. Namelijk de key en de entries waarin je de data plaatst. Hiervan maakt ie een nest en geeft nieuwe volgorde terug. Let hier bij dat de volgorde echt uitmaakt en al een planning moet hebben hoe je het wilt presenteren.

## Vrijdag

https://www.youtube.com/watch?v=6Xynj_pBybc
Ben een video bekeken over de basis van d3 en een barchart. Het is van belang dit in ieder geval een keer gezien te hebben om beter te begrijp wat er allemaal gebeurt. Hoe wel alles nog steeds aanvoelt als magie heb je toch een stukje controle hier over.

# Week 2

## Maandag
Ik heb al een paar keer gehad dat ik niet door kon werken doordat de opgehaalde data opeens niet te verkrijgen is.
Ik heb daarom dus een maatregel genomen twee versies te maken van de bar chart. Een waarbij ik data ophaal en de andere is een offline versie waardoor ik altijd door kan werken.

Enige verschil hier is, is wanneer de data in de dezelfde script staat, alles globaal te bereiken is.


## Dinsdag 
Vandaag kon ik niet aanwezig zijn in het museum en ben ik thuis aan de slag geweest met het updaten van mijn visualisatie. Aller eerst om te filteren had ik een dropdown menu nodig van de data die ik binnenhaal. Ik heb over een beetje rond gekeken hoe te werkte met `.append()` maar eerste moest ik de body selecteren.

```js
    // hier maak ik een dropdown keuze menu van de continenten die in de database staan
    let dropdown = d3.select('body')
        .append('select')
        .attr('id', 'filter')

    dropdown
        .selectAll('option')
        .data(continentList)
        .enter()
        .append('option')
        .text(d => d)
```
Nu geef ik de data van de lijst continenten die ik voorheen heb gemaakt voor mijn kleuren toepassing per continent.

## Woensdag

Op deze dagen ben ik aan de slag geweest met mijn visualisatie. Ik heb een groepering gemaakt per categorie en daar in de landen. Mijn doel is de geselecteerde data terug geven en dit mee geven aan de svg. Met een update function die ik aan roep met de selectie. Hier in bouw ik een nieuwe data omdat het veranderd aangezien ik per categorie 1 land wilt terug geven. Het is vooral meer gedoe en debuggen van de data en de opzet veranderen. 

Om de update voor mekaar te krijgen ben ik uren bezig geweest hoe ik dit moet toepassen. 
Ik heb daarom na een tijdje zoeken gezien dat mijn geneste data niet meer klopt met de nieuwe data en dit dus met elkaar probeert te vergelijken.

```js
 let continentUpdate = data.filter(row => row.continent === selectedContinent)
        let countAllValue = d3.sum(continentUpdate.map(d => d.value))

        let beauty = d3.nest()
            .key(d => d.category)
            .key(d => d.continent)
            .rollup(v => {
                return d3.sum(v, d => d.value)
            })
            .entries(continentUpdate)
```

Alles wat ik wil updaten moest daarom ook in de update functie. Deze functie geeft nieuwe waardes en nieuwe data terug wanneer er geklikt wordt op een bepaald soort data uit de collectie.


## Donderdag
Vandaag heb ik vooral mijn wiki geschreven en mijn ReadMe weer ge-update. Ook heb ik een transitie toegevoegd als de data veranderd. Eigenlijk maar getypt vandaag. Ik merkte wel dat het niet meer allemaal vers in me hoofd is. Het proces waar ik voor miste is hoe ik voor elkaar heb gekregen iets werkend te maken en dit te kunnen presenteren.



## Vrijdag
Beoordeling