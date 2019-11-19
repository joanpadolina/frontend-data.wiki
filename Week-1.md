# Introductie

Hier plaats ik dagelijkse bijzonderheden die mij opvallen en vooral mijn valkuilen. 

## Maandag

Vandaag was de kick-of voor de laatste twee weken waarbij wij een interactie/animatie maken voor de gasten en voor de NMVW. Ik ben vandaag vooral aan de slag geweest met de data van vorige week (het veranderen van de termcodes in de query). 

## Modules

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

