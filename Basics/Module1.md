# JavaScript Crash Course — Module 1: Setup & Variables

**Module Goal:** Learn how to connect JavaScript to a webpage, test code in the browser, and store different types of data using modern variables.

---

## 1. Connecting JavaScript to HTML

JavaScript brings static HTML pages to life. The cleanest way to use JavaScript is to write it in a separate `.js` file (e.g., `app.js`) and link it to your HTML file.

### Best Practice: Place `<script>` at the Bottom
Always put your `<script>` tag right before the closing `</body>` tag. This ensures the HTML page loads visually *before* the browser runs your JavaScript.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My First JS App</title>
</head>
<body>

  <h1>Hello, World!</h1>

  <!-- Link your JavaScript file here -->
  <script src="app.js"></script>
</body>
</html>
```

---

## 2. Using the Browser Console

Before building complex features, developers use `console.log()` to print messages and check if their code works.

```javascript
// app.js
console.log("JavaScript is connected!");
console.log(2 + 2);
```

### How to View Your Output:
1. Open your `index.html` file in a web browser (Chrome, Firefox, Edge, etc.).
2. Right-click anywhere on the page and click **Inspect**.
3. Click the **Console** tab to see your printed messages and any error alerts.

---

## 3. Variables: Storing Information

A variable is a labeled container that holds data in your computer's memory. Modern JavaScript gives you two keywords to create variables: `const` and `let`.

| Keyword | Can Reassign? | When to Use | Example |
| :--- | :--- | :--- | :--- |
| **`const`** | No | Use **by default** for values that should stay fixed. | `const birthYear = 1998;` |
| **`let`** | Yes | Use **only** when the value needs to change later. | `let currentScore = 0;` |
| **`var`** | Yes | **Avoid.** Old syntax that causes scoping bugs. | ~~`var name = "Sam";`~~ |

### Code Example:
```javascript
const country = "Kenya";
let temperature = 24;

// Updating a 'let' variable works fine:
temperature = 26;
console.log(temperature); // Outputs: 26

// Trying to update a 'const' variable causes an error:
// country = "Uganda"; // TypeError: Assignment to constant variable.
```

---

## 4. Variable Naming Rules

Follow these rules and conventions so your code doesn't crash and stays easy to read:

* **Use camelCase:** Start with a lowercase letter and capitalize each new word (`firstName`, `totalPrice`, `isLoggedIn`).
* **No spaces or hyphens:** `user name` and `user-name` are invalid.
* **Cannot start with a number:** `1stPlace` is invalid; use `firstPlace` instead.
* **Case-sensitive:** `score` and `Score` are treated as two completely different variables.

---

## 5. Basic Data Types

Every value you store in a variable has a data type. Here are the foundational ones:

1. **String (Text):** Wrapped in single `' '` or double `" "` quotes.
   ```javascript
   const greeting = "Jambo!";
   const city = 'Nairobi';
   ```
2. **Number:** Whole numbers or decimals (no quotes).
   ```javascript
   const items = 5;
   const price = 499.50;
   ```
3. **Boolean:** Logical `true` or `false` flags.
   ```javascript
   const isOnline = true;
   let hasPaid = false;
   ```
4. **Undefined & Null:** Represent empty or missing values.
   ```javascript
   let middleName; // undefined (declared, but no value assigned yet)
   let discountCode = null; // null (intentionally set to empty)
   ```

*(Tip: You can check any variable's type using `typeof`, e.g., `console.log(typeof price);` -> `"number"`.)*

---

## 6. Module 1 Practice Exercise

Create an `index.html` and an `app.js` file, link them together, and write code in `app.js` to complete these tasks:

1. Create a `const` variable called `shopName` and set it to a store name of your choice.
2. Create a `let` variable called `itemsInCart` and set it to `0`.
3. Update `itemsInCart` to `3` on the next line.
4. Create a `const` boolean variable called `isMember` and set it to `true`.
5. Use `console.log()` to print all three variables to your browser console.

### Solution (Try it yourself first!):
```javascript
const shopName = "Kariobangi Tech Hub";
let itemsInCart = 0;

itemsInCart = 3;
const isMember = true;

console.log(shopName);
console.log(itemsInCart);
console.log(isMember);
```
