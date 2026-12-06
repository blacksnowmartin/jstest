# JavaScript Crash Course — Module 3: Functions & Scope

**Module Goal:** Learn how to group code into reusable blocks using functions, pass data into them, return results, and understand where variables can be accessed (scope).

---

## 1. What is a Function?

A function is a reusable machine: you give it an input, it runs a set of instructions, and it gives you back an output. Writing functions keeps your code **DRY** (*Don't Repeat Yourself*).

### Function Declaration (Classic Way)
```javascript
// 1. Define the function
function greetUser() {
  console.log("Welcome to the system!");
}

// 2. Call (run) the function
greetUser(); // Outputs: Welcome to the system!
greetUser(); // You can reuse it as many times as you want
```

---

## 2. Parameters, Arguments & `return`

Functions become truly useful when they accept dynamic inputs and send back answers.

* **Parameters:** Placeholder names listed inside the parentheses when *defining* the function.
* **Arguments:** The actual values you pass in when *calling* the function.
* **`return`:** Sends a final value out of the function and stops the function immediately.

```javascript
// 'price' and 'taxRate' are parameters
function calculateTotal(price, taxRate) {
  const tax = price * taxRate;
  return price + tax; // Sends the result back
}

// 1000 and 0.16 are arguments
const finalBill = calculateTotal(1000, 0.16);
console.log(finalBill); // Outputs: 1160
```

*(Note: Without a `return` statement, a function automatically returns `undefined`.)*

---

## 3. Arrow Functions (Modern Syntax)

Introduced in ES6, **arrow functions (`=>`)** are a shorter, modern way to write functions. You will see them constantly in real-world JavaScript projects.

### Standard Arrow Function:
```javascript
const greet = (name) => {
  return "Jambo, " + name + "!";
};

console.log(greet("Wanjiku")); // Outputs: Jambo, Wanjiku!
```

### Implicit Return (One-Liner Shortcut):
If your function only has **one line** that returns a value, you can remove the `{}` curly braces and the `return` keyword:

```javascript
const multiply = (a, b) => a * b;

console.log(multiply(4, 5)); // Outputs: 20
```

---

## 4. Default Parameters

You can set fallback values for parameters in case the caller forgets to pass an argument.

```javascript
const sendMessage = (user = "Guest") => {
  return `Hello, ${user}!`; // Template literal using backticks (` `)
};

console.log(sendMessage("Brian")); // Outputs: Hello, Brian!
console.log(sendMessage());        // Outputs: Hello, Guest!
```
*(Bonus Tip: Wrapping strings in backticks `` ` ` `` lets you inject variables directly using `${variableName}` instead of `+` signs!)*

---

## 5. Scope (Where Variables Live)

**Scope** determines where your variables are visible and accessible in your code.

| Scope Type | Where It Is Declared | Where It Can Be Used |
| :--- | :--- | :--- |
| **Global Scope** | Outside all functions and `{}` blocks | Anywhere in your entire script |
| **Function Scope** | Inside a function | **Only** inside that specific function |
| **Block Scope** | Inside `{}` (like an `if` statement or `for` loop) | **Only** inside those curly braces |

### Code Example:
```javascript
const appName = "M-Soko"; // Global variable

function showReceipt() {
  const receiptId = "TXN-908"; // Function-scoped variable
  console.log(appName);        // Works! Functions can see global variables
  console.log(receiptId);      // Works! Inside the same function
}

showReceipt();
// console.log(receiptId); // ReferenceError: receiptId is not defined
```

---

## 6. Module 3 Practice Exercise

Write a script in `app.js` to complete these two tasks:

1. **M-Pesa Fee Estimator:** Write an arrow function called `getTotalCost` that takes two parameters: `amount` and `fee` (give `fee` a default value of `15`). The function should **return** `amount + fee`. Log the result of calling `getTotalCost(500)` and `getTotalCost(2000, 33)`.
2. **Temperature Converter:** Write a one-line arrow function called `celsiusToFahrenheit` that takes `celsius` and returns `(celsius * 9/5) + 32`. Test it with `25` degrees.

### Solution (Try it yourself first!):
```javascript
// 1. M-Pesa Fee Estimator
const getTotalCost = (amount, fee = 15) => {
  return amount + fee;
};

console.log(getTotalCost(500));      // Outputs: 515
console.log(getTotalCost(2000, 33)); // Outputs: 2033

// 2. Temperature Converter
const celsiusToFahrenheit = (celsius) => (celsius * 9 / 5) + 32;

console.log(celsiusToFahrenheit(25)); // Outputs: 77
```
