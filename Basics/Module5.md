# JavaScript Crash Course — Module 5: DOM Manipulation & Events

**Module Goal:** Connect your JavaScript code to live HTML elements so you can change text, update styles, respond to user clicks, and build a working interactive web app.

---

## 1. What is the DOM?

When a browser loads an HTML webpage, it builds a live, tree-like map of all the tags on the screen called the **DOM (Document Object Model)**. 

JavaScript accesses this map through the global `document` object, allowing you to read, edit, add, or delete HTML elements in real time without reloading the page.

---

## 2. Selecting HTML Elements

Before changing an element, you must grab it and store it in a `const` variable.

```javascript
// 1. querySelector() — Grabs the FIRST element matching a CSS selector (Most versatile!)
const heading = document.querySelector("h1");          // By tag name
const submitBtn = document.querySelector("#submit");   // By ID (#)
const card = document.querySelector(".product-card");  // By class (.)

// 2. querySelectorAll() — Grabs ALL matching elements as a list
const allButtons = document.querySelectorAll("button");
```

---

## 3. Changing Content & Styles

Once you select an element, you can modify its text, HTML, or CSS properties.

```javascript
const title = document.querySelector("#main-title");

// Change plain text (Safest & fastest)
title.textContent = "Welcome to My Web App!";

// Change inner HTML tags
title.innerHTML = "Welcome to <em>My Web App!</em>";

// Change inline CSS styles (Use camelCase for CSS properties)
title.style.color = "green";
title.style.backgroundColor = "#f0f0f0";

// Add, remove, or toggle CSS classes
title.classList.add("highlight");
title.classList.remove("hidden");
title.classList.toggle("dark-mode");
```

---

## 4. Event Listeners (Reacting to Users)

**Events** are actions the user takes—like clicking a button, typing in an input box, or submitting a form. Use `.addEventListener()` to run a function whenever an event happens.

### Syntax:
`element.addEventListener("eventType", () => { /* code to run */ });`

### Common Events:
* `"click"` — User clicks an element.
* `"input"` — User types or deletes text in an `<input>` box.
* `"submit"` — User submits a `<form>`.
* `"keydown"` — User presses a key on the keyboard.

### Code Example:
```javascript
const btn = document.querySelector("#like-btn");
const countText = document.querySelector("#like-count");
let likes = 0;

btn.addEventListener("click", () => {
  likes++;
  countText.textContent = `Likes: ${likes}`;
});
```

---

## 5. Creating & Adding New Elements

You can build brand-new HTML tags from scratch in JavaScript and inject them onto the page:

```javascript
const list = document.querySelector("#item-list");

// 1. Create the element in memory
const newItem = document.createElement("li");

// 2. Give it text or classes
newItem.textContent = "Buy milk and bread";

// 3. Attach it to the visible page
list.appendChild(newItem);
```

---

## 6. Capstone Mini-Project: Interactive To-Do List

Put all 5 modules together! Create two files (`index.html` and `app.js`) in the same folder, paste the code below, and open `index.html` in your browser.

### File 1: `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JS To-Do App</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 40px auto; }
    .completed { text-decoration: line-through; color: gray; }
    li { cursor: pointer; padding: 8px 0; }
  </style>
</head>
<body>

  <h2>My Daily Tasks</h2>
  <input type="text" id="task-input" placeholder="Enter a new task...">
  <button id="add-btn">Add Task</button>

  <ul id="task-list"></ul>

  <script src="app.js"></script>
</body>
</html>
```

### File 2: `app.js`
```javascript
// 1. Select DOM elements
const taskInput = document.querySelector("#task-input");
const addBtn = document.querySelector("#add-btn");
const taskList = document.querySelector("#task-list");

// 2. Function to add a task
const addTask = () => {
  const taskText = taskInput.value.trim();

  // Prevent adding empty tasks
  if (taskText === "") {
    alert("Please type a task first!");
    return;
  }

  // Create new <li> element
  const li = document.createElement("li");
  li.textContent = taskText;

  // Toggle 'completed' style when clicked
  li.addEventListener("click", () => {
    li.classList.toggle("completed");
  });

  // Add to list and clear input box
  taskList.appendChild(li);
  taskInput.value = "";
};

// 3. Listen for button click or 'Enter' key
addBtn.addEventListener("click", addTask);

taskInput.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    addTask();
  }
});
```

---

## What to Learn Next (Roadmap Beyond the Basics)
Once you finish building the To-Do List, explore these next-step JavaScript topics:
1. **`localStorage`:** Save your To-Do tasks in the browser so they don't disappear when you refresh the page.
2. **Fetch API & Async/Await:** Pull live data from external APIs (like weather, currency rates, or news).
3. **ES6+ Destructuring & Spread Operator:** Cleaner shortcuts for unpacking objects and arrays.
