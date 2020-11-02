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
Shoutout to [Victor](https://github.com/BVictorB) voor dit stukje code en uitvinding. 
https://npropendata.rdw.nl/parkingdata/v2/




Async await > kan geen 6 calls. Syntax Sugar bovenop promises.
Promise.all() kan beter omgeaan met error handling, geeft allemaal in 1x error ipv async await dat doet. Daarbij weet je nooit welke promise een error heeft. 
## Bij alles over het 'proces' hebben 
- Wat vond ik goed/slecht gaan?
- Wat heb ik veranderd?