
JavaScript : JavaScript (often abbreviated as JS) is a high-level, interpreted programming language that is primarily used to make web pages interactive, dynamic, and functional.

Primitive data Types (single values)

string → "hello", 'abc'

number → 42, 3.14

boolean → true, false

null → intentional empty value

undefined → variable declared but not assigned

symbol → unique identifiers

bigint → very large integers

let name = "Shaik";   // string
let age = 25;         // number
let active = true;    // boolean
let score = null;     // null
let x;                // undefined

Non-Primitive data Types:

Objects & Arrays
Objects
const user = {
  id: 1,
  name: "Shaik",
  active: true
};

console.log(user.name); 

Arrays
const nums = [1, 2, 3];
const names = ["Ali", "Zara", "Shaik"];

What is a Function?

A function in JavaScript is a block of code designed to perform a task.
It can take inputs (parameters), process them, and return an output (return value).

function greet(name) {
  return "Hello, " + name;
}

console.log(greet("Shaik")); // Hello, Shaik

Let vs Const :

let
1.It is mutable. We can change after assigning a value.
2.It is block scoped. We cannot access it outside the block.
3.It can be used without initialization. Ex : let a; 

const
1.It is immutable. We cannot change after assigning.
2.It is also block scoped.
3.It can't be used without initialization.
4.We can push and pop operations in arrays in const but cannot reassign.

var
1.var is the old way to declare variables in JavaScript.
2.var is block scope.
3.var cannot be redeclared.

What is a Class?

A class in JavaScript is a blueprint for creating objects with properties and methods.
It was introduced in ES6 (2015) as a cleaner way to work with objects & prototypes.

class Person {
  constructor(name, age) {
    this.name = name; // property
    this.age = age;
  }

  // method
  greet() {
    return `Hello, my name is ${this.name} and I am ${this.age} years old.`;
  }
}

const p1 = new Person("Shaik", 25);
console.log(p1.greet());
// Hello, my name is Shaik and I am 25 years old.

The DOM is a programming interface that allows JavaScript to access, modify, add, or remove HTML elements on a web page.

🔹 Accessing DOM Elements
1️⃣ By ID
document.getElementById("title");

2️⃣ By Class
document.getElementsByClassName("box");

3️⃣ By Tag
document.getElementsByTagName("p");

4️⃣ Modern (Most Used) ⭐
document.querySelector("#title");      // single element
document.querySelectorAll(".box");     // multiple elements

🔹 Changing Content
Change text
element.textContent = "New Text";

Change HTML
element.innerHTML = "<b>Hello</b>";

🔹 Changing Styles
element.style.color = "red";
element.style.fontSize = "20px";

🔹 Handling Events
button.addEventListener("click", () => {
  alert("Button clicked!");
});


Common events:

-click

-input

-submit

-mouseover

-keydown

➡️ Arrow Functions in JavaScript (ES6)

An arrow function is a shorter, cleaner way to write functions in JavaScript, introduced in ES6, with different this behavior compared to normal functions.

1️⃣ Normal Function vs Arrow Function
// Normal function
function add(a, b) {
  return a + b;
}

// Arrow function
const add = (a, b) => a + b;

2️⃣ Single Parameter (No brackets needed)
const square = x => x * x;

3️⃣ No Parameters
const greet = () => console.log("Hello");

4️⃣ Implicit Return (Important)
const double = n => n * 2;


✔ return keyword not required
❌ Only works for single expression

5️⃣ Returning an Object (Common Mistake ❗)
const user = () => ({ name: "Shaik", age: 25 });


✔ Object must be wrapped in ()


Destructuring is a JavaScript feature that allows you to unpack values from arrays or properties from objects into separate variables in a concise and readable way.

👉 In simple words:
Destructuring lets you take data out of arrays or objects and store it directly into variables.

What is a Promise?

Promises are a very important concept in JavaScript, especially for handling asynchronous code (like API calls, file reading, timers, etc.).

A Promise in JavaScript is an object that represents the eventual completion (or failure) of an asynchronous operation.

Think of it like:
👉 “I promise to give you a value in the future (success or failure).”

🔹 Promise States

A promise can be in one of 3 states:

Pending → Initial state, neither fulfilled nor rejected.

Fulfilled → Operation completed successfully (resolve).

Rejected → Operation failed (reject).

const myPromise = new Promise((resolve, reject) => {
  let success = true;

  if (success) {
    resolve("✅ Operation successful!");
  } else {
    reject("❌ Operation failed!");
  }
});


Consuming a Promise

We use .then() (for success) and .catch() (for error).

myPromise
  .then(result => {
    console.log(result); // ✅ Operation successful!
  })
  .catch(error => {
    console.log(error); // ❌ Operation failed!
  })
  .finally(() => {
    console.log("Promise finished (success or failure).");
  });

Solution: async & await

async/await makes asynchronous code look like synchronous code.

async → makes a function return a Promise.

await → pauses execution until a Promise resolves or rejects.

async function getData() {
  console.log("Fetching...");        // 1️⃣ Prints immediately

  const result = await fetchData();  // 2️⃣ Pauses here until fetchData() finishes

  console.log(result);               // 3️⃣ Prints only AFTER fetchData resolves
  console.log("Done!");              // 4️⃣ Prints right after result
}

JavaScript modules allow you to split code into multiple files and reuse functionality using export and import.

🔹 What is a Module?

A module is a JavaScript file that exports code and can be imported into another file.

✔ Each file is its own scope
✔ Prevents global variable pollution
✔ Makes code clean & maintainable

🔹 1️⃣ Named Export

Export multiple values from a file.

📁 math.js
export const add = (a, b) => a + b;
export const sub = (a, b) => a - b;

📁 app.js
import { add, sub } from "./math.js";

add(2, 3);
sub(5, 2);

🔹 2️⃣ Default Export

Export only one main value from a file.

📁 greet.js
export default function greet(name) {
  return `Hello ${name}`;
}

📁 app.js
import greet from "./greet.js";

greet("Shaik");


📌 You can rename default imports freely

🔹 3️⃣ Export at Bottom
const mul = (a, b) => a * b;
const div = (a, b) => a / b;

export { mul, div };

🔹 4️⃣ Rename While Importing
import { add as sum } from "./math.js";

sum(2, 3);

🔹 5️⃣ Import Everything
import * as math from "./math.js";

math.add(2, 3);

🔹 7️⃣ Modules in Browser (Important ❗)
<script type="module" src="app.js"></script>


✔ Enables import / export
✔ Uses strict mode automatically

🔹 8️⃣ Modules in React (Everywhere)
import React from "react";
import Header from "./Header";
import { useState } from "react";

🔹 Common Mistakes ❌

Forgetting .js extension (browser)

Using export default multiple times

Mixing require() with import 

🔹 Optional Chaining (?.)
✅ What is Optional Chaining?

Optional chaining allows you to safely access nested properties without causing an error if a value is null or undefined.

Instead of crashing, it returns undefined.

❌ Without Optional Chaining
const user = {};

console.log(user.profile.name); 
// ❌ TypeError: Cannot read properties of undefined

✅ With Optional Chaining
console.log(user.profile?.name); 
// undefined (no error)

🔹 Optional Chaining with Methods
user.getName?.();


✔ Calls method only if it exists

🔹 Optional Chaining with Arrays
user.skills?.[0];

🔹 Optional Chaining with Function Call
callback?.();

❗ Important Rules

Works only for null or undefined

❌ Does NOT work for other falsy values (0, "", false)

❌ Cannot be used on the left side of assignment

user?.name = "Shaik"; // ❌ Error

⭐ Interview One-Liner

Optional chaining prevents runtime errors when accessing nested properties by returning undefined instead of throwing an error.

🔹 Truthy and Falsy Values
✅ What are Truthy / Falsy?

In JavaScript, values are automatically converted to true or false in conditions.

❌ Falsy Values (ONLY 6)
false
0
-0
""        // empty string
null
undefined
NaN


👉 Everything else is truthy

✅ Truthy Values Examples
"0"
"false"
[]
{}
42
-1

🔹 Example in if Condition
if ("hello") {
  console.log("Truthy");
}

if (0) {
  console.log("Won't run");
}

🔹 Optional Chaining + Truthy/Falsy (Real Use)
if (user?.profile?.isActive) {
  console.log("User is active");
}


✔ Safe
✔ Clean
✔ No crashes

🔹 Common Interview Traps ❗
❓ Is empty array falsy?
if ([]) console.log("Yes");


✔ Truthy

❓ Difference between || and ??
let count = 0;

count || 10;  // 10 ❌ (0 is falsy)
count ?? 10;  // 0 ✅ (only null/undefined)


📌 Use Nullish Coalescing (??) with optional chaining

🔹 Best Practice (Modern JS)
const city = user?.address?.city ?? "Not provided";

🔹 Final Interview Summary ⭐

?. → safe property access

Falsy values → false, 0, "", null, undefined, NaN

?? → handles null & undefined only

Optional chaining prevents crashes

