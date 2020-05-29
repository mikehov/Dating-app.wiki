## Closures Research
_Mike Hovenier | Tech-4_

#### What is Closures
Closure gives you access to an outer functions scope fom an inner function. A closure is a combination of functions bundeld togheter to its surrounding state. Closures are getting made all the time you make a function in Javascript. See it as little folders, bubbles, containers, whatever you want to call them. Function is being enclosed in another function. 

An example:
```
const myName = "Mike"

function printName() {
  console.log(myName);
}

printName();
```
This code will just print "Mike". But what if we add `myName = "Theodor"` at the bottom above the `printName()`. This code will not print "Theodor", cause it will error because its a const and not a let. But let's see we also change the `const` to a `let`, it will now print "Theodor" and not "Mike". It listens to the most recent value `myName` is given. 

Another example:
```
function music() {
    function piano() {
         
    }
}

piano();
```
Is piano not accessible because it's inside another function. But if you want to run `music();`, this will work and will run all the code. Closures can be really handy if you want code to be accessible in certaint situations but maybe not always. 

## How can I use Closures for my project?
The hold structure and make things only accessiable if I need to.

#### Source

Closures. (2020, May 16). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

The Coding Train. (2015, December 4). 9.6: JavaScript Closure - p5.js Tutorial [Video file]. YouTube. Retrieved from https://www.youtube.com/watch?v=-jysK0nlz7A

Web Dev Simplified. (2019, December 3). Learn Closures In 7 Minutes [Video file]. YouTube. Retrieved from https://www.youtube.com/watch?v=3a0I8ICR1Vg