# JavaScript Crash Course — Module 4: Arrays & Objects

**Module Goal:** Learn how to store, organize, and manipulate collections of data using Arrays (ordered lists) and Objects (labeled records).

---

## 1. Arrays (Ordered Lists)

An **Array** stores multiple values inside a single variable using square brackets `[]`. JavaScript arrays are **zero-indexed**, meaning the first item is always at position `0`.

```javascript
const fruits = ["Mango", "Banana", "Avocado", "Pineapple"];

// Accessing items by index
console.log(fruits[0]); // Outputs: "Mango"
console.log(fruits[2]); // Outputs: "Avocado"

// Checking how many items are in the array
console.log(fruits.length); // Outputs: 4

// Updating an item
fruits[1] = "Passion";
console.log(fruits); // ["Mango", "Passion", "Avocado", "Pineapple"]
```

---

## 2. Essential Array Methods

JavaScript gives arrays built-in tools (methods) to add, remove, and transform data easily.

### Adding & Removing Items

| Method | What It Does | Example |
| :--- | :--- | :--- |
| `.push(item)` | Adds an item to the **end** | `fruits.push("Orange")` |
| `.pop()` | Removes the **last** item | `fruits.pop()` |
| `.unshift(item)` | Adds an item to the **start** | `fruits.unshift("Guava")` |
| `.shift()` | Removes the **first** item | `fruits.shift()` |
| `.includes(item)` | Checks if item exists (`true`/`false`) | `fruits.includes("Mango")` |

### Looping & Transforming Arrays (Modern Essentials)
1. **`.forEach()`** — Runs a function once for every item in the list.
   ```javascript
   const names = ["Amina", "Kevin", "Zainab"];
   names.forEach((name) => {
     console.log(`Jambo, ${name}!`);
   });
   ```
2. **`.map()`** — Creates a **new array** by transforming every item.
   ```javascript
   const prices =;
   const discounted = prices.map((price) => price * 0.9);
   console.log(discounted); // [90, 180, 270]
   ```
3. **`.filter()`** — Creates a **new array** containing only items that pass a test.
   ```javascript
   const scores =;
   const passing = scores.filter((score) => score >= 60);
   console.log(passing); // [82, 90, 76]
   ```

---

## 3. Objects (Key-Value Pairs)

While arrays are great for lists, **Objects** describe a single item with multiple properties using curly braces `{}` and `key: value` pairs.

```javascript
const student = {
  fullName: "David Ochieng",
  age: 22,
  course: "Software Development",
  isEnrolled: true,
  skills: ["HTML", "CSS", "JavaScript"]
};

// Accessing properties (Dot notation is preferred)
console.log(student.fullName);   // Outputs: "David Ochieng"
console.log(student.skills[2]);  // Outputs: "JavaScript"

// Updating and adding new properties
student.age = 23;
student.city = "Nairobi";
```

---

## 4. Combining Arrays and Objects

In real-world web apps, data almost always comes as an **Array of Objects** (e.g., a list of products, users, or transactions).

```javascript
const products = [
  { name: "Laptop", price: 45000, inStock: true },
  { name: "Mouse", price: 1200, inStock: true },
  { name: "Monitor", price: 18000, inStock: false }
];

// Access the second product's name
console.log(products[1].name); // Outputs: "Mouse"

// Filter only products that are currently in stock
const availableProducts = products.filter((item) => item.inStock === true);
console.log(availableProducts);
```

---

## 5. Module 4 Practice Exercise

Write a script in `app.js` to complete these two tasks:

1. **Matatu Route Array:** Create an array called `stops` with `"CBD"`, `"Pangani"`, and `"Muthaiga"`. Add `"Kariobangi"` to the end using `.push()`, then log the total number of stops using `.length`.
2. **User Profile Object:** Create an object called `user` with `username`, `email`, and `points` (set to `50`). Add `25` to `user.points`, then print a template literal sentence: `"User [username] has [points] points."`

### Solution (Try it yourself first!):
```javascript
// 1. Matatu Route Array
const stops = ["CBD", "Pangani", "Muthaiga"];
stops.push("Kariobangi");

console.log(stops);        // ["CBD", "Pangani", "Muthaiga", "Kariobangi"]
console.log(stops.length); // Outputs: 4

// 2. User Profile Object
const user = {
  username: "dev_njeri",
  email: "njeri@example.com",
  points: 50
};

user.points += 25;
console.log(`User ${user.username} has ${user.points} points.`);
```
