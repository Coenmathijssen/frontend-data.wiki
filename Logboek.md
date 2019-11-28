## Maandag - 18-11
Vandaag weer een nieuwe dag, een nieuwe opdracht. We kregen te horen dat we twee opties hadden: of je ging verder met je bestaande concept, of je ging met iets nieuws beginnen. De enige vereisten voor deze opdracht zijn: het creëeren van een zinvolle visualisatie (dus de gebruiker is op enige manier getrokken, geïnspireerd of geïnformeerd geraakt door de visualisatie met betrekking tot het museum). Na een kleine brainstorm sessie kwam ik erachter dat ik toch graag door wil met mijn huidige visualisatie. Ik ben ontevreden met hoever ik nu ben gekomen en ben gemotiveerd om dit uit te werken tot een rond concept. Zo heb ik het concept als volgt uitgewerkt:

Bij het rad van fortuin is een schijf aanwezig met eeuwen (tussen bijv. jaartal 1900 en 1999). Daarnaast zijn er een aantal knoppen aanwezig waarmee een categorie gekozen kan worden. Met een spin gaat de schijf draaien en stopt deze op een willekeurige waarde. Vervolgens worden hier de bijpassende objecten voor opgehaald en geplaatst op de wereldkaart via GEO coördinaten. Om te voorkomen dat er alleen maar objecten op dezelfde plek wordt weergegeven, worden er maar 3 tot 5 items weeergegeven per continent. Ook is er een toggle aanwezig. Deze toggled om óf alle objecten te laten zien, óf alle objecten die al ooit tentoon zijn gesteld. Zo kan de gebruiker kiezen of hij objecten wil zien waar het museum trots op is of om te bekijken wat de enorme collectie allemaal te bieden heeft. De objecten kunnen vervolgens aangeklikt worden, om uitvergroot te worden tot een gerond vierkant met hierin informatie zoals de titel, een foto, het jaartal, de categorie en een mogelijke beschrijving van het object.

Verder hebben we nog een kleine uitleg gekregen over het animeren van data. Wat nuttig is voor het vervolg van deze opdracht. 

## Dinsdag 19-11
### Inspiratie 
Om nog tot extra inspiratie te komen, heb ik besloten om een rondje door het museum te maken. Het zou toch gek zijn om zo veel bezig te zijn met de collectie van het museum, zonder deze überhaupt in het echt meegemaakt te hebben. Ik moet zeggen dat het een erg mooi museum is. Ik heb mij zeker geamuseerd. Ik heb inspiratie gekregen om een aantal leuke categorieën te kiezen die ik kan gebruiken als thema's voor mijn visualisatie. 

### Tooltip
Ook heb ik vandaag genomen om een tooltip te maken. Opzich was dit niet heel moeilijk om te doen. Ik roep de volgende functies aan bij een mouseover en mouseout om de tooltip te laten verschijnen en te laten verdwijnen. Hiermee geef ik ook de data mee, zodat deze in de tooltip kan verschijnen:

```javascript
.on('mouseover', result => { tooltipIn(result, div) })
    .on('mouseout', result => { tooltipOut(div) })
```

Vervolgens schrijf ik twee functies om de tooltip te laten verschijnen. Deze berekent de locatie van de muis en telt / trekt hier een aantal pixels van op / af om het midden van de muis te vinden. Zo blijft de tooltip altijd op de juiste plek. Zie [tooltip](#) voor meer informatie hierover.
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

## Woensdag - 20-11
### Functionaliteit opsplitsen in verschillende stukken en data juist doorgeven.
Ik heb alle functionaliteiten nu in één functie staan, maar dit is natuurlijk absoluut niet netjes. Zo heb ik alle functies apart gezet en deze aangeroepen in mijn main functie waarin ik de svg's creëer en elementen append met de .enter() en .apend() functies. Vervolgens was het wel zaak om deze data goed door te geven. Hier kwam ik een tijd niet uit, maar toen kwam ik erachter dat je de data ook nog moet doorgeven met een anonymous arrow function om het vervolgens weer door te geven in de functie die je oproept. Robbert heeft mij hierbij op weg kunnen helpen. Dit gaat als volgt:
```javascript
g.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Wanneer je het schrijft zoals ik eerder had, ziet het er als volgt uit. Hiermee wordt de selection en data niet juist doorgegeven naar de functie:
```javscript
g.on('click', tranformDataPoint(selection, data))
```
- Alle functies apart zetten, code overzichtelijk maken, moeite met data doorgeven via this. Maar robbert geholpen

### Alleen het element targetten met de functie waar op geklikt wordt. 
Dut was ook niet geheel makkelijk om te doen. Ik had moeite met het targetten van het element waarop geklikt wordt in een functie die ergens anders wordt uitgevoerd. Hierbij was de anonymous functie dus ook van belang. Na lang Googlen en een vraagsessie bij Robbert kwam ik erachter dat hier een selector voor is binnen d3. Namelijk met de volgende selector:
```javscript
d3.select(d3.event.currentTarget)
```
Hierbij kwam ik er ook achter dat je niet gewoon `d3.select(d3.event.target)` moet gebruiken. Dit omdat als bijvoorbeeld de situatie ontstaat dat je op een element wil klikken waar een onzichtbare div overheen ligt, de div wordt gepakt met de target. Met currentTarget zorg je er dus voor dat ook echt alleen het element wordt gepakt waar op wordt geklikt. Dit zorgde namelijk voor een hoop frustatie.

Vervolgens kan ik vrij eenvoudig deze properties gaan aanpassen nu het juiste element is getarget met:
```javscript
  selection
    .select('circle')
    .classed('circle-active', true)
    .transition()
    .duration(500)
    .attr('r', '100')
```

Zie hier meer over in [D3](#)

## Donderdag - 21-11
## Visualisatie verder uitbouwen
Tot nu toe had ik alleen maar een cirkel die ik kon animeren. Hier kan je niet zoveel aan veranderen behalve de radius, background en de border. Voor mijn visualisatie heb ik een cirkel nodig die verandert in een gerond vierkant, om hier vervolgens nieuwe data in te laten verschijnen. Dus toen begon ik met een vierkant te appenden en hier css properties aan toe te voegen met een class. Zo ontstonden er kleine cirkels die eigenlijk een vierkant waren. Dit komt door de 'rx' die je kan toevoegen (radius van de x-as):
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
```

Zie hier meer over in [D3 map](#)

Vervolgens kan je dus op de click de data veranderen met:
```javascript
 g.on('click', (selection, data) => { tranformDataPoint(selection, data) })
```

Nu kan ik deze vierkanten groter maken, de radius minder maken en een transition toevoegen. Ik doe alle stijling met een css-class, behalve de x en y as. Naar mijn mening kan je deze toch beter en soepeler animeren binnen de d3 syntax. Zo komt het als volgt eruit te zien:
```javascript
selection
    .select('rect')
    .classed('square-active', true)
    .transition()
    .duration(500)
    .attr('x', '400')
    .attr('y', '280')
```

Zie hier meer over in [D3 map](#)

### Wiki bijwerken
Verder was het ook meer dan nodig om mijn wiki weer even bij te werken. Ik merk dat ik zo druk bezig met de code dat ik telkens mijn wiki vergeet bij te werken. Deze heb ik dus weer even (enigszins) geüpdatet. 

## Weekend (ik was helaas vanaf vrijdag ziek) - 22-11
Helaas was ik vrijdag ziek geworden door een voedselvergiftiging, met het restje energie wat ik had ben ik vol goede moed doorgegaan met mijn visualisatie. 

### Titel laten verschijnen in vierkant bij on click
- Nu was het taak om het appenden van rectangle en titel op een group. Dit kan ik vrij simpel doen met de g (mijn selectie van het gehele vierkant met alles erin) .append('text'). Deze tekst moet goed in het vierkant komen. Toen ik de 'text' gebruikte kwam ik erachter dat deze niet netjes afbreekt wanneer het buiten het vierkant treedt. Dit heb ik opgelost door een mooie functie te schrijven die zorgt dat er een break verschijnt in de titel wanneer het meer dan 20 karakters bevat. Daarnaast heb ik met css ervoor gezorgd dat de text pas verschijnt wanneer de animatie van het vierkant klaar is. 
```javascript
  // Append title to group
  g.append('text')
    .attr('class', 'title')
    .classed('title-active', false)
    .html(function (d) {
      let str = d.title
      // https://stackoverflow.com/questions/16313903/how-can-i-break-text-in-2-lines-in-d3-js
      if (str.length > 20) {
       let txt1 = str.slice(0, 20)
        txt1 += "<br/>"
        let txt2 = str.slice(20, str.length)
        str = txt1+txt2
        console.log(str)
      }
      return str
    })
```

Toen kwam ik er helaas (of gelukkig) achter dat wanneer je het foreignObject gebruikt in combinatie met de .html, d3 de tekst wel juist afbreekt wanneer het buiten het vierkant komt. Dus toen werd mijn code:
```javascript
// Append title to group
  g.append('foreignObject')
    .attr('class', 'title')
    .classed('title-active', true)
    .html(function (d) {
      return d.title
    })
```

### Een foto laten verschijnen in het vierkant.
Hiervoor moest ik eerst natuurlijk weer de foto omzetten naar https met de volgende functie:
```javascript
fetchedData.forEach(item => {
  item.imageLink.value = item.imageLink.value.replace('http', 'https')
})
```

Vervolgens heb ik een foto geappend aan de g (het vierkant met alle data). Deze hou ik nog onzichtbaar met een css class. De link wordt doorgegeven met de 'xlink:href'. Deze loopt door de data heen en returned het adres met de https. 
```javascript
g.append('image')
    .attr('xlink:href', function (d) { return d.image })
    .attr('class', 'img')
    .classed('img-active', false)
```

Vervolgens bereken ik bij het laten verschijnen van de image de plaatsing door uit te rekenen of de titel één of twee lines gaat innemen binnen het vierkant. Bij twee lines plaats ik hem een aantal pixels lager. Dt heb ik met de volgende functie gefixt:
```javascript
selection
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

Zie hier meer over in [D3 map](#)

## TODO's voor volgende week: 
- Close button toevoegen
- Jaartallen afronden
- Categorie en jaartal toevoegen in tekst
- Functie schrijven waarbij query wordt aangepast met een mathRandom (op categorie en jaartal)
- Wheel of Fortune bouwen
- WIKIIII

## Dilemma 
- Erachter gekomen dat je geen after kan toevoegen in een d3 gegenereerd element.
- close button is toegevoegd, maar om hem de hele tijd opnieuw te laten animeren moet ik hem voor elk element appenden. Probleem is dat ik op deze hele groep (het element) al een event listener heb gegeven. Deze overschrijft dus de event listener op de close button, want deze zit in de groep. 

## Maandag - 23-11
### Wheel of Fortune 
Vanochtend ben ik flink gezegend met een perfect voorbeeld van wat mijn wheel of fortune in mijn visualisatie moet gaan doen. Bl.ocks heeft een goede visualisatie hiervan gemaakt:
[wheel of fortune](http://bl.ocks.org/jrue/a2aaf36b3c096925ccbf)

Het nadeel is is dat het in d3 v3 is geschreven. Deze is dus verre van werkend binnen mijn eigen code. Maarrr, een goede oefening dus! Ik ben de code gaan doorspitten en heb van alles bekeken hoe dit is veranderd van v3 naar v4. Dit was een behoorlijk klusje, maar uiteindelijk is dit redelijk goed gelukt. Alleen het aanmaken van de slices geeft nog een hele vage error. Op donderdag heb ik dit probleem ook weten te tackelen. Voor de uitgebreide omschrijving, check [D3 wheel of fortune](#)

### Close button opnieuw laten animeren en goed laten werken 
Uiteindelijk heb ik ervoor gekozen om de close button maar één keer te appenden aan de svg, zodat de aanmaak van elementen zo compact mogelijk blijft. Ik doe dit met een aparte functie (wel zo netjes):
```javscript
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

Ik maak een cirkel en een tekst element aan (het x'je). Deze geef ik de goede positie met een iets lagere Y as, zodat deze nog mooi omhoog animeert bij het aanklikken van een nieuw data punt. Wanneer deze wordt aangeklikt, wordt er een functie afgevuurd waarbij alle data weer wordt gereset. 

Rectangles laten animeren zodat je het verschil ziet bij een nieuwe query. Deze worden dus met de reset functie weer teruggebracht naar hun originele plek. Doel hiervan is om aan de gebruiker goed te laten zien waar deze vierkanten vandaan komen en naartoe gaan. 

## Dinsdag - 24-11
### Wiki
Ook vandaag ben ik weer flink bezig geweest met het bijwerken van mijn wiki. Ik heb mijn logboek beter uitgewerkt voor deze week en ik ben iets dieper ingegaan op de materie op andere pagina's.

### Wheel Of Fortune van VizHub naar files
Nu was het zaak om de code die ik heb geschreven van de fortune wheel ook te laten werken met mijn andere visualisatie. Nadat ik de code erin had verwerkt, werkte mijn close button van mijn visualisatie opeens niet meer. Na lang zoeken kwam ik erachter dat dit lag aan het feit dat ik enter() had gebruikt om de close button te appenden:
```javscript
function createCloseButton () {
  svgSecond
    .append('circle')
      .enter()
      .attr('class', 'close')
      .classed('close-active', false)
      .attr('r', '12')
      .attr('cx', '595')
      .attr('cy', '305')
      .on('click', (selection) => { resetDataPoint(selection) })
```
Met enter werkt dit niet, omdat ik deze al heb gebruikt in de functie waar ik deze functie aanroep. Daarnaast moest ik de naamgeving van de svg's onderscheiden om het soepel te laten werken. Ook waren css selectors dubbel waardoor het even stuk was. Uiteindelijk heb ik dit allemaal werkend gekregen in één javascript bestand.

## Woensdag 25-11
Om het spinning wheel goed te laten werken, moet ik al mijn jaartallen afronden naar eeuwen. Zo komen er brede tijdvakken waardoor ik uitgebreidere data kan laten zien. Toen ik hiermee begon, kwam ik er opeens achter dat meer dan 50% van mijn data opeens als NaN terugkwam. Dit was een tegenvaller, want hierdoor moest ik weer mijn hele data cleaning javascript doorlopen om te kijken wat er mis ging. Na een tijd zoeken kwam ik erachter dat er een heel deel van mijn code binnen mijn cleanCharacter functie was verdwenen. Deze heb ik dus opnieuw geschreven:
```javascript
  itemDateValue.replace("VOOR", "")
               .replace("NA", "")
               .replace("OF", "")
               .replace("EERDER", "")
               .replace("INOF", "")
               .replace("INVOOR", "")
               .replace("VOORIN", "")
               .replace("INOPVOOR", "")
               .replace("OFIN", "")
               .replace("EIND", "")
               .replace("BEGIN", "")
               .replace("MOGELIJK", "")
               .replace("ORGINEEL", "")
               .replace("OFEERDER", "")
               .replace("CA.", "")
               .replace("CA", "")
               .replace("EEUW", "")
               .replace("HELFT", " ")
               .replace("LAATSTE", "")
               .replace("KWART", "")
```

Nu kon ik eindelijk mijn jaartallen omzetten naar afgeronde eeuwen. Hiervoor moet ik eerst een property aanmaken met century: null, om deze vervolgens te vullen:
```javscript
return {
 id: item.cho.value,
 ...
 century: null
}
```

Daarna heb ik een functie gemaakt om de jaartallen af te ronden. Daarvoor moest ik eerst zorgen dat de jaartallen nooit een NaN zou teruggeven, dan zou deze functie namelijk op z'n bek gaan. Dus heb ik eerst in mijn functie alles eruit gefilterd wat NaN is met:
```javascript
const finalArray = array.filter(item => {
    if (item.year.toString().length === 4 && item.year <= 2019 && item.year >= 0) {
            return item
        }
  })
```
Als het jaar dus tussen 0 en 2019 is, dan houd ik het. De rest filter ik eruit.

Vervolgens zet ik het jaartal eerst even tijdelijk om naar een string. Zo kan ik de string splitten op het tweede character (de eeuw). Dan hou ik alleen het eerste gedeelte en plak ik er twee nullen achter. Dit nieuwe getal koppel ik vervolgens aan de property 'century' van het object.
```javacript
function convertToCentury (newData) {
  newData.forEach(item => {
    let string = item.year.toString()
    item.century = splitValue(string, 2)
    console.log(item.century)
    string = parseInt(string)
    return string
  })
  return newData
}

splitValue (value, index) {
  return value.substring(0, index) + '00'
}
```

### Aanmaken en stijlen van slices
Het enige waar ik nog niet uit was gekomen bij het omzetten van het spinning wheel is het juist aanmaken van de slices. Het was een enorm vage error, maar ik ben er nu achter dat D3 op dit moment niet goed kan vinden wat de beginradius en eindradius is. Dat komt omdat het aanmaken van een inner en outer radius met v4 nu anders gaat. Ik heb dat dus opgelost door het om te schrijven naar dit:
```javascript
let arc = d3.arc()
  .innerRadius(0)
  .outerRadius(r)

waarbij r:
 r = Math.min(w, h) / 2
```

Vervolgens was het zaak om de kleuren van de slices af te wisselen. Dit kan ik doen door te berekenen of de index van de slice even of oneven is. Bij even geef ik de ene kleur terug, bij oneven de andere. Ik heb het zo geschreven dat deze code volledig functioneel is:
```javascript
// Check if number is even or uneven
function evenOrOddColor (index, color1, color2) {
  if (index % 2 === 0) {
    return color1
  } else {
    return color2
  }
}
```

## Donderdag 26-1 
### De data updaten wanneer er aan het spinning wheel is gedraaid
Ik dacht dat ik dit vrij snel had gefixt. Eerst had ik in de data van de spinning wheel functies gezet, die af worden gevuurd wanneer dat jaartal wordt gedraaid. Dat heb ik zo in de data geschreven:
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

En zo had ik de render() functie geschreven. Ik dacht dat ik er zo was, alleen dit bleek totaal fout te gaan toen ik de data inspecteerde. De data-points gingen opeens naar een andere plek als erop werd geklikt en de data werd niet goed gebruikt in de functie, terwijl ik deze wel goed had doorgegeven. Na lang proberen en na hulp van de **legende Lennart** kwam ik erachter dat ik heleemaal niet newRects moet aanmaken maar gewoon de hele tijd moet doorgaan op één variabele. Deze moet namelijk de hele tijd veranderen. Hierdoor werd niet de juiste data verwijderd en kwam er alleen maar data bij. Hierdoor klopte ook het plotten op de map niet meer en ging mijn hele functie fout. Na deze functie een halve dag te hebben herschreven ging het wel goed. De uiteindelijke functie is te vinden op [D3 map](https://github.com/Coenmathijssen/repo-data/wiki/D3-Map).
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

### Wiki schrijven
Ook heb ik vandaag enorm veel tijd gespendeerd om mijn wiki af te maken. Dit liep as always weer flink achter. Ik heb nu alle verschillende elementen uitgewerkt. 