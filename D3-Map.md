# Proces
- Ik dacht dat ik het updaten van de data wanneer er aan het spinning wheel is gedraaid vrij snel had gefixt. Eerst had ik in de data van de spinning wheel functies gezet, die af worden gevuurd wanneer dat jaartal wordt gedraaid. Dat heb ik zo in de data geschreven:
```javascript
let categories = [
  { 'year': '11e eeuw', 'value': 1, run: function () { render(svgSecond, transformedData[3].values, div) } }, // padding
  { 'year': '12e eeuw', 'value': 1, run: function () { render(svgSecond, transformedData[1].values, div) } },
  { 'year': '18e eeuw', 'value': 1, run: function () { render(svgSecond, transformedData[2].values, div) } },
  { 'year': '19e eeuw', 'value': 1, run: function () { render(svgSecond, transformedData[0].values, div) } }
]
```

Vervolgens wordt de functie opgeroepen als de draai is geweest op deze manier:
```javascript
// Run function the update function
      categories[picked].run()
```

En zo had ik de render() functie geschreven. Ik dacht dat ik er zo was, alleen dit bleek totaal fout te gaan toen ik de data inspecteerde. De data-points gingen opeens naar een andere plek als erop werd geklikt en de data werd niet goed gebruikt in de functie, terwijl ik deze wel goed had doorgegeven. Na lang proberen en na hulp van de **legende Lennart** kwam ik erachter dat ik heleemaal niet newRects moet aanmaken maar gewoon de hele tijd moet doorgaan op één variabele. Deze moet namelijk de hele tijd veranderen. Hierdoor werd niet de juiste data verwijderd en kwam er alleen maar data bij. Hierdoor klopte ook het plotten op de map niet meer en ging mijn hele functie fout. Na deze functie een halve dag te hebben herschreven ging het wel goed. De uiteindelijke functie is te vinden bij het kopje 'stap voor stap'.
```javascript
// Render the data points
function render (selection, newData, div) {
  // ENTER
  let rects = selection
    .selectAll('.data-point')
    .data(newData)
    console.log('data: ', newData)

  rects
    .attr('x', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[0]
    })
    .attr('y', function (d) {
      return projection([d.geoLocation.long, d.geoLocation.lat])[1]
    })
    .on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })

  let newRects = rects
    .enter()
    .append('g')
    .attr('class', 'group')

  console.log('g: ', newRects)

  // UPDATE
  // Append rectangles to group and run tooltip functions
  newRects.append('rect')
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
  newRects.append('foreignObject')
    .attr('class', 'title')
    .classed('title-active', false)
    .html(function (d) {
      return d.title
    })

  // Append image to group
  newRects.append('image')
    .attr('xlink:href', function (d) { return d.image })
    .attr('class', 'img')
    .classed('img-active', false)

  // Run function to transform the data point on click
  newRects.on('click', (selection, data) => { tranformDataPoint(selection, data) })
  rects.on('click', (selection, data) => { tranformDataPoint(selection, data) })

  // Run function to append a close button to the svg
  createCloseButton()

  // EXIT
  rects
    .exit()
    .remove()
}
```
- Ook heb ik er voor gekozen om in plaats van het vierkant per data-point groter te maken, naar het midden te verplaatsen en data erin te laten verschijnen het maar één keer aan te maken. Dit bleek uiteindelijk namelijk net te veel moeite en het resultaat was er niet veel beter op. Eerst had ik namelijk dit:
```javascript
g.append('rect')
    .attr('class', 'data-point')
    .attr('rx', '8')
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

g.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

```javascript
selection
    .select('rect')
    .classed('square-active', true)
    .transition()
    .duration(500)
    .attr('x', '400')
    .attr('y', '280')
```
Dit bleek niet lekker te werken, de geoLocatie van andere data-punten werden namelijk ook aangetast. Daarom heb ik een functie geschreven die maar één vierkant maakt die verschijnt en animeert on click. Deze is onderaan te vinden.

# Stap voor stap
## Enter, update en exit functie 
Eerst render ik de map. Dit doe ik met de code van Laurens en hier heb ik zelf dus niks aan gedaan.
```javascript
function setupMap () {
  svgSecond
    .append('path')
    .attr('class', 'rectangle')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap () {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
    const countries = feature(data, data.objects.countries)
    svgSecond
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator)
  })
}
```

Vervolgens begint mijn eigen werk. Ik run de function plotLocations() om de data op te halen met de fetch. Deze maakt gebruik van een SPARQL query die ik bovenaan mijn code heb geschreven. Vervolgens clean ik deze data met een functie die ik als module heb geschreven. De opgeschoonde data geef ik vervolgens mee aan de render functie, waarmee alle data-points worden gerendered volgens de enter, update, exit methode. Bekijk [enter, update, exit](#) voor meer informatie hierover. 
```javascript
function plotLocations () {
  fetch(endpoint + '?query=' + encodeURIComponent(query) + '&format=json')
    .then(res => res.json())
    .then(json => {
      let fetchedData = json.results.bindings

      fetchedData.forEach(item => {
        item.imageLink.value = item.imageLink.value.replace('http', 'https')
      })
      return fetchedData
    })
    .then(fetchedData => {
      let newData = cleanDataYear(fetchedData)
      transformedData = transformData(newData)

      console.log('transformed data: ', transformedData)

      // Define the div for the tooltip
      let div = d3.select('body').append('div')
        .attr('class', 'tooltip')
        .style('opacity', 0)

      // Run the render() function to render the data points
      render(svgSecond, newData, div)
    })
}
```

Als parameters geef ik de selectie (=svg), de data (=opgeschoonde data) en de div (= voor tooltip) mee. Deze vuurt meteen de functie af waarmee ik de container creëer die verschijnt bij het aanklikken van een data-point. Alle functies binnen deze functie zal ik na de toelichting op de render() uitwerken.
```javascript 
function render (selection, newData, div) {
   // Run function to append the item container to the svg
  createItemContainer()
```

Vervolgens begin ik met het selecteren van de dan nog niet bestaande data-points. Voor elk object van de data wordt een .data-point class aangemaakt. Dit is de basis van waar alles in komt.
```javscript
  // ENTER
  let rects = selection
    .selectAll('.data-point')
    .data(newData)
    console.log('data: ', newData)
```

Dan begin ik met een enter(), omdat nu alle te verwachten elemtenten worden aangemaakt. Ik begin met een groep te appenden, hier komen alle elementen in. Deze groep plot ik op de kaart door de geolocatie per object door te geven aan de groep. Ook run ik de [tooltip]() functie bij een mouseover en mouseout op de elementen. Dit doe ik hier al, omdat dit niet geüpdatet hoeft te worden. 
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
```

Vervolgens begin ik met de code die de hele tijd geüpdatet gaat worden als de functie wordt gerunned met nieuwe data. Hierbij maak ik pak ik alle net aangemaakte groups en hier koppel ik opnieuw de data aan. Deze data gaat dus telkens veranderen naar aanleiding van de draai aan de wheel of fortune. Hier append ik de rectangle aan wat het data-punt is op de map. Hier geef ik dan dus ook de geolocatie aan mee zodat deze geplot kan worden. Vervolgens zet ik hier weer de tooltip functie op bij de mouseover en mouseout. Dit omdat de data binnen de tooltip ook moet veranderen wanneer de data wordt geüpdatet. Ook geef ik een transition waarbij de data-points veranderen van een width en height van 0, naar een width en height van 10. Hier geef ik een vertraging op met de delay(). Deze heeft een arrow functie waarbij de delay telkens 10 toeneemt per index. Zo krijgt de gebruiker goed mee waar en hoeveel data-points er verschijnen.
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
```

Daarna append ik een titel op de groep met een foreignObject. Dit dus (zoals hierboven uitgelegd) omdat je op een foreignObject een html functie kan gooien. Met de html functie weet de titel wanneer deze buiten de rectangle valt en dus moet afbreken. Ook heeft deze een title-active false, omdat deze nog niet moet verschijnen wanneer een data-point nog niet is aangeklikt.
```javascript
  // Append title to group
  groups.append('foreignObject')
    .attr('class', 'title')
    .classed('title-active', false)
    .html(function (d) {
      return d.title
    })
```

Als laatste append ik aan de groep een image. Hierbij geef ik de link mee met de `.attr('xlink:href'`. Deze geeft weer voor elk object de image property terug, zodat de image wordt ingeladen. Ook hier weer geef ik een class image-active mee, omdat deze nog niet moet verschijnen wanneer een data-point nog niet is aangeklikt.
```javascript
  // Append image to group
  groups.append('image')
    .attr('xlink:href', function (d) { return d.image })
    .attr('class', 'img')
    .classed('img-active', false)
```

Daarna run ik een functie waarbij de data van het specifiek aangeklikte element en de bijbehorende gekoppelde data wordt meegegeven. Deze functie leg ik net als de andere functies binnen deze functie hierna uit. Het was wel belangrijk om een anonymous functie te gebruiken om de functie vervolgens daarin af te vuren. Dit komt omdat anders de data niet goed wordt doorgegeven. Hier was ik behoorlijk lang mee bezig voordat ik hier achter kwam.
```javascript 
    // Run function to transform the data point on click
  groups.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Als laatste run ik de exit() en remove() functies op het basis-element (waar alle geappende elementen in zitten) aan. Dit omdat ik regelmatig heb dat ik na een spin aan het wheel of fortune minder data mee geef. Hierdoor zijn er elementen over die weer verwijderd moeten worden met de remove() functie.
```javascript
  // EXIT
  rects
    .exit()
    .remove()
```

Ook run ik nog een createCloseButton() functie, waarmee er een button wordt aangemaakt die de geselecteerde groep weer terugbrengt naar zijn default staat. Deze zal ik hieronder toelichten.
```javascript
  // Run function to append a close button to the svg
  createCloseButton()
}
```
## Functies aangeroepen in mijn enter, update, exit
Hierbij heb ik een functie gemaakt die één container creëert waar de data in komt als een element wordt aangeklikt. Dit append ik dus op de direct op de svg. Deze heeft nu nog een container-active: false, omdat deze pas moet verschijnen wanneer transformData() wordt gerunned: dan wordt namelijk een specifiek data-punt geselecteerd en moet informatie hierover verschijnen. De height ga ik animeren, dus deze zet ik op 0. De rx is voor een border-radius van de x op de rectangle.
```javacript
function createItemContainer () {
  svgSecond
    .append('rect')
    .attr('class', 'item-container')
    .classed('container-active', false)
    .attr('x', '400')
    .attr('y', '270')
    .attr('rx', '8')
    .attr('height', '0')
}
```

Vervolgens heb ik een functie die de close button maakt. Ook dit is er net als bovenstaande fucntie maar één keer aangemaakt op de svg, omdat ik er maar één nodig heb. Deze functie is verder niet heel spannend. Het maakt een cirkel aan en plaatst deze op de goede plek in de map.  Ook maakt append het een text element (namelijk een X'je) en plaatst deze ook op de juiste plek in de visualisatie. Wanneer op één van de twee geklikt wordt, wordt de functie resetDataPoint(selection) gerunned. Deze zorgt ervoor dat alle data-punten weer klein worden gemaakt. De titel, image en het vlak worden hierdoor dus weer onzichtbaar. Ik leg deze functie hieronder uit.
```javascript
// Function to append a close button to the svg
function createCloseButton () {
  svgSecond
    .append('circle')
      .attr('class', 'close')
      .classed('close-active', false)
      .attr('r', '12')
      .attr('cx', '595')
      .attr('cy', '305')
      .on('click', (selection) => { resetDataPoint(selection) })

  svgSecond
    .append('text')
      .text('x')
      .attr('class', 'close-text')
      .classed('close-active', false)
      .attr('x', '589')
      .attr('y', '311')
      .on('click', (selection) => { resetDataPoint(selection) })
}
```
## Data transformeren on click.
Wanneer op een data-point wordt geklikt, wordt onderstaande functie afgevuurd. Deze functie maakt gebruik van de d3.event.currentTarget. Dit zorgt ervoor dat alleen het element (de group) waar op wordt geklikt wordt getarget. Dit is een verschil met gewoon target. Dit omdat als bijvoorbeeld de situatie ontstaat dat je op een element wil klikken waar een onzichtbare div overheen ligt, de div wordt gepakt met de target. Met currentTarget zorg je er dus voor dat ook echt alleen het element wordt gepakt waar op wordt geklikt. Dit zorgde namelijk voor een hoop frustatie. 

```javascript
// Transform the selected data point to make square larger and make text and image appear
function tranformDataPoint (selection, data) {
  // https://stackoverflow.com/questions/38297185/get-reference-to-target-of-event-in-d3-in-high-level-listener
  console.log('clicked item ', d3.event.currentTarget)
  console.log('clicked item ', selection)

  // // Resetting all transformations before starting a new one
  // console.log('joe ', data)
  resetDataPoint(data)

  let current = d3.select(d3.event.currentTarget)
```

Vervolgens target ik de titel, maak ik de class active waardoor deze verschijnt en verander ik de x en y zodat deze op de juiste plek binnen de rectangle terecht komt. Voor image idem dito. Het verschil met image is dat ik bereken of de titel meer dan 20 karakters heeft. Wanneer dit namelijk zo is, dan breekt deze af en moet ik de y lager op de map zetten. Dat doet die functie dus.
```javascript
  // Tranform title
  current
    .select('foreignObject')
    .classed('title-active', true)
    .attr('x', '410')
    .attr('y', '290')

  // Transform image
  current
    .select('image')
    .classed('img-active', true)
    .attr('x', '410')
    // Checking if the title will take up 2 lines or 1 line and placing image accordingly
    .attr('y', function (d) {
      if (d.title.length > 20) {
        return 340
      } else {
        return 320
      }
    })
```

Vervolgens verander ik de class van de container waar de informatie in komt te staan zodat deze verschijnt. Ook verander ik de height en geef ik een transition hierop, zodat deze mooi omhoog schuift als animatie. Als laatste run ik hierin een transformCloseButton() functie waarmee ik ook de close button laat verschijnen. Deze is wederom hieronder uitgelegd.
```javascript
  d3.select('.item-container')
    .classed('container-active', true)
    .transition()
    .duration(500)
    .attr('height', '220px')

  // Function to transform the close button
  transformCloseButton()
}
```

Met deze functie zet ik de x en y van de cirkel en het x'je op de juiste plek. Eerst zet ik de y iets lager. Om hem vervolgens met een transition omhoog te laten schuiven. Dit geeft een mooi effect. Ook verander ik de classes naar true om hem te laten verschijnen. 
```javascript
function transformCloseButton () {
  // Change class and y and x for the circle element
  d3.select('.close')
    .classed('close-active', false)
    .attr('r', '12')
    .attr('cx', '595')
    .attr('cy', '305')
    .classed('close-active', true)
    .transition()
      .duration(300)
      .attr('cx', '595')
      .attr('cy', '280')
      .delay(500)

  // Change class and y and x for the text element
  d3.select('.close-text')
    .classed('close-active', false)
    .attr('x', '589')
    .attr('y', '311')
    .classed('close-active', true)
    .transition()
      .duration(300)
      .attr('x', '589')
      .attr('y', '286')
      .delay(500)
}
```

## Data resetten on click
Deze functie wordt op twee instanties uitgevoerd. De eerste: wanneer een data-point wordt aangeklikt. Eerst moet alles worden gereset (dus het data-point wat al open stond) om daarna het nieuwe data-point te transformeren. De tweede: als de close button wordt ingedrukt.

De functie doet eigenlijk de hele tijd hetzelfde. Het selecteerd alle, titels, images, data-points, de close-button en de container en zet de classes weer op false zodat ze verdwijnen. De container geef ik nog een animatie naar height 0. Zodat dit er strak uitziet.
```javascript
function resetDataPoint (data) {
   d3.select('.item-container')
    .classed('container-active', false)
    .transition()
    .duration(500)
    .attr('height', '0px')

  // Reset all text elements
  svgSecond.selectAll('foreignObject')
    .classed('title-active', false)

  // Reset all image elements
  svgSecond.selectAll('image')
    .classed('img-active', false)

    // Reset all image elements
  svgSecond.selectAll('.data-point')
    .classed('rect-active', false)

  // Reset close button
  svgSecond.selectAll('circle')
    .classed('close-active', false)
  svgSecond.selectAll('.close-text')
    .classed('close-active', false)
}
```