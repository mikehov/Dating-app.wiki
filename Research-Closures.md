## Closures Research
_Mike Hovenier | Tech-4_

#### What are Closures
Closure gives you access to an outer functions scope fom an inner function. A closure is a combination of functions bundeld together to its surrounding state. Closures get made all the time when you make a function in Javascript. 
See it as a chest with boxes, in those boxes there are folders and all these folders have information. Function is being enclosed in another function. Closures isn't something, it's a type of thinking and giving your code a clearer structure for in the long run. 

An example:
```
const myName = "Mike"

function printName() {
  console.log(myName);
}

printName();
```
This code will just print "Mike". But what if you add `myName = "Theodor"` at the bottom above the `printName()`. This code will not print "Theodor", cause it will error because its a `const` and not a `let` (you cant change the value of `const`). But let's say we also change the `const` to a `let`, it will now print "Theodor" and not "Mike". It listens to the most recent value `myName` is given. 

Another example:
```
function music() {
    function piano() {
         // code
    }
}

piano();
```
Is piano not accessible because it's inside another function. But if you want to run `music();`, this will work and will run all the code. Closures can be really handy if you want code to be accessible in certaint situations but maybe not always. 

## How can I use Closures for my project?
The hold structure and make things only accessiable if I need to.
My feature has a few functions:
* Array with Id's: 
  - Loops through all Id's of the database.
  - Filters your own Id out

* Like and Dislike: 
  - When you hit the like or superlike button, it adds that ID of that person to your profile into the like array.
  - When you hit the dislike button, it adds that ID of that person to your profile into the dislike array.

* Notification: 
  - You liked someone, someone likes you, its a match, after the click on a button it will send you to the notification page of that person. 

#### Source

Closures. (2020, May 16). Retrieved May 28, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

The Coding Train. (2015, December 4). 9.6: JavaScript Closure - p5.js Tutorial [Video file]. YouTube. Retrieved from https://www.youtube.com/watch?v=-jysK0nlz7A

Web Dev Simplified. (2019, December 3). Learn Closures In 7 Minutes [Video file]. YouTube. Retrieved from https://www.youtube.com/watch?v=3a0I8ICR1Vg