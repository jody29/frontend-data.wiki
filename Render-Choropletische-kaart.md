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