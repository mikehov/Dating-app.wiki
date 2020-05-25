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

## Sources

All Things JavaScript, LLC. (n.d.). Higher Order Functions: A JavaScript Strong Point. Retrieved May 25, 2020, from https://www.youtube.com/watch?v=O9lMynNdka4&t=337s

Fun Fun Function. (n.d.). Higher-order functions - Part 1 of Functional Programming in JavaScript. Retrieved May 25, 2020, from https://www.youtube.com/watch?v=BMUiFMZr7vk
