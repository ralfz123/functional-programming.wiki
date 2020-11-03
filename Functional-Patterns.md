De Functional Patterns die ik heb gebruikt zijn `.map()` en `.filter()`.  

Deze patterns zijn erg handig om data mee op te schonen en te filteren. Ze kunnen in verschillende contexten worden gebruikt en als je pattern op een bepaalde, universele manier schrijft, voldoet hij aan een goede reusability.

👉 _[Hier](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data)_ heb ik `.map()` en `.filter()` gebruikt.

👉 _[Hier](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data#transform-data)_ heb ik het transformeren van data gebruikt.

## Collecting data

### receive data (fetch)
Allereerst om data van de API te 'fetchen', wil ik een promise gebruiken, omdat je met de `fetch()` methode ook een promise terugkrijgt. Ik handel dit dan af met een `.then` en `.catch`. Dit is een vorm van synchronous programming.

###### Code

```javascript
const endpointOne = 'https://opendata.rdw.nl/resource/b3us-f26s.json'; // API endpoint - Charging Points (dataset 1)

fetch(endpointOne)
    .then(res => res.json()) // Translates to JSON format
    .then(data => console.log("Data is:", data)) // Logging the retrieved data
    .catch(error => console.log('ERROR')) // Catches and shows an error when it's occurring
```

Maar om asynchronous programming toe te passen, wat eigenlijk wel hoort bij de `fetch()` methode, zal ik gebruik moeten maken van `async await`. Hierbij start een functie terwijl een andere functie nog bezig is. Er komt zoals [Danny](https://github.com//dandevri) zou zeggen 'Syntax Sugar' bovenop de promises.

###### Code
```javascript
const endpointOne = 'https://opendata.rdw.nl/resource/b3us-f26s.json'; // API endpoint - Charging Points (dataset 1)
const selectedColumn = 'areaid';

// Fetching data - API
fetchingData(endpointOne)
  .then((dataRDW) => {
          console.log(dataRDW) 
  })

// Receiving data using fetch()
async function fetchingData(url) {
  try {
    const response = await fetch(url); // Waits till the data is fetched
    const data = await response.json(); // Waits till the data is formatted to JSON
    return data; // Returns the JSON data
  } catch {
    console.log(err); // Catches and shows an error when it's occurring
  }
}
```

Ik vind deze code wel veel gemakkelijker (lezen) en het is overzichtelijker, omdat de functie nu uit elkaar is gehaald en in meerdere functies is opgeschreven. Daarom heb ik de `fetchingData` function in async geschreven.



#### Filter data
De `.map()` methode maakt een nieuw array aan met een unieke key. De key wordt meegegeven als tweede parameter aan de functie. Hij returnt de waarden in de console.log.

###### Code
```javascript
// Fetching data - API
fetchingData(endpointOne)
  .then((dataRDW) => {
    const getAreaIdArray = newDataArray(dataRDW, selectedColumn);
    const getCapacityArray = newDataArray(dataRDW, 'capacity');
    console.log("AreaId is:", getAreaIdArray);
    console.log("Charging Capacity is:", getCapacityArray);
  })

// Receiving data using fetch()
async function fetchingData(url) {
  try {
    const response = await fetch(url); // Waits till the data is fetched
    const data = await response.json(); // Waits till the data is formatted to JSON
    return data; // Returns the JSON data
  } catch {
    console.log(err); // Catches and shows an error when it's occurring
  }
}

// Filter data - Make a new Array based on an unique key
function newDataArray(dataArray, key) { 
  return dataArray.map((item) => item[key]);
}
```

Ik heb nu een stukje code geschreven, samen met [Sam de Kanter](https://github.com/Vuurvos1) (shoutout to you!), waardoor alle items per object van een unieke key (variabele) naar nummer (`Number()`) worden getransformeerd. Hierbij wordt ook gekeken of de waarden niet gelijk aan of onder de 0 zijn, anders worden deze waarden 'undefined'. De reden hiervoor, is omdat het bij deze functie vooral gaat over de capaciteit van een parkeergebied. Die kan niet gelijk aan 0 zijn en al helemaal niet negatief. Daarom heb ik ervoor gekozen dat deze waarden getransformeerd worden naar `null`.

###### Code
```javascript
// Filter and transform data - Make a new Array based on an unique key and checks if value is correct
function newDataArray(dataArray, key) {
   return dataArray.map((item) => {
	item[key] = Number(item[key]); // Makes all items from unique key a NUMBER type.

	if (item[key] <= 0) { // When item is lower than or equal to 0, return null
		console.log('Negative or zero value');
		return null;
	} else {
		return item[key];
	}
});
}

```


### using data (.then)


### Datasets combineren dmv NPR
https://npropendata.rdw.nl/parkingdata/v2/   
Shoutout to [Victor](https://github.com/BVictorB) en [Laurens](https://github.com/razpudding) voor dit stukje code en uitvinding. 
De dataset is van een andere API endpoint (NPR)en hiermee kun je data ophalen die overeenkomt met de datasets van de RDW, maar die nog meer data toevoegt. Met het stukje code kun je de `staticDataUrl` van alle 7942 entries ophalen, waardoor je door middel van `.map()` of `.filter()` bepaalde stukken data (bv. capacity) op kunt halen.


###### Code
```javascript
console.log("geladen", d3)
//We need this proxy becuse our resource service hasn't allows cross origin requests explicitly
const proxyUrl = 'https://cors-anywhere.herokuapp.com/'
const overviewUrl = 'https://npropendata.rdw.nl/parkingdata/v2/'
const dataSource1 = 'https://npropendata.rdw.nl//parkingdata/v2/static/1208d277-9367-4c5b-8d90-611afaf92086'
const dataSource2 = 'https://npropendata.rdw.nl//parkingdata/v2/static/fc749565-1fe9-42f0-920a-3b4e718d62f9'

const parkingLocationsOverview = d3.json(proxyUrl + overviewUrl)
	.then(locationsOverview => {
    console.log("locationsoverview", locationsOverview)
    //Let's continue with just 10 items
    //Why do you think I won't use splice here?
		const allParkingLocations = locationsOverview.ParkingFacilities
    const selection = locationsOverview.ParkingFacilities.slice(0,10)
    console.log("firstTen", selection)
    const firstTenIDs = selection.map(parkingLocation => parkingLocation.identifier)
    console.log(allParkingLocations)
    const allAmsterdamLocations = allParkingLocations.filter(parkingLocation =>	{
      if (!parkingLocation.name) return false
      parkingLocation.name.includes('Amsterdam')
    })
    console.log(allAmsterdamLocations)
  })

//Let's get the first bit of data
const data1 = d3.json(proxyUrl + dataSource1)
	.then(data => {
    //If we don't return the data, the promise will resolve to undefined!
    return data
})

//Let's get the second bit of data
const data2 = d3.json(proxyUrl + dataSource2)
	.then(data => {
 		return data
})

//How can we combine this data?
//We first need to wait for both pieces
Promise.all([data1, data2])
  .then(results => { 
  	console.log(results)
  	//d3 ga visualiseren
})
```

#### Verschil `Async Await` vs `Promise.all()` bij fetching
`Async await` --> kan geen 6 calls. Syntax Sugar bovenop promises.  
`Promise.all()` kan beter omgaan met error handling, geeft allemaal in 1 keer de error ipv async await dat doet. Bij `async await` namelijk weet je nooit welke promise een error heeft gegeven. 


## Bij alles over het 'proces' hebben 
- Wat vond ik goed/slecht gaan?
- Wat heb ik veranderd?