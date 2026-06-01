# ❓ Frequently Asked Questions

---

**Q: Do I need to know HTML/CSS before learning JavaScript?**
A: Basic HTML knowledge helps a lot, especially for DOM topics. You don't need CSS expertise — just understand what HTML elements are.

---

**Q: How long will it take to learn JavaScript?**
A: The basics take 4–8 weeks of consistent daily practice (1–2 hours/day). To become job-ready takes 6–12 months. There's no finish line — you keep learning as you go.

---

**Q: Should I use `var`, `let`, or `const`?**
A: Use `const` by default. Use `let` when you need to reassign. Never use `var` in modern code.

---

**Q: What editor should I use?**
A: **VS Code** is the industry standard and free. Install extensions: Prettier, ESLint, and JavaScript (ES6) code snippets.

---

**Q: Do I need Node.js to learn JavaScript?**
A: No — you can run JS in the browser. But install Node.js anyway so you can run `.js` files in the terminal.

---

**Q: What's the difference between `==` and `===`?**
A: `==` compares values with type coercion (converts types first). `===` compares both value AND type. Always use `===`.

```javascript
0 == "0"   // true  (type coercion happens)
0 === "0"  // false (different types)
```

---

**Q: Why does `typeof null` return `"object"`?**
A: It's a historical bug in JavaScript from 1995. It was never fixed to avoid breaking the web. Just remember: `null` is NOT an object.

---

**Q: What is `undefined` vs `null`?**
A: `undefined` means a variable was declared but never assigned a value. `null` means "intentionally empty" — you set it explicitly.

---

**Q: Should I learn jQuery?**
A: Modern browsers make jQuery unnecessary. Focus on vanilla JS. You may encounter jQuery in legacy codebases, so a basic awareness is helpful.

---

**Q: What framework should I learn after JavaScript?**
A: **React** is the most in-demand. Vue.js is a great alternative. Don't jump to a framework until you're solid on vanilla JS fundamentals.

---

**Q: Is JavaScript good for backend development?**
A: Yes! Node.js lets you run JavaScript on servers. It's widely used for APIs and web servers with Express, Fastify, and others.

---

**Q: How do I get unstuck when I can't figure out an error?**
A: 1) Read the error message carefully, 2) Google the exact error, 3) Check MDN docs, 4) Use `console.log` to inspect values, 5) Rubber duck debug (explain your code out loud), 6) Open an issue here!

---

**Q: I'm confused by `this`. Is that normal?**
A: Absolutely normal. `this` is one of JavaScript's trickiest concepts. See `20-This-Keyword/` for a thorough explanation with lots of examples.

---

**Q: What is the event loop?**
A: It's the mechanism that lets JavaScript handle async operations despite being single-threaded. See `22-Advanced-JavaScript/` for a full visual explanation.
