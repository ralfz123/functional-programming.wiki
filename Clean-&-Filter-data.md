Ik vind het vrij moeilijk om al gelijk aan de slag te gaan met het importeren van de Survey data van DV-2, omdat het een hele tijd geleden is dat ik heb gewerkt met JSON bestanden. Na veel onderzoek op internet gedaan te hebben en nagevraagd te hebben bij mijn medestudenten, ben ik er gelukkig wel uitgekomen. 

Mijn beginstappen voor het opschonen van de data zijn eerst heel erg precies kijken wat voor data ik voor ogen heb. Daarna wil ik een keuze maken welke data ik ga gebruiken. Dan zal ik hier een plan voor schrijven en uitwerken.

<!--Tip: https://github.com/ManoukK/functional-programming/wiki/Data-opschonen-->

Het is me helaas alleen gelukt om 1 kolom op te schonen van de surveydata, omdat er andere aspecten van het project ook even goed aandacht nodig hadden en wegens privé redenen.

## Map
Ik ben na het college van Laurens op 21/10/2020 zelf aan de slag gegaan met het opschonen van de data. Er zijn 2 manieren om een nieuw array te maken. Manier 1 is de 'handmatige map'. Dat is eigenlijk veel code die elke stapje duidelijk langsgaat. Dit is vrij toegankelijk voor een beginner, omdat je dan zo stapsgewijs de code schrijft.

```javascript

let kolomNaam = "grootteSlaapkamer" // create a column name that is equal to the question in the survey
let lijstAntwoorden = getAnswersForQuestion(myData, kolomNaam)  // Hoisted invoked function with 2 parameters - myData refers to survey data

function getAnswersForQuestion(answers, question) { 
   let answersForQuestion=[]
   for (answer of answers){ // loop for each of the values of the column name
        answersForQuestion.push(answer[question])
        }
   return answersForQuestion //aray from answers for a specific question
}
```


Naarmate je meer code-bekwaam bent, kan je de manier 2 toepassen. Dit is de `map` methode. Deze code is een stuk eenvoudiger te schrijven en functioneert eigenlijk hetzelfde als manier 1. 

```javascript
let kolomNaam = "grootteSlaapkamer" // create a column name that is equal to the question in the survey
let lijstAntwoorden = getAnswersForQuestion(myData, kolomNaam)  // Hoisted invoked function with 2 parameters - myData refers to survey data

function getAnswersForQuestion(answers, question) { 
    return answers.map(answer => answer[question]) // it takes the first parameter and transfers all answers from that one question (2nd parameters) in one new Array
}
```

Ik zat heel lang te twijfelen welke manier ik nou moest kiezen, maar ik ben toch voor de laatste (`map`) gegaan, omdat ik dat makkelijker schrijven vond omdat het veel minder code is. Overigens is het voor mij als developer als lezer duidelijker te lezen.


Om `map` te gebruiken _zonder_ functie, dan kan je een variabele aanmaken en daarin `map` gebruiken. Dit heeft precies dezelfde uitkomst als wanneer je map in een functie gebruikt. Vervolgens `console.log` je deze variabele en komt de data in de console in je browser terecht:

```javascript
let kolomNaam = "grootteSlaapkamer" // create a column name that is equal to the question in the survey

const uniqueAnswers = myData.map(answer => answer[kolomNaam])

console.log("Unique answers are:", uniqueAnswers)
```
## Proces
Ik snap nu veel beter hoe map werkt en hoe je het kunt toepassen en in welke context.
___

### Filter een lijst met correct ingevoerde namen (zonder viezigheid)
Ik ben nu bezig met het filteren van alle namen op correcte invoer. Daarmee wil ik zeggen dat alle namen die zijn ingevoerd correct zijn en alle andere antwoorden incorrect. Incorrecte antwoorden luiden als: ```" "```, ``` "-" ```, ``` "/" ```, ```"nvt"``` etc. Op het moment dat iemand niks heeft ingevuld, dan kan dat zijn omdat hij het antwoord niet weet of om een andere reden. In ieder geval, dit soort antwoorden wil ik uit de namenlijst halen, omdat dit geen valide waardes zijn.
Aan de hand van de [video](https://youtu.be/HB1ZC7czKRs?t=949) van Wes Bos (SO naar Wes Bos) over Javascript Array methods, heb ik de methodes ```map``` en ```filter``` gebruikt. Op deze manier maak ik een nieuw array aan met `map` en vervolgens ga ik met `filter` de juiste data eruit 'pikken'.

```javascript
// Filter 'naamAnderGeslacht' in 1 new filtered Array (without incorrect answers)
let anderGeslachtNaam = 'naamAnderGeslacht';
let allNames = myData.map((name) => name[anderGeslachtNaam]); // Makes new Array, of all names
console.log('Alle namen zijn', allNames); // List of ALL names

// This function gives a filtered list of names 
let filteredNames = allNames.filter(function (name) {
	return name != '-' && name != '/' && name != '' && name != 'geen' && name != 'nvt' && name.indexOf(' ') < 1; // https://stackoverflow.com/q/17616624 - Checks if there are 1 or more whitespaces
});
console.log('Gefilterde namen zijn', filteredNames); // List of FILTERED names
```

En dan zie ik ook antwoorden die meer dan 1 woord bevatten. Dit zijn de antwoorden die luiden als `"Weet ik niet"`, `"Geen idee"` etc. Dit zijn dus incorrecte antwoorden, want de vraag is welke naam zou je hebben als je van het andere geslacht zou zijn. Dan wordt er een antwoord verwacht die bestaat uit 1 woord (de naam). Op het moment dat er meerdere woorden gebruikt zijn, zal dit dus geen correct antwoord zijn en daarom wil ik deze antwoorden eruit hebben.

Ik ben bezig geweest met de `filter()` methode, maar ik kwam er niet echt lekker uit. Toen heb ik [Chelsea](https://github.com/chelseadoeleman) gevraagd om mij te helpen en zij kwam met het idee om Regex te gebruiken. Ik was hier totaal niet bekend mee en heb hier onderzoek naar gedaan, maar het is me niet gelukt om Regex toe te passen, omdat ik een snellere en makkelijkere code vond:

```javascript
name.indexOf(' ') < 1
```
Dit stukje code zoekt naar witruimtes in strings en kijkt of er minder dan 1 witruimtes (oftwewel: geen) zijn gebruikt. Op deze manier worden alle incorrecte antwoorden eruit gefilterd en komt er een mooie gefilterde lijst uitzetten.

____

### Transform data
Na een gesprek op 23/10/2020 te hebben gehad met Laurens, ben ik erachter gekomen dat het handiger is om **niet** de incorrecte antwoorden eruit te filteren, maar juist te transformeren naar `null`. De betekenis hiervan is dat dit element moedwillig is weggelaten. De reden dat ik het dus transform en laat staan is omdat ik dan de data-rows behoud. Dat is alleen maar fijn, anders filter ik gelijk de hele data-row weg en dat is zonde. Ik heb het opgelost met de [ternary operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) en dat bevalt mij erg goed, omdat het lekker overzichtelijk en fijn werken is.

```javascript
let filteredNames = allNames.map(function (name) {
	    return name == '-' ? null :
		   name == '/' ? null :
		   name == '' ? null :
		   name == 'geen' ? null :
		   name == 'nvt' ? null :
		   name.indexOf(' ') > 0 ? null :
		   name;
});
```