# Feedback
Tijdens mijn beoordeling met Laurens kwamen de volgende punten naar boven, resulterend in mijn herkansing.
- Mijn enter(), update(), exit() pattern is niet goed uitgevoerd. Ik append de hele tijd opnieuw elementen in een groep, waardoor het een enorm aantal wordt. Niks van de bestaande elementen wordt geüpdatet. 
- Het ziet er allemaal vrij onaf en gehaast uit. De stijling is niet on-point en nog vrij kaal. Het zijn een beetje losse elementen op een hoop. Dit moet meer een geheel worden.
- Wat ook een verrijking zou zijn, is als je verschillende categorieën kan kiezen. En dat de data hiermee wordt veranderd. Op dit moment is het nog maar één categorie die er hard-coded in staat.
- Een gevolg van het hebben van één categorie is dat ook de data van de eeuwen hard-coded in het Rad van Fortuin staan. Het zou tof zijn als deze data per categorie dynamisch wordt ingeladen.

# Wat ik eerst had en wat ik nu heb
## Enter(), update(), exit() volledig omgegooid.
### Oud
#### Enter()
Eerst maakte ik voor alle items in de data die ik mee gaf een g aan. Vervolgens plotte ik deze groepen op de kaart. Geen idee waarom, maar ik dacht dat dit de enter() was. Het klopt dat ik bij de enter() evenveel elementen moet aanmaken als de hoeveelheid data. Maar uiteindelijk plotte ik helemaal niet deze groep, maar de rectangles die ik bij update heb benoemd.
<details>
<summary>Mijn eerdere enter() code</summary>

```javascript
// ENTER
 let rects = selection
  .selectAll('.data-point')
  .data(newData)
  console.log('data: ', newData)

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

</details>

#### Update()
Hier ging ik rectangles appenden in de groep. Deze werden wel juist geplot. Maar doordat ik het patroon niet snapte, wordt hierbij dus telkens opnieuw een rectangle, een titel en een foto toegevoegd aan de group. Er wordt dus niks veranderd, alleen maar toegevoegd. Van de buitenkant zag je dit probleem niet, maar dit is natuurlijk niet hoe het update() patroon werkt. Uiteindelijk stonden er tientallen elementen in elke group en werd er niks geüpdatet.
<details>
<summary>Mijn eerdere update() code</summary>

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

</details>

#### Exit()
Hier werd dus daadwerkelijk wat verwijderd, omdat er telkens rectangles werden geappend. 
<details>
<summary>Mijn eerdere ext() code</summary>

```javascript
 // EXIT
rects
    .exit()
    .remove()
```
</details>

### Nieuw
Ik heb mijn hele enter(), update() en exit() patroon omgegooid. Wat ik eerst deed, was alle informatie van een object in een group te zetten. Deze informatie (los van de rectangle) zweefde dus allemaal ergens onzichtbaar in mijn visualisatie. Wanneer je dan op een rectangle zou klikken om informatie over het object te bekijken, gebruikte ik `d3.event.currentTarget`. Ik heb dat eerder zo gedaan [bij mijn map](https://github.com/Coenmathijssen/frontend-data/wiki/D3-Map). Tijdens het aanpassen van het patroon bedacht ik mij dat dit super omslachtig is. Je hebt namelijk helemaal niet al die data nodig in je visualisatie. Als je alleen rectangles plot met de juiste data, kun je dit gewoon doorgeven aan een functie. Zo wordt alleen de data van het aangeklikte element getoond en hoef je niet alles te laten bestaan binnen de visualisatie. Ik zal dit zo verder toelichten.

#### Enter()
Nu heb ik het veel logischer gedaan. Bij de enter() maak je nieuwe elementen aan, mochten er te weinig zijn in verhouding tot de doorgegeven data. Dus als er al 100 elementen zijn aangemaakt en je geeft daarna data mee van 103 elementen, dan worden er dus 3 bijgemaakt. Eerst had ik dit niet helemaal door. Wat ik nu dus doe, is de data doorgeven en vervolgens met bij de enter() zoveel rectangles toevoegen als nodig. 
<details>
<summary>Mijn nieuwe update()</summary>

```javascript
 let points = selection
    .selectAll('.data-point')
    .data(newData)

  // Enter
  points.enter()
    .append('rect')
    .attr('class', 'data-point')
    .attr('width', '10')
    .attr('height', '10')
    .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
    .on('click', d => { infoAppear(d) })
```

</details>
Deze plot ik meteen op de juiste locatie, matchend aan de data. Vervolgens moet ik aan de rectangles een aantal functies toevoegen. De tooltip moet bijvoorbeeld verschijnen en de bijbehorende titel tonen bij `mouseover` en weer weghalen bij `mouseout`. Hierbij geef ik dus de aangemaakte div voor de tooltip en de bijbehorende data mee, zodat de titel kan worden getoond. Ook geef ik een functie mee voor als er op een rectangle wordt geklikt. Deze zorgt er dus voor dat alle detailinformatie van het object wordt getoond. Deze functie leg ik straks uit bij 'detailinformatie tonen'.

#### Update()
Het updaten werkt nu naar behoren. Nu maak ik geen nieuwe elementen meer aan door te appenden. Dat doe je namelijk eerst met de enter(), mocht er teveel data zijn en niet genoeg elementen. Met het updaten pak ik alle bestaande (inclusief wellicht net door enter bijgemaakte) elementen en geef ik hier weer de x en y plot aan mee. Zodat de objecten op de juiste locatie terecht komen. Daarnaast moet ik de functies weer opnieuw meegeven, omdat de data is veranderd. Deze moet dus geüpdatet worden in de functies. 
<details>
<summary>Mijn nieuwe update()</summary>

```javascript
// Update
  points
    .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
    .on('click', d => { infoAppear(d) })
```

</details>

#### Exit() 
Ook dit werkt nu naar behoren. Het is namelijk ook heel waarschijnlijk dat er minder data wordt meegegeven dan het aantal elementen die al zijn aangemaakt. In dat geval doet enter niks. Een gedeelte van de elementen worden geüpdatet met de juiste data. Maar er zijn dan ook nog elementen die je overhoud. Deze moeten dus verwijderd worden. Dit doe je met exit. De `points` haal ik dus weg met dit patroon.
<details>
<summary>Mijn nieuwe update()</summary>

```javascript
// EXIT
  points
    .exit()
    .remove()
```

</details>

