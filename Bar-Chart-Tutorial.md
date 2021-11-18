Op Youtube heb ik nog een andere Bar Chart tutorial gevonden. Deze tutorial legt nog eens alle basis dingen van D3 uit en legt stap voor stap uit hoe iets precies moet. Omdat ik nog niet helemaal goed me weg kon vinden in D3.js ben ik deze tutorial gaan volgen en ben ik live mee gaan typen. Dit is de tutorial [Making a Bar Chart Graph](https://www.youtube.com/watch?v=BDpBAFvdjYo&t=334s&ab_channel=KrisFoster) van Kris Foster.

In de Tutorial wordt nep data gebruikt maar ik heb ervoor gekozen om mijn eigen gekozen Punk API te gaan gebruiken voor de Data als uitdaging.  Het binnenhalen van die Data uit de API heb ik weer gedaan met de D3 Fetch functie. Dit heb ik zo gedaan:

```javascript
d3.json('https://api.punkapi.com/v2/beers').then((data) => {
    console.log(data)
```

<br/>

Vervolgens ben ik net als in de andere Tutorials de width, height en margin van de SVG gaan bepalen. Dit heb ik als volgt gedaan:

```javascript
const width = 1200
const height = 700
const margin = { top: 50, bottom: 400, left: 0, right: 0 }
```

<br/>

Vervolgens ben ik een ```<svg>```gaan genereren die in de HTML uiteindelijk verschijnt. Aan deze ```<svg>``` geef ik vervolgens een height, width en een viewBox mee. Hierbij worden de margins ook meegenomen van de SVG:

```javascript
const svg = d3.select('#d3-container')
        .append('svg')
        .attr('height', height - margin.top - margin.bottom)
        .attr('width', width - margin.left - margin.right)
        .attr("viewBox", [20, 20, width, height])
```

<br/>

Vervolgens ben ik weer net als in de Tutorial de X en Y as gaan toevoegen met schalen. Dit heb ik op deze manier gedaan:

```javascript
 const x = d3.scaleBand()
        .domain(d3.range(data.length))
        .range([margin.left, width - margin.right])
        .padding(0.1)

    const y = d3.scaleLinear()
        .domain([0, 20])
        .range([height - margin.bottom, margin.top])
```

