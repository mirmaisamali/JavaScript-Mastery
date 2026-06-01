# 07 — Arrays

Arrays are ordered lists of values. They're one of the most-used data structures in JavaScript.

## Creating Arrays
```javascript
const fruits = ["apple", "banana", "cherry"];
const numbers = [1, 2, 3, 4, 5];
const mixed = [1, "hello", true, null];
const empty = [];
const fromConstructor = new Array(3); // [undefined, undefined, undefined]
```

## Accessing and Modifying
```javascript
const arr = ["a", "b", "c", "d"];
console.log(arr[0]);    // "a"
console.log(arr[arr.length - 1]); // "d" (last element)

arr[1] = "B";           // modify
console.log(arr);       // ["a", "B", "c", "d"]
```

## Essential Methods

### Adding and Removing
```javascript
const arr = [1, 2, 3];
arr.push(4);       // Add to end → [1,2,3,4]
arr.pop();         // Remove from end → [1,2,3]
arr.unshift(0);    // Add to start → [0,1,2,3]
arr.shift();       // Remove from start → [1,2,3]
arr.splice(1, 1);  // Remove 1 element at index 1 → [1,3]
arr.splice(1, 0, 99); // Insert 99 at index 1 → [1,99,3]
```

### Finding Elements
```javascript
const arr = [1, 2, 3, 4, 5];
arr.indexOf(3);          // 2 (index) or -1 if not found
arr.includes(3);         // true
arr.find(x => x > 3);   // 4 (first match)
arr.findIndex(x => x > 3); // 3 (index of first match)
```

### Transforming (These return NEW arrays)
```javascript
const numbers = [1, 2, 3, 4, 5];

// map — transform each element
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter — keep elements matching condition
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// reduce — combine all elements into one value
const sum = numbers.reduce((acc, n) => acc + n, 0);
// 15

// slice — extract part of array (doesn't modify original)
const middle = numbers.slice(1, 4); // [2, 3, 4]

// flat — flatten nested arrays
[1, [2, [3]]].flat();      // [1, 2, [3]]
[1, [2, [3]]].flat(Infinity); // [1, 2, 3]
```

### Sorting
```javascript
const names = ["Charlie", "Alice", "Bob"];
names.sort(); // ["Alice", "Bob", "Charlie"] (mutates!)

const nums = [10, 1, 20, 2];
nums.sort();                    // [1, 10, 2, 20] ❌ wrong!
nums.sort((a, b) => a - b);    // [1, 2, 10, 20] ✅ ascending
nums.sort((a, b) => b - a);    // [20, 10, 2, 1] ✅ descending
```

### Joining and Splitting
```javascript
const arr = ["Hello", "World"];
arr.join(" ");       // "Hello World"
arr.join("-");       // "Hello-World"

"a,b,c".split(","); // ["a", "b", "c"]
```

## Spread and Destructuring
```javascript
// Spread — copy or combine arrays
const copy = [...arr];
const combined = [...arr1, ...arr2];

// Destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first=1, second=2, rest=[3,4,5]
```

## Practice Exercises
1. Create an array of 5 numbers. Double each, filter those > 5, sum them.
2. Sort an array of objects by a property value.
3. Flatten `[1, [2, 3], [4, [5, 6]]]` to `[1, 2, 3, 4, 5, 6]`.
4. Remove duplicates from an array using `Set`.
