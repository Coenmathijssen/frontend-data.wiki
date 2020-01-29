# Feedback
Tijdens mijn beoordeling met Laurens kwamen de volgende punten naar boven, resulterend in mijn herkansing.
- Mijn enter(), update(), exit() pattern is niet goed uitgevoerd. Ik append de hele tijd opnieuw elementen in een groep, waardoor het een enorm aantal wordt. Niks van de bestaande elementen wordt geüpdatet. 
- Wat ook een verrijking zou zijn, is als je verschillende categorieën kan kiezen. En dat de data hiermee wordt veranderd. Op dit moment is het nog maar één categorie die er hard-coded in staat.
- Een gevolg van het hebben van één categorie is dat ook de data van de eeuwen hard-coded in het Rad van Fortuin staan. Het zou tof zijn als deze data per categorie dynamisch wordt ingeladen.
- Het ziet er allemaal vrij onaf en gehaast uit. De stijling is niet on-point en nog vrij kaal. Het zijn een beetje losse elementen op een hoop. Dit moet meer een geheel worden.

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
<summary>Mijn nieuwe exit()</summary>

```javascript
// EXIT
  points
    .exit()
    .remove()
```

</details>

## Detailinformatie tonen
Het tonen van detailinformatie heb ik nu losgetrokken van D3. Dit omdat het eigenlijk helemaal niet nodig is om binnen D3 te tonen. Je kan de juiste data van het aangeklikte element gewoon doorgeven. Daarnaast kan ik het dan netjes aan de linkerkant tonen, terwijl de kaart ernaast staat. Zo is er ruimte om ook uitleg te tonen met betrekking tot het aangeklikte object. Dit is veel fijner voor de gebruiker, omdat hij er nu écht wat aan heeft en niet alleen een plaatje en titel kan bekijken. Nu kan hij ook echt wijzer worden van wat hij nou eigenlijk ziet.
<details>
<summary>infoAppear functie</summary>

```javascript
function infoAppear (data) {
  let information = select('.information')

  information.selectAll('h2, img, p')
    .remove()

  information
    .append('img')
    .attr('src', data.image)
    .attr('class', 'img')

  information
    .append('h2')
    .attr('class', 'title')
    .text(data.title)

  information
    .append('p')
    .attr('class', 'description')
    .text(data.description)
}
```

</details>
Ik heb nu één div aangemaakt in de html, namelijk `.information`. Hier zet ik de data in van het object wat wordt aangeklikt. Ik haal dus eerst alle aangemaakte elementen weg. Dan voeg ik een plaatje, titel (h2) en een stuk informatie (p) toe aan de div met de juiste data. Zo kan de gebruiker hier meer over te weten komen.

## Verschillende categorieën kiezen
Ik wou voor mijn herkansing fixen dat je een categorie kan aanklikken en dat hiermee een andere query wordt ingeladen. Dit was vrij simpel om te doen. Ik heb een aantal categorieën in de html neergezet en deze een class `categoryItems` gegeven. Vervolgens heb ik een array aangemaakt met de bijbehorende `termmaster` codes op dezelfde volgorde als de elementen in de html. Vervolgens loop ik hier doorheen en run ik een functie waarbij de juiste termmaster wordt doorgegeven als parameter. Deze functie past de query aan door er de juiste termmaster in te zetten en runt vervolgens mijn plotLocations functie (opnieuw)
<details>
<summary>changeCategory functie</summary>

```javascript
const categoryItems = document.getElementsByClassName('category')
const categoryArray = ['13201', '5929', '14842', '14607', '14395']

for (let i = 0; i < categoryItems.length; i++) {
  categoryItems[i].addEventListener('click', function () { changeCategory(categoryArray[i]); changeClass(i) })
}

function changeCategory (termmaster) {
  let query = `PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT * WHERE {
     # alle subcategorieen van sieraden
     <https://hdl.handle.net/20.500.11840/termmaster${termmaster}> skos:narrower* ?type .
     ?type skos:prefLabel ?typeName .
     # geef alle sieraden in Oceanie, met plaatje en lat/long van de plaats
     ?cho dct:spatial ?place ;
         edm:object ?type ;
         edm:isShownBy ?imageLink .
     ?place skos:exactMatch/wgs84:lat ?lat .
     ?place skos:exactMatch/wgs84:long ?long .

     ?place skos:exactMatch/gn:parentCountry ?land .
     ?place skos:prefLabel ?placeName .
     ?land gn:name ?landLabel .

     ?cho dc:title ?title .
     ?cho dc:description ?desc .
     ?cho dct:created ?date .
}
GROUP BY ?type
LIMIT 250`

  plotLocations(query)
}
```

</details>

## Wheel of Fortune aanmaken met de juiste data
Nu heb ik wel de data juist geplot in de kaart met de bijbehorende categorie, maar de wheel of fortune moet zich ook gaan aanpassen. Hiervoor moet ik eerst de data nog even juist sorteren. Ik had het al gesorteerd op eeuw. Alleen deze eeuwen stonden nog niet in de juiste volgorde. Nu is dat noodzakelijk, omdat ik anders de wheel of fortune niet goed kan maken. Hiervoor moest ik de transformedData sorteren met een simpele sort functie.
<details>
<summary>transformData functie</summary>

```javascript
export function transformData (data) {
  let transformedData =  d3.nest()
    .key(function (d) { return d.century })
    .entries(data)
  transformedData.forEach(century => {
    century.amount = century.values.length
  })

  transformedData = transformedData.sort((a, b) => (a.key > b.key) ? 1 : -1)
  return transformedData
}
```

</details>

Vervolgens moet ik deze data doorgeven. Daarom heb ik de wheel of fortune js in een functie gezet. Hier geef ik de net getransformeerde data van de juiste categorie aan mee. Deze zet ik eerst even in de juiste structuur, door het in een object te plaatsen en deze in een array te pushen. Vervolgens heb ik een array met de juiste data van een categorie! Deze kan ik weer doorgeven om mijn wheel of fortune te maken. Eerst verwijder ik de al bestaande wheel of fortune met de onjuiste data. Het spinning wheel maken heb ik al [eerder beschreven](https://github.com/Coenmathijssen/frontend-data/wiki/D3-Wheel-Of-Fortune)

<details>
<summary>transformData functie</summary>

```javascript
function createSpinningWheel (data) {
  // Get the transformed data in the right format
  let categories = []
  data.forEach(century => {
    let arrayItem = {
      'year': century.key.toString().slice(0, -2) + 'e eeuw',
      'value': 1,
      run: function () { render(svgSecond, century.values, div) }
    }
    categories.push(arrayItem)
  })

  // Reset spinning wheel
  d3.select('.spinning-wheel').remove()
  d3.select('#question h1').text('')

...Spinning wheel maken
```
</details>

## BONUS: Zoomen op de map
Ook heb ik nu gefixt dat je kan inzoomen op de kaart. Dit heb ik gedaan door de D3 ingebouwde zoom en event functies te gebruiken. Ik heb een container over de map heen gegooid. Wanneer daar op gezoomd wordt, vergroot de map.
<details>
<summary>Zoom functie</summary>

```javascript
const zoomContainer = d3.select('.zoom-container')

zoomContainer.call(zoom().on('zoom', () => {
  svgSecond.attr('transform', event.transform)
}))
```

</details>


## Het meer als een geheel maken
Wat ik eerder had, zag er niet heel aantrekkelijk uit. Het voelde bij elkaar geraapt en gehaast. Iets wat ik niet kan ontkennen. Ik heb voor mijn herkansing even wat meer mijn best gedaan met css. Het heeft nu meer een identiteit en voelt als een geheel. Ik heb ervoor gekozen om er een donkere stijling aan te geven. Daarnaast heb ik met wat simpele javascript en css een informatie scherm gemaakt. Deze kan getoond worden door op het vraagteken te klikken. Hier staat uitleg over de data en wat je moet doen. Ik denk dat dit al vrij duidelijk is op zichzelf. Maar een beetje extra informatie kan nooit kwaad.