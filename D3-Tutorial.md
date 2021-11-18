Bij deze oefening heb ik een Tutorial gevolgd die Robert aangeraden heeft tijdens de College's. Dit is de [Student's First Bar Chart - Tutorial](https://github.com/sgratzl/d3tutorial/blob/main/README.md). In deze Tutorial wordt simpel uitgelegd wat D3 is en wat er allemaal bij komt kijken. Ik vond het zelf aan het begin wel lastig omdat dit een Tutorial is via tekst en ik vind het zelf altijd wel fijn als de tutorial via video wordt gedaan.

Als eerste ben ik voor deze Tutorial natuurlijk de D3.js Library in gaan laden. Dit heb ik op de volgende manier gedaan:
```html
<script src="https://d3js.org/d3.v7.js" charset="utf-8"></script>
```

<br/>

Vervolgens werd in de Tutorial uitgelegd dat het (vaak) een standaard is om de margin, width en height vast te leggen als variabelen in D3. Dit heb ik op de volgende manier gedaan:

```javascript
const margin = { top: 40, bottom: 10, left: 120, right: 20 }
const width = 800 - margin.left - margin.right
const height = 1600 - margin.top - margin.bottom
```

Omdat ik die margin, width en height daar al bepaal kan ik dit laten gebruiken in het maken van de Bar Chart en kan D3 automatisch bepaalde dingen uitrekenen. Vervolgens ben ik de SVG gaan maken waarin de Bar Chart uiteindelijk moet komen. Dit heb ik met het volgende stukje code gedaan:

```javascript
const svg = d3
    .select("body")
    .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
```

<br/>

Met het bovenstaande stukje code is de ```<svg>``` wel aangemaakt maar is er nog niks in te vinden. Dit komt omdat de Data nog ingeladen moet worden en vervolgens gezet moet worden in de ```<svg>```. Ik heb eerst nog een ```<g>``` (group) toegevoegd aan de SVG en heb hier vervolgens een transform op toegepast zodat aan de bovenkant en de linkerkant de juiste margins zitten. Ook heb ik de hoogte van elke Bar bepaald. Dit heb ik met het volgende stuk code gedaan:

```javascript
const g = svg.append("g").attr("transform", `translate(${margin.left},${margin.top})`)
let data
const bar_height = 50
```

<br/>

Toen was het tijd om de API te gaan koppelen. D3 heeft een eigen Fetch die je hiervoor kunt gebruiken. Dit heb ik op de volgende manier gedaan:

```javascript
d3.json('https://api.punkapi.com/v2/beers').then((json) => {
  data = json;
  console.log(data)
  update(data);
});

```

<br/>

Als laatste was het de bedoeling dat de Data uit de API omgezet wordt naar de breedte van de Bars in de Bar Chart SVG. Dit heb ik met het volgende stukje code uit de Tutorial gedaan:

```javascript
function update(new_data) {
    const rect = g
        .selectAll("rect")
        .data(new_data)
        .join(
            (enter) => {
                const rect_enter = enter.append('rect').attr('x', 0)
                rect_enter.append('title')
                console.log(rect_enter)
                return rect_enter
            },
            (update) => update,
            (exit) => exit.remove()
        );
    rect
        .attr("height", bar_height)
        .attr("width", (d) => d.abv * 20)
        .attr("y", (d, i) => i * (bar_height + 5))
}

```

<br/>

**Note: In de nieuwste versie van D3 is het niet perse nodig om enter(), update() en exit() te gebruiken en kan dit ook opgelost worden door alleen .join te gebruiken.**

<br/>

In de Browser zag het er uiteindelijk als volgt uit. De Data uit de API is nu verwerkt als de lengte van de Bars:

![](https://github.com/stilravi/Frontend-Data/blob/main/_wiki/02-barchart.png)