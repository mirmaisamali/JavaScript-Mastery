# 08 — Objects

Objects store related data and functionality as key-value pairs.

## Creating Objects
```javascript
// Object literal (most common)
const person = {
  name: "Alice",
  age: 30,
  isStudent: false,
  greet() {
    return `Hi, I'm ${this.name}`;
  }
};

// From a constructor function
function Car(make, model) {
  this.make = make;
  this.model = model;
}
const myCar = new Car("Toyota", "Camry");

// Object.create()
const proto = { greet() { return "Hello"; } };
const obj = Object.create(proto);
```

## Accessing Properties
```javascript
const user = { name: "Bob", age: 25 };

// Dot notation (preferred when key is known)
console.log(user.name); // "Bob"

// Bracket notation (use for dynamic keys or special characters)
console.log(user["age"]); // 25

const key = "name";
console.log(user[key]); // "Bob"
```

## Modifying Objects
```javascript
const obj = { a: 1, b: 2 };

obj.c = 3;       // add
obj.a = 10;      // modify
delete obj.b;    // remove

console.log(obj); // { a: 10, c: 3 }
```

## Destructuring
```javascript
const { name, age, city = "Unknown" } = person;
const { name: fullName } = person; // rename

// In function parameters
function greet({ name, age }) {
  return `${name} is ${age}`;
}
```

## Spread and Object Methods
```javascript
// Spread (shallow copy)
const copy = { ...original };
const merged = { ...obj1, ...obj2 };

// Object.keys / values / entries
Object.keys(person);    // ["name", "age"]
Object.values(person);  // ["Alice", 30]
Object.entries(person); // [["name","Alice"], ["age",30]]

// Object.assign
const target = { a: 1 };
Object.assign(target, { b: 2 }, { c: 3 });
// target = { a: 1, b: 2, c: 3 }

// Check for property
"name" in person; // true
person.hasOwnProperty("name"); // true
```

## Practice Exercises
1. Create a product object (name, price, quantity). Add a `totalValue()` method.
2. Merge two user objects, with the second overriding the first's duplicate keys.
3. Convert an array of entries `[["a",1],["b",2]]` to an object using `Object.fromEntries`.
