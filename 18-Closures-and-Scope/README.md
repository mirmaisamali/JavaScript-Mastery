# 18 — Closures and Scope

Closures are one of JavaScript's most powerful features — and one of the most asked-about topics in interviews.

---

## 🔭 What is Scope?

**Scope** determines where a variable is accessible.

### Global Scope
```javascript
const globalVar = "I'm everywhere";

function myFunc() {
  console.log(globalVar); // ✅ accessible
}

console.log(globalVar); // ✅ accessible
```

### Function (Local) Scope
```javascript
function myFunc() {
  const localVar = "I'm only inside myFunc";
  console.log(localVar); // ✅
}

// console.log(localVar); // ❌ ReferenceError
```

### Block Scope (`let` and `const` only)
```javascript
if (true) {
  let blockVar = "I'm block-scoped";
  var oldVar = "I'm NOT block-scoped";
}

// console.log(blockVar); // ❌ ReferenceError
console.log(oldVar); // ✅ var ignores blocks!

for (let i = 0; i < 3; i++) {
  // i is scoped to the loop block
}
// console.log(i); // ❌ ReferenceError
```

### Scope Chain
JavaScript looks for variables from inner → outer:

```javascript
const a = "global a";

function outer() {
  const b = "outer b";

  function inner() {
    const c = "inner c";
    // Can access all: a, b, c
    console.log(a); // ✅ found in global scope
    console.log(b); // ✅ found in outer scope
    console.log(c); // ✅ found in local scope
  }

  // Can access: a, b
  // console.log(c); // ❌ c doesn't exist here
  inner();
}
```

---

## 🔒 What is a Closure?

A **closure** is a function that **remembers the variables from its outer scope** even after the outer function has finished running.

```javascript
function makeCounter() {
  let count = 0; // This variable is "closed over"

  return function() {
    count++;
    console.log(count);
  };
}

const counter = makeCounter();
counter(); // 1
counter(); // 2
counter(); // 3

// count is NOT accessible from outside
// console.log(count); // ❌ ReferenceError
```

Think of it like a **backpack**: when the inner function leaves the outer function, it takes a backpack containing references to the outer variables.

---

## 💡 Why Are Closures Useful?

### 1. Data Privacy / Encapsulation
```javascript
function createBankAccount(initialBalance) {
  let balance = initialBalance; // private!

  return {
    deposit(amount) {
      balance += amount;
      console.log(`Deposited ${amount}. Balance: ${balance}`);
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log("Insufficient funds");
        return;
      }
      balance -= amount;
      console.log(`Withdrew ${amount}. Balance: ${balance}`);
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount(100);
account.deposit(50);    // Deposited 50. Balance: 150
account.withdraw(30);   // Withdrew 30. Balance: 120
console.log(account.getBalance()); // 120
// Can't access balance directly — it's private!
```

### 2. Function Factories
```javascript
function multiplier(factor) {
  return (number) => number * factor; // closes over 'factor'
}

const double = multiplier(2);
const triple = multiplier(3);
const tenTimes = multiplier(10);

console.log(double(5));   // 10
console.log(triple(5));   // 15
console.log(tenTimes(5)); // 50
```

### 3. Memoization (Caching)
```javascript
function memoize(fn) {
  const cache = {}; // closed over by the returned function

  return function(...args) {
    const key = JSON.stringify(args);
    if (cache[key]) {
      console.log("Cached!");
      return cache[key];
    }
    cache[key] = fn(...args);
    return cache[key];
  };
}

function slowSquare(n) {
  // Simulate slow calculation
  return n * n;
}

const fastSquare = memoize(slowSquare);
fastSquare(4); // Calculates: 16
fastSquare(4); // Cached! 16
fastSquare(5); // Calculates: 25
```

### 4. Event Handlers with State
```javascript
function makeButton(label) {
  let clickCount = 0;

  const button = document.createElement("button");
  button.textContent = label;

  button.addEventListener("click", () => {
    clickCount++;
    console.log(`${label} clicked ${clickCount} times`);
  });

  return button;
}

const btn1 = makeButton("Button 1");
const btn2 = makeButton("Button 2");
// Each button has its own independent clickCount
```

---

## 🪤 Classic Closure Trap

```javascript
// ❌ The classic loop closure bug with var
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i); // 3, 3, 3 — NOT 0, 1, 2!
  }, 1000);
}
// By the time setTimeout runs, the loop is done and i = 3

// ✅ Fix 1: Use let (block-scoped)
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i); // 0, 1, 2 ✅
  }, 1000);
}

// ✅ Fix 2: IIFE to capture value
for (var i = 0; i < 3; i++) {
  ((j) => {
    setTimeout(() => {
      console.log(j); // 0, 1, 2 ✅
    }, 1000);
  })(i);
}
```

---

## 🏋️ Practice Exercises

### Exercise 1: Make a counter with reset
```javascript
// Create a makeCounter function that returns an object with:
// - increment(): increases count by 1
// - decrement(): decreases count by 1
// - reset(): sets count back to 0
// - getCount(): returns current count

function makeCounter() {
  // your code
}

const c = makeCounter();
c.increment(); // 1
c.increment(); // 2
c.decrement(); // 1
c.reset();     // 0
```

### Exercise 2: Function factory
```javascript
// Create an 'adder' function that takes a number
// and returns a function that adds that number to its argument.
// adder(5)(3) → 8
// adder(10)(7) → 17

function adder(x) {
  // your code
}
```

### Exercise 3: Once
```javascript
// Create a 'once' function that takes a function
// and returns a new function that can only be called ONCE.
// After the first call, it returns the first result every time.

function once(fn) {
  // your code
}

const init = once(() => {
  console.log("Initialized!");
  return 42;
});

init(); // "Initialized!" → 42
init(); // (no log) → 42
init(); // (no log) → 42
```

---

## 📋 Summary

- **Scope** determines variable accessibility
- `let`/`const` are block-scoped; `var` is function-scoped
- **Scope chain**: inner functions access outer variables
- A **closure** = function + reference to its outer scope
- Closures remember variables even after the outer function returns
- Use cases: data privacy, factories, memoization, event handlers

---

## ➡️ Next: [19 — Execution Context](../19-Execution-Context/README.md)
