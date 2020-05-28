## Higher Order Functions Research
_Mike Hovenier | Tech-4_

## Higher Order Functions
Higher order functions are functions that operate on other functions by either taking them as arguments or returning them. The fact that JavaScript supports first-class functions makes it possible to create higher order functions. Functions are values. Higher order functions are good for multiple reasons. 

* Composition: taking one function and put it in another function.

Simple function:
```
function triple(x) {
  return x * 3
}
```

```
var triple = function(x) {
  return x * 3
}
```

Let's say you want a filter and filter out all the dogs.
```
var animals = [
  { name: 'Fluf', species: 'rabbit' },
  { name: 'Puffle', species: 'cat' },
  { name: 'Henry', species: 'dog' },
  { name: 'Theodor', species: 'goat' },
  { name: 'Kiko', species: 'dog' }
]

var dogs = animals.filter(function(animal) {
  return animal.species === 'dog'
})
```

or

```
var dog = function(animal) {
  return animal.species === 'dog'
}
var dogs = animals.filter(dog);
var otherAnimals = animals.reject(dog);
```
Filter is all the dogs, reject is all the none dogs.


That code will do the same as this code but this code is more:
```
var animals = [
  { name: 'Fluf', species: 'rabbit' },
  { name: 'Puffle', species: 'cat' },
  { name: 'Henry', species: 'dog' },
  { name: 'Theodor', species: 'goat' },
  { name: 'Kiko', species: 'dog' }
]

var dogs = []
for (var i = 0; i < animals.length; i++) {
  if (animals[i].species === 'dog')
  dogs.push(animals[i])
}
```

## Map, Filter and Reduce
* Mapping: Mapping is taking a part of the array and making it in to a new array. So for examples you want all the species of the animals you have. So you can return those. 

Mapping example:
```
const animals = [
  {
    name: 'Hansie',
    species: 'dog',
    cost: 45
  },
  {
    name: 'Joopie',
    species: 'dog',
    cost: 22
  },
  {
    name: 'Beppy',
    species: 'fish',
    cost: 10
  },
  {
    name: 'Sem',
    species: 'fish',
    cost: 10
  },
  {
    name: 'Lolita',
    species: 'dog',
    cost: 60
  }, 
  {
    name: 'Fluffybeans',
    species: 'pig',
    cost: 20
  },
  {
    name: 'BearFluf',
    species: 'pig',
    cost: 15
  },
  {
    name: 'Manke Neel',
    species: 'dog',
    cost: 1
  }
];

const speciesAnimals = animals.map(function (animal) {
    return animal.species;
});
console.log(speciesAnimals);
```

* Filtering: It takes a array and filters out the unwanted elements of the array.

```
const dogsOnly = animals.filter(function (animal) {
    return animal.species === 'dog';
});

console.log(dogsOnly);
```

* Reduceing: Map creates a new array by transforming every element in an array, individually. filter creates a new array by removing elements that don't belong. reduce, on the other hand, takes all of the elements in an array, and reduces them into a single value.

```
function reduceAnimals(input) {
  let species = [];
  input.map((i) => species.push(i.species));
  return species;
}

let filterDogs = animals.filter(function (animal) {
  return animal.species === 'dog';
})

console.log(reduceAnimals(animals));
console.log(filterDogs);
```

## Sources

Array.prototype.reduce(). (2020, May 20). Retrieved May 27, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce

A Guide To The Reduce Method In Javascript​. (2019b, October 3). Retrieved May 27, 2020, from https://www.freecodecamp.org/news/reduce-f47a7da511a9/

All Things JavaScript, LLC. (n.d.). Higher Order Functions: A JavaScript Strong Point. Retrieved May 25, 2020, from https://www.youtube.com/watch?v=O9lMynNdka4&t=337s

Fun Fun Function. (n.d.). Higher-order functions - Part 1 of Functional Programming in JavaScript. Retrieved May 25, 2020, from https://www.youtube.com/watch?v=BMUiFMZr7vk

Sengstacke, P. (2016, August 9). How to Use Map, Filter, & Reduce in JavaScript. Retrieved May 26, 2020, from https://code.tutsplus.com/tutorials/how-to-use-map-filter-reduce-in-javascript--cms-26209

A Guide To The Reduce Method In Javascript​. (2019, October 3). Retrieved May 26, 2020, from https://www.freecodecamp.org/news/reduce-f47a7da511a9/
