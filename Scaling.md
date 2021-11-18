Na het uitproberen van D3 en het meetypen van de eerste tutorial hebben wij college gehad over Scaling in D3. Dit is best belangrijk omdat er vaak in Datavisualisaties gebruik gemaakt wordt van veel verschillende soorten schalen. Nadat wij het college over Scaling gehad hebben ben ik gaan oefenen met wat oefeningen en Codepens die hiervoor bedoeld waren. 

Ik ben gaan oefenen met wat code die ik vanuit de Codepen van Vincent heb gehaald. Deze heb ik vervolgens aan mijn API gekoppeld en hier ben ik een paar schalen op gaan toepassen. De Code van deze oefening ziet er als volgt uit:

<br/>

```javascript
d3.json('https://api.punkapi.com/v2/beers').then((data) => {
    
    const linearScale = d3.scaleLinear()
	    .domain(d3.extent(data, d=> d.abv)) 
	    .range([0, 700])

    const sqrtScale = d3.scaleSqrt()
        .domain(d3.extent(data, d=> d.abv))
        .range([0, 30])

    // const linearScale = d3.scaleLinear()
	//     .domain(d3.extent(data, d=> d.abv)) 
	//     .range([0, 700])

    d3.select('#wrapper')
        .selectAll('circle')
        .data(data)
        .join('circle')
        .attr('r', d => sqrtScale(d.abv))
        .attr('cx', d => linearScale(d.abv))
        // .attr("height", bar_height)
        // .attr("width", (d) => d.abv * 20)
        // .attr("y", (d, i) => i * (bar_height + 5))
});
```

<br/>

Doordat ik bij beide schalen gebruik maak van ```.domain(d3.extent(data, d=> d.abv))``` pakt D3 automatisch het hoogste getal uit de aangeleverde Data en hoef je dus niet handmatig telkens het grootste getal in te voeren bijvoorbeeld.

Voor de rest geef ik met het volgende stukje code aan dat de Data in de ```<circle>``` elementen geladen moet worden en dat dit dan het alchohol percentage uit de data is (d.abv).

<br/>

```javascript
   d3.select('#wrapper')
        .selectAll('circle')
        .data(data)
        .join('circle')
        .attr('r', d => sqrtScale(d.abv))
        .attr('cx', d => linearScale(d.abv))
```

<br/>

Uiteindelijk ziet het er dan zo uit:
<br/>

![](https://github.com/stilravi/Frontend-Data/blob/main/_wiki/03-scaling.png)