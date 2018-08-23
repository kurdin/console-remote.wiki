Welcome to the console-remote wiki!

`const` - immutable variable assignment

`let` - block scope variable assignment 

### hoisted

`Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution.`

```js
function hoist() {
  a = 20;
  var b = 100;
}

hoist();

console.log(a); 
/* 
Accessible as a global variable outside hoist() function
Output: 20
*/

console.log(b); 
/*
Since it was declared, it is confined to the hoist() function scope.
We can't print it out outside the confines of the hoist() function.
Output: ReferenceError: b is not defined
*/

```

```js
const hoisted = function(x) {
  if (x === 3) {
    y = 4;
  } else {
    y = 5;
  }
  var y;
  return y;
}

const hoisted = function(x = 3) {
	return x === 3 ? 4 : 5;
}

console.log(hoisted());

console.log({x: 3, y: 5});
````

### Strict mode

`Strict mode` makes several changes to normal JavaScript semantics:

* Eliminates some JavaScript silent errors by changing them to throw errors.
* Fixes mistakes that make it difficult for JavaScript engines to perform optimizations: strict mode code can sometimes be made to run faster than identical code that's not strict mode.
* Prohibits some syntax likely to be defined in future versions of ECMAScript.

### IIFE Immediately-Invoked Function Expression 
```js
(function() {
  var name = 'wes';
})();
```
