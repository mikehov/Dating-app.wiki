## Chapter 11 - Eloquent JavaScript
_Mike Hovenier | Tech-4_

#### Summary
A central part of the computer is called the processor, the part that carreis out the individual steps that make up our programs.

**Asynchronousmodel**
In a _synchronous_ programming model, things happen once at a time. If you call a function that takes a long-running action. It return only if the action is finished, this stops your program alittle bit. So the _asynchronousmodel_ will fix this so you can do multiple things at the time. 

You can with _synchronous_ model do things at the same time, but then you need two processors what is duelable for a computer. But also this has limitations.  

**Callback**
Callbacks are the values of the argument that you return. So for example:
```
function add (x, y) {
	return x + y;
}

function addFive (x, referencedFunction) {
	return referencedFunction (5, x);
}

addFive(10, add);
```

So the call back will be x and y. But a really cool thing you can do is that `10` will fill in the `x`, but `add` will fill in `referencedFunction` in the argument. The name doesn't need to be the same, but place should be equal cause its both the second argument in the parameter. This can be useful for better naming.

**Promise**
A promise is an asynchronous action that may complete at some point and produce a value. The easiest way to create promises is by Promise.resolve. 

```
let fifteen = Promise.resolve(15);
fifteen.then(value => console.log('Got ${value}' ));
// Got 15
```

**Async Function**


#### Source
Haverbeke, M. (n.d.-a). Asynchronous Programming :: Eloquent JavaScript. Retrieved June 13, 2020, from https://eloquentjavascript.net/11_async.html





