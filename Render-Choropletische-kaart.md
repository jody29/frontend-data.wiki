Nadat het mij gelukt is om een barchart te maken in d3, had ik het gevoel dat ik de basis van d3 genoeg kende om aan een volgende uitdagende stap te beginnen. Daarom besloot ik een choropletische kaart te gaan renderen van alle gemeentes in Nederland. Ik ben begonnen door de data voor de kaart te fetchen. De data die ik ga gebruiken is de vaccinatie graad per Nederlandse gemeente. Ook heb ik een geojson bestand gebruikt  van alle gemeentes van Nederland.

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