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
