# 06 — Functions

Functions are **reusable blocks of code** that perform a specific task. They are one of the most important concepts in all of programming.

---

## 🧩 Why Functions?

Without functions, you'd repeat yourself constantly:

```javascript
// Without functions — repetitive! ❌
console.log("Good morning, Alice!");
console.log("Good morning, Bob!");
console.log("Good morning, Charlie!");

// With functions — reusable! ✅
function greet(name) {
  console.log(`Good morning, ${name}!`);
}
greet("Alice");
greet("Bob");
greet("Charlie");
```

---

## 📝 Function Declaration

```javascript
// Syntax: function keyword → name → parameters → body
function functionName(parameter1, parameter2) {
  // code to run
  return result; // optional
}

// Example
function add(a, b) {
  return a + b;
}

const result = add(3, 5);
console.log(result); // 8
```

---

## 🔄 Function Expression

Assign a function to a variable:

```javascript
const multiply = function(a, b) {
  return a * b;
};

console.log(multiply(4, 5)); // 20

// Named function expression (useful for debugging)
const square = function square(n) {
  return n * n;
};
```

---

## ➡️ Arrow Functions (ES6)

Shorter syntax for functions:

```javascript
// Regular function
function double(n) {
  return n * 2;
}

// Arrow function — equivalent
const double = (n) => {
  return n * 2;
};

// Concise arrow — single expression, implicit return
const double = n => n * 2;

// Multiple parameters — need parentheses
const add = (a, b) => a + b;

// No parameters — empty parentheses required
const greet = () => "Hello!";

// Returning an object — wrap in parentheses
const makePerson = (name, age) => ({ name, age });
```

---

## 📦 Parameters and Arguments

```javascript
function describe(name, age, city) {
  console.log(`${name} is ${age} years old and lives in ${city}.`);
}

// Arguments are the actual values passed in
describe("Alice", 30, "New York");
// "Alice is 30 years old and lives in New York."
```

### Default Parameters
```javascript
function greet(name = "stranger") {
  return `Hello, ${name}!`;
}

console.log(greet("Alice")); // "Hello, Alice!"
console.log(greet());        // "Hello, stranger!"
```

### Rest Parameters (collect extra arguments)
```javascript
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3));       // 6
console.log(sum(1, 2, 3, 4, 5)); // 15

// numbers is an array: [1, 2, 3]
```

---

## 🔙 Return Values

```javascript
function add(a, b) {
  return a + b; // returns a value
}

function logMessage(msg) {
  console.log(msg); // no return = returns undefined
}

const total = add(2, 3);     // 5
const nothing = logMessage("hi"); // undefined

// Early return
function isAdult(age) {
  if (age < 18) return false; // exit early
  return true;
}
```

---

## 🌐 Scope

Variables declared inside a function are **local** — not accessible outside.

```javascript
let globalVar = "I'm global"; // accessible everywhere

function myFunc() {
  let localVar = "I'm local"; // only inside myFunc
  console.log(globalVar); // ✅ can access global
  console.log(localVar);  // ✅ can access local
}

myFunc();
console.log(globalVar); // ✅ works
// console.log(localVar); // ❌ ReferenceError!
```

---

## 🏃 Immediately Invoked Function Expression (IIFE)

A function that runs immediately:

```javascript
(function() {
  console.log("I run immediately!");
})();

// Arrow function IIFE
(() => {
  const secret = "hidden from global scope";
  console.log(secret);
})();
```

---

## 🔢 Higher-Order Functions

Functions that take other functions as arguments or return functions:

```javascript
// Function that takes a function (callback)
function doTwice(fn) {
  fn();
  fn();
}

doTwice(() => console.log("Hello!"));
// Hello!
// Hello!

// Function that returns a function
function multiplier(factor) {
  return (number) => number * factor;
}

const double = multiplier(2);
const triple = multiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

---

## 🔁 Recursion

A function that calls itself:

```javascript
function countdown(n) {
  if (n <= 0) {
    console.log("Done!");
    return;
  }
  console.log(n);
  countdown(n - 1); // calls itself
}

countdown(5); // 5, 4, 3, 2, 1, Done!

// Factorial: n! = n × (n-1) × (n-2) × ... × 1
function factorial(n) {
  if (n <= 1) return 1;       // base case
  return n * factorial(n - 1); // recursive case
}

console.log(factorial(5)); // 120
```

---

## 🏋️ Practice Exercises

### Exercise 1: Basic functions
```javascript
// 1. Write a function that returns the area of a rectangle
function rectangleArea(width, height) {
  // your code
}

// 2. Write a function that checks if a number is even
function isEven(number) {
  // your code
}

// 3. Write a function that converts Celsius to Fahrenheit
// Formula: (C × 9/5) + 32
function celsiusToFahrenheit(celsius) {
  // your code
}
```

### Exercise 2: Arrow functions
```javascript
// Rewrite these as concise arrow functions:

function square(n) { return n * n; }
// Arrow version: 

function greet(name) { return `Hi, ${name}!`; }
// Arrow version:
```

### Exercise 3: Higher-order functions
```javascript
// Write a function 'applyToAll' that takes an array and a function,
// and returns a new array with the function applied to each element.
// Example: applyToAll([1,2,3], x => x * 2) → [2, 4, 6]

function applyToAll(array, fn) {
  // your code
}
```

---

## 🚫 Common Mistakes

```javascript
// ❌ Calling before declaration (only works with function declarations)
greet(); // ✅ Works due to hoisting
function greet() { console.log("Hi"); }

greet2(); // ❌ TypeError — arrow functions/expressions NOT hoisted
const greet2 = () => console.log("Hi");

// ❌ Forgetting to return
function add(a, b) {
  a + b; // calculates but doesn't return!
}
console.log(add(2, 3)); // undefined ← forgot return

// ❌ Modifying parameters directly (confusing)
function addTax(price) {
  price = price * 1.1; // modifies the parameter variable, not the original
  return price;
}
// Better: use a new variable name
```

---

## 📋 Summary

| Type | Syntax | Hoisted? |
|---|---|---|
| Function Declaration | `function name() {}` | ✅ Yes |
| Function Expression | `const f = function() {}` | ❌ No |
| Arrow Function | `const f = () => {}` | ❌ No |

**Key concepts:**
- Parameters = placeholders in the definition
- Arguments = actual values passed when calling
- `return` sends a value back (without it, returns `undefined`)
- Functions create their own scope
- Arrow functions have no own `this`

---

## ➡️ Next: [07 — Arrays](../07-Arrays/README.md)
