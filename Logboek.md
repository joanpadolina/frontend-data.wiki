# Introductie

Hier plaats ik dagelijkse bijzonderheden die mij opvallen en vooral mijn valkuilen. 

## Maandag

Vandaag was de kick-of voor de laatste twee weken waarbij wij een interactie/animatie maken voor de gasten en voor de NMVW. Ik ben vandaag vooral aan de slag geweest met de data van vorige week (het veranderen van de termcodes in de query). 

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

Waar ik tegenaan gaat lopen is de manier hoe ik dit wil filteren. De data staat er al gelukkig maar hoe kan ik een leuk en betekenisvolle interactie maken met mijn collectie?

## Donderdag

Laures is begonnen met een college met een barchart en hoe je het beste manier D3.nest kan gebruiken.


## Vrijdag

https://www.youtube.com/watch?v=6Xynj_pBybc
Ben een video bekeken over de basis van d3 en een barchart. Het is van belang dit in ieder geval een keer gezien te hebben om beter te begrijp wat er allemaal gebeurt. Hoe wel alles nog steeds aanvoelt als magie heb je toch een stukje controle hier over.


