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
