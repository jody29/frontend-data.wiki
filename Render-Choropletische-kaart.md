
## geojson
Nadat het mij gelukt is om een barchart te maken in d3, had ik het gevoel dat ik de basis van d3 genoeg kende om aan een volgende uitdagende stap te beginnen. Daarom besloot ik een choropletische kaart te gaan renderen van alle gemeentes in Nederland. Ik ben begonnen door de data voor de kaart te fetchen. De data die ik ga gebruiken is de vaccinatie graad per Nederlandse gemeente. Ook heb ik een geojson bestand gebruikt  van alle gemeentes van Nederland. Hieronder een voorbeeld van dat geojson bestand.

```json
{"type":"Feature","geometry":{"type":"Polygon","coordinates":[[[4.836904719830233,51.71261186219708],[4.842367931828861,51.67965404535827],[4.781071321809747,51.66390211812952],[4.787505939028108,51.63704801116956],[4.731388847030403,51.64299386821649],[4.699059657817242,51.638073190658574],[4.684902977273319,51.666366490887185],[4.64513658535018,51.71906732347356],[4.676304223904792,51.724923649009945],[4.698553145800539,51.72199204842582],[4.733650891305746,51.73650736658969],[4.764199375929489,51.759857403256646],[4.853126170313312,51.750748274252956],[4.836904719830233,51.71261186219708]]]},"properties":{"fid":1,"code":"1719","gemeentena":"Drimmelen"}},
```
## Data binnenhalen
Hier haal ik het geojson bestand binnen met een d3.json methode. Vervolgens loop ik over de data.features. De features zijn de gemeentes en hun coördinaten. Om uiteindelijk overeen te komen met de data over de vaccinaties heb ik de namen van de gemeentes door een paar filters gehaald. Alle data gaat uiteindelijk in het variabel gemeentenData

```js
export default d3.json(gemeenten).then( // fetch the municipalities
    data => {
        data.features.map(obj => { // mapping over the features in the data object
        Object.keys(obj).forEach(key => {
            obj.properties.gemeentena = removeArrow(obj.properties.gemeentena) // removing strange arrow symbol
            obj.properties.gemeentena = removeSpace(obj.properties.gemeentena) // removing spaces 
            obj.properties.gemeentena = removeSign(obj.properties.gemeentena) // removing strange sign
        })
    })
    return data
})
.then(data => {
    gemeentenData = data.features // assigning the featurelist to gemeentenData
})
```
Nadat ik de geojson bestand heb opgehaald en opgeschoond, haal ik de data op van de vaccinatie graden per gemeente. Deze data haal ik van het RIVM. De data schoon ik vervolgens op door een aantal filters. Hierna voeg ik de naam van de gemeente en de vaccinatie percentage van deze gemeente toe als object aan een array.

```js
.then(
    d3.json(vaccinatie) // fetching the vaccination data
    .then(data => {
        data.map(obj => { // looping over the data
            Object.keys(obj).forEach(key => {
                obj[key] = removeArrow(obj[key]) // removing strange arrow
                obj[key] = removeSpace(obj[key]) // removing spaces
                obj[key] = removeSign(obj[key]) // removing strange sign
            })
        })
        return data
    })
    .then(data => {
        data.map(obj => {
            obj.Age_group === '18+' ? vaccinData.push({region: obj.Region_name, vaccination: obj.Vaccination_coverage_completed}) : false
            // if the age is 18+, then assign the region name and vaccination percentage as object to the array
        })
        drawMap(gemeentenData, vaccinData, colors) // call drawMap function with gemeentenData, vaccinatieData & colors as arguments
        renderLegend(colors) // call renderLegend function with colors as argument
        
    })
)
```
## Kaart renderen
Nu alle nodige data is opgehaald en opgeschoond kan ik beginnen met het maken van de kaart. Ten eerste heb ik voor de kaart een aantal belangrijke variabelen gedefinieerd zoals de breedte en hoogte van het canvas dat ik wil gaan gebruiken. Vervolgens selecteer ik met d3 het SVG element met id #canvas. Deze krijgt de breedte en hoogte mee.

```js
let width = 600, // define width and height
height = '89vh'

let canvas = d3.select('#canvas') // select the canvas where the map should be rendered
.attr('width', width) // give the canvas a width
.attr('height', height) // give the canvas a height
```
Nu de belangrijke variabelen zijn gedefinieerd kan ik de functie schrijven die de kaart gaat renderen. Deze functie krijgt 3 parameters mee: data van de gemeentes, vaccinatie percentage en de kleuren. In de functie definieer ik 3 variabelen die nodig zijn voor de projectie zijn van de kaart. Scale is de schaal van de kaart, projection is de manier hoe de kaart gepresenteerd gaat worden, over deze verschillende kaart projecties vertel ik in mijn documentatie over [kaarten renderen](). Path is om ervoor te zorgen dat er van de coördinaten die in het geojson bestand zitten een path wordt gemaakt en deze vervolgens geprojecteerd wordt volgens de eerder gedefinieerde projection.

Vervolgens voeg ik aan mijn canvas een data element toe. Voor elk data object worden er nu paths aangemaakt. Deze paths krijgen een d attribute mee. Het d attribute definieert een path dat getekend moet worden. De coördinaten uit het Geojson bestand worden nu omgezet naar d coördinaten. Zo ontstaat er een kaart met alle Nederlandse gemeentes.

Nu de kaart gerenderd wordt kan ik de vaccinatie data toevoegen. Dit doe ik doormiddel van de fill van de paths. Er wordt gekeken naar de vaccinatie graad en op basis daarvan wordt de fill kleur bepaald.
```js
function drawMap(gemeentenData, vaccinData, colors) { // define function with gemeentenData, vaccinData & colors as parameters
    let scale = 7500 // define scale
    let projection = d3.geoMercator().scale(scale) // define the map projection with the scale

    let path = d3.geoPath().projection(projection) // define the path with geoMercator projection

    canvas.selectAll('path') // select all paths (municipalities of Holland)
    .data(gemeentenData) // geojson file of all municipalities as data
    .join('path') // create paths for every object from the data and delete if there are too many
    .attr('transform', `translate(-${scale/8.3}, ${scale+585})`) // due to the fact that te map was going up because of the scale, i had to transform the paths so it would fit inside the canvas
    .attr('d', path) // d element of path should contain the path coordinates
    .attr('class', 'gemeente') // assign class gemeente to the path element
    .attr('fill', (d) => {
        let id = d.properties.gemeentena // id is the name of the municipality
        let gemeente = vaccinData.find((item) => {
            return item['region'] === id // return all objects from vaccinData that contain the same region name as the id variabel
        })
        let percentage = gemeente.vaccination // assign the vaccination percentage of the municipality to percentage
        d.properties.percentage = percentage // create object property percentage in the geojson file with the vaccination percentage of the municipality as value
        
        // I could also use a switch statement for this. For this time i decided to use a if/else statement
        if (percentage <= 50) { // check the percentage and assign the right color to it
            return colors[0].color
        } else if (percentage <= 60) {
            return colors[1].color // colors are from the color parameter. These colors are assigned in fetch-map.js
        } else if (percentage <= 70) {
            return colors[2].color
        } else if (percentage <= 80) {
            return colors[3].color
        } else if (percentage <= 90) {
            return colors[4].color
        } else if (percentage <= 100) {
            return colors[5].color
        }
    })
```

## progress bar na klikken op gemeente
Nu de kaart met de juiste kleuren is gerenderd wil ik er een click event aan toevoegen. De bedoeling is dat als ik op een gemeente klik dat er dan naast de kaart een progress bar te zien is die de percentage van die gemeente weergeeft. Daar boven komt de naam van de gemeente en het percentage.

Om te beginnen maak ik met d3 een SVG aan en geef deze SVG een breedte en hoogte mee. Vervolgens voeg ik aan dit SVG element een rectangle mee die voor de achtergrond is. Deze heeft een vaste kleur die niet veranderd. Daarna komt er een rectangle overheen die de progressie moet gaan tonen.

```js
let svg = d3.select('#percentage') // select div with id #percentage
.append('svg') // append a svg to it
.attr('width', 300) // give it a width of 300
.attr('height', 100) // give it a height of 100

let bgRect = svg.append('rect') // append rectangle to svg
.attr('width', 300) // give it a default width
.attr('height', 50) // give it a default height
.style('opacity', 0) // opacity of the rect to 0
.attr('fill', 'dimgray') // fill of th rect to dimgray

let fillRect = svg.append('rect') // this is the progress rectangle
```
Nu ik deze variabelen heb aangemaakt, kan ik een click event toevoegen aan de paths op de kaart. Dit doe ik doormiddel van een .on() methode. Deze .on() geef ik een event en een functie mee. Het event in dit geval is een click. De functie die ik meegeef heeft een e parameter. Deze e parameter is een Event object. Deze Event object bevat verschillen properties. De property die ik gebruik is target. De target property kijkt waar op wordt geklikt en is in dit geval dus een path. Vervolgens haal ik uit dit path element 2 attributen. Namelijk de naam van de gemeente en de bijbehorende vaccinatie graad.

Eerst creëer ik met d3 een h2 element. Dit h2 element krijgt de naam van de gemeente als tekst. Onder deze h2 element komt een p element. Deze krijgt de vaccinatie percentage als tekst mee. Daarna zorg ik ervoor dat de rectangle op de achtergrond zichtbaar is doormiddel van een transition. Als dat is gedaan dan zorg ik dat de progressie rectangle een hoogte krijgt. Deze krijgt daarna doormiddel van een transitie een breedte en een vulling. De vulling wordt opnieuw bepaald door de hoogte van de vaccinatie percentage. Dit doe ik doormiddel van een if/else statement.

```js
.on('click', (e) => { // launch event when clicking on a path element

        let value = e.target.getAttribute('data-value') // get the vaccination percentage of the path the user clicked on
        let gemeente = e.target.getAttribute('data-gemeente') // get the municipality of the path the user clicked on

        d3.select('#percentage') // select the div with id percentage
        .style('padding', '2em') // give this div a padding of 2em
        .select('h2') // select the h2 in the div
        .text(gemeente) // give this h2 the municipality name as text

        d3.select('#percentage') // select div with id percentage
        .select('p') // select p element in the div
        .text(value + '%') // assign vaccination percentage as text to this p element

        bgRect.transition() // add a transition to the bgRect
        .style('opacity', 1) // opacity will go from 0 to 1 now

        fillRect.attr('height', 50) // give the progress rectangle a height of 50
        .transition() // add a transition
        .ease(d3.easeCircle) // add a ease to the transition
        .duration(1000) // transition should take a second
        .attr('width', (value * 300) / 100) // width should go from 0 to the right percentage
        .attr('fill', () => {
            if (value <= 50) { // already explained this on row 42 but now i use the value instead of percentage
                return colors[0].color
            } else if (value <= 60) {
                return colors[1].color
            } else if (value <= 70) {
                return colors[2].color
            } else if (value <= 80) {
                return colors[3].color
            } else if (value <= 90) {
                return colors[4].color
            } else if (value <= 100) {
                return colors[5].color
            }
        })  
    })
```
## Legenda
Om te laten zien waar alle kleuren in de kaart voor staan, maak ik een legenda die aangeeft welke kleur welk percentage is.

Eerst definieer ik de breedte en hoogte van het SVG element waar de legenda in komt. De innerPadding is de afstand die de blokken moeten krijgen tussen elkaar. Nu deze zijn gedefinieerd selecteer ik het SVG element dat ik wil gebruiken. Deze geef ik de eerder gedefinieerde hoogte en breedte mee. Daarna voeg ik voor elke kleur die er is een g element toe aan de SVG.

```js
function renderLegend(colors) { // define function renderLegend with colors as parameter
    const width = 150 // width for the svg
    const height = 280 // height for the svg
    const innerPadding = 30 // innerPadding for the svg

    const svg = d3.select('#legend') // select svg with id legend
    .attr('width', width) // assign width to the svg
    .attr('height', height) // assign height to the svg
    .attr('transform', 'translate(350, -290)') // svg should go up a bit, so it's visible

    const g = svg.selectAll('g') // select groups in the svg
    .data(colors, (d) => d.colors) // every color is a data object
    .join('g') // for every color make a color
    .attr('class', 'legend') // add class legend to group element
```
Nadat alle variabelen zijn aangemaakt, kan ik beginnen met het maken van de rectangles. De rectangles krijgen een vaste breedte en hoogte mee. Ook de x coördinaten zijn allemaal hetzelfde. Alleen het y element wordt bepaald aan de hand van de index en de innerPadding. Zo staan de rectangles niet allemaal over elkaar. De rectangles krijgen daarna allemaal een kleur. Hier wordt gewoon geloopt door alle kleuren die in mijn colors array staan.

Naast de rectangles komt er nog tekst die aangeeft wat de kleur betekent. De tekst elementen krijgen dezelfde y coördinaten als de rectangles. Zo staat alles gelijk. De inhoud van de tekst zal de percentage zijn.

```js
const rect = g.append('rect') // add rectangle to g
    .attr('width', 20) // width is 20
    .attr('height', 20) // height is 20
    .attr('x', 20) // go 20px to the right on the x axis
    .attr('y', (d, i) => d.value + (i * innerPadding) - 15) // y is the value + index * 30 - 15 so each rect will be a bit lower
    .attr('fill', (d) => d.color) // fill should be the current color
    .attr('stroke', 'white') // stroke is white
    .style('opacity', '.5') // opacity is .5

    const text = g.append('text') // add text element
    .text((d) => 'onder ' + d.value + '%') // add text to the text element
    .attr('x', 60) // go 60px to the right
    .attr('y', (d, i) => d.value + (i * innerPadding)) // same as the rectangles
    .style('fill', 'white') // color of the text should be white
    .style('font-family', 'sans-serif') // font of the text is sans-serif
```