# 05 — Loops

Loops repeat code multiple times.

## for Loop
```javascript
for (let i = 0; i < 5; i++) {
  console.log(`Iteration ${i}`);
}
// 0, 1, 2, 3, 4

// Loop through an array
const fruits = ["apple", "banana", "cherry"];
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

## while Loop
```javascript
let count = 0;
while (count < 5) {
  console.log(count);
  count++;
}
```

## do...while Loop
```javascript
let num = 0;
do {
  console.log(num);
  num++;
} while (num < 3);
// Runs at least once even if condition is false
```

## for...of (Arrays, Strings)
```javascript
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
  console.log(fruit);
}

for (const char of "hello") {
  console.log(char); // h, e, l, l, o
}
```

## for...in (Objects)
```javascript
const person = { name: "Alice", age: 30, city: "NY" };
for (const key in person) {
  console.log(`${key}: ${person[key]}`);
}
```

## break and continue
```javascript
for (let i = 0; i < 10; i++) {
  if (i === 3) continue; // skip 3
  if (i === 7) break;    // stop at 7
  console.log(i); // 0, 1, 2, 4, 5, 6
}
```

## Practice Exercises
1. Print all even numbers from 1 to 20.
2. Calculate the sum of numbers 1 to 100.
3. Loop through an array of names and print "Hello, [name]!".
