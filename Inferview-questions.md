Welcome to the console-remote wiki!

hoisted in js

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