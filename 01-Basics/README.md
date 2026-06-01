# 01 — JavaScript Basics

Welcome to the very beginning! Before writing any code, let's understand what JavaScript is and how it works.

---

## 🧠 What is JavaScript?

JavaScript is a **programming language** that runs in web browsers. It makes websites interactive.

Think of a website like this:
- **HTML** = the skeleton (structure)
- **CSS** = the skin (appearance)
- **JavaScript** = the muscles (behavior)

Without JavaScript, websites would be static pages. JavaScript lets you click buttons, see animations, submit forms, and load new data without refreshing the page.

---

## 📜 A Brief History

| Year | Event |
|---|---|
| 1995 | Brendan Eich created JavaScript in 10 days at Netscape |
| 1997 | ECMAScript 1 standardized |
| 2009 | Node.js released — JS on servers! |
| 2015 | ES6 (ES2015) — biggest update in JS history |
| Today | New features added every year |

---

## ⚙️ How JavaScript Runs

In a browser, the **JavaScript Engine** reads and executes your code.

- **Chrome** uses the **V8 engine** (also used in Node.js)
- **Firefox** uses **SpiderMonkey**
- **Safari** uses **JavaScriptCore**

These engines compile your JS to machine code for super fast execution.

---

## 🛠️ Setting Up Your Environment

### Option 1: Browser Console (zero setup)
1. Open Chrome
2. Press `F12` (or right-click → Inspect)
3. Click "Console" tab
4. Type JavaScript and press Enter!

```javascript
console.log("Hello, World!");
// Output: Hello, World!
```

### Option 2: VS Code + Node.js (recommended)
1. Install [VS Code](https://code.visualstudio.com/)
2. Install [Node.js](https://nodejs.org/)
3. Create a file: `hello.js`
4. Run: `node hello.js`

---

## 📝 Adding JavaScript to HTML

### Internal Script (inside HTML)
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello</h1>

    <!-- JavaScript goes at the bottom of body -->
    <script>
      console.log("JavaScript is running!");
      alert("Welcome!");
    </script>
  </body>
</html>
```

### External Script (recommended)
```html
<!-- In your HTML file -->
<script src="script.js"></script>
```

```javascript
// In script.js
console.log("External script loaded!");
```

> ✅ **Best practice:** Always put `<script>` at the end of `<body>` so the HTML loads first.

---

## 🖨️ Output Methods

```javascript
// Print to the browser console (most common)
console.log("Hello!");
console.log(42);
console.log(true);

// Show a popup box (avoid in production)
alert("This is an alert!");

// Show text on the webpage (rarely used)
document.write("Hello from JS!");

// Log different types of console messages
console.log("Regular message");
console.warn("Warning message");
console.error("Error message");
console.table([1, 2, 3]); // Show data as a table
```

---

## 💬 Comments

Comments are notes for humans — JavaScript ignores them.

```javascript
// This is a single-line comment

/*
  This is a
  multi-line comment
*/

// Use comments to explain WHY, not WHAT
let speed = 60; // Speed limit in mph (the WHY is useful here)
```

---

## ✏️ Practice Exercises

1. Open the browser console and type `console.log("My name is [your name]")`.
2. Create an `index.html` file and add a `<script>` tag. Make it show an `alert("Hello!")`.
3. Create a `script.js` file and link it to your HTML. Log 3 different messages.
4. Use `console.warn` and `console.error` and observe how they look different.

---

## 🎯 Common Mistakes

```javascript
// ❌ Forget semicolons (JS usually forgives this, but be consistent)
console.log("Hello")  // works but...
console.log("Hello"); // ...this is better

// ❌ Case sensitivity matters!
Console.log("Hello"); // ❌ Error! Capital C
console.Log("Hello"); // ❌ Error! Capital L
console.log("Hello"); // ✅ Correct
```

---

## 📋 Summary

- JavaScript makes web pages interactive
- It runs in browsers using engines like V8
- You can run JS in the browser console or with Node.js
- Add JS to HTML with `<script>` tags
- `console.log()` is your best friend for debugging

---

## ➡️ Next: [02 — Variables and Data Types](../02-Variables-and-Data-Types/README.md)
