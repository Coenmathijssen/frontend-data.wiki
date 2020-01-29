# Enter
## Wat is het?
Bij enter bereid je D3 als het ware voor om te berekenen hoeveel elementen er aangemaakt moeten worden. Je kunt het als een soort dinertafel zien. Hierbij is de data de hoeveelheid gasten die er komen dineren. De volgorde bij enter is dus vrijwel altijd:
```javascript
.enter()
.data(aantal gasten)
```
Nu D3 weet hoeveel gasten er komen, kan het gaan berekenen hoeveel stoelen (elementen) er moeten komen. De exacte details van deze stoelen kan je doorgeven met de .attribute() functie. Zo kan je bijvoorbeeld width en height meegeven. Zo kan D3 dezelfde hoeveelheid stoelen maken voor hoeveel gasten er in de wachtruimte staan. Wanneer dit minder of meer wordt, kan D3 ze weer aanmaken / weghalen. Enter() is niks meer dan het **binden van je data aan de elementen die je aan wil maken** [bron](https://medium.com/@c_behrens/enter-update-exit-6cafc6014c36). Met enter maak je alle elementen aan die je nodig gaat hebben binnen je visualisatie. De hoeveelheid maakt dus niet uit, want dat wordt (her)berekend naar aanleiding van de data.

## Enter binnen mijn concept
Eerst koppel ik mijn selection aan een (nog niet bestaande class) .data-points. Mijn selection is in dit geval de svg die al in de html staat en waar de visualisatie in gaat komen. Hier koppel ik vervolgens mijn opgeschoonde data aan, zodat D3 weet hoeveel data-points het voor nu moet aanmaken. Dit is de basis, hier wordt namelijk alle data in genest. Dit ga ik telkens gebruiken om dingen aan te appenden met de .enter()
```javascript
  // ENTER
  let rects = selection
    .selectAll('.data-point')
    .data(newData)
    console.log('data: ', newData)
```

Vervolgens append ik aan deze classes met enter ook echt een groepelement, zodat er echt wat wordt aangemaakt met de enter. Aan deze group koppel ik de geolocatie van elk data-punt, zodat deze geplot worden op de kaart. Ook de tooltip verwerk ik al hierin, omdat deze onveranderd gaat blijven door mijn visualisatie heen. Vervolgens sla ik de groups op in een variabele, omdat ik hier telkens mee ga werken om mijn data te updaten.
```javascript
  rects.enter()
  .append('g')
  .attr('class', 'group')
  .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })

let groups = d3.selectAll('.group')
  .data(newData)
```

# Update 
## Wat is update?
De update is, in tegenstelling tot wat ik lang dacht, geen unieke functie. Update doet eigenlijk wat het woord betekent: het updaten van je de data. Dit zorgt ervoor dat je data interactief wordt. Je veranderd dus de vorm, de data, de positie, etc van de aangemaakte elementen. Met update zorg je ervoor dat een visualisatie ook echt interactief wordt en dat je er wat mee kan.

## Update binnen mijn concept

Ik update de data door de functie render opnieuw te runnen met nieuwe data. Wanneer het spinning wheel wordt gedraaid, wordt er per gedraaid vlak andere data doorgegeven. De eerste keer geef ik dus alle data mee: newData. De overige keren geef ik nieuwe data mee. Dit doe ik door de volgende functie af te vuren. 
```javscript
render(svgSecond, transformedData[3].values, div)
```

Deze runt dus onderstaande functie (de enter en de letterlijke functie staat hier niet bij), met nieuwe data. Nu append ik dus waar nodig nieuwe rectangles, een nieuwe titel en een nieuwe foto. Als er al genoeg elementen zijn en teveel data, wordt er niet extra bijgemaakt. Dit wordt dus alleen aangemaakt bij te weinig elementen. Hoe de (mogelijk) overige elementen vervolgens worden verwijderd, zie je bij exit(). Alle elementen worden genest in de groups, zodat het makkelijk te targetten is en het ook gewoon net is om te groeperen. De nieuwe data wordt dus ook aangepast in de d.titel, d.geoLocation, d.image, etc. Zodat de elemeten corresponderen met de data die wordt meegegeven. Bij elke spin aan het wiel, verandert deze data dus.
```javascript
 // UPDATE
  let groups = d3.selectAll('.group')
  .data(newData)
  
  // Append rectangles to group and run tooltip functions
  groups.append('rect')
    .attr('class', 'data-point')
    .attr('rx', '8')
    .attr('width', '0')
    .attr('height', '0')
    .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
    .transition()
      .delay((d, i) => { return i * 10 })
      .duration(1500)
      .attr('width', '10')
      .attr('height', '10')

  // Append title to group
  groups.append('foreignObject')
    .attr('class', 'title')
    .classed('title-active', false)
    .html(function (d) {
      return d.title
    })

  // Append image to group
  groups.append('image')
    .attr('xlink:href', function (d) { return d.image })
    .attr('class', 'img')
    .classed('img-active', false)

  console.log('Rects: ', rects)

    // Run function to transform the data point on click
  groups.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Met `groups.on('click', (selection, data) => { tranformDataPoint(selection, data) })` transformeer ik het specifieke datapunt waar op geklikt wordt. Dit is overigens geen update pattern. Hierbij verander ik van de rectangle in de groep de grootte en laat ik de titel en foto verschijnen. Daarnaast verander ik hierin de x en y as zodat het steeds onderaan de kaart verschijnt. 

# Exit 
## Wat is exit?
Met exit worden alle overige elementen die nog over zijn en waar geen data voor is, weggehaalt. Dit is dus altijd handig om te gebruiken voor het geval er teveel data is. Ook al is dit op het eerste gezicht niet zo, kan het gebruiken van deze functie geen kwaad.

## Hoe gebruik ik exit?
Ik heb bij het spinning wheel regelmatig dat ik van meer data naar minder data ga. Ik filter sowieso na de eerste spin als het ware de data. Daarom heb ik exit regelmatig nodig om de overige elementen te verwijderen.
```javascript
rects
    .exit()
    .remove()
```
Hierbij verwijderen ik dus rects. Dit is het basis element waar de data aan wordt gekoppeld. Als ik de group zo removen, dan blijft de rects nog over. Dit is dus de way to go.