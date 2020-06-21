## Progressive Context Research
_Mike Hovenier | Tech-4_

## What is This?
`this` is the object that is executing the current function. If the function is a part of an object, you call this a method. `this` can be everything, but it depends on it's context. By default, `this` will just be `window` An example:

```
let obj = {
  nameFunction: function() {
    console.log(this); // object
  }
};

obj.nameFunction();
```

Now `this` is a object, because it sits on nameFunction that is a object. So if you type `console.log(this === window)`, it will say false, cause it's the default anymore cause it changed. By how you run it, who runs it and how you call it, `this` will and can change. There are three different Javascript methods of changing context. 

* Call
* Apply
* Bind

### Call
With call you change the context of the call. So if you say `obj.nameFunction.call(window);` than `this` === now window again. But window is an argument but get's kind of ignored, so if you want to fill in the parameters window get's ignored.

### Apply
Apply is almost the exact same as call, but it can only take two arguments, so window will be one argument now and the other argument. If you want to use multiple arguments, you can put them in to an array. 

### Bind
Bind return a bound function, so what it does, it executes nameFunction but with the context off window.
```
let obj = {
  nameFunction: function() {
    console.log(this); // window
  }
};

let boundNameFunction = obj.nameFunction.bind(window);
boundNameFunction();
```
`this` will now be a window. 

## How can I use Scope for my project?
I don't really see that many use cases of using `this`, it can sometimes maybe be really useful but not for my project I suppose. 


## Sources
Programming with Mosh. (2018, May 15). JavaScript this Keyword [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=gvicrj31JOM

this. (n.d.). Retrieved June 21, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this


