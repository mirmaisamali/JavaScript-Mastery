# 💼 27 — JavaScript Interview Questions

200+ JavaScript interview questions with detailed answers. Organized by topic and difficulty.

---

## 📋 Table of Contents

- [Beginner Questions](#-beginner-questions)
- [Intermediate Questions](#-intermediate-questions)
- [Advanced Questions](#-advanced-questions)
- [Output-Based Questions](#-output-based-questions)
- [Coding Challenges](#-coding-challenges)

---

## 🟢 Beginner Questions

### 1. What is JavaScript?
JavaScript is a lightweight, interpreted, single-threaded programming language with first-class functions. It's primarily used for web development (client-side) but also runs server-side via Node.js.

---

### 2. What are the differences between `var`, `let`, and `const`?

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Hoisting | Yes (undefined) | Yes (TDZ) | Yes (TDZ) |
| Reassign | ✅ | ✅ | ❌ |
| Re-declare | ✅ | ❌ | ❌ |
| Global property | ✅ | ❌ | ❌ |

```javascript
// var is function-scoped
function test() {
  if (true) {
    var x = 1;
  }
  console.log(x); // 1 — accessible outside the block!
}

// let is block-scoped
function test2() {
  if (true) {
    let y = 1;
  }
  // console.log(y); // ReferenceError
}
```

---

### 3. What is the difference between `==` and `===`?

`==` (loose equality) compares values after type coercion.
`===` (strict equality) compares both value AND type.

```javascript
0 == "0"   // true  (string "0" coerced to number 0)
0 === "0"  // false (different types)

null == undefined   // true
null === undefined  // false

false == 0   // true
false === 0  // false
```

**Always use `===`** to avoid unexpected behavior.

---

### 4. What are the JavaScript data types?

7 primitive types + Object:
- `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`
- `object` (includes arrays, functions, dates, etc.)

---

### 5. What is `typeof null` and why?

```javascript
typeof null // "object"
```

This is a historical bug from JavaScript's first version (1995). The original implementation stored type tags in the lower bits of values, and null (representing a null pointer) had all zeros — the same tag as objects. It was never fixed to avoid breaking the web.

---

### 6. What is `NaN`? How to check for it?

`NaN` (Not a Number) is the result of invalid numeric operations.

```javascript
"hello" * 2  // NaN
0 / 0        // NaN
parseInt("abc") // NaN

// NaN is the only value that is not equal to itself!
NaN === NaN  // false

// How to check:
Number.isNaN(NaN)       // true ✅ (most reliable)
isNaN("hello")          // true (but converts first — less reliable)
Number.isNaN("hello")   // false (doesn't convert)
```

---

### 7. What is the difference between `null` and `undefined`?

- `undefined`: A variable declared but not yet assigned a value
- `null`: Explicitly assigned to indicate "no value"

```javascript
let x;           // undefined — JS sets this
let y = null;    // null — programmer sets this

typeof undefined  // "undefined"
typeof null       // "object" (bug!)
```

---

### 8. What are truthy and falsy values?

**Falsy values** (6 of them):
```javascript
false, 0, "", null, undefined, NaN
// Also: 0n (BigInt zero), -0
```

**Everything else is truthy**, including:
```javascript
"false"  // truthy (non-empty string)
[]       // truthy (empty array)
{}       // truthy (empty object)
-1       // truthy (non-zero number)
```

---

### 9. What is hoisting?

Hoisting moves declarations to the top of their scope before execution.

```javascript
// Variable hoisting (var)
console.log(x); // undefined (not ReferenceError)
var x = 5;

// Equivalent to:
var x;          // hoisted (but not the assignment)
console.log(x); // undefined
x = 5;

// Function declaration hoisting
greet(); // ✅ Works! Function declarations are fully hoisted
function greet() { console.log("Hello"); }

// let/const — hoisted but in Temporal Dead Zone
// console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 5;
```

---

### 10. What are template literals?

```javascript
const name = "Alice";
const age = 30;

// Old way
const str1 = "Hello, " + name + "! You are " + age + " years old.";

// Template literal
const str2 = `Hello, ${name}! You are ${age} years old.`;

// Multi-line
const multiLine = `
  Line 1
  Line 2
  Line 3
`;

// Expressions
const result = `2 + 2 = ${2 + 2}`;
const conditional = `Status: ${age >= 18 ? "adult" : "minor"}`;
```

---

## 🟡 Intermediate Questions

### 11. What is a closure?

A closure is a function that retains access to its outer scope even after the outer function has returned.

```javascript
function makeCounter() {
  let count = 0;
  return () => ++count;
}

const counter = makeCounter();
counter(); // 1
counter(); // 2
counter(); // 3
// 'count' persists in closure even though makeCounter() is done
```

---

### 12. Explain the event loop.

JavaScript is single-threaded but handles async via the event loop:

1. **Call Stack** — executes synchronous code (LIFO)
2. **Web APIs** — browser handles async tasks (setTimeout, fetch)
3. **Microtask Queue** — Promise callbacks (higher priority)
4. **Macrotask Queue** — setTimeout/setInterval callbacks

The event loop checks: *Is the call stack empty? If yes, run the next microtask. When microtasks are empty, run the next macrotask.*

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
// Output: 1, 4, 3, 2
```

---

### 13. What is the prototype chain?

Every object in JavaScript has a hidden `[[Prototype]]` link to another object. When you access a property, JS looks up the chain until it finds it or reaches `null`.

```javascript
const animal = { breathes: true };
const dog = Object.create(animal);
dog.barks = true;

console.log(dog.barks);   // true (own property)
console.log(dog.breathes); // true (inherited from animal)

// Chain: dog → animal → Object.prototype → null
```

---

### 14. What is the difference between `call`, `apply`, and `bind`?

All three set `this` explicitly:

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const user = { name: "Alice" };

// call — invoke immediately, args passed individually
greet.call(user, "Hello", "!");      // "Hello, Alice!"

// apply — invoke immediately, args passed as array
greet.apply(user, ["Hi", "."]);     // "Hi, Alice."

// bind — returns a new function, doesn't call immediately
const boundGreet = greet.bind(user);
boundGreet("Hey", "?");             // "Hey, Alice?"
```

---

### 15. What is `this` in JavaScript?

`this` refers to the object that is executing the current function. Its value depends on HOW the function is called:

```javascript
// 1. Global context (browser)
console.log(this); // window

// 2. Object method
const obj = {
  name: "Alice",
  greet() { console.log(this.name); } // 'this' = obj
};
obj.greet(); // "Alice"

// 3. Regular function (strict mode: undefined, non-strict: window)
function show() { console.log(this); }
show(); // window or undefined

// 4. Arrow function — inherits 'this' from surrounding scope
const obj2 = {
  name: "Bob",
  greet: () => console.log(this.name) // 'this' = outer (window)
};
obj2.greet(); // undefined (not "Bob"!)

// 5. new keyword
function Person(name) {
  this.name = name; // 'this' = new object
}
const p = new Person("Charlie");
```

---

### 16. What are Promises?

A Promise represents the eventual result of an async operation.

```javascript
// States: pending → fulfilled OR rejected

const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Success!"); // or reject("Error!")
  }, 1000);
});

promise
  .then(value => console.log(value))   // "Success!"
  .catch(error => console.log(error))
  .finally(() => console.log("Done"));
```

---

### 17. What is async/await?

Syntactic sugar over Promises that makes async code look synchronous:

```javascript
async function fetchUser(id) {
  try {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    return user;
  } catch (error) {
    console.error(error);
  }
}
```

---

### 18. What is destructuring?

Extracting values from arrays or objects into variables:

```javascript
// Array destructuring
const [a, b, c] = [1, 2, 3];
const [first, , third] = [10, 20, 30]; // skip second

// Object destructuring
const { name, age } = { name: "Alice", age: 30 };
const { name: fullName } = { name: "Bob" }; // rename
const { city = "Unknown" } = {}; // default value
```

---

### 19. What is the spread operator?

```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]

// Objects
const obj1 = { a: 1 };
const obj2 = { ...obj1, b: 2 }; // { a: 1, b: 2 }

// Function calls
Math.max(...arr1); // same as Math.max(1, 2, 3)

// Cloning (shallow copy!)
const clone = [...arr1];
const objClone = { ...obj1 };
```

---

## 🔴 Advanced Questions

### 20. What is the Temporal Dead Zone (TDZ)?

The period between when a `let`/`const` variable is hoisted and when it's initialized. Accessing it during this period throws a `ReferenceError`.

```javascript
console.log(x); // ReferenceError: Cannot access 'x' before initialization
let x = 5;      // x exists here, initialized here

// vs var:
console.log(y); // undefined (hoisted but initialized to undefined)
var y = 5;
```

---

### 21. What is a WeakMap?

A Map where keys are objects and references are weak (can be garbage collected):

```javascript
const wm = new WeakMap();
let obj = { name: "Alice" };
wm.set(obj, { role: "admin" });

obj = null; // obj can now be garbage collected
// The WeakMap entry is also cleaned up automatically
```

Use cases: private data for class instances, caching without memory leaks.

---

### 22. What is a Proxy?

An object that wraps another object and intercepts operations:

```javascript
const handler = {
  get(target, key) {
    return key in target ? target[key] : `Property ${key} not found`;
  },
  set(target, key, value) {
    if (typeof value !== "number") throw new TypeError("Must be a number");
    target[key] = value;
    return true;
  }
};

const person = new Proxy({}, handler);
person.age = 30;          // ✅
// person.name = "Alice"; // ❌ TypeError
console.log(person.age);  // 30
console.log(person.xyz);  // "Property xyz not found"
```

---

### 23. Explain memory management and garbage collection.

JavaScript automatically manages memory:

1. **Allocation** — memory given when you create variables/objects
2. **Use** — reading/writing to memory
3. **Release** — garbage collector frees memory no longer reachable

JS uses **mark-and-sweep**: the GC marks all reachable objects from roots (global, stack), then sweeps (deletes) everything unmarked.

```javascript
// Memory leak example
let elements = [];
function addElement() {
  const el = document.createElement("div");
  elements.push(el); // keeps reference — never collected
}
// Fix: remove from array when no longer needed
```

---

## 🧩 Output-Based Questions

Predict the output before running!

### Q1: Classic var in loop
```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// Answer: 3, 3, 3
```

### Q2: typeof chain
```javascript
console.log(typeof typeof 42);
// Answer: "string" (typeof 42 = "number", typeof "number" = "string")
```

### Q3: Loose equality chain
```javascript
console.log([] == ![]);
// Answer: true
// [] == false → "" == false → 0 == 0 → true
```

### Q4: Hoisting
```javascript
console.log(a);
var a = 5;
console.log(a);
// Answer: undefined, 5
```

### Q5: Closure in loop
```javascript
const funcs = [];
for (let i = 0; i < 3; i++) {
  funcs.push(() => i);
}
console.log(funcs[0](), funcs[1](), funcs[2]());
// Answer: 0, 1, 2  (let creates new binding per iteration)
```

### Q6: Promise order
```javascript
console.log("A");
Promise.resolve().then(() => console.log("B"));
console.log("C");
// Answer: A, C, B
```

### Q7: Object comparison
```javascript
console.log({} === {});
console.log([] === []);
// Answer: false, false (different references in memory)
```

### Q8: Tricky this
```javascript
const obj = {
  value: 42,
  getValue: () => this.value
};
console.log(obj.getValue());
// Answer: undefined (arrow functions don't have own 'this')
```

---

## 💻 Coding Challenges

### Challenge 1: Debounce
```javascript
// Implement a debounce function that delays execution
// until after 'delay' ms have passed since the last call.

function debounce(fn, delay) {
  let timeoutId;
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

### Challenge 2: Deep Clone
```javascript
// Implement deepClone without using JSON.parse/JSON.stringify
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  if (Array.isArray(obj)) return obj.map(deepClone);
  
  const cloned = {};
  for (const key in obj) {
    if (obj.hasOwnProperty(key)) {
      cloned[key] = deepClone(obj[key]);
    }
  }
  return cloned;
}
```

### Challenge 3: Flatten Array
```javascript
// Flatten a nested array to any depth
function flatten(arr, depth = Infinity) {
  return arr.reduce((flat, item) => {
    if (Array.isArray(item) && depth > 0) {
      return flat.concat(flatten(item, depth - 1));
    }
    return flat.concat(item);
  }, []);
}

flatten([1, [2, [3, [4]]]]); // [1, 2, 3, 4]
```

### Challenge 4: Curry
```javascript
// Implement curry function
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn(...args);
    }
    return (...moreArgs) => curried(...args, ...moreArgs);
  };
}

const add = curry((a, b, c) => a + b + c);
add(1)(2)(3); // 6
add(1, 2)(3); // 6
add(1)(2, 3); // 6
```

### Challenge 5: Promise.all implementation
```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;

    if (promises.length === 0) {
      resolve([]);
      return;
    }

    promises.forEach((promise, index) => {
      Promise.resolve(promise).then(value => {
        results[index] = value;
        completed++;
        if (completed === promises.length) resolve(results);
      }).catch(reject);
    });
  });
}
```

---

## 📋 Quick Reference Cheatsheet

```
Closures      → Function remembers its outer scope
Hoisting      → Declarations moved to top (var: undefined, let/const: TDZ)
Event Loop    → Call stack → Microtasks (Promises) → Macrotasks (setTimeout)
Prototype     → Object's hidden link for property lookup
this          → Determined by how function is called, not where defined
== vs ===     → Always use === to avoid coercion surprises
null vs undef → null = intentional empty; undefined = not yet assigned
```

---

> 💡 **Interview Tip:** Don't just memorize answers. Understand the underlying concepts. Interviewers want to see you think, not recite.
