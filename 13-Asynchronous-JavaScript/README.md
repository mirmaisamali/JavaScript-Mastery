# 13 — Asynchronous JavaScript

JavaScript is **single-threaded** — it can only do one thing at a time. But with asynchronous programming, it can handle long tasks (like fetching data) without freezing.

---

## 🤔 Why Asynchronous?

Imagine ordering at a restaurant:

- **Synchronous (bad):** Waiter stands and watches your food cook. Nothing else happens until your food is done.
- **Asynchronous (good):** Waiter takes your order, then takes other orders. Your food comes when it's ready.

```javascript
// Synchronous — blocks everything
console.log("1. Order placed");
// Pretend this takes 3 seconds and blocks everything:
// ... wait ...
console.log("2. Food arrives");
console.log("3. Eat");

// Asynchronous — non-blocking
console.log("1. Order placed");
setTimeout(() => {
  console.log("2. Food arrives (after 3 seconds)");
}, 3000);
console.log("3. Walk around while waiting");
// Output order: 1, 3, 2
```

---

## ⏰ setTimeout and setInterval

```javascript
// setTimeout — run once after a delay (in milliseconds)
setTimeout(() => {
  console.log("This runs after 2 seconds");
}, 2000);

// setInterval — run repeatedly at an interval
const intervalId = setInterval(() => {
  console.log("This runs every second");
}, 1000);

// Stop the interval after 5 seconds
setTimeout(() => {
  clearInterval(intervalId);
  console.log("Stopped!");
}, 5000);
```

---

## 📞 Callbacks

A **callback** is a function passed as an argument to another function, called when the task is done.

```javascript
function fetchData(callback) {
  setTimeout(() => {
    const data = { user: "Alice", age: 30 };
    callback(data);
  }, 1000);
}

fetchData(function(data) {
  console.log("Got data:", data);
});
// After 1 second: "Got data: { user: 'Alice', age: 30 }"
```

### Callback Hell (the problem)
When callbacks nest deeply, code becomes hard to read:

```javascript
// 😱 Callback Hell — hard to read and maintain
getUser(userId, function(user) {
  getOrders(user.id, function(orders) {
    getOrderDetails(orders[0].id, function(details) {
      processPayment(details, function(result) {
        sendConfirmationEmail(result, function(email) {
          console.log("Done!"); // finally!
        });
      });
    });
  });
});
```

---

## 🤝 Promises

A **Promise** represents a value that will be available in the future. It's either:
- **Pending** — waiting
- **Fulfilled** — success ✅
- **Rejected** — failure ❌

```javascript
// Creating a Promise
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Data loaded!"); // fulfilled
  } else {
    reject("Something went wrong"); // rejected
  }
});

// Using a Promise
myPromise
  .then(data => console.log("Success:", data))
  .catch(error => console.log("Error:", error))
  .finally(() => console.log("Always runs"));
```

### Chaining Promises (solving callback hell)
```javascript
getUser(userId)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => processPayment(details))
  .then(result => sendConfirmationEmail(result))
  .then(() => console.log("Done!"))
  .catch(error => console.log("Error:", error));
// Much cleaner! ✅
```

### Promise Methods
```javascript
// Promise.all — wait for ALL promises to resolve
Promise.all([fetch("/api/users"), fetch("/api/posts")])
  .then(([users, posts]) => {
    console.log(users, posts);
  });

// Promise.allSettled — wait for all, even if some fail
Promise.allSettled([promise1, promise2])
  .then(results => {
    results.forEach(result => {
      if (result.status === "fulfilled") console.log(result.value);
      else console.log(result.reason);
    });
  });

// Promise.race — resolve/reject with the FIRST to settle
Promise.race([slowPromise, fastPromise])
  .then(result => console.log("First result:", result));

// Promise.any — resolve with the FIRST successful one
Promise.any([failPromise, successPromise])
  .then(result => console.log("First success:", result));
```

---

## ✨ Async/Await (ES2017)

`async/await` makes asynchronous code look synchronous. It's built on top of Promises.

```javascript
// Mark function as async
async function loadUserData() {
  // await pauses until the Promise resolves
  const user = await getUser(1);
  const orders = await getOrders(user.id);
  const details = await getOrderDetails(orders[0].id);
  
  return details;
}

loadUserData().then(data => console.log(data));
```

### Error Handling with try/catch
```javascript
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Failed to fetch user:", error.message);
    return null;
  }
}
```

### Parallel vs Sequential
```javascript
// ❌ Sequential — slow (waits for each)
async function sequential() {
  const user = await getUser();      // 1 second
  const posts = await getPosts();    // 1 second
  // Total: 2 seconds
}

// ✅ Parallel — fast (both run at once)
async function parallel() {
  const [user, posts] = await Promise.all([getUser(), getPosts()]);
  // Total: 1 second (both run simultaneously)
}
```

### Async/Await with Arrays
```javascript
const userIds = [1, 2, 3];

// ❌ forEach doesn't work well with async
userIds.forEach(async (id) => {
  const user = await getUser(id);
  // This doesn't work as expected!
});

// ✅ Use for...of for sequential
async function processSequentially() {
  for (const id of userIds) {
    const user = await getUser(id);
    console.log(user);
  }
}

// ✅ Use Promise.all for parallel
async function processParallel() {
  const users = await Promise.all(userIds.map(id => getUser(id)));
  console.log(users);
}
```

---

## 🔁 The Event Loop

JavaScript's secret for handling async:

```
┌─────────────────────────┐
│      Call Stack         │  ← Currently running code
└─────────────────────────┘
         ↑ ↓
┌─────────────────────────┐
│      Web APIs           │  ← setTimeout, fetch, DOM events
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│    Callback Queue       │  ← Waiting to run
│    (Macrotask Queue)    │
└─────────────────────────┘
         ↓ (when stack is empty)
┌─────────────────────────┐
│   Microtask Queue       │  ← Promise callbacks (run FIRST)
└─────────────────────────┘
```

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0); // Macrotask (queued)

Promise.resolve().then(() => console.log("3")); // Microtask (runs before macrotask)

console.log("4");

// Output: 1, 4, 3, 2
// Microtasks (Promise) run before macrotasks (setTimeout)!
```

---

## 🏋️ Practice Exercises

### Exercise 1: Promisify setTimeout
```javascript
// Write a function 'delay(ms)' that returns a Promise
// that resolves after ms milliseconds.
// Usage: await delay(2000) // waits 2 seconds

function delay(ms) {
  // your code
}
```

### Exercise 2: Async fetch
```javascript
// Write an async function that fetches a user from:
// https://jsonplaceholder.typicode.com/users/1
// Log the user's name and email.

async function fetchUser() {
  // your code
}
```

### Exercise 3: Promise.all
```javascript
// Fetch 3 users simultaneously (ids 1, 2, 3) using Promise.all
// Log all three names when done.

async function fetchThreeUsers() {
  // your code
}
```

---

## 🚫 Common Mistakes

```javascript
// ❌ Forgetting await — get a Promise object, not the value
async function wrong() {
  const data = fetch("/api/data"); // Missing await!
  console.log(data); // Promise object, not the data
}

// ❌ Using async/await outside an async function
// await fetch("/api"); // SyntaxError!

// ❌ Not handling errors
async function risky() {
  const data = await fetch("/api/data"); // What if this fails?
  // Always wrap in try/catch!
}
```

---

## 📋 Summary

| Concept | Use When |
|---|---|
| Callbacks | Simple async tasks, event handlers |
| Promises | Async operations, chainable |
| async/await | Cleaner async code, reading top-to-bottom |
| Promise.all | Multiple independent async tasks in parallel |

---

## ➡️ Next: [14 — APIs](../14-APIs/README.md)
