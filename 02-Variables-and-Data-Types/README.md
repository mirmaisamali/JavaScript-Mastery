# 02 — Variables and Data Types

Variables are like **labeled boxes** where you store information.

---

## 📦 What is a Variable?

```javascript
// Imagine you have a box labeled "age"
// You put the number 25 inside it
let age = 25;

// Later you can open the box and get the value
console.log(age); // 25
```

---

## 🔑 Three Ways to Declare Variables

### `const` — Value cannot change (use this by default)
```javascript
const PI = 3.14159;
const name = "Alice";
const isLoggedIn = true;

// PI = 3; // ❌ Error! Cannot reassign a const
```

### `let` — Value can change
```javascript
let score = 0;
score = 10;  // ✅ OK to reassign
score = 20;  // ✅ OK again
console.log(score); // 20
```

### `var` — Old way, avoid in modern JS
```javascript
var x = 5; // ❌ Don't use var in modern code
// It has confusing behavior (function-scoped, hoisted)
```

### The Rule of Thumb
```
Use const → unless you know the value will change
Use let   → when the value will change
Never var → it's outdated
```

---

## 🗂️ Data Types

JavaScript has 8 data types. The 7 **primitive** types + **objects**.

### 1. String — Text
```javascript
const firstName = "Alice";
const lastName = 'Smith';          // single quotes work too
const greeting = `Hello, ${firstName}!`; // template literal

console.log(typeof firstName); // "string"
console.log(greeting);         // "Hello, Alice!"
```

### 2. Number — All numbers (integers and decimals)
```javascript
const age = 25;
const price = 9.99;
const negative = -10;
const bigNum = 1_000_000; // underscores for readability

// Special number values
console.log(10 / 0);        // Infinity
console.log(-10 / 0);       // -Infinity
console.log("hello" * 2);   // NaN (Not a Number)

console.log(typeof age); // "number"
```

### 3. Boolean — True or False
```javascript
const isRaining = true;
const isLoggedIn = false;

console.log(typeof isRaining); // "boolean"

// Booleans come from comparisons
console.log(5 > 3);   // true
console.log(10 === 9); // false
```

### 4. Undefined — Variable declared but not assigned
```javascript
let city;
console.log(city);        // undefined
console.log(typeof city); // "undefined"
```

### 5. Null — Intentionally empty
```javascript
let user = null; // "I know this is empty on purpose"
console.log(typeof null); // "object" ← famous JS bug, null is NOT an object
```

### 6. BigInt — For very large integers
```javascript
const bigNumber = 9007199254740991n; // add 'n' at the end
console.log(typeof bigNumber); // "bigint"
```

### 7. Symbol — Unique identifiers (advanced, used in libraries)
```javascript
const id = Symbol("id");
console.log(typeof id); // "symbol"
```

### 8. Object — Collections of related data
```javascript
const person = {
  name: "Alice",
  age: 30,
  isStudent: false
};

const colors = ["red", "green", "blue"]; // Arrays are objects too

console.log(typeof person); // "object"
console.log(typeof colors); // "object"
```

---

## 🔄 Type Coercion (Automatic Type Conversion)

JavaScript sometimes automatically converts types. This can be surprising!

```javascript
// String + Number → String (concatenation wins)
console.log("5" + 3);   // "53" (not 8!)
console.log("5" + "3"); // "53"

// Other operators try to convert to Number
console.log("5" - 3);   // 2
console.log("5" * 2);   // 10
console.log("5" / 2);   // 2.5

// Truthy and Falsy values
// These are FALSY (treated as false in conditions):
console.log(Boolean(0));         // false
console.log(Boolean(""));        // false
console.log(Boolean(null));      // false
console.log(Boolean(undefined)); // false
console.log(Boolean(NaN));       // false

// Everything else is TRUTHY:
console.log(Boolean(1));         // true
console.log(Boolean("hello"));   // true
console.log(Boolean([]));        // true (empty array is truthy!)
console.log(Boolean({}));        // true (empty object is truthy!)
```

---

## 🔍 Checking Types with `typeof`

```javascript
console.log(typeof "hello");     // "string"
console.log(typeof 42);          // "number"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" ← bug!
console.log(typeof {});          // "object"
console.log(typeof []);          // "object"
console.log(typeof function(){}); // "function"
```

---

## 🔄 Explicit Type Conversion

```javascript
// String to Number
let strNum = "42";
console.log(Number(strNum));     // 42
console.log(parseInt("42px"));   // 42 (ignores non-numeric suffix)
console.log(parseFloat("3.14")); // 3.14
console.log(+"42");              // 42 (shorthand using + operator)

// Number to String
let num = 42;
console.log(String(num));  // "42"
console.log(num.toString()); // "42"
console.log(`${num}`);     // "42"

// To Boolean
console.log(Boolean(0));   // false
console.log(Boolean(1));   // true
console.log(Boolean(""));  // false
console.log(Boolean("hi")); // true
console.log(!!0);          // false (!! is a shorthand)
console.log(!!"hello");    // true
```

---

## 📝 Variable Naming Rules

```javascript
// ✅ Valid names
let userName = "Alice";      // camelCase (standard for variables)
let user_name = "Alice";     // snake_case (less common in JS)
let _privateVar = "hidden";  // starts with underscore (convention for private)
let $price = 9.99;           // starts with $ (used in jQuery)
let age2 = 25;               // numbers allowed (not at start)

// ❌ Invalid names
// let 2fast = true;         // cannot start with number
// let my-var = true;        // hyphens not allowed
// let let = "hello";        // reserved keyword

// ✅ Naming conventions
const MAX_SIZE = 100;        // SCREAMING_SNAKE_CASE for constants
class UserAccount {}         // PascalCase for classes
```

---

## 🏋️ Practice Exercises

### Exercise 1: Declare your profile
```javascript
// Create variables for:
// - your name (string, won't change)
// - your age (number, might change)
// - whether you like JavaScript (boolean)
// - your current city (string, might change)

// Your code here:

```

### Exercise 2: Type prediction
What does each line output? Predict, then run it!
```javascript
console.log(typeof (5 + "5"));
console.log(typeof (5 - "5"));
console.log(typeof null);
console.log(typeof undefined);
console.log(typeof true);
console.log(Boolean(0));
console.log(Boolean("false")); // careful!
```

### Exercise 3: Type conversion
```javascript
// Convert each value to the specified type:
let str = "123";
// Convert to number: ___

let num = 456;
// Convert to string: ___

let zero = 0;
// Convert to boolean: ___
```

---

## 🚫 Common Mistakes

```javascript
// ❌ Reassigning a const
const PI = 3.14;
// PI = 3; // TypeError!

// ❌ Not declaring before use
// console.log(x); // ReferenceError: x is not defined

// ❌ Relying on type coercion
console.log("5" + 1);  // "51" — probably not what you wanted
// Use Number("5") + 1 = 6 instead

// ❌ Confusing null and undefined
let a = null;      // You explicitly set it to nothing
let b;             // JS set it to undefined by default
```

---

## 📋 Summary

| Concept | Key Point |
|---|---|
| `const` | Cannot be reassigned — use by default |
| `let` | Can be reassigned — use when needed |
| `var` | Outdated — avoid |
| string | Text in quotes |
| number | Any number (integer or decimal) |
| boolean | `true` or `false` |
| undefined | Not yet assigned |
| null | Intentionally empty |
| object | Collection of data |

---

## ➡️ Next: [03 — Operators](../03-Operators/README.md)
