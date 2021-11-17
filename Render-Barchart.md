# Render Barchart

Om te beginnen met d3.js ben ik gaan proberen een barchart te renderen in de browser.
Ik ben begonnen met de data die ik wil gebruiken op te halen. Ik heb ervoor gekozen om de vaccinatie percentages per gemeente op te halen van het RIVM. Deze d3.json wordt ook geëxporteerd, zodat ik deze in mijn index.js kan ophalen.

```js
let regionValue = []

export default d3.json('https://data.rivm.nl/covid-19/COVID-19_vaccinatiegraad_per_gemeente_per_week_leeftijd.json')
.then(json => {
    json.map(obj => {
        Object.keys(obj).forEach(key => {
            obj[key] = removeArrow(obj[key])
        })
    })
    return json
})
.then(json => {
    json.map(obj => {
        obj.Age_group === '18+' ? regionValue.push({region: obj.Region_name, vaccination: obj.Vaccination_coverage_completed}) : false
    })
    update(regionValue.slice(30, 60))
})
.catch(err => console.log(err))
```

vervolgens maak ik de render-barchart module. Deze heeft de functie update(). Deze functie exporteer ik en importeer ik in de eerst getoonde fetch.

In deze module definieer ik eerst belangrijke dingen zoals de margin, width en height. Ook maak ik een svg met een g element aan waar de barchart in moet. Ook maak ik de x en y scale aan. Vervolgens maak ik nog de x en y assen met hun bijbehorend groepen.

```js
const margin = {top: 40, bottom: 20, left: 120, right: 20}
const width = 800 - margin.left - margin.right
const height = 600 - margin.top - margin.bottom

const svg = d3.select('body')
.append('svg')
.attr('width', width + margin.left + margin.right)
.attr('height', height + margin.top + margin.bottom)

const g = svg.append('g')
.attr('transform', `translate(${margin.left},${margin.top})`)

const xscale = d3.scaleLinear().range([0, width])
const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.5)

const xaxis = d3.axisTop().scale(xscale)
const g_xaxis = g.append('g').attr('class', 'x axis')
const yaxis = d3.axisLeft().scale(yscale)
const g_yaxis = g.append('g').attr('class', 'y axis')
```

Nadat ik alle belangrijke dingen heb gedefinieerd, heb ik een functie geschreven die de barchart maakt. De functie neemt een parameter new_data mee. Eerst geef ik de x en y scale een domain mee. Daarna geef roep ik de x en y assen op voor de groepen van deze assen. Als laatste voeg ik aan de groep voor rectangels de rectangles toe. Door de .join worden deze automatisch geupdated op het moment dat de data wordt aangepast. Voor een beetje animatie heb ik een transition() toegevoegd. Hierdoor komen nu de rectangles met een transitie binnen. Deze transitie zou ik nog een duration() mee kunnen geven, zodat ik zelf kan bepalen hoelang de transitie duurt.

```js
function update(new_data) {
    xscale.domain([0, 100]);
    yscale.domain(new_data.map((d) => d.region));

    g_xaxis.transition().call(xaxis);
    g_yaxis.transition().call(yaxis);
  
    g.selectAll('rect')
    .data(new_data, (d) => d.region)
    .join('rect')
    .transition()
    .attr('height', yscale.bandwidth())
    .attr('width', (d) => xscale(d.vaccination))
    .attr('y', (d) => yscale(d.region))
    .select('title').text((d) => d.region)
}
```

Nu het mij gelukt is om een barchart te kunnen renderen met d3, wil ik mezelf opnieuw uitdagen door een choropletische kaart van Nederland te renderen. Hoe ik dit ga doen zie je in mijn [proces om een kaart te renderen](https://github.com/jody29/frontend-data/wiki/Render-Choropletische-kaart)

