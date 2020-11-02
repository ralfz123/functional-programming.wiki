De Functional Patterns die ik heb gebruikt zijn `.map()` en `.filter()`.  

Deze patterns zijn erg handig om data mee op te schonen en te filteren. Ze kunnen in verschillende contexten worden gebruikt en als je pattern op een bepaalde, universele manier schrijft, voldoet hij aan een goede reusability.

👉 [Hier](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data) heb ik `.map()` en `.filter()` gebruikt.

👉 [Hier](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data#transform-data) heb ik het transformeren van data gebruikt.

## Collecting data

### receive data (fetch)
Allereerst om data van de API te 'fetchen', wil ik een promise gebruiken, omdat je met de `fetch()` methode ook een promise terugkrijgt. Ik handel dit dan af met een `.then` en `.catch`. Dit is een vorm van synchronous programming.

```javascript
fetch(chargingPointsData)
    .then(res => res.json()) // Translates to JSON format
    .then(data => console.log("Data is:", data)) // Logging the retrieved data
    .catch(error => console.log('ERROR')) // Catches and shows an error when it's occurring
```

Maar om asynchronous programming toe te passen, wat eigenlijk wel hoort bij de `fetch()` methode, zal ik gebruik moeten maken van async await. Hierbij start een functie terwijl een andere functie nog bezig is. Syntax Sugar bovenop promises.

### using data (.then)


### Datasets combineren dmv NPR
https://npropendata.rdw.nl/parkingdata/v2/   
Shoutout to [Victor](https://github.com/BVictorB) en [Laurens](https://github.com/razpudding) voor dit stukje code en uitvinding. 
De dataset is van een andere API endpoint (NPR)en hiermee kun je data ophalen die overeenkomt met de datasets van de RDW, maar die nog meer data toevoegt. Met het stukje code kun je de `staticDataUrl` van alle 7942 entries ophalen, waardoor je door middel van `.map()` of `.filter()` bepaalde stukken data (bv. capacity) op kunt halen.




#### Verschil `Async Await` vs `Promise.all()` bij fetching
`Async await` --> kan geen 6 calls. Syntax Sugar bovenop promises.  
`Promise.all()` kan beter omgaan met error handling, geeft allemaal in 1 keer de error ipv async await dat doet. Bij `async await` namelijk weet je nooit welke promise een error heeft gegeven. 


## Bij alles over het 'proces' hebben 
- Wat vond ik goed/slecht gaan?
- Wat heb ik veranderd?