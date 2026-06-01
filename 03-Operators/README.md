# 03 — Operators

Operators perform operations on values.

## Arithmetic Operators
```javascript
console.log(5 + 3);  // 8 (addition)
console.log(5 - 3);  // 2 (subtraction)
console.log(5 * 3);  // 15 (multiplication)
console.log(10 / 4); // 2.5 (division)
console.log(10 % 3); // 1 (modulus — remainder)
console.log(2 ** 3); // 8 (exponentiation)

let x = 5;
x++;  // x = 6 (increment)
x--;  // x = 5 (decrement)
```

## Comparison Operators
```javascript
console.log(5 > 3);    // true
console.log(5 < 3);    // false
console.log(5 >= 5);   // true
console.log(5 <= 4);   // false
console.log(5 === 5);  // true (strict equality)
console.log(5 !== "5");// true (strict inequality)
```

## Logical Operators
```javascript
console.log(true && false); // false (AND)
console.log(true || false); // true (OR)
console.log(!true);         // false (NOT)

// Short-circuit evaluation
const name = null;
const displayName = name || "Guest"; // "Guest"
const user = { name: "Alice" };
const city = user?.address?.city ?? "Unknown"; // "Unknown" (nullish coalescing)
```

## Assignment Operators
```javascript
let a = 10;
a += 5;  // a = 15
a -= 3;  // a = 12
a *= 2;  // a = 24
a /= 4;  // a = 6
a %= 4;  // a = 2
a **= 3; // a = 8
```

## Ternary Operator
```javascript
const age = 20;
const status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"
```

## Practice Exercises
1. Calculate: `(5 + 3) * 2 - 10 / 2`
2. What is `17 % 5`?
3. Use ternary to check if a number is positive or negative.
