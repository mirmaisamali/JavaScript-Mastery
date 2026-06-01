# 28 — Mini Projects

10 guided projects from beginner to intermediate. Full source code included.

---

## Project 01 — Counter App

**Difficulty:** Beginner | **Concepts:** DOM, Events, Variables

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Counter</title>
<style>
body { font-family: Arial, sans-serif; display:flex; justify-content:center; align-items:center; height:100vh; background:#f0f0f0; }
.card { background:white; padding:2rem 3rem; border-radius:16px; text-align:center; box-shadow:0 4px 20px rgba(0,0,0,.1); }
#count { font-size:5rem; font-weight:bold; color:#4f46e5; }
.btns { display:flex; gap:1rem; justify-content:center; margin-top:1rem; }
button { padding:.75rem 1.5rem; font-size:1.5rem; border:none; border-radius:8px; cursor:pointer; }
#dec { background:#fee2e2; color:#dc2626; }
#rst { background:#f3f4f6; color:#6b7280; font-size:1rem; }
#inc { background:#dcfce7; color:#16a34a; }
</style></head>
<body>
<div class="card">
  <h1>Counter App</h1>
  <div id="count">0</div>
  <div class="btns">
    <button id="dec">−</button>
    <button id="rst">Reset</button>
    <button id="inc">+</button>
  </div>
</div>
<script>
let count = 0;
const display = document.getElementById("count");
const update = () => display.textContent = count;
document.getElementById("inc").onclick = () => { count++; update(); };
document.getElementById("dec").onclick = () => { count--; update(); };
document.getElementById("rst").onclick = () => { count = 0; update(); };
</script>
</body></html>
```

---

## Project 02 — To-Do App

**Difficulty:** Beginner | **Concepts:** Arrays, DOM, LocalStorage

```javascript
// Core todo logic
let todos = JSON.parse(localStorage.getItem("todos")) || [];

function addTodo(text) {
  todos.push({ id: Date.now(), text, completed: false });
  save();
  render();
}

function toggleTodo(id) {
  todos = todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
  save();
  render();
}

function deleteTodo(id) {
  todos = todos.filter(t => t.id !== id);
  save();
  render();
}

function save() {
  localStorage.setItem("todos", JSON.stringify(todos));
}

function render() {
  const list = document.getElementById("list");
  list.innerHTML = todos.map(t => `
    <li data-id="${t.id}" style="text-decoration:${t.completed ? 'line-through' : 'none'}">
      <input type="checkbox" ${t.completed ? 'checked' : ''}> ${t.text}
      <button onclick="deleteTodo(${t.id})">x</button>
    </li>
  `).join('');

  list.querySelectorAll('input[type=checkbox]').forEach(cb => {
    cb.addEventListener('change', () => toggleTodo(Number(cb.closest('li').dataset.id)));
  });
}

document.getElementById("addBtn").addEventListener("click", () => {
  const input = document.getElementById("input");
  if (input.value.trim()) { addTodo(input.value.trim()); input.value = ""; }
});

render();
```

---

## Project 03 — Weather App

**Difficulty:** Intermediate | **Concepts:** Fetch API, async/await

```javascript
const API_KEY = "YOUR_KEY"; // Free at openweathermap.org

async function getWeather(city) {
  try {
    const res = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric`
    );
    if (!res.ok) throw new Error("City not found");
    const data = await res.json();

    document.getElementById("result").innerHTML = `
      <h2>${data.name}, ${data.sys.country}</h2>
      <p>${Math.round(data.main.temp)}°C — ${data.weather[0].description}</p>
      <p>Humidity: ${data.main.humidity}% | Wind: ${data.wind.speed} m/s</p>
    `;
  } catch (err) {
    document.getElementById("result").textContent = err.message;
  }
}

document.getElementById("search").addEventListener("click", () => {
  const city = document.getElementById("city").value.trim();
  if (city) getWeather(city);
});
```

---

## Project 04 — Quiz App

**Difficulty:** Intermediate | **Concepts:** Arrays, Objects, DOM

```javascript
const questions = [
  { q: "What does CSS stand for?", options: ["Creative Style Sheets","Cascading Style Sheets","Computer Style Sheets","Colorful Style Sheets"], answer: 1 },
  { q: "Which keyword declares a constant?", options: ["var","let","const","def"], answer: 2 },
  { q: "What does `typeof null` return?", options: ['"null"','"undefined"','"object"','"boolean"'], answer: 2 }
];

let current = 0, score = 0;

function showQuestion() {
  const q = questions[current];
  document.getElementById("question").textContent = q.q;
  document.getElementById("options").innerHTML = q.options
    .map((opt, i) => `<button onclick="answer(${i})">${opt}</button>`)
    .join('');
  document.getElementById("progress").textContent = `${current + 1}/${questions.length}`;
}

function answer(index) {
  if (index === questions[current].answer) score++;
  current++;
  if (current < questions.length) showQuestion();
  else document.body.innerHTML = `<h1>Score: ${score}/${questions.length}</h1>`;
}

showQuestion();
```

---

## More Projects

See `29-Real-World-Projects/` for full-featured production apps.

Extension ideas for each project are listed in the source comments.
