Wat de vervolg stap is in mijn project, is het organiseren van data op jaartal. Zo kan ik makkelijk alleen data tonen die correspondeert met het jaartal dat gedraaid is met het Wheel of Fortune. Gelukkig leent D3 zich hier goed voor met data transformatie. Eerst schrijf ik alles van jaartal om naar eeuw.
Hiervoor moet ik eerst een property aanmaken met century: null, om deze vervolgens te vullen:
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
```javascript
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

Nu kan ik de data gaan nesten per eeuw. Ik heb met het voorbeeld van Laurens een functie geschreven. Deze returned eerst de eeuwen in een array. Elke eeuw krijgt een object, waarbij de eeuw de key is en als property wordt opgeslagen. Dan wordt door de data heen gelooped. Hierbij geef ik aan dat de eeuwen die overeen komen bij elkaar moeten worden opgeteld: namelijk de century.values.length. Deze wordt in een ook als property opgeslagen. Namelijk als amount. De werkelijke hoeveelheid is de key van de property amount. 
```javascript 
// TRANSFORMING THE DATA TO GROUP ON DATE
// Used the example code of Laurens
export function transformData (data) {
  let transformedData =  d3.nest()
    .key(function (d) { return d.century })
    .entries(data)
  transformedData.forEach(century => {
    century.amount = century.values.length
  })
  return transformedData
}
```