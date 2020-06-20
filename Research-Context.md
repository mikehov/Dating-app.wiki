## Progressive Context Research
_Mike Hovenier | Tech-4_

## What is This?
.this is the object that is executing the current function. If the function is a part of an object, you call this a method. this is almost the same as window, if you try to do `console.log(this === window);` it will state true. If you call a function for example, it will have the default on the thing where it sits on, example: 

```
let obj = {
  nameFunction: function() {
    console.log(this ==== window);
  }
};

obj.nameFunction();
```

now the nameFunction is a object, so this will now equal obj. what this is, depends on the context, this can be anything almost. Depending on how you call it and you are running it, it can change. 


If a function is a regular function, then its a global object (window of your browser).

## Sources
Programming with Mosh. (2018, May 15). JavaScript this Keyword [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=gvicrj31JOM



