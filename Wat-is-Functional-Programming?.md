**Functional Programmming** (ook wel FP) is het proces van het bouwen van software door pure functies samen te stellen. Hiermee kan je (web-)applicaties bouwen die erg functioneel kunnen zijn in allerlei contexten. Bovendien is FP een term en tegelijk omgeving waarin je als designer/developer denkt en codeert de termen van functies.

***


### Higher Order functions
Een Higher Order function is een functie dat een functie als een argument ontvangt of een functie terugstuurt als output (return functie). 

Er zijn 3 soorten Higher Order Functions:
- `.map()` method  
- `.filter(`) method  
- `.reduce()` method  

#### `.map()`
Deze methode maakt een nieuwe array aan door de callback-functie aan te roepen die als argument voor elk element in de invoerarray is opgegeven. Deze methode neemt elke geretourneerde waarde van de callback-functie en maakt een nieuwe array met die waarden.

###### Voorbeeld 
``` const arr1 = [1, 2, 3];
const arr2 = arr1.map(item => item * 2);
console.log(arr2);
```

#### `.filter()`
Deze methode maakt een nieuwe array aan met alle elementen die de test van de callback-functie doorstaan. De callback-functie die is doorgegeven aan deze methode accepteert 3 argumenten: `element`, `index` en `array`.

###### Voorbeeld
```const persons = [
  { name: 'Peter', age: 16 },
  { name: 'Mark', age: 18 },
  { name: 'John', age: 27 },
  { name: 'Jane', age: 14 },
  { name: 'Tony', age: 24},
];
const fullAge = persons.filter(person => person.age >= 18);
console.log(fullAge);
 ```

#### `.reduce()`
Deze methode voert de callback-functie uit op elk lid van de aanroepende array, wat resulteert in een enkele uitvoerwaarde. De reduceer methode accepteert twee parameters: (1) De reducer functie (callback), en (2) een optionele `initialValue`.

1) De reducer-functie (callback) accepteert vier parameters; `accumulator`, `currentValue`, `currentIndex`, `sourceArray`.

Als een `initialValue` is opgegeven, is de accumulator gelijk aan de `initialValue` en is de `currentValue` gelijk aan het eerste element in de array.

Als er geen `initialValue` is opgegeven, is de accumulator gelijk aan het eerste element in de array en is de `currentValue` gelijk aan het tweede element in de array.

###### Voorbeeld (som een reeks getallen op)
```const arr = [5, 7, 1, 8, 4];
const sum = arr.reduce(function(accumulator, currentValue) {
  return accumulator + currentValue;
});
// prints 25
console.log(sum); 
```


##### Bronnen:
- https://blog.bitsrc.io/understanding-higher-order-functions-in-javascript-75461803bad  
- https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99  