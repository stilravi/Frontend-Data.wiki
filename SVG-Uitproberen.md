# SVG Oefening

Op de eerste dag hebben we veel informatie gekregen over wat SVG's precies zijn en wat je hiermee precies kunt doen. Uit de presentatie die Vincent in de ochtend gegeven heeft bleek dat er enorm veel gedaan kan worden met SVG's. Omdat SVG's erg belangrijk zijn voor de D3.js Library hebben wij ons hier eerst mee bezig gehouden.

Om SVG's beter te snappen heb ik een oefening gedaan met het stylen van verschillende elementen in een ```<svg>```. Ik heb een SVG afbeelding aangeleverd gekregen die geen kleur heeft. De bedoeling was om hiermee een beetje te spelen en om te kijken wat je allemaal in die SVG kunt gaan stijlen. Het gaat om de volgende SVG:

<br/>

![](https://github.com/stilravi/Frontend-Data/blob/main/_wiki/01-svg.png)

<br/>

In deze ```<svg>``` zitten veel ```<path>``` elementen die ik uiteindelijk met CSS ben gaan stijlen. Dit heb ik op de volgende manier gedaan:

```css
svg {
    max-height: 85vh;
}

svg #Contours path {
    animation: backgroundColor 8s ease infinite;
}

@keyframes backgroundColor {
    0% {fill: #ff0000;}
    20% {fill: #ffa600;}
    40% {fill: #fbff00;}
    60% {fill: #00ff22;}
    80% {fill: #00fff2;}
    100% {fill: #811278;}
}

svg #triangles path {
    animation: colorTransition 6s ease infinite;
    animation-direction: reverse;
}

svg #triangles path:first-of-type {
    fill: green !important;
}

svg #triangles path:nth-of-type(18) {
    fill: red !important;
}

svg #triangles path:nth-of-type(23) {
    fill: yellow !important;
}

@keyframes colorTransition {
    0% {fill: #ff0000;}
    20% {fill: #ffa600;}
    40% {fill: #fbff00;}
    60% {fill: #00ff22;}
    80% {fill: #00fff2;}
    100% {fill: #811278;}
}

svg #disco_x5F_eye path, svg #third_x5F_eye path {
    fill: #ff00f2;
}
```

<br/>

Door deze CSS styling toe te voegen is de SVG nu in verschillende kleuren en worden de kleuren ook nog is geanimeerd door de CSS Animaties die ik heb toegevoegd. Hieronder is een afbeelding van het uiteindelijke resultaat te zien. **In het uiteindelijke resultaat animeren de kleuren ook alleen kan ik dit moeilijk op Github laten zien.***

<br/>

![](https://github.com/stilravi/Frontend-Data/blob/main/_wiki/01-svg2.png)