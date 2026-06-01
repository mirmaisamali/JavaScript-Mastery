# JavaScript Quick Reference Cheatsheet

## Variables
```js
const x = 1;   // immutable binding
let y = 2;     // mutable
```

## Data Types
```js
"string"  42  true  null  undefined  { }  [ ]  Symbol()  42n
```

## Functions
```js
function fn(a, b = 0) { return a + b; }
const fn = (a, b) => a + b;
const fn = (...args) => args.reduce((a, b) => a + b, 0);
```

## Array Methods
```js
arr.map(fn)       // transform each → new array
arr.filter(fn)    // keep matching → new array
arr.reduce(fn, 0) // accumulate → single value
arr.find(fn)      // first match or undefined
arr.some(fn)      // true if any match
arr.every(fn)     // true if all match
arr.flat(depth)   // flatten nested arrays
arr.includes(val) // boolean check
arr.sort((a,b) => a - b) // ascending sort
```

## Object Methods
```js
Object.keys(obj)     // array of keys
Object.values(obj)   // array of values
Object.entries(obj)  // array of [key, value] pairs
Object.assign(t, s)  // merge s into t
Object.freeze(obj)   // make immutable
{ ...obj, key: val } // spread/merge
```

## Destructuring
```js
const { a, b = 10 } = obj;
const [x, , z] = arr;
const { name: alias } = obj;
```

## Promises & Async
```js
const p = new Promise((resolve, reject) => { ... });
p.then(val => ...).catch(err => ...).finally(() => ...);
Promise.all([p1, p2])       // all or fail
Promise.allSettled([p1, p2]) // all, even failures
Promise.race([p1, p2])       // first to settle
Promise.any([p1, p2])        // first to succeed

async function fn() {
  try { const data = await fetch(url); }
  catch (err) { console.error(err); }
}
```

## Classes
```js
class Animal {
  #private = 0;
  constructor(name) { this.name = name; }
  speak() { return `${this.name}!`; }
  get val() { return this.#private; }
  static create(n) { return new Animal(n); }
}
class Dog extends Animal {
  constructor(name) { super(name); }
}
```

## Useful Patterns
```js
// Nullish coalescing
const val = input ?? "default";

// Optional chaining
const city = user?.address?.city;

// Short-circuit
const name = user && user.name;
doSomething && doSomething();

// Ternary
const label = isAdmin ? "Admin" : "User";

// Spread clone
const copy = [...arr];
const obj2 = { ...obj1 };

// Debounce
function debounce(fn, ms) {
  let t;
  return (...args) => { clearTimeout(t); t = setTimeout(() => fn(...args), ms); };
}
```

## Error Handling
```js
try {
  // risky code
} catch (err) {
  console.error(err.message);
} finally {
  // always runs
}

throw new Error("Custom error");
throw new TypeError("Wrong type");
```

## typeof Quick Reference
```
"string"    "number"   "boolean"
"undefined" "object"   "function"
"symbol"    "bigint"
typeof null === "object"  ← bug!
```
