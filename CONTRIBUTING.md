# 🤝 Contributing to JavaScript Mastery

First off — **thank you** for wanting to contribute! This repository exists to help people learn JavaScript, and contributions from the community make it better for everyone.

---

## 📋 Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Getting Started](#getting-started)
- [Style Guidelines](#style-guidelines)
- [Code of Conduct](#code-of-conduct)

---

## 🛠️ Ways to Contribute

You can contribute by:

- 🐛 **Fixing bugs** — typos, broken code, incorrect explanations
- 📝 **Improving docs** — clearer explanations, better examples
- 💻 **Adding examples** — more code snippets for concepts
- 🏋️ **Adding exercises** — practice problems with solutions
- 🌟 **Adding new topics** — content for missing sections
- 🌍 **Translations** — help make this accessible in other languages

---

## 🚀 Getting Started

### 1. Fork the repository

Click the **Fork** button at the top right of this page.

### 2. Clone your fork

```bash
git clone https://github.com/mirmaisamali/JavaScript-Mastery.git
cd JavaScript-Mastery
```

### 3. Create a branch

```bash
git checkout -b feature/add-closures-example
# or
git checkout -b fix/typo-in-arrays-readme
```

### 4. Make your changes

Edit files, add examples, fix issues.

### 5. Commit your changes

```bash
git add .
git commit -m "docs: add closure example with counter pattern"
```

### 6. Push and open a Pull Request

```bash
git push origin feature/add-closures-example
```

Then go to GitHub and open a **Pull Request**.

---

## 📐 Style Guidelines

### Markdown Files

- Use clear headings (`##`, `###`)
- Add emojis for visual clarity 🎯
- Keep explanations simple — imagine you're teaching a beginner
- Always include code examples in fenced code blocks

### Code Examples

```javascript
// ✅ Good — well-commented, clear variable names
function greetUser(name) {
  // Combine greeting with the user's name
  return `Hello, ${name}!`;
}

// ❌ Bad — no comments, unclear names
function f(n) {
  return "Hello, " + n + "!";
}
```

### Commit Messages

Use conventional commits:

- `docs:` — documentation changes
- `feat:` — new content/features
- `fix:` — bug fixes
- `refactor:` — restructuring without changing content

---

## 🤗 Code of Conduct

- Be kind and respectful
- Help beginners — we were all beginners once
- Constructive criticism only
- No gatekeeping — everyone is welcome here

---

Thank you for making JavaScript Mastery better! 🙏
