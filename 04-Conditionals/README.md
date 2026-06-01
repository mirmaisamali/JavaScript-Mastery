# 04 — Conditionals

Conditionals let your code make decisions.

## if / else if / else
```javascript
const temperature = 75;

if (temperature > 90) {
  console.log("It's very hot!");
} else if (temperature > 70) {
  console.log("It's warm and comfortable.");
} else if (temperature > 50) {
  console.log("It's a bit cool.");
} else {
  console.log("It's cold!");
}
// Output: "It's warm and comfortable."
```

## switch Statement
```javascript
const day = "Monday";

switch (day) {
  case "Monday":
  case "Tuesday":
  case "Wednesday":
  case "Thursday":
  case "Friday":
    console.log("Weekday");
    break;
  case "Saturday":
  case "Sunday":
    console.log("Weekend!");
    break;
  default:
    console.log("Unknown day");
}
```

## Short-Circuit & Nullish Coalescing
```javascript
const username = null;
const display = username || "Guest";         // "Guest"
const display2 = username ?? "Guest";        // "Guest" (nullish only)

// Optional chaining
const user = null;
console.log(user?.profile?.avatar);          // undefined (no error)
```

## Practice Exercises
1. Write an if/else chain to grade a score (A, B, C, D, F).
2. Use switch to convert a number 1-7 to a day name.
3. Use ternary to return "even" or "odd" for a number.
