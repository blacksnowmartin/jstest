# JavaScript Crash Course — Module 2: Operators & Control Flow

**Module Goal:** Learn how to perform calculations, compare values, make decisions with conditional statements, and repeat tasks automatically using loops.

---

## 1. Arithmetic & Assignment Operators

JavaScript uses standard math symbols to calculate values and update variables.

| Operator | Meaning | Example | Result |
| :--- | :--- | :--- | :--- |
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2` |
| `%` | Modulus (Remainder) | `10 % 3` | `1` |
| `**` | Exponentiation (Power) | `2 ** 3` | `8` |

### Shorthand Updates:
When updating a `let` variable, you can combine math with `=`:
```javascript
let score = 10;

score += 5; // Same as: score = score + 5 (Result: 15)
score -= 3; // Same as: score = score - 3 (Result: 12)
score++;    // Adds 1 (Result: 13)
score--;    // Subtracts 1 (Result: 12)
```

---

## 2. Comparison & Logical Operators

Comparison operators always return a **Boolean** (`true` or `false`).

### Strict vs. Loose Equality
* **`===` (Strict Equal):** Checks both **value AND data type**. Always use this!
* **`!==` (Strict Not Equal):** Checks if values or types are different.
* **`==` (Loose Equal):** **Avoid.** Converts types automatically, causing weird bugs.

```javascript
console.log(5 === 5);     // true
console.log(5 === "5");   // false (Number vs. String)
console.log(5 == "5");    // true (Bug-prone! Avoid using ==)
console.log(10 > 7);      // true
console.log(10 <= 10);    // true
```

### Logical Operators (Combining Conditions)
* **`&&` (AND):** True only if **both** sides are true.
* **`||` (OR):** True if **at least one** side is true.
* **`!` (NOT):** Flips `true` to `false` (and vice versa).

```javascript
const hasTicket = true;
const isVIP = false;

console.log(hasTicket && isVIP); // false
console.log(hasTicket || isVIP); // true
console.log(!isVIP);             // true
```

---

## 3. Conditionals (`if`, `else if`, `else`)

Conditionals let your program make decisions and run different blocks of code depending on whether a condition is `true`.

```javascript
const balance = 1500;
const fare = 100;

if (balance >= fare) {
  console.log("Payment successful. Enjoy your ride!");
} else if (balance > 0) {
  console.log("Insufficient balance. Please top up.");
} else {
  console.log("Your account balance is zero.");
}
```

### The Ternary Operator (Short `if/else`)
For simple true/false assignments, you can write a one-line conditional:
`condition ? valueIfTrue : valueIfFalse`

```javascript
const age = 20;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status); // Outputs: "Adult"
```

---

## 4. Loops (Repeating Actions)

Loops let you run the same block of code multiple times without copying and pasting.

### The `for` Loop
Best when you know **how many times** you want to repeat an action.

```javascript
// Syntax: for (start; condition; step)
for (let i = 1; i <= 5; i++) {
  console.log("Count is: " + i);
}
// Outputs: Count is: 1, 2, 3, 4, 5
```

### The `while` Loop
Best when you want to keep looping **as long as a condition remains true**. *(Be careful to update your variable inside the loop so it doesn't run forever!)*

```javascript
let battery = 3;

while (battery > 0) {
  console.log("Phone is on. Battery: " + battery + "%");
  battery--; // Decreases battery by 1 each loop
}
console.log("Phone shutting down...");
```

---

## 5. Module 2 Practice Exercise

Write a script in `app.js` to solve these two mini-challenges:

1. **Grade Checker:** Create a `const` variable `marks = 78`. Write an `if / else if / else` statement that logs:
   * `"Grade: A"` if marks are `80` or above.
   * `"Grade: B"` if marks are between `60` and `79`.
   * `"Grade: C"` for anything below `60`.
2. **Even Number Counter:** Write a `for` loop that counts from `1` to `10`, and uses the modulus operator (`%`) inside an `if` statement to print **only the even numbers** (`2, 4, 6, 8, 10`). *(Hint: A number is even if `i % 2 === 0`.)*

### Solution (Try it yourself first!):
```javascript
// 1. Grade Checker
const marks = 78;

if (marks >= 80) {
  console.log("Grade: A");
} else if (marks >= 60) {
  console.log("Grade: B");
} else {
  console.log("Grade: C");
}

// 2. Even Number Counter
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    console.log(i);
  }
}
```
