Opzich is de tooltip niet heel moeilijk om te doen. Ik heb namelijk een perfect voorbeeld gevonden van een simpele tooltip om te gebruiken. Dit voorbeeld ziet er als volgt uit:
```javascript
.on("mouseover", function(d) {		
            div.transition()		
                .duration(200)		
                .style("opacity", .9);		
            div	.html(formatTime(d.date) + "<br/>"  + d.close)	
                .style("left", (d3.event.pageX) + "px")		
                .style("top", (d3.event.pageY - 28) + "px");	
            })					
        .on("mouseout", function(d) {		
            div.transition()		
                .duration(500)		
                .style("opacity", 0);	
        });
```
[bron](http://bl.ocks.org/d3noob/a22c42db65eb00d4e369)

Vervolgens is het slechts een beetje aanpassen.
Ik roep de volgende functies aan bij een mouseover en mouseout om de tooltip te laten verschijnen en te laten verdwijnen. Hiermee geef ik ook de data mee, zodat deze in de tooltip kan verschijnen:

```javascript
.on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
```

Vervolgens schrijf split ik deze functie om de tooltip te laten verschijnen. Deze berekent de locatie van de muis en telt / trekt hier een aantal pixels van op / af om het midden van de muis te vinden. Zo blijft de tooltip altijd op de juiste plek. Zie [tooltip](#) voor meer informatie hierover. De titel geef ik mee door de data mee te geven in de parameters van de tooltip. Ook geef ik verander ik de opacity met een transition zodat deze netjes verschijnt bij mouseover en verdwijnt bij mouseout. Stijling heb ik volledig met css gedaan.
```javascript
function tooltipIn (result, div) {
  div.html(result.title)
    .style('left', (d3.event.pageX + 25) + 'px')
    .style('top', (d3.event.pageY - 20) + 'px')
  div.transition()
    .duration(200)
    .style('opacity', 0.9)
}

// Bring opacity back to 0
function tooltipOut (div) {
  div.transition()
    .duration(500)
    .style('opacity', 0)
}
```

http://bl.ocks.org/d3noob/a22c42db65eb00d4e369