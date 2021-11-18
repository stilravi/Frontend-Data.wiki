Nadat ik een aantal Tutorials en oefeningen gedaan heb met D3 en SVG's is het tijd om te beginnen aan de uiteindelijke eindopdracht. Zoals ik eerder benoemd heb ben ik van plan een Bar Chart te maken waarin het alcohol percentage getoond wordt van verschillende soorten biertjes die uit de Punk API komen.

Als aller eerste ben ik begonnen met het definiëren van de ```margin```, ```width``` en ```height``` van de Bar Chart. Dit heb ik in variabelen gedaan zodat D3 hier makkelijk mee aan de slag kan voor berekeningen etc. Dit heb ik op de volgende manier gedaan:

<br/>

```javascript
const margin = { top: 40, bottom: 10, left: 300, right: 20 }
const width = 850 - margin.left - margin.right
const height = 600 - margin.top - margin.bottom
```

<br/>

Nadat ik de margin, width en height bepaald heb ben ik het ```<svg>``` element gaan aanmaken en heb ik hier meerdere attributen aan meegegeven. Dit heb ik gedaan met het volgende stukje code:

<br/>

```javascript
const svg = d3
  .select("#chart")
  .append("svg")
  .attr("width", width + margin.left + margin.right)
  .attr("height", height + margin.top + margin.bottom)
```

<br/>

Met ```.select("#chart")``` geef ik aan dat het ```<section id="chart">``` element in de HTML geselecteerd moet worden en dat hier vervolgens met ```.append("svg")``` een ```<svg>``` in aangemaakt moet worden. Daarna geef ik met ```.attr``` de width en height mee met de bijbehorende margins. Deze heb ik eerder hierboven al gedefinieerd.

<br/>

Vervolgens ben ik een group (g) gaan toevoegen in de ```<svg>`` waaraan ik vervolgens een transform kan meegeven waardoor de ```<svg>``` goed op zijn plek komt te staan en waar de ```margin.left``` en ```margin.top``` meegenomen worden. Dit heb ik met de volgende code gedaan:

<br/>

```javascript
const g = svg.append("g").attr("transform", `translate(${margin.left},${margin.top})`)
```

<br/>

Hiermee geef ik dus aan met ```.append(g)``` dat ik een group (g) wil toevoegen aan de SVG. Daarna geef ik met ```.atrr``` de transform mee waar ik het hierboven net over heb gehad.

<br/>

Vervolgens ben ik de Scale gaan bepalen voor de X en Y axis (as). Dit heb ik als volgt gedaan:

<br/>

```javascript
const xscale = d3.scaleLinear().range([0, width])
const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.4)
```

<br/>

Doormiddel van ```d3.scaleLinear()``` geef ik aan dat de X as een lineaire schaal moet hebben en met ```d3.scaleBand()``` geef ik aan dat de Y as de Band Scale moet gebruiken.

<br/>

Vervolgens ben ik de X en Y as gaan opzetten met het volgende stuk code:

<br/>

```javascript
const xaxis = d3.axisTop().scale(xscale).tickSizeOuter([0])
const g_xaxis = g.append("g").attr("class", "x axis")
const yaxis = d3.axisLeft().scale(yscale).tickSizeOuter([0])
const g_yaxis = g.append("g").attr("class", "y axis")
```

<br/>

Hierin geef ik onder andere aan met ```.scale(xscale)``` en ```.scale(yscale)``` dat de schalen gepakt moet worden voor de assen die ik eerder al bepaald heb.

<br/>

Omdat ik ook een kleur wil gaan toevoegen aan de Bar Chart heb ik gebruik gemaakt van de Color Scale functies die D3 bezit. Ik heb hiervoor het volgende stukje code getypt:

<br/>

```javascript
const colorScale = d3.scaleSequential(d3.interpolateRgb("#a8c0ff", "#3A4FCF")).domain([0,25])
```

<br/>

Eerlijk gezegd weet ik niet helemaal tot in detail hoe dit precies werkt maar ik geef aan met ```d3.interpolateRgb``` dat hij de kleuren van ```("#a8c0ff", "#3A4FCF")``` moet pakken als kleuren voor de schaal. 

<br/>

Nu ik de SVG gemaakt heb. Groups heb toegevoegd en de X en Y assen bepaald heb is het tijd om de Data in te laden. Dit heb ik gedaan doormiddel van de D3 Fetch functie die D3 zelf gebruikt. Dit heb ik op de volgende manier gedaan:

<br/>

```javascript 
d3.json('https://api.punkapi.com/v2/beers').then((json) => {
  data = json
  update(data)
});
```

<br/>

In deze Fetch functie geef ik aan dat hij de Data uit de desbetreffende URL moet halen en vervolgens de JSON data opslaat in de ```data```. Hierna wordt de ```update(data)``` functie uitgevoerd waar ik hieronder meer over uitleg.

<br/>

Zoals ik hierboven al noem wordt er een functie genaamd ```update(data)``` uitgevoerd. Deze functie zorgt ervoor dat de Data uit de API uiteindelijk wordt ingeladen in de ```svg``` die ik eerder aangemaakt heb. Ik laat hieronder eerst de gehele functie zien en daarna beschrijf ik de verschillende onderdelen die in deze functie staan:

<br/>

```javascript
function update(data) {
  //Update the scales
  xscale.domain([0, d3.max(data, (d) => d.abv)])
  yscale.domain(data.map((d) => d.name))
  
  //Render the axis
  g_xaxis.transition().call(xaxis)
  g_yaxis.transition().call(yaxis)

  // Render the chart with new data
  const rect = g
      .selectAll('rect')
      .data(data, (d) => d.name)
      .join('rect')
      .transition()
      .attr('height', yscale.bandwidth())
      .attr('width', (d) => xscale(d.abv))
      .attr('y', (d) => yscale(d.name))
      .attr('fill', (d,i) => colorScale(i))
}
```

<br/>

Aan het begin van deze functie geeft ik aan dat aan de ```xscale``` het alcoholpercentage (abv) van een biertje toegevoegd moet worden en dat aan de ```yscale``` de naam van het biertje toegevoegd moet worden. Dit doe ik met dit stukje code:

<br/>

```javascript
xscale.domain([0, d3.max(data, (d) => d.abv)])
yscale.domain(data.map((d) => d.name))
```

<br/>

Vervolgens render ik de ```g_xaxis``` en ```g_yaxis``` op de volgende manier. Hier heb ik ook een ```.transition()``` toegevoegd zodat dit er gebruikersvriendelijker uit ziet:

<br/>

```javascript
g_xaxis.transition().call(xaxis)
g_yaxis.transition().call(yaxis)
```

<br/>

Met het volgende stuk code zorg ik ervoor dat de Data ingeladen wordt in het ```svg``` element. Dit ziet er als volgt uit:

<br/>

```javascript
const rect = g
  .selectAll('rect')
  .data(data, (d) => d.name)
  .join('rect')
  .transition()
  .attr('height', yscale.bandwidth())
  .attr('width', (d) => xscale(d.abv))
  .attr('y', (d) => yscale(d.name))
  .attr('fill', (d,i) => colorScale(i))
```

<br/>

Als eerste selecteer ik met ```.selectAll('rect')``` alle ```<rect>``` elementen in de ```<svg>```. Hierna geef ik aan met ```.data(data)``` dat de data gebruikt moet worden die ik eerder uit de API gehaald heb met de D3 Fetch. Vervolgens geef ik aan met ```.join('rect')``` dat deze data de ```<rect>``` elementen in moet gaan die in de ```<svg>``` staan. Vervolgens voeg ik nog een transition toe met ```.transition()``` zodat dit er mooier uit ziet als het geladen wordt. 

Daarna voeg ik wat attributen toe aan de ```<rect>``` met ```.attr```. Dit zijn onder andere de height en width van de ```<rect>```. Hierbij geef ik aan dat hiervoor de Data gebruikt moet worden die uit de API komt. Als laatste geef ik met ```.attr('fill', (d,i) => colorScale(i))``` aan dat de color scale toegevoegd moet worden die ik eerder gedefineerd heb. Uiteindelijk zorgt dit stuk code er dus voor dat alle Data die ik ophaal verwerkt wordt op de juiste manier in de SVG.

<br/>

Als laatste heb ik nog een Filter functie toegevoegd. Deze Filter functie heb ik overgenomen van een Tutorial en vervolgens een beetje aangepast om het overeen te laten komen met mijn uitwerking. Deze code is afkomstig van [deze tutorial](https://github.com/sgratzl/d3tutorial/blob/main/README.md).

De Code van deze Filter Functie ziet er als volgt uit:

<br/>

```javascript
// Filter option (This Code is from a Tutorial)
// https://github.com/sgratzl/d3tutorial/blob/main/README.md)
d3.select("#filter-beers-only").on("change", function () {
  // This will be triggered when the user selects or unselects the checkbox
  const checked = d3.select(this).property("checked")
  if (checked === true) {
    // Checkbox was just checked

    // Keep only data element whose alchohol percentage (abv) is under 8
    const filtered_data = data.filter((d) => d.abv < 8)

    update(filtered_data) // Update the chart with the filtered data
  } else {
    // Checkbox was just unchecked
    update(data) // Update the chart with all the data we have
  }
})
```

<br/>

Uiteindelijk is de volgende Bar Chart dus het eindresultaat. Hierbij is de filter functie helemaal werkend en wordt alle data live opgehaald uit de API:

<br/>

![](https://github.com/stilravi/Frontend-Data/blob/main/_wiki/00-overview.png)
[Live Demo - Bar Chart](https://stilravi.github.io/Frontend-Data/02-BarChart/index.html)
