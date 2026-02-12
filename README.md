# 📘 JavaScript — Complete Guide: From Basics to Expert

> **Author:** Kartik  
> **Goal:** Master every JavaScript concept with deep explanations, syntax, and real-world examples.  
> **Format:** Each topic includes — Explanation → Syntax → 3 Examples (Easy / Medium / Complex)

---

## 📑 Table of Contents

1. [Variables & Data Types](#1--variables--data-types)
2. [Type Conversion & Operations](#2--type-conversion--operations)
3. [Comparison Operators](#3--comparison-operators)
4. [Strings](#4--strings)
5. [Numbers & Math](#5--numbers--math)
6. [Dates](#6--dates)
7. [Arrays](#7--arrays)
8. [Objects](#8--objects)
9. [Functions](#9--functions)
10. [Scope & Hoisting](#10--scope--hoisting)
11. [Control Flow](#11--control-flow)
12. [Iterations & Loops](#12--iterations--loops)
13. [DOM Manipulation](#13--dom-manipulation)
14. [Events](#14--events)
15. [Asynchronous JavaScript](#15--asynchronous-javascript)
16. [OOP — Object-Oriented Programming](#16--oop--object-oriented-programming)
17. [Closures](#17--closures)
18. [Error Handling](#18--error-handling)
19. [Modules (ES Modules)](#19--modules-es-modules)
20. [Regular Expressions (RegExp)](#20--regular-expressions-regexp)
21. [Destructuring (Advanced)](#21--destructuring-advanced)
22. [Advanced JavaScript](#22--advanced-javascript)
23. [Browser APIs](#23--browser-apis)
24. [Design Patterns](#24--design-patterns)
25. [Performance & Optimization](#25--performance--optimization)

---

## 1. ✅ Variables & Data Types

### 1.1 What are Variables?

Variables are named containers that store data values in memory.
Think of them like labeled boxes — you put a value inside, and the label (variable name) lets you access it later.
JavaScript provides three keywords to declare variables: `var`, `let`, and `const`, each with different scoping and reassignment rules.

**Syntax:**

```javascript
var variableName = value; // Function-scoped, hoisted, can be redeclared
let variableName = value; // Block-scoped, not hoisted usably, can be reassigned
const variableName = value; // Block-scoped, not hoisted usably, CANNOT be reassigned
```

**🟢 Easy Example — Declaring variables**

```javascript
// Aim: Understand the basic difference between var, let, and const

// 'const' creates a variable whose value cannot be changed after assignment.
// Use const when the value should never change (like an ID).
const accountId = 12345;

// 'let' creates a variable that CAN be reassigned later.
// Use let when the value might change during the program.
let accountEmail = "kartik@gmail.com";

// 'var' is the old way of declaring variables. It is function-scoped, not block-scoped.
// Avoid using var in modern JavaScript — prefer let or const.
var accountPassword = "12345";

// Assigning without any keyword creates a global variable — this is BAD practice.
// It pollutes the global scope and can cause bugs in larger programs.
accountCity = "Surat";

// A variable declared but not assigned has the value 'undefined'.
let accountState;

// console.table displays data in a nice table format in the console.
console.table([
  accountId,
  accountEmail,
  accountPassword,
  accountCity,
  accountState,
]);
```

**🟡 Medium Example — Reassignment and const restriction**

```javascript
// Aim: Show that const prevents reassignment but let and var allow it

const PI = 3.14159;
let score = 100;
var level = 1;

// This works fine — let allows reassignment
score = 200;
console.log("Score updated to:", score); // 200

// This also works — var allows reassignment
level = 2;
console.log("Level updated to:", level); // 2

// This will throw a TypeError at runtime!
// Once a const variable is assigned, you CANNOT change its value.
// Uncomment the line below to see the error:
// PI = 3.14;  // TypeError: Assignment to constant variable

// IMPORTANT: const only prevents reassignment of the variable itself.
// If the value is an object or array, you CAN still modify its properties.
const user = { name: "Kartik" };
user.name = "Aryan"; // This works! We changed a property, not the variable.
console.log(user.name); // "Aryan"
```

**🔴 Complex Example — var vs let in loops (hoisting behavior)**

```javascript
// Aim: Demonstrate why 'var' in loops causes unexpected behavior

// PROBLEM with var: var is function-scoped, so the loop variable 'i'
// is shared across all iterations. By the time setTimeout runs,
// the loop has already finished and 'i' is 3.
console.log("Using var:");
for (var i = 0; i < 3; i++) {
  setTimeout(function () {
    console.log("var i =", i); // Prints: 3, 3, 3 (all same!)
  }, 100);
}

// SOLUTION with let: let is block-scoped, so each iteration of the loop
// gets its own separate copy of 'j'. When setTimeout runs, each callback
// remembers its own 'j' value from that specific iteration.
console.log("Using let:");
for (let j = 0; j < 3; j++) {
  setTimeout(function () {
    console.log("let j =", j); // Prints: 0, 1, 2 (correct!)
  }, 200);
}

// This is one of the most important reasons to use 'let' instead of 'var'.
// Understanding this requires knowledge of closures and scope, which we
// will cover in later sections.
```

---

### 1.2 Data Types — Primitive vs Reference

JavaScript is a dynamically typed language, meaning you don't need to specify the type of a variable — the engine figures it out automatically at runtime.
There are two main categories of data types: **Primitive** (stored in Stack memory as direct values) and **Reference/Non-Primitive** (stored in Heap memory as references).
Understanding this distinction is critical because it affects how values are copied, compared, and passed to functions.

**7 Primitive Types:**

| Type        | Example                  | Description                          |
| ----------- | ------------------------ | ------------------------------------ |
| `Number`    | `42`, `3.14`             | Integers and decimals (64-bit float) |
| `String`    | `"Hello"`, `'World'`     | Text enclosed in quotes              |
| `Boolean`   | `true`, `false`          | Logical true or false                |
| `null`      | `null`                   | Intentional absence of value         |
| `undefined` | `undefined`              | Variable declared but not assigned   |
| `Symbol`    | `Symbol("id")`           | Unique and immutable identifier      |
| `BigInt`    | `123456789012345678901n` | Integers larger than Number limit    |

**3 Reference Types:**

| Type       | Example              | Description            |
| ---------- | -------------------- | ---------------------- |
| `Object`   | `{ name: "Kartik" }` | Key-value pairs        |
| `Array`    | `[1, 2, 3]`          | Ordered list of values |
| `Function` | `function() {}`      | Reusable block of code |

**Syntax — `typeof` operator:**

```javascript
typeof value; // Returns a string indicating the type
```

**🟢 Easy Example — Checking types of all primitives**

```javascript
// Aim: Learn typeof for every primitive type

const score = 100; // Number
const price = 99.99; // Number (JS doesn't separate int/float)
const name = "Kartik"; // String
const isLoggedIn = true; // Boolean
const emptyValue = null; // null — intentional "nothing"
let notAssigned; // undefined — not yet given a value
const uniqueId = Symbol("id"); // Symbol — always unique
const bigNum = 9007199254740991n; // BigInt — for very large numbers

console.log(typeof score); // "number"
console.log(typeof price); // "number"
console.log(typeof name); // "string"
console.log(typeof isLoggedIn); // "boolean"
console.log(typeof emptyValue); // "object" ← This is a famous JS bug!
console.log(typeof notAssigned); // "undefined"
console.log(typeof uniqueId); // "symbol"
console.log(typeof bigNum); // "bigint"

// NOTE: typeof null returns "object" — this is a historical bug in JavaScript
// that was never fixed for backward compatibility. null is NOT an object.
```

**🟡 Medium Example — Stack vs Heap memory behavior**

```javascript
// Aim: Understand how primitives (Stack) and references (Heap) behave differently

// PRIMITIVES are stored in the STACK.
// When you copy a primitive, you get a completely independent copy.
let originalScore = 100;
let copiedScore = originalScore; // A new copy is made in Stack
copiedScore = 200;

console.log("Original:", originalScore); // 100 — unchanged!
console.log("Copied:", copiedScore); // 200 — only copy changed

// REFERENCES are stored in the HEAP.
// When you "copy" a reference type, you copy the REFERENCE (address), not the value.
// Both variables now point to the SAME object in memory.
let originalUser = { name: "Kartik", age: 21 };
let copiedUser = originalUser; // Only the reference is copied, NOT the object
copiedUser.name = "Aryan";

console.log("Original:", originalUser.name); // "Aryan" — CHANGED! Both point to same object
console.log("Copied:", copiedUser.name); // "Aryan"

// This is why understanding Stack vs Heap is critical.
// To create a truly independent copy of an object, you need techniques like
// spread operator {...obj} or structuredClone(obj).
```

**🔴 Complex Example — Symbol uniqueness and NaN quirks**

```javascript
// Aim: Explore tricky data type behaviors that confuse beginners

// SYMBOLS: Even if two symbols have the same description, they are NEVER equal.
// Symbols are guaranteed to be unique. This makes them perfect for object keys
// where you don't want accidental name collisions.
const id1 = Symbol("123");
const id2 = Symbol("123");
console.log(id1 === id2); // false — every Symbol is unique!

// NaN (Not a Number) — the most confusing value in JavaScript.
// NaN is the result of invalid math operations.
console.log(typeof NaN); // "number" — yes, "Not a Number" is a number type!
console.log(NaN === NaN); // false — NaN is NOT equal to itself!
console.log(isNaN("hello")); // true — but this is unreliable (converts string first)
console.log(Number.isNaN(NaN)); // true — this is the correct way to check
console.log(Number.isNaN("hello")); // false — doesn't convert, much more reliable

// Deep Copy vs Shallow Copy
const original = { name: "Kartik", address: { city: "Surat" } };
const shallowCopy = { ...original }; // Spread only copies ONE level deep
shallowCopy.address.city = "Mumbai";
console.log(original.address.city); // "Mumbai" — nested object was NOT copied!

// structuredClone creates a TRUE deep copy (ES2022+)
const original2 = { name: "Kartik", address: { city: "Surat" } };
const deepCopy = structuredClone(original2);
deepCopy.address.city = "Delhi";
console.log(original2.address.city); // "Surat" — original is safe!
```

---

## 2. ✅ Type Conversion & Operations

### 2.1 Type Conversion (Type Casting)

Type conversion is the process of changing a value from one data type to another.
JavaScript performs two kinds of type conversion: **Explicit** (you do it manually using functions like `Number()`, `String()`, `Boolean()`) and **Implicit** (JavaScript does it automatically behind the scenes, called **coercion**).
Understanding type conversion is crucial because unexpected coercion is the #1 source of bugs for JS beginners.

**Syntax:**

```javascript
Number(value); // Convert to number
String(value); // Convert to string
Boolean(value); // Convert to boolean
parseInt(str); // Parse integer from string
parseFloat(str); // Parse float from string
```

**🟢 Easy Example — Explicit type conversion**

```javascript
// Aim: Learn how to manually convert between types

// String to Number conversion
let score = "33";
let scoreInNumber = Number(score);
console.log(typeof scoreInNumber); // "number"
console.log(scoreInNumber); // 33

// Conversion rules for Number():
// "33"     → 33        (numeric string converts normally)
// "33abc"  → NaN       (cannot parse mixed content)
// true     → 1         (boolean true = 1)
// false    → 0         (boolean false = 0)
// null     → 0         (null becomes zero)
// undefined → NaN      (undefined cannot become a number)

// Number to Boolean conversion
let isLoggedIn = 1;
let booleanValue = Boolean(isLoggedIn);
console.log(booleanValue); // true

// Falsy values (become false): 0, "", null, undefined, NaN, false
// Truthy values (become true): everything else, including "0", " ", [], {}

// parseInt vs Number — parseInt is more forgiving
console.log(Number("42px")); // NaN — Number() rejects mixed content
console.log(parseInt("42px")); // 42  — parseInt extracts the number part
console.log(parseFloat("3.14m")); // 3.14 — parseFloat handles decimals
```

**🟡 Medium Example — Implicit coercion traps**

```javascript
// Aim: Understand JavaScript's automatic type conversion (coercion)

// The + operator with strings triggers STRING concatenation, not addition.
// If ANY operand is a string, JS converts the other to string too.
console.log("1" + 2); // "12"  — number 2 becomes string "2"
console.log(1 + "2"); // "12"  — number 1 becomes string "1"
console.log("1" + 2 + 2); // "122" — left to right: "1"+2="12", then "12"+2="122"
console.log(1 + 2 + "2"); // "32"  — left to right: 1+2=3, then 3+"2"="32"

// Other arithmetic operators (-, *, /) ALWAYS convert to numbers.
console.log("6" - 2); // 4     — string "6" becomes number 6
console.log("6" * 2); // 12    — string "6" becomes number 6
console.log("6" / 2); // 3     — string "6" becomes number 6

// The unary + operator converts to number (shorthand for Number())
console.log(+true); // 1
console.log(+""); // 0
console.log(+"42"); // 42
console.log(+null); // 0
console.log(+undefined); // NaN

// Boolean coercion in conditions
if ("") console.log("Won't print"); // empty string is falsy
if ("hello") console.log("Will print"); // non-empty string is truthy
if (0) console.log("Won't print"); // 0 is falsy
if ([]) console.log("Will print"); // empty array is truthy!
```

**🔴 Complex Example — All operators and modern assignment operators**

```javascript
// Aim: Master all operators including ES2021 features

// ARITHMETIC OPERATORS
let a = 10,
  b = 3;
console.log(a + b); // 13 — Addition
console.log(a - b); // 7  — Subtraction
console.log(a * b); // 30 — Multiplication
console.log(a / b); // 3.333... — Division
console.log(a % b); // 1  — Modulus (remainder)
console.log(a ** b); // 1000 — Exponentiation (10^3)

// PREFIX vs POSTFIX increment
let x = 5;
console.log(x++); // 5 — returns current value, THEN increments
console.log(x); // 6 — now x is 6
console.log(++x); // 7 — increments FIRST, then returns new value

// NULLISH COALESCING (??) — returns right side ONLY if left is null/undefined
let userInput = null;
let defaultName = userInput ?? "Guest";
console.log(defaultName); // "Guest"

let emptyString = "";
console.log(emptyString ?? "Fallback"); // "" — empty string is NOT null/undefined
console.log(emptyString || "Fallback"); // "Fallback" — || treats "" as falsy

// LOGICAL ASSIGNMENT OPERATORS (ES2021)
let config = { theme: null, lang: "en" };
config.theme ??= "dark"; // Assign "dark" only if theme is null/undefined
config.lang ??= "hi"; // lang is "en" (not null), so no assignment
console.log(config); // { theme: "dark", lang: "en" }

let debug = false;
debug ||= true; // Assign true because debug is falsy (false)
console.log(debug); // true

let features = { darkMode: true };
features.darkMode &&= false; // Assign false because darkMode is truthy
console.log(features.darkMode); // false

// OPTIONAL CHAINING with function calls
const user = { greet: null };
console.log(user.greet?.()); // undefined — doesn't crash even though greet is null
console.log(user.address?.city); // undefined — safe navigation through undefined properties
```

---

## 3. ✅ Comparison Operators

### 3.1 Equality and Relational Comparisons

Comparison operators compare two values and return a boolean (`true` or `false`).
JavaScript has two types of equality: **loose equality (`==`)** which performs type coercion before comparing, and **strict equality (`===`)** which checks both value AND type without any conversion.
Always prefer `===` over `==` to avoid unexpected bugs caused by automatic type conversion.

**Syntax:**

```javascript
a == b; // Loose equality (converts types, then compares)
a === b; // Strict equality (no conversion — type must also match)
a != b; // Loose inequality
a !== b; // Strict inequality
a > b; // Greater than
a >= b; // Greater than or equal
a < b; // Less than
a <= b; // Less than or equal
```

**🟢 Easy Example — == vs ===**

```javascript
// Aim: Understand the critical difference between == and ===

// LOOSE EQUALITY (==): converts types before comparing
console.log(2 == "2"); // true — string "2" is converted to number 2
console.log(0 == false); // true — false is converted to 0
console.log("" == false); // true — both become 0
console.log(null == undefined); // true — special rule: they are equal to each other

// STRICT EQUALITY (===): NO conversion — both type AND value must match
console.log(2 === "2"); // false — number vs string = different types
console.log(0 === false); // false — number vs boolean = different types
console.log("" === false); // false — string vs boolean = different types
console.log(null === undefined); // false — different types

// BEST PRACTICE: Always use === and !== to avoid confusion.
// The only exception is when intentionally checking for null/undefined with ==.
```

**🟡 Medium Example — Quirky null and undefined comparisons**

```javascript
// Aim: Understand why null comparisons behave inconsistently

// null with relational operators (>, <, >=, <=) is converted to 0
console.log(null > 0); // false — (0 > 0) is false
console.log(null == 0); // false — special rule: null only equals undefined
console.log(null >= 0); // true  — (0 >= 0) is true

// This is confusing: null is NOT > 0, NOT == 0, but IS >= 0!
// The reason: == uses special rules (null only equals null or undefined)
// but >=, >, <, <= convert null to number 0 before comparing.

// undefined comparisons — undefined ALWAYS returns false in relational comparisons
console.log(undefined == 0); // false
console.log(undefined > 0); // false — undefined converts to NaN
console.log(undefined < 0); // false — NaN compared to anything is false

// LESSON: Never compare null or undefined with relational operators.
// Use explicit checks: if (value === null) or if (value == null) for null/undefined.
```

**🔴 Complex Example — Object.is(), ternary, and switch**

```javascript
// Aim: Learn advanced comparison tools — Object.is, ternary operator, and switch

// OBJECT.IS() — Even stricter than ===
// It handles two special edge cases that === gets wrong:
console.log(NaN === NaN); // false — === says NaN is not equal to itself
console.log(Object.is(NaN, NaN)); // true — Object.is correctly says it IS the same

console.log(0 === -0); // true — === treats +0 and -0 as equal
console.log(Object.is(0, -0)); // false — Object.is correctly distinguishes them

// TERNARY OPERATOR — shorthand for if/else
// Syntax: condition ? valueIfTrue : valueIfFalse
let age = 18;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status); // "Adult"

// Nested ternary (use sparingly — can be hard to read)
let score = 85;
let grade = score >= 90 ? "A" : score >= 80 ? "B" : score >= 70 ? "C" : "F";
console.log(grade); // "B"

// SWITCH STATEMENT — cleaner than multiple if/else if
let day = new Date().getDay(); // 0=Sun, 1=Mon, ... 6=Sat
switch (day) {
  case 0:
    console.log("Sunday — Rest day!");
    break; // Without break, execution "falls through" to next case
  case 1:
  case 2:
  case 3:
  case 4:
  case 5:
    console.log("Weekday — Work hard!");
    break;
  case 6:
    console.log("Saturday — Party time!");
    break;
  default:
    console.log("Invalid day");
}
// switch uses === (strict equality) internally.
```

[🔝 Back to Table of Contents](#-table-of-contents)

---

## 4. ✅ Strings

### 4.1 String Basics and Template Literals

Strings represent text data in JavaScript. They can be created using single quotes, double quotes, or backticks (template literals).
Template literals (backticks) are the modern preferred way because they support **string interpolation** (embedding variables with `${}`), **multi-line strings**, and **tagged templates**.
Strings in JavaScript are **immutable** — once created, individual characters cannot be changed. Every string method returns a NEW string instead of modifying the original.

**Syntax:**

```javascript
let str1 = "Single quotes";
let str2 = "Double quotes";
let str3 = `Template literal — supports ${variableName} and
multi-line text`;
let str4 = new String("String object"); // Rarely used, creates wrapper object
```

**🟢 Easy Example — String creation and basic methods**

```javascript
// Aim: Learn basic string operations and commonly used methods

const name = "kartik";
const repoCount = 50;

// OLD WAY: String concatenation with + (avoid this)
console.log(name + " has " + repoCount + " repos"); // messy with many variables

// MODERN WAY: Template literals with ${} (always prefer this)
// Template literals allow you to embed expressions directly inside strings.
// They also preserve line breaks and whitespace automatically.
console.log(`Hello, my name is ${name} and I have ${repoCount} repos`);

// String as an object (using new String)
const gameName = new String("kartik-aryan-paresh-vivek");

// Access individual characters using index (0-based)
console.log(gameName[0]); // "k" — first character
console.log(gameName.length); // 24 — total characters

// Common string methods (ALL return new strings, don't modify original)
console.log(gameName.toUpperCase()); // "KARTIK-ARYAN-PARESH-VIVEK"
console.log(gameName.toLowerCase()); // "kartik-aryan-paresh-vivek"
console.log(gameName.indexOf("a")); // 1 — first occurrence of "a"
console.log(gameName.charAt(3)); // "t" — character at index 3
```

**🟡 Medium Example — Slicing, trimming, and replacing**

```javascript
// Aim: Master essential string manipulation methods

const gameName = "kartik-aryan-paresh-vivek";

// SUBSTRING: Extracts a portion of string. Cannot use negative indices.
// substring(startIndex, endIndex) — endIndex is NOT included
const sub = gameName.substring(0, 6);
console.log(sub); // "kartik"

// SLICE: Similar to substring but SUPPORTS negative indices.
// Negative indices count from the end of the string (-1 = last char).
console.log(gameName.slice(0, 6)); // "kartik" — same as substring
console.log(gameName.slice(-5)); // "vivek" — last 5 characters
console.log(gameName.slice(-10, -6)); // "resh" — from 10th-last to 6th-last

// TRIM: Removes whitespace from both ends of a string.
// trimStart() and trimEnd() remove from only one side.
const messyString = "   Hello World!   ";
console.log(messyString.trim()); // "Hello World!"
console.log(messyString.trimStart()); // "Hello World!   "
console.log(messyString.trimEnd()); // "   Hello World!"

// REPLACE: Replaces FIRST occurrence only. Use replaceAll() for all.
const url = "https://kartik.com/kartik%20ahir";
console.log(url.replace("%20", "-")); // replaces first %20 only

// REPLACEALL (ES2021): Replaces ALL occurrences
const text = "foo-bar-baz";
console.log(text.replaceAll("-", " ")); // "foo bar baz"

// SPLIT: Splits string into an array based on a separator
console.log(gameName.split("-")); // ["kartik", "aryan", "paresh", "vivek"]
```

**🔴 Complex Example — Modern string methods and search**

```javascript
// Aim: Learn all modern string search and utility methods

const sentence =
  "JavaScript is the best programming language for web development";

// INCLUDES: Returns true/false if substring exists (case-sensitive)
console.log(sentence.includes("best")); // true
console.log(sentence.includes("Best")); // false — case matters!

// STARTSWITH / ENDSWITH: Check beginning or end of string
console.log(sentence.startsWith("JavaScript")); // true
console.log(sentence.endsWith("development")); // true
console.log(sentence.startsWith("is", 11)); // true — starts checking from index 11

// REPEAT: Creates a new string by repeating N times
const star = "⭐";
console.log(star.repeat(5)); // "⭐⭐⭐⭐⭐"
console.log("Ha".repeat(3)); // "HaHaHa"

// PADSTART / PADEND: Pad string to a target length
// Commonly used for formatting numbers, IDs, timestamps
const orderNumber = "42";
console.log(orderNumber.padStart(6, "0")); // "000042" — pad with zeros
console.log(orderNumber.padEnd(6, "*")); // "42****" — pad at end

// Practical use: masking credit card numbers
const cardNumber = "4532123456789012";
const lastFour = cardNumber.slice(-4);
const masked = lastFour.padStart(cardNumber.length, "*");
console.log(masked); // "************9012"

// AT() method (ES2022): Access characters with negative index support
const str = "Hello";
console.log(str.at(0)); // "H" — same as str[0]
console.log(str.at(-1)); // "o" — last character (can't do this with [])
console.log(str.at(-2)); // "l" — second to last

// Raw strings — String.raw prevents escape sequence processing
console.log(String.raw`Hello\nWorld`); // "Hello\nWorld" — prints \n literally
console.log(`Hello\nWorld`); // Hello
// World — \n creates actual new line
```

[🔝 Back to Table of Contents](#-table-of-contents)

---

## 5. ✅ Numbers & Math

### 5.1 Number Basics

JavaScript uses a single `Number` type for both integers and decimals, based on the IEEE 754 double-precision 64-bit floating-point format.
This means all numbers have a limited precision — approximately 15-17 significant digits. For extremely large integers, JavaScript provides the `BigInt` type.
The `Number` object provides useful methods for formatting, and the `Math` object offers mathematical constants and functions.

**Syntax:**

```javascript
let num = 42;                  // Regular number literal
let num2 = new Number(100);    // Number wrapper object (rarely used)
let big = 9007199254740991n;   // BigInt literal (note the 'n' suffix)
```

**🟢 Easy Example — Number formatting methods**

```javascript
// Aim: Learn how to format numbers for display

const balance = new Number(100);

// toString() — converts number to string
console.log(balance.toString());        // "100"
console.log(typeof balance.toString()); // "string"

// toFixed(digits) — rounds to specified decimal places, returns string
// Commonly used for currency formatting.
console.log(balance.toFixed(2)); // "100.00" — always shows 2 decimals

// toPrecision(significantDigits) — formats to total significant digits
const pi = 123.8966;
console.log(pi.toPrecision(3)); // "124" — 3 significant digits, rounded
console.log(pi.toPrecision(5)); // "123.90" — 5 significant digits

// toLocaleString() — formats with thousand separators based on locale
const amount = 10000000;
console.log(amount.toLocaleString());       // "10,000,000" (US format)
console.log(amount.toLocaleString("en-IN")); // "1,00,00,000" (Indian format)
```

**🟡 Medium Example — Math object methods**

```javascript
// Aim: Use Math object for common mathematical operations

// Math constants
console.log(Math.PI);  // 3.141592653589793
console.log(Math.E);   // 2.718281828459045

// Rounding methods — each rounds differently
console.log(Math.round(4.3));  // 4 — nearest integer
console.log(Math.round(4.7));  // 5 — nearest integer
console.log(Math.ceil(4.1));   // 5 — always rounds UP
console.log(Math.floor(4.9));  // 4 — always rounds DOWN
console.log(Math.trunc(4.9));  // 4 — removes decimal (no rounding)
console.log(Math.trunc(-4.9)); // -4 — just removes decimal part

// Absolute value — removes the negative sign
console.log(Math.abs(-5)); // 5

// Power, Square Root, Cube Root
console.log(Math.pow(2, 8));  // 256 — 2 to the power of 8
console.log(Math.sqrt(144));  // 12  — square root
console.log(Math.cbrt(27));   // 3   — cube root

// Min and Max — find smallest/largest from a set of values
console.log(Math.min(3, 1, 7, 2)); // 1
console.log(Math.max(3, 1, 7, 2)); // 7

// Random number generation
console.log(Math.random()); // 0.0 to 0.999... (never reaches 1)
```

**🔴 Complex Example — Random ranges and floating point issues**

```javascript
// Aim: Generate random numbers in ranges and understand precision issues

// FORMULA: Random integer between min and max (inclusive)
// Math.floor(Math.random() * (max - min + 1)) + min
function getRandomInt(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}
console.log(getRandomInt(10, 20)); // Random number between 10 and 20

// Generate random hex color
function getRandomColor() {
    const hex = Math.floor(Math.random() * 16777215).toString(16);
    return "#" + hex.padStart(6, "0");
}
console.log(getRandomColor()); // e.g., "#a3f2c1"

// FLOATING POINT PRECISION — the most important JS gotcha
console.log(0.1 + 0.2);         // 0.30000000000000004 — NOT 0.3!
console.log(0.1 + 0.2 === 0.3); // false!

// Why? JS uses binary floating point. 0.1 and 0.2 cannot be represented
// exactly in binary, just like 1/3 can't be exact in decimal.

// SOLUTION 1: Use Number.EPSILON for comparison
console.log(Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON); // true

// SOLUTION 2: Work with integers (multiply by 100 for currency)
const price = 10; // Store in cents: $0.10
const tax = 20;   // Store in cents: $0.20
console.log((price + tax) / 100); // 0.3 — correct!

// Number validation methods
console.log(Number.isInteger(42));       // true
console.log(Number.isInteger(42.5));     // false
console.log(Number.isFinite(Infinity));  // false
console.log(Number.isFinite(42));        // true
console.log(Number.isSafeInteger(9007199254740991)); // true (MAX_SAFE_INTEGER)
console.log(Number.isSafeInteger(9007199254740992)); // false — too large!
console.log(Number.MAX_SAFE_INTEGER); // 9007199254740991
```

---

## 6. ✅ Dates

### 6.1 Working with Dates

The `Date` object in JavaScript is used to work with dates and times.
JavaScript stores dates internally as the number of milliseconds since **January 1, 1970 00:00:00 UTC** (called the Unix Epoch or UNIX timestamp).
One important gotcha: months are **0-indexed** in JavaScript (January = 0, December = 11), while days are 1-indexed.

**Syntax:**

```javascript
new Date()                    // Current date and time
new Date(year, month, day)    // Specific date (month is 0-indexed!)
new Date("2023-01-14")        // From ISO string
new Date(milliseconds)        // From Unix timestamp
Date.now()                    // Current timestamp in milliseconds
```

**🟢 Easy Example — Creating and displaying dates**

```javascript
// Aim: Learn different ways to create and display dates

// Current date and time
let now = new Date();
console.log(now);               // Full date object
console.log(now.toString());    // "Thu Feb 12 2026 10:11:54 GMT+0530"
console.log(now.toDateString()); // "Thu Feb 12 2026" — just the date

// Creating specific dates — WARNING: month is 0-indexed!
let date1 = new Date(2023, 0, 14);      // January 14, 2023 (0 = January)
let date2 = new Date(2023, 11, 25);     // December 25, 2023 (11 = December)
let date3 = new Date("2023-01-14");     // ISO format string (always works)
let date4 = new Date("01-14-2023");     // US format (MM-DD-YYYY)

console.log(date1.toDateString()); // "Sat Jan 14 2023"

// Locale-aware formatting
console.log(now.toLocaleString());         // "2/12/2026, 10:11:54 AM"
console.log(now.toLocaleDateString());     // "2/12/2026"
console.log(now.toLocaleTimeString());     // "10:11:54 AM"
```

**🟡 Medium Example — Getting and setting date components**

```javascript
// Aim: Extract and modify individual parts of a date

let date = new Date();

// GETTER methods — extract parts of the date
console.log("Year:", date.getFullYear());    // 2026
console.log("Month:", date.getMonth() + 1);  // 1-12 — add 1 because months are 0-indexed
console.log("Date:", date.getDate());        // 1-31 — day of month
console.log("Day:", date.getDay());          // 0-6 — 0=Sunday, 6=Saturday
console.log("Hours:", date.getHours());      // 0-23
console.log("Minutes:", date.getMinutes());  // 0-59
console.log("Seconds:", date.getSeconds());  // 0-59

// SETTER methods — modify parts of the date
let birthday = new Date();
birthday.setFullYear(2000);
birthday.setMonth(5);     // June (0-indexed)
birthday.setDate(15);
console.log("Birthday:", birthday.toDateString()); // "Thu Jun 15 2000"

// Timestamps — milliseconds since Jan 1, 1970
console.log(Date.now());           // Current timestamp in ms
console.log(date.getTime());       // Timestamp of the date object
console.log(Math.floor(Date.now() / 1000)); // Convert to seconds (Unix timestamp)

// Formatted output with options
let formatted = date.toLocaleString("en-IN", {
    weekday: "long",
    year: "numeric",
    month: "long",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit"
});
console.log(formatted); // "Wednesday, 12 February 2026, 10:11 am"
```

**🔴 Complex Example — Date comparison and calculations**

```javascript
// Aim: Compare dates and calculate differences

// Comparing two dates — compare their timestamps
let startDate = new Date("2026-01-01");
let endDate = new Date("2026-12-31");

if (startDate < endDate) {
    console.log("Start date is before end date"); // This runs
}

// Calculate difference in days between two dates
let diffInMs = endDate.getTime() - startDate.getTime();
let diffInDays = Math.ceil(diffInMs / (1000 * 60 * 60 * 24));
console.log(`Difference: ${diffInDays} days`); // 364 days

// How many days until a future event?
function daysUntil(dateString) {
    const today = new Date();
    const target = new Date(dateString);
    today.setHours(0, 0, 0, 0); // Reset time to midnight for accurate day count
    target.setHours(0, 0, 0, 0);
    const diffMs = target - today;
    return Math.ceil(diffMs / (1000 * 60 * 60 * 24));
}
console.log(`Days until New Year: ${daysUntil("2027-01-01")}`);

// Intl.DateTimeFormat — modern internationalization API
const intlDate = new Intl.DateTimeFormat("en-IN", {
    dateStyle: "full",
    timeStyle: "short"
}).format(new Date());
console.log(intlDate); // "Thursday, 12 February 2026 at 10:11 am"

// Relative time formatting (ES2020) — "3 days ago", "in 2 hours"
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
console.log(rtf.format(-1, "day"));   // "yesterday"
console.log(rtf.format(2, "hour"));   // "in 2 hours"
console.log(rtf.format(-3, "week"));  // "3 weeks ago"
```

---

## 7. ✅ Arrays

### 7.1 Array Basics and Methods

Arrays are ordered, indexed collections of values. They can hold any type of data (numbers, strings, objects, even other arrays).
Arrays in JavaScript are **objects** internally (typeof [] returns "object"), and they are **zero-indexed** — the first element is at index 0.
Arrays are **mutable** — most methods modify the original array. However, ES2023 introduced immutable alternatives like `toSorted()`, `toReversed()`, etc.

**Syntax:**

```javascript
let arr1 = [1, 2, 3];              // Array literal (preferred)
let arr2 = new Array(1, 2, 3);     // Array constructor
let arr3 = Array.of(1, 2, 3);      // Creates array from arguments
let arr4 = Array.from("hello");    // Creates array from iterable
```

**🟢 Easy Example — Basic array operations**

```javascript
// Aim: Learn fundamental array methods (add, remove, search)

const fruits = ["Apple", "Banana", "Cherry"];

// ADDING elements
fruits.push("Date");          // Add to END → ["Apple","Banana","Cherry","Date"]
fruits.unshift("Avocado");    // Add to START → ["Avocado","Apple","Banana","Cherry","Date"]

// REMOVING elements
fruits.pop();                 // Remove from END → returns "Date"
fruits.shift();               // Remove from START → returns "Avocado"

// SEARCHING
console.log(fruits.includes("Banana"));  // true — checks if element exists
console.log(fruits.indexOf("Cherry"));   // 2 — returns index, or -1 if not found

// JOIN — converts array to string with separator
console.log(fruits.join(" | ")); // "Apple | Banana | Cherry"
console.log(typeof fruits.join()); // "string" — join returns a string

// SLICE vs SPLICE — the most confusing pair!
const nums = [0, 1, 2, 3, 4, 5];

// slice(start, end) — extracts WITHOUT modifying original
const sliced = nums.slice(1, 4);
console.log(sliced); // [1, 2, 3] — end index NOT included
console.log(nums);   // [0, 1, 2, 3, 4, 5] — original unchanged!

// splice(start, deleteCount) — extracts AND MODIFIES original
const spliced = nums.splice(1, 3);
console.log(spliced); // [1, 2, 3] — removed elements
console.log(nums);    // [0, 4, 5] — original is modified!
```

**🟡 Medium Example — Merging, flattening, and converting arrays**

```javascript
// Aim: Master array combination and transformation methods

// CONCAT — merge arrays (non-destructive, returns new array)
const marvel = ["Spider-Man", "Iron Man"];
const dc = ["Batman", "Superman"];
const all = marvel.concat(dc);
console.log(all); // ["Spider-Man", "Iron Man", "Batman", "Superman"]

// SPREAD OPERATOR — modern alternative to concat (preferred)
const allHeroes = [...marvel, ...dc, "Deadpool"];
console.log(allHeroes); // ["Spider-Man","Iron Man","Batman","Superman","Deadpool"]

// FLAT — flattens nested arrays to specified depth
const nested = [1, 2, [3, 4], [5, [6, 7, [8]]]];
console.log(nested.flat(1));        // [1,2,3,4,5,[6,7,[8]]] — 1 level deep
console.log(nested.flat(2));        // [1,2,3,4,5,6,7,[8]] — 2 levels deep
console.log(nested.flat(Infinity)); // [1,2,3,4,5,6,7,8] — completely flat

// Array.isArray — reliably check if something is an array
console.log(Array.isArray([1,2,3]));     // true
console.log(Array.isArray("hello"));     // false
console.log(typeof [1,2,3]);            // "object" — not helpful!

// Array.from — create array from iterable or array-like object
console.log(Array.from("Hello"));       // ["H","e","l","l","o"]
console.log(Array.from({length: 5}, (_, i) => i * 2)); // [0,2,4,6,8]
// Note: Array.from({name: "K"}) returns [] — plain objects need special handling

// Array.of — creates array from arguments (unlike Array constructor)
console.log(Array.of(5));     // [5] — one element with value 5
console.log(new Array(5));    // [empty × 5] — 5 empty slots! Confusing!
```

**🔴 Complex Example — find, sort, every, some, and modern methods**

```javascript
// Aim: Learn advanced array methods for searching, sorting, and immutable ops

const users = [
    { name: "Kartik", age: 21 },
    { name: "Aryan", age: 18 },
    { name: "Paresh", age: 25 },
    { name: "Vivek", age: 20 }
];

// FIND — returns FIRST element that matches the condition
const adult = users.find(user => user.age >= 21);
console.log(adult); // { name: "Kartik", age: 21 }

// FINDINDEX — returns INDEX of first matching element
const index = users.findIndex(user => user.name === "Paresh");
console.log(index); // 2

// SOME — returns true if AT LEAST ONE element passes the test
console.log(users.some(u => u.age >= 25)); // true (Paresh)

// EVERY — returns true if ALL elements pass the test
console.log(users.every(u => u.age >= 18)); // true (all are 18+)

// SORT — sorts IN PLACE (mutates original array!)
// Default sort converts to strings — BAD for numbers
const numbers = [40, 100, 1, 5, 25];
numbers.sort(); // [1, 100, 25, 40, 5] — WRONG! Sorted as strings!
numbers.sort((a, b) => a - b); // [1, 5, 25, 40, 100] — correct numeric sort
// If a - b is negative, a comes first; positive, b comes first; 0, no change

// Sort objects by age
users.sort((a, b) => a.age - b.age);
console.log(users[0].name); // "Aryan" (youngest)

// ES2023 IMMUTABLE METHODS — don't modify original
const original = [3, 1, 2];
const sorted = original.toSorted((a, b) => a - b);
console.log(original); // [3, 1, 2] — unchanged!
console.log(sorted);   // [1, 2, 3] — new sorted array

const reversed = original.toReversed();
console.log(original); // [3, 1, 2] — unchanged!
console.log(reversed); // [2, 1, 3] — new reversed array

// AT() — access elements with negative index
const arr = [10, 20, 30, 40];
console.log(arr.at(0));    // 10
console.log(arr.at(-1));   // 40 — last element
console.log(arr.at(-2));   // 30 — second-to-last

// ARRAY DESTRUCTURING
const [first, second, ...rest] = [10, 20, 30, 40, 50];
console.log(first);  // 10
console.log(second); // 20
console.log(rest);   // [30, 40, 50] — rest collects remaining
```

---
## 8. ✅ Objects

### 8.1 Object Fundamentals

Objects are collections of **key-value pairs** where keys are strings (or Symbols) and values can be anything.
They are the foundation of JavaScript — almost everything in JS is an object (arrays, functions, dates, etc.).
Objects are stored in **Heap memory** and variables hold a **reference** to them, not the actual data.

**Syntax:**

```javascript
const obj1 = {}; // Object literal (non-singleton)
const obj2 = new Object(); // Constructor (singleton)
const obj3 = Object.create(proto); // Create with specific prototype
```

**🟢 Easy Example — Creating and accessing objects**

```javascript
// Aim: Learn object creation, access patterns, and Symbol keys

// Symbol keys — guaranteed unique, won't collide with string keys
const mySym = Symbol("key1");

const user = {
  name: "Kartik",
  "full name": "Kartik Ahir", // Keys with spaces need quotes
  [mySym]: "mySymbolValue", // Symbol as key (use [] syntax)
  age: 21,
  isLoggedIn: false,
  hobbies: ["coding", "gaming"],
};

// Dot notation — simple, preferred when key is a valid identifier
console.log(user.name); // "Kartik"

// Bracket notation — required for spaces, variables, or Symbols
console.log(user["full name"]); // "Kartik Ahir"
console.log(user[mySym]); // "mySymbolValue"

// Object.freeze — prevents ALL modifications
const frozen = { name: "Kartik", age: 21 };
Object.freeze(frozen);
frozen.age = 25; // Silently fails (no error, but no change)
frozen.email = "x"; // Cannot add new properties
console.log(frozen.age); // 21 — unchanged

// Adding methods to objects
user.greet = function () {
  console.log(`Hello, I am ${this.name}`);
  // 'this' refers to the object the method is called on
};
user.greet(); // "Hello, I am Kartik"
```

**🟡 Medium Example — Nested objects, spread, and useful methods**

```javascript
// Aim: Work with complex objects, merging, and destructuring

// Nested objects with optional chaining
const company = {
  name: "TechCorp",
  address: {
    city: "Surat",
    state: "Gujarat",
    geo: { lat: 21.17, lng: 72.83 },
  },
};

// Optional chaining (?.) — safe navigation, returns undefined instead of error
console.log(company.address?.city); // "Surat"
console.log(company.address?.zipcode); // undefined (not error)
console.log(company.contact?.phone); // undefined (contact doesn't exist)

// Merging objects — spread operator (preferred modern way)
const defaults = { theme: "light", lang: "en" };
const userPrefs = { theme: "dark", fontSize: 16 };
const config = { ...defaults, ...userPrefs }; // Later values override earlier
console.log(config); // { theme: "dark", lang: "en", fontSize: 16 }

// Object.keys, Object.values, Object.entries
console.log(Object.keys(config)); // ["theme", "lang", "fontSize"]
console.log(Object.values(config)); // ["dark", "en", 16]
console.log(Object.entries(config)); // [["theme","dark"],["lang","en"],["fontSize",16]]

// hasOwnProperty — check if key exists on the object itself (not prototype)
console.log(config.hasOwnProperty("theme")); // true
console.log(config.hasOwnProperty("toString")); // false (inherited)

// DESTRUCTURING with renaming
const course = {
  courseName: "JavaScript",
  price: "free",
  instructor: "Hitesh",
};
const { instructor: teacher, price } = course;
console.log(teacher); // "Hitesh" — renamed from 'instructor' to 'teacher'
console.log(price); // "free"
```

**🔴 Complex Example — freeze vs seal, JSON, computed keys, fromEntries**

```javascript
// Aim: Master advanced object techniques

// FREEZE vs SEAL
// freeze: no add, no delete, no modify
// seal: no add, no delete, BUT CAN modify existing values
const sealed = { name: "Kartik", age: 21 };
Object.seal(sealed);
sealed.age = 25; // WORKS — can modify existing properties
sealed.email = "x"; // FAILS — cannot add new properties
delete sealed.name; // FAILS — cannot delete properties
console.log(sealed); // { name: "Kartik", age: 25 }

// JSON.stringify / JSON.parse — serialization
const data = { name: "Kartik", scores: [90, 85, 92] };
const jsonString = JSON.stringify(data);
console.log(jsonString); // '{"name":"Kartik","scores":[90,85,92]}'
const parsed = JSON.parse(jsonString);
console.log(parsed.name); // "Kartik"

// Computed property names — dynamic keys using expressions
const field = "email";
const dynamicObj = {
  [field]: "kartik@gmail.com", // key becomes "email"
  [`${field}Verified`]: true, // key becomes "emailVerified"
};
console.log(dynamicObj.email); // "kartik@gmail.com"
console.log(dynamicObj.emailVerified); // true

// Shorthand properties — when variable name matches key name
const name = "Kartik",
  age = 21;
const shorthand = { name, age }; // same as { name: name, age: age }
console.log(shorthand); // { name: "Kartik", age: 21 }

// Object.fromEntries — reverse of Object.entries
const entries = [
  ["name", "Kartik"],
  ["age", 21],
];
const fromEntries = Object.fromEntries(entries);
console.log(fromEntries); // { name: "Kartik", age: 21 }

// Practical: Convert Map to Object
const map = new Map([
  ["a", 1],
  ["b", 2],
]);
const mapToObj = Object.fromEntries(map);
console.log(mapToObj); // { a: 1, b: 2 }
```

---

## 9. ✅ Functions

### 9.1 Function Types and Concepts

Functions are reusable blocks of code. In JavaScript, functions are **first-class citizens** — they can be assigned to variables, passed as arguments, and returned from other functions.
There are multiple ways to define functions: **declarations**, **expressions**, **arrow functions**, and **IIFE** (Immediately Invoked Function Expressions).
Understanding functions deeply (default params, rest, callbacks, closures, currying) is essential for mastering JS.

**Syntax:**

```javascript
// Function Declaration — hoisted, can call before definition
function greet(name) {
  return "Hello " + name;
}

// Function Expression — NOT hoisted
const greet = function (name) {
  return "Hello " + name;
};

// Arrow Function — shorter syntax, different 'this' behavior
const greet = (name) => "Hello " + name;

// IIFE — runs immediately, creates isolated scope
(function () {
  console.log("Runs now!");
})();
```

**🟢 Easy Example — Declaration, parameters, and rest operator**

```javascript
// Aim: Learn function basics, rest parameters, and passing objects/arrays

// Function with rest parameters (...) — collects all arguments into an array
function calculateTotal(...prices) {
  // prices is a real array, so we can use array methods
  let total = 0;
  for (let price of prices) {
    total += price;
  }
  return total;
}
console.log(calculateTotal(100, 200, 300)); // 600

// Passing objects to functions
function displayUser(userObj) {
  console.log(`Name: ${userObj.name}, Age: ${userObj.age}`);
}
displayUser({ name: "Kartik", age: 21 }); // Direct object literal

// Passing arrays to functions
function getSecond(arr) {
  return arr[1]; // Return element at index 1
}
console.log(getSecond([10, 20, 30])); // 20

// Default parameters — fallback value if argument not provided
function greet(name = "Guest") {
  return `Welcome, ${name}!`;
}
console.log(greet("Kartik")); // "Welcome, Kartik!"
console.log(greet()); // "Welcome, Guest!"
```

**🟡 Medium Example — Arrow functions, 'this', and IIFE**

```javascript
// Aim: Understand arrow functions, 'this' behavior, and IIFE

// Arrow function — concise syntax
const add = (a, b) => a + b; // Implicit return (single expression)
const square = (n) => n * n; // Single param: parentheses optional
const getUser = () => ({ name: "K" }); // Return object: wrap in ()

console.log(add(2, 3)); // 5
console.log(getUser().name); // "K"

// 'this' in arrow vs regular functions
const user = {
  name: "Kartik",
  // Regular function: 'this' refers to the object
  greetRegular: function () {
    console.log(`Regular: ${this.name}`); // "Kartik"
  },
  // Arrow function: 'this' inherits from surrounding scope (window/global)
  greetArrow: () => {
    console.log(`Arrow: ${this.name}`); // undefined — 'this' is NOT the object
  },
};
user.greetRegular(); // Works as expected
user.greetArrow(); // 'this' is NOT user — arrow inherits outer scope

// IIFE — Immediately Invoked Function Expression
// Runs immediately, creates a private scope. Used to avoid polluting global scope.
(function () {
  const dbUrl = "mongodb://localhost";
  console.log("DB Connected:", dbUrl);
})(); // The () at the end invokes it immediately

// Arrow IIFE with parameters — note the semicolon between multiple IIFEs
((name) => {
  console.log(`Hello from IIFE, ${name}`);
})("Kartik");
```

**🔴 Complex Example — Callbacks, higher-order functions, recursion, currying**

```javascript
// Aim: Master advanced function patterns

// CALLBACK — a function passed to another function to be called later
function processArray(arr, callback) {
  const result = [];
  for (let item of arr) {
    result.push(callback(item)); // Call the provided function on each item
  }
  return result;
}
const doubled = processArray([1, 2, 3], (n) => n * 2);
console.log(doubled); // [2, 4, 6]

// HIGHER-ORDER FUNCTION — returns a function
function multiplier(factor) {
  // The returned function "remembers" factor (this is a closure!)
  return function (number) {
    return number * factor;
  };
}
const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5)); // 10
console.log(triple(5)); // 15

// RECURSION — function calling itself
function factorial(n) {
  if (n <= 1) return 1; // Base case — stops recursion
  return n * factorial(n - 1); // Recursive case
}
console.log(factorial(5)); // 120 (5 * 4 * 3 * 2 * 1)

// CURRYING — transforming f(a, b, c) into f(a)(b)(c)
function curry(fn) {
  return function (a) {
    return function (b) {
      return fn(a, b);
    };
  };
}
const curriedAdd = curry((a, b) => a + b);
console.log(curriedAdd(3)(5)); // 8
const add5 = curriedAdd(5); // Partially applied — adds 5 to anything
console.log(add5(10)); // 15

// MEMOIZATION — caching expensive function results
function memoize(fn) {
  const cache = {};
  return function (n) {
    if (cache[n] !== undefined) {
      console.log("From cache");
      return cache[n];
    }
    const result = fn(n);
    cache[n] = result;
    return result;
  };
}
const memoFact = memoize(factorial);
console.log(memoFact(10)); // 3628800 (calculated)
console.log(memoFact(10)); // 3628800 (from cache — instant!)
```

---

## 10. ✅ Scope & Hoisting

### 10.1 Understanding Scope

Scope determines **where variables are accessible** in your code. JavaScript has three types: **Global scope** (accessible everywhere), **Function scope** (accessible only inside the function), and **Block scope** (accessible only inside `{}`).
`var` is function-scoped, while `let` and `const` are block-scoped. This difference is critical.
**Hoisting** is JavaScript's behavior of moving declarations to the top of their scope before execution.

**🟢 Easy Example — Function scope and lexical scoping**

```javascript
// Aim: Understand how nested functions access outer variables

function outer() {
  const username = "Kartik"; // Defined in outer function

  function inner() {
    const secret = "Hello";
    // inner CAN access outer's variables (lexical scoping)
    console.log("Inner sees:", username); // "Kartik"
  }
  // outer CANNOT access inner's variables
  // console.log(secret); // ReferenceError!

  inner();
}
outer();

// Lexical scoping means: a function can access variables from
// the scope where it was DEFINED, not where it is CALLED.
```

**🟡 Medium Example — Hoisting and TDZ**

```javascript
// Aim: Understand hoisting differences between var, let, const, and functions

// FUNCTION DECLARATIONS are fully hoisted — you can call before definition
console.log(addOne(5)); // 6 — works because function is hoisted
function addOne(num) {
  return num + 1;
}

// FUNCTION EXPRESSIONS are NOT hoisted
// console.log(addTwo(5)); // TypeError: addTwo is not a function
const addTwo = function (num) {
  return num + 2;
};

// VAR is hoisted with value 'undefined'
console.log(x); // undefined — hoisted but value not assigned yet
var x = 10;

// LET and CONST are hoisted but in "Temporal Dead Zone" (TDZ)
// TDZ: the period from start of block to the declaration line
// Accessing them in TDZ throws ReferenceError
// console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 20;

// BLOCK SCOPE demonstration
{
  var a = 1; // var ignores block scope — leaks out!
  let b = 2; // let is confined to this block
  const c = 3; // const is confined to this block
}
console.log(a); // 1 — var leaked out of the block
// console.log(b); // ReferenceError — let is block-scoped
// console.log(c); // ReferenceError — const is block-scoped
```

**🔴 Complex Example — Scope chain, shadowing, and module scope**

```javascript
// Aim: Understand the scope chain and variable shadowing

// SCOPE CHAIN: JS looks for variables starting from current scope,
// then moves UP through parent scopes until it finds it (or hits global).
const globalVar = "I am global";

function level1() {
  const level1Var = "I am level 1";

  function level2() {
    const level2Var = "I am level 2";

    function level3() {
      // JS looks here first, then level2, then level1, then global
      console.log(level2Var); // Found in level2
      console.log(level1Var); // Found in level1
      console.log(globalVar); // Found in global
    }
    level3();
  }
  level2();
}
level1();

// VARIABLE SHADOWING: inner variable "hides" outer variable with same name
let name = "Global Kartik";
function showName() {
  let name = "Local Kartik"; // This "shadows" the outer 'name'
  console.log(name); // "Local Kartik" — uses the closest (inner) one
}
showName();
console.log(name); // "Global Kartik" — outer is unaffected

// var in global scope attaches to window object (browser)
// let and const in global do NOT attach to window
var globalV = "Hello";
let globalL = "World";
// In browser: window.globalV = "Hello", but window.globalL = undefined
```

---

## 11. ✅ Control Flow

> ⚠️ **This section was NOT covered in your course files — learn it from here!**

### 11.1 Conditional Statements

Control flow determines which code runs based on conditions.
`if/else` is the foundation of decision-making in programming.
JavaScript evaluates conditions as **truthy** or **falsy** — not just true/false booleans.

**Syntax:**

```javascript
if (condition) {
  // runs if condition is truthy
} else if (anotherCondition) {
  // runs if first is false and this is truthy
} else {
  // runs if all above are false
}
```

**🟢 Easy Example — Basic if/else**

```javascript
// Aim: Learn conditional branching with if/else

const age = 18;

if (age >= 18) {
  console.log("You can vote!"); // This runs because 18 >= 18
} else {
  console.log("Too young to vote");
}

// Multiple conditions with else if
const score = 75;
if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 80) {
  console.log("Grade: B");
} else if (score >= 70) {
  console.log("Grade: C"); // This runs (75 >= 70)
} else {
  console.log("Grade: F");
}

// Truthy/Falsy values in conditions
// Falsy: false, 0, "", null, undefined, NaN
// Truthy: everything else (including "0", " ", [], {})
if ("hello") console.log("Non-empty string is truthy");
if ([]) console.log("Empty array is truthy!"); // Surprise!
if (0) console.log("Won't print"); // 0 is falsy
```

**🟡 Medium Example — Ternary and switch**

```javascript
// Aim: Learn concise conditional patterns

// TERNARY OPERATOR — shorthand for if/else
// Syntax: condition ? valueIfTrue : valueIfFalse
const isAdult = age >= 18 ? "Yes" : "No";
console.log(isAdult); // "Yes"

// Practical use: conditional assignment
const greeting = new Date().getHours() < 12 ? "Good Morning" : "Good Evening";
console.log(greeting);

// SWITCH — cleaner than many if/else if chains
// Uses === (strict equality) internally
const fruit = "apple";
switch (fruit) {
  case "apple":
    console.log("Apples are $1/kg");
    break; // Without break, execution "falls through" to next case
  case "banana":
    console.log("Bananas are $0.50/kg");
    break;
  case "cherry":
  case "grape": // Multiple cases can share same code
    console.log("Cherries and grapes are $3/kg");
    break;
  default:
    console.log("Unknown fruit");
}
```

**🔴 Complex Example — Guard clauses and logical operators in conditions**

```javascript
// Aim: Write clean conditional code with professional patterns

// GUARD CLAUSE pattern — return early to avoid deep nesting
function processOrder(order) {
  // Check invalid cases first and return early
  if (!order) {
    console.log("No order provided");
    return;
  }
  if (!order.items || order.items.length === 0) {
    console.log("Order has no items");
    return;
  }
  if (!order.paymentMethod) {
    console.log("No payment method");
    return;
  }
  // Main logic — only runs if all checks passed
  // Code is flat, not deeply nested — much more readable!
  console.log(
    `Processing ${order.items.length} items via ${order.paymentMethod}`,
  );
}

processOrder(null); // "No order provided"
processOrder({ items: [] }); // "Order has no items"
processOrder({ items: ["book"], paymentMethod: "card" }); // "Processing 1 items via card"

// Short-circuit evaluation
const username = null;
const displayName = username || "Anonymous"; // "Anonymous" (null is falsy)
console.log(displayName);

// Nullish coalescing is better — only checks null/undefined, not all falsy
const count = 0;
console.log(count || 10); // 10 — BAD! 0 is falsy but is a valid count
console.log(count ?? 10); // 0  — GOOD! ?? only triggers for null/undefined
```

---

## 12. ✅ Iterations & Loops

### 12.1 All Loop Types

Loops let you execute code repeatedly. JavaScript has traditional loops (`for`, `while`, `do...while`), modern iteration methods (`for...of`, `for...in`, `forEach`), and higher-order array methods (`map`, `filter`, `reduce`).
Each loop type has specific use cases — choosing the right one makes your code cleaner and faster.

**🟢 Easy Example — for, while, do...while, and forEach**

```javascript
// Aim: Learn all basic loop types

// FOR LOOP — most common traditional loop
// Syntax: for (initialization; condition; update)
for (let i = 0; i < 5; i++) {
  console.log("for:", i); // 0, 1, 2, 3, 4
}

// WHILE LOOP — runs while condition is true (checked BEFORE each iteration)
let count = 0;
while (count < 3) {
  console.log("while:", count); // 0, 1, 2
  count++;
}

// DO...WHILE — runs AT LEAST ONCE (condition checked AFTER each iteration)
let num = 10;
do {
  console.log("do-while:", num); // 10 — runs once even though 10 > 3
  num++;
} while (num < 3);

// FOREACH — array method, cleaner than for loop for arrays
const fruits = ["Apple", "Banana", "Cherry"];
fruits.forEach((fruit, index) => {
  console.log(`${index}: ${fruit}`);
});
// Note: forEach does NOT return a value and you cannot break out of it!

// BREAK and CONTINUE
for (let i = 0; i < 10; i++) {
  if (i === 3) continue; // Skip this iteration
  if (i === 7) break; // Exit the entire loop
  console.log(i); // 0, 1, 2, 4, 5, 6
}
```

**🟡 Medium Example — for...of, for...in, and Map/Set**

```javascript
// Aim: Understand when to use for...of vs for...in

// FOR...OF — iterates over VALUES of iterable objects (arrays, strings, Maps, Sets)
const colors = ["red", "green", "blue"];
for (const color of colors) {
  console.log(color); // "red", "green", "blue"
}

// Works with strings too
for (const char of "Hello") {
  if (char === " ") continue; // Skip spaces
  console.log(char); // H, e, l, l, o
}

// FOR...IN — iterates over KEYS/INDICES of objects and arrays
const user = { name: "Kartik", age: 21, city: "Surat" };
for (const key in user) {
  console.log(`${key}: ${user[key]}`); // "name: Kartik", "age: 21", etc.
}

// Map — key-value collection that remembers insertion order
const map = new Map();
map.set("IN", "India");
map.set("US", "United States");
map.set("FR", "France");

// for...of with Map gives [key, value] pairs
for (const [key, value] of map) {
  console.log(`${key} => ${value}`);
}

// Set — collection of UNIQUE values (duplicates auto-removed)
const uniqueNums = new Set([1, 2, 3, 2, 1, 4]);
console.log(uniqueNums); // Set {1, 2, 3, 4}
for (const num of uniqueNums) {
  console.log(num); // 1, 2, 3, 4
}
// Practical use: remove duplicates from array
const arr = [1, 2, 2, 3, 3, 3];
const unique = [...new Set(arr)];
console.log(unique); // [1, 2, 3]
```

**🔴 Complex Example — filter, map, reduce, and method chaining**

```javascript
// Aim: Master higher-order array methods and chaining

const products = [
  { name: "Laptop", price: 50000, category: "Electronics" },
  { name: "Shirt", price: 1500, category: "Clothing" },
  { name: "Phone", price: 30000, category: "Electronics" },
  { name: "Jeans", price: 2500, category: "Clothing" },
  { name: "Tablet", price: 20000, category: "Electronics" },
];

// FILTER — returns new array with elements that pass the test
const electronics = products.filter((p) => p.category === "Electronics");
console.log(electronics.length); // 3

// MAP — transforms each element, returns new array
const names = products.map((p) => p.name);
console.log(names); // ["Laptop", "Shirt", "Phone", "Jeans", "Tablet"]

// REDUCE — combines all elements into a single value
// acc = accumulator (running total), cv = current value
const totalPrice = products.reduce((acc, cv) => acc + cv.price, 0);
console.log("Total:", totalPrice); // 104000

// METHOD CHAINING — combine filter, map, reduce in one chain
const electronicsTotal = products
  .filter((p) => p.category === "Electronics") // Keep only electronics
  .map((p) => p.price) // Extract just prices
  .reduce((acc, price) => acc + price, 0); // Sum them up
console.log("Electronics total:", electronicsTotal); // 100000

// filter vs forEach: forEach doesn't return, filter does
const expensiveNames = products
  .filter((p) => p.price > 5000)
  .map((p) => `${p.name} (Rs.${p.price})`);
console.log(expensiveNames);
// ["Laptop (Rs.50000)", "Phone (Rs.30000)", "Tablet (Rs.20000)"]
```

---
## 13. ✅ DOM Manipulation

### 13.1 Selecting and Modifying DOM Elements

The **DOM (Document Object Model)** is a tree-like representation of an HTML page. JavaScript can access, modify, create, and delete any element in this tree.
`document.querySelector()` (returns first match) and `document.querySelectorAll()` (returns all matches) are the modern, preferred methods for selecting elements.
Understanding the difference between `innerHTML` (parses HTML), `textContent` (raw text), and `innerText` (visible text) is important for both functionality and **security** (preventing XSS attacks).

**🟢 Easy Example — Selecting and reading elements**

```javascript
// Aim: Learn how to select and read DOM elements

// Select by ID
const heading = document.getElementById("main-heading");
console.log(heading.id); // "main-heading"
console.log(heading.className); // CSS classes as string

// Select by CSS selector (returns FIRST match)
const firstItem = document.querySelector(".list-item");

// Select ALL matching elements (returns NodeList)
const allItems = document.querySelectorAll(".list-item");
console.log(allItems.length); // Number of matching elements

// Reading content
console.log(heading.innerHTML); // Includes HTML tags inside
console.log(heading.textContent); // Raw text (includes hidden text)
console.log(heading.innerText); // Only visible text

// Modifying content
heading.innerHTML = "New <em>Heading</em>"; // Parses HTML
heading.textContent = "Safe Text"; // Does NOT parse HTML (XSS-safe)

// Modifying styles
heading.style.color = "blue";
heading.style.backgroundColor = "#f0f0f0";
heading.style.fontSize = "24px";
```

**🟡 Medium Example — DOM traversal and classList**

```javascript
// Aim: Navigate the DOM tree and manage CSS classes

const parent = document.querySelector(".container");

// CHILDREN — only element nodes (no text/comment nodes)
console.log(parent.children); // HTMLCollection of child elements
console.log(parent.children[0]); // First child element
console.log(parent.firstElementChild); // Same as children[0]
console.log(parent.lastElementChild); // Last child element
console.log(parent.childElementCount); // Number of children

// PARENT and SIBLING traversal
const child = document.querySelector(".item");
console.log(child.parentElement); // Parent element
console.log(child.nextElementSibling); // Next sibling element
console.log(child.previousElementSibling); // Previous sibling element

// classList API — modern way to manage CSS classes
const box = document.querySelector(".box");
box.classList.add("active", "highlight"); // Add classes
box.classList.remove("highlight"); // Remove a class
box.classList.toggle("dark-mode"); // Add if missing, remove if present
console.log(box.classList.contains("active")); // true — check if class exists

// Attributes
const link = document.querySelector("a");
console.log(link.getAttribute("href")); // Read attribute
link.setAttribute("target", "_blank"); // Set attribute
console.log(link.dataset.userId); // Read data-user-id attribute
```

**🔴 Complex Example — Creating, replacing, and removing elements**

```javascript
// Aim: Dynamically build DOM elements and manage the page

// CREATE a new element
const div = document.createElement("div");
div.className = "card";
div.id = "main-card";
div.setAttribute("data-category", "premium");

// Add text using createTextNode (performance optimization)
const textNode = document.createTextNode("Hello World!");
div.appendChild(textNode);

// APPEND to the document
document.body.appendChild(div);

// Create multiple elements efficiently using DocumentFragment
// DocumentFragment is a lightweight container — changes are made in memory
// and applied to the DOM in one operation (better performance)
const fragment = document.createDocumentFragment();
for (let i = 1; i <= 5; i++) {
  const li = document.createElement("li");
  li.textContent = `Item ${i}`;
  fragment.appendChild(li); // Append to fragment (not yet in DOM)
}
document.querySelector("ul").appendChild(fragment); // One DOM update!

// REPLACE an element
const oldElement = document.querySelector("#old");
const newElement = document.createElement("span");
newElement.textContent = "I replaced the old element!";
oldElement.replaceWith(newElement);

// REMOVE an element
const toRemove = document.querySelector(".remove-me");
toRemove.remove(); // Modern way — simply removes itself

// insertAdjacentHTML — insert HTML at specific positions
const list = document.querySelector("ul");
list.insertAdjacentHTML("beforeend", "<li>New Last Item</li>");
list.insertAdjacentHTML("afterbegin", "<li>New First Item</li>");
// Positions: "beforebegin", "afterbegin", "beforeend", "afterend"
```

---

## 14. ✅ Events

### 14.1 Event Handling

Events are actions that happen in the browser — clicks, key presses, form submissions, scrolling, etc.
JavaScript can **listen** for these events and execute code when they occur.
`addEventListener()` is the modern, preferred way (supports multiple listeners, bubbling/capturing control). `onclick` is the older approach (only one handler per event).

**🟢 Easy Example — addEventListener and event object**

```javascript
// Aim: Learn basic event handling

// addEventListener(eventType, callbackFunction)
const button = document.querySelector("#myBtn");

button.addEventListener("click", function (event) {
  // 'event' (or 'e') is automatically passed — contains event details
  console.log("Event type:", event.type); // "click"
  console.log("Target:", event.target); // The clicked element
  console.log("Mouse X:", event.clientX); // X coordinate
  console.log("Timestamp:", event.timeStamp); // When it happened
});

// preventDefault — stop default browser behavior
const link = document.querySelector("a");
link.addEventListener("click", function (e) {
  e.preventDefault(); // Stops the link from navigating
  console.log("Link click prevented!");
});

// Form submit prevention
const form = document.querySelector("form");
form.addEventListener("submit", function (e) {
  e.preventDefault(); // Stop page reload on form submit
  const data = new FormData(form);
  console.log("Name:", data.get("name"));
});
```

**🟡 Medium Example — Bubbling, capturing, and event delegation**

```javascript
// Aim: Understand event propagation and delegation pattern

// EVENT BUBBLING: When you click a child, the event "bubbles up"
// through all parent elements. (Default behavior)
// Child clicked → Parent notified → Grandparent notified → document

// EVENT CAPTURING: Opposite direction — top-down.
// Set 3rd parameter to true to use capturing.
document.querySelector("#parent").addEventListener(
  "click",
  () => {
    console.log("Parent - Capturing phase");
  },
  true,
); // true = capturing phase

document.querySelector("#child").addEventListener("click", (e) => {
  console.log("Child - Bubbling phase");
  e.stopPropagation(); // STOP! Don't bubble up to parent
});

// EVENT DELEGATION — listen on parent, handle child events
// Instead of adding listeners to 100 list items, add ONE to the parent.
// This is more efficient and works with dynamically added elements.
document.querySelector("#images").addEventListener("click", function (e) {
  // Check what was actually clicked using e.target
  if (e.target.tagName === "IMG") {
    console.log("Image clicked:", e.target.id);
    e.target.parentNode.remove(); // Remove the image's container
  }
});
```

**🔴 Complex Example — Timers, keyboard events, and debouncing**

```javascript
// Aim: Handle timers, keyboard input, and performance patterns

// setTimeout — execute ONCE after delay (milliseconds)
const timeoutId = setTimeout(() => {
  console.log("This runs after 2 seconds");
}, 2000);
// clearTimeout(timeoutId); // Cancel before it runs

// setInterval — execute REPEATEDLY at interval
let counter = 0;
const intervalId = setInterval(() => {
  counter++;
  console.log("Tick:", counter);
  if (counter >= 5) clearInterval(intervalId); // Stop after 5 ticks
}, 1000);

// KEYBOARD events
document.addEventListener("keydown", function (e) {
  console.log("Key:", e.key); // "a", "Enter", "ArrowUp"
  console.log("Code:", e.code); // "KeyA", "Enter", "ArrowUp"
  console.log("Ctrl?", e.ctrlKey); // true if Ctrl was held
  console.log("Shift?", e.shiftKey);

  // Example: Ctrl+S to save
  if (e.ctrlKey && e.key === "s") {
    e.preventDefault(); // Prevent browser save dialog
    console.log("Custom save triggered!");
  }
});

// DEBOUNCING — delay execution until user stops typing
// Without debounce: search fires on EVERY keystroke (wasteful)
// With debounce: search fires only after user STOPS typing for 300ms
function debounce(func, delay) {
  let timeoutId;
  return function (...args) {
    clearTimeout(timeoutId); // Cancel previous timer
    timeoutId = setTimeout(() => func(...args), delay); // Set new timer
  };
}

const searchInput = document.querySelector("#search");
const debouncedSearch = debounce((query) => {
  console.log("Searching for:", query); // Only runs after 300ms pause
}, 300);

searchInput.addEventListener("input", (e) => {
  debouncedSearch(e.target.value);
});
```

---

## 15. ✅ Asynchronous JavaScript

### 15.1 Promises and Async/Await

JavaScript is **single-threaded** — it can only do one thing at a time. But it uses an **event loop** to handle asynchronous operations (network requests, timers, file operations) without blocking the main thread.
**Promises** represent a value that may be available now, later, or never. They have three states: **pending**, **fulfilled** (resolved), **rejected**.
`async/await` is syntactic sugar over Promises — it makes async code look like synchronous code, which is much easier to read.

**🟢 Easy Example — Creating and consuming Promises**

```javascript
// Aim: Understand Promise creation and basic consumption

// Creating a Promise
// The executor function receives resolve (success) and reject (failure)
const fetchUser = new Promise(function (resolve, reject) {
  // Simulating an API call with setTimeout
  setTimeout(() => {
    let success = true;
    if (success) {
      resolve({ name: "Kartik", age: 21 }); // Promise fulfilled
    } else {
      reject("Failed to fetch user"); // Promise rejected
    }
  }, 1000);
});

// Consuming with .then() / .catch() / .finally()
fetchUser
  .then((user) => {
    // Runs if Promise is resolved (success)
    console.log("User:", user.name); // "Kartik"
    return user.age; // Pass data to next .then()
  })
  .then((age) => {
    console.log("Age:", age); // 21
  })
  .catch((error) => {
    // Runs if Promise is rejected (error)
    console.error("Error:", error);
  })
  .finally(() => {
    // Runs ALWAYS — whether resolved or rejected
    console.log("Fetch attempt complete");
  });
```

**🟡 Medium Example — async/await and fetch API**

```javascript
// Aim: Use async/await for cleaner asynchronous code

// async keyword marks a function as asynchronous — it always returns a Promise
// await keyword pauses execution until the Promise resolves

async function getGithubUser() {
  try {
    // fetch() returns a Promise for the network request
    const response = await fetch(
      "https://api.github.com/users/hiteshchoudhary",
    );

    // response.json() also returns a Promise — must await it too
    const data = await response.json();

    console.log("Name:", data.name);
    console.log("Followers:", data.followers);
    console.log("Avatar:", data.avatar_url);
  } catch (error) {
    // Catches BOTH network errors and JSON parsing errors
    console.error("Something went wrong:", error.message);
  }
}
getGithubUser();

// Same thing with .then() chain (compare readability!)
fetch("https://api.github.com/users/hiteshchoudhary")
  .then((response) => response.json())
  .then((data) => console.log(data.name))
  .catch((error) => console.error(error));
```

**🔴 Complex Example — Promise combinators and event loop**

```javascript
// Aim: Master Promise.all, race, allSettled, and understand event loop

// Promise.all — runs ALL promises in parallel, fails if ANY fails
const p1 = fetch("https://api.github.com/users/user1").then((r) => r.json());
const p2 = fetch("https://api.github.com/users/user2").then((r) => r.json());
const p3 = fetch("https://api.github.com/users/user3").then((r) => r.json());

Promise.all([p1, p2, p3])
  .then(([user1, user2, user3]) => {
    console.log("All users fetched!");
  })
  .catch((err) => console.log("At least one failed:", err));

// Promise.allSettled — waits for ALL, never rejects
Promise.allSettled([p1, p2, p3]).then((results) => {
  results.forEach((result) => {
    if (result.status === "fulfilled") {
      console.log("Success:", result.value.name);
    } else {
      console.log("Failed:", result.reason);
    }
  });
});

// Promise.race — first settled (resolved or rejected) wins
Promise.race([p1, p2]).then((fastest) => console.log("Fastest:", fastest.name));

// Promise.any — first FULFILLED wins (ignores rejections)
Promise.any([p1, p2]).then((first) =>
  console.log("First success:", first.name),
);

// EVENT LOOP — understanding execution order
console.log("1: Synchronous"); // Runs FIRST (call stack)

setTimeout(() => {
  console.log("2: Macrotask"); // Runs LAST (macrotask queue)
}, 0);

Promise.resolve().then(() => {
  console.log("3: Microtask"); // Runs SECOND (microtask queue)
});

console.log("4: Synchronous"); // Runs FIRST (call stack)

// Output order: 1, 4, 3, 2
// Microtasks (Promises) have HIGHER priority than Macrotasks (setTimeout)
```

---

## 16. ✅ OOP — Object-Oriented Programming

### 16.1 Constructor Functions and Prototypes

OOP is a programming paradigm that uses **objects** and **classes** to organize code.
JavaScript uses **prototypal inheritance** — objects can inherit from other objects via the prototype chain.
ES6 `class` syntax is syntactic sugar over constructor functions and prototypes.

**🟢 Easy Example — Constructor functions and `new` keyword**

```javascript
// Aim: Understand how constructor functions create object instances

// Constructor function — convention: capitalize first letter
function User(name, age, email) {
  // 'this' refers to the NEW object being created
  this.name = name;
  this.age = age;
  this.email = email;
  this.greet = function () {
    console.log(`Hi, I'm ${this.name}`);
  };
}

// 'new' keyword does 4 things:
// 1. Creates a new empty object {}
// 2. Sets the prototype of new object to User.prototype
// 3. Executes the constructor with 'this' = new object
// 4. Returns the new object

const user1 = new User("Kartik", 21, "kartik@gmail.com");
const user2 = new User("Aryan", 20, "aryan@gmail.com");

console.log(user1.name); // "Kartik"
console.log(user1 instanceof User); // true
console.log(user1.constructor); // [Function: User]
user1.greet(); // "Hi, I'm Kartik"
```

**🟡 Medium Example — Prototypes and inheritance**

```javascript
// Aim: Understand prototypal inheritance and prototype chain

// Adding methods to prototype (shared by ALL instances — memory efficient)
function Animal(name, sound) {
  this.name = name;
  this.sound = sound;
}

// Methods on prototype are shared, not duplicated per instance
Animal.prototype.speak = function () {
  console.log(`${this.name} says ${this.sound}`);
};

const dog = new Animal("Dog", "Woof");
const cat = new Animal("Cat", "Meow");
dog.speak(); // "Dog says Woof"

// PROTOTYPAL INHERITANCE — one prototype inheriting from another
function Pet(name, sound, owner) {
  Animal.call(this, name, sound); // Call parent constructor
  this.owner = owner;
}

// Set up inheritance chain
Pet.prototype = Object.create(Animal.prototype);
Pet.prototype.constructor = Pet;

// Add method specific to Pet
Pet.prototype.showOwner = function () {
  console.log(`${this.name} belongs to ${this.owner}`);
};

const myDog = new Pet("Buddy", "Woof", "Kartik");
myDog.speak(); // "Buddy says Woof" — inherited from Animal
myDog.showOwner(); // "Buddy belongs to Kartik"

// Extending built-in prototypes (use carefully!)
String.prototype.trueLength = function () {
  return this.trim().length;
};
console.log("  Hello  ".trueLength()); // 5
```

**🔴 Complex Example — ES6 Classes, inheritance, static, private, getters/setters**

```javascript
// Aim: Master modern class syntax with all features

class User {
  #password; // Private field (ES2022) — cannot access outside class

  constructor(name, email, password) {
    this.name = name;
    this.email = email;
    this.#password = password;
  }

  // Getter — access like a property, not a method call
  get info() {
    return `${this.name} (${this.email})`;
  }

  // Setter — validate before setting
  set newEmail(email) {
    if (!email.includes("@")) throw new Error("Invalid email");
    this.email = email;
  }

  // Static method — called on class itself, not instances
  static createGuest() {
    return new User("Guest", "guest@example.com", "guest123");
  }

  // Regular method
  login(inputPassword) {
    return inputPassword === this.#password;
  }
}

class Teacher extends User {
  constructor(name, email, password, subject) {
    super(name, email, password); // Call parent constructor
    this.subject = subject;
  }

  // Override parent method
  get info() {
    return `${this.name} teaches ${this.subject}`;
  }

  addCourse(course) {
    console.log(`${this.name} is now teaching ${course}`);
  }
}

// Usage
const teacher = new Teacher("Hitesh", "hitesh@lco.dev", "pw123", "JavaScript");
console.log(teacher.info); // "Hitesh teaches JavaScript" (getter)
teacher.newEmail = "new@lco.dev"; // setter
teacher.addCourse("React"); // "Hitesh is now teaching React"

console.log(teacher instanceof Teacher); // true
console.log(teacher instanceof User); // true

// Static method — called on class, not instance
const guest = User.createGuest();
console.log(guest.info); // "Guest (guest@example.com)"

// Private field — cannot access outside
// console.log(teacher.#password); // SyntaxError!

// call() and bind()
function introduce(greeting) {
  console.log(`${greeting}, I am ${this.name}`);
}
const person = { name: "Kartik" };
introduce.call(person, "Hello"); // "Hello, I am Kartik" — call with args
introduce.apply(person, ["Hi"]); // "Hi, I am Kartik" — apply with array of args

// bind creates a NEW function with 'this' permanently set
const boundIntro = introduce.bind(person);
boundIntro("Hey"); // "Hey, I am Kartik"
```

---

## 17. ✅ Closures

### 17.1 Understanding Closures

A **closure** is when a function "remembers" the variables from its outer scope even after the outer function has finished executing.
This happens because of **lexical scoping** — functions have access to variables from the scope where they were **defined**, not where they are called.
Closures are used everywhere: event handlers, callbacks, data privacy, factory functions, and memoization.

**🟢 Easy Example — Basic closure concept**

```javascript
// Aim: Understand what closures are

function outer() {
  let count = 0; // This variable lives in outer's scope

  function inner() {
    count++; // inner "closes over" count — remembers it
    console.log("Count:", count);
  }

  return inner; // Return the function itself (not its result)
}

const counter = outer(); // outer() runs and returns inner function
// At this point, outer() is DONE executing.
// But 'count' is NOT garbage collected because inner still references it!

counter(); // Count: 1
counter(); // Count: 2
counter(); // Count: 3
// 'count' persists between calls — that's the closure!
```

**🟡 Medium Example — Practical closure: click handler and data privacy**

```javascript
// Aim: See real-world use cases of closures

// USE CASE 1: Event handler with configuration
function clickHandler(color) {
  // 'color' is "closed over" by the returned function
  return function () {
    document.body.style.backgroundColor = color;
  };
}

document.getElementById("red-btn").onclick = clickHandler("red");
document.getElementById("blue-btn").onclick = clickHandler("blue");
// Each button remembers its own color through closure!

// USE CASE 2: Data privacy (Module Pattern)
// Variables inside are PRIVATE — no way to access from outside
function createBankAccount(initialBalance) {
  let balance = initialBalance; // Private variable

  return {
    deposit(amount) {
      balance += amount;
      console.log(`Deposited: ${amount}. Balance: ${balance}`);
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log("Insufficient funds!");
        return;
      }
      balance -= amount;
      console.log(`Withdrawn: ${amount}. Balance: ${balance}`);
    },
    getBalance() {
      return balance;
    },
  };
}

const account = createBankAccount(1000);
account.deposit(500); // Balance: 1500
account.withdraw(200); // Balance: 1300
console.log(account.getBalance()); // 1300
// console.log(account.balance); // undefined — truly private!
```

**🔴 Complex Example — Closure with loops and factory pattern**

```javascript
// Aim: Solve the classic 'var in loop' problem and create factories

// CLASSIC PROBLEM: var in loop with setTimeout
// var is function-scoped, so all callbacks share the SAME 'i'
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 100); // 3, 3, 3
}

// SOLUTION 1: Use let (block-scoped — each iteration gets its own copy)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log("let:", i), 200); // 0, 1, 2
}

// SOLUTION 2: Use IIFE to create a closure (old-school way)
for (var i = 0; i < 3; i++) {
  (function (j) {
    // 'j' is a NEW variable for each iteration
    setTimeout(() => console.log("IIFE:", j), 300);
  })(i); // Pass current 'i' as argument
}
// Output: 0, 1, 2

// FACTORY PATTERN using closures
function createMultiplier(factor) {
  return (number) => number * factor; // Closure over 'factor'
}
const double = createMultiplier(2);
const triple = createMultiplier(3);
const tenTimes = createMultiplier(10);
console.log(double(5)); // 10
console.log(triple(5)); // 15
console.log(tenTimes(5)); // 50

// COUNTER factory — each counter is independent
function createCounter(start = 0) {
  let count = start;
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
    reset: () => {
      count = start;
      return count;
    },
  };
}
const c1 = createCounter(0);
const c2 = createCounter(100);
c1.increment();
c1.increment();
c2.decrement();
console.log(c1.value()); // 2
console.log(c2.value()); // 99  — completely independent!
```

---
## 18. ✅ Error Handling

> ⚠️ **This section was NOT covered in your course files — learn it from here!**

### 18.1 try/catch/finally and Custom Errors

Error handling prevents your program from crashing when something goes wrong.
`try` wraps code that might throw an error. `catch` handles the error. `finally` runs cleanup code regardless.
You can also `throw` your own custom errors for input validation and business logic.

**🟢 Easy Example — Basic try/catch**

```javascript
// Aim: Handle errors gracefully instead of crashing

try {
  // Code that might throw an error
  const result = JSON.parse("invalid json"); // This will throw!
} catch (error) {
  // Catch and handle the error
  console.log("Error type:", error.name); // "SyntaxError"
  console.log("Error message:", error.message); // "Unexpected token..."
} finally {
  // Always runs — perfect for cleanup
  console.log("Parsing attempt finished");
}
console.log("Program continues!"); // Does NOT crash
```

**🟡 Medium Example — Throwing custom errors**

```javascript
// Aim: Create and throw custom errors for validation

function validateAge(age) {
  if (typeof age !== "number") {
    throw new TypeError("Age must be a number");
  }
  if (age < 0 || age > 150) {
    throw new RangeError("Age must be between 0 and 150");
  }
  return true;
}

try {
  validateAge("twenty"); // Throws TypeError
} catch (e) {
  if (e instanceof TypeError) {
    console.log("Type Error:", e.message);
  } else if (e instanceof RangeError) {
    console.log("Range Error:", e.message);
  }
}
```

**🔴 Complex Example — Custom Error classes**

```javascript
// Aim: Build custom Error classes for professional error handling

class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.name = "AppError";
    this.statusCode = statusCode;
  }
}

class NotFoundError extends AppError {
  constructor(resource) {
    super(`${resource} not found`, 404);
    this.name = "NotFoundError";
  }
}

class ValidationError extends AppError {
  constructor(field, message) {
    super(`Validation failed for ${field}: ${message}`, 400);
    this.name = "ValidationError";
    this.field = field;
  }
}

// Usage
function findUser(id) {
  const users = [{ id: 1, name: "Kartik" }];
  const user = users.find((u) => u.id === id);
  if (!user) throw new NotFoundError("User");
  return user;
}

try {
  findUser(99);
} catch (e) {
  console.log(e.name); // "NotFoundError"
  console.log(e.message); // "User not found"
  console.log(e.statusCode); // 404
}
```

---

## 19. ✅ Modules (ES Modules)

> ⚠️ **This section was NOT covered in your course files — learn it from here!**

### 19.1 Import and Export

Modules let you split code into separate files and share functionality between them.
ES Modules use `import`/`export` syntax (modern standard). CommonJS uses `require`/`module.exports` (Node.js traditional).
Each file is a module with its own scope — variables don't leak into global scope.

**🟢 Easy Example — Named exports and imports**

```javascript
// Aim: Learn basic module export/import

// ---- math.js ----
// Named exports — export specific items by name
export const PI = 3.14159;
export function add(a, b) {
  return a + b;
}
export function multiply(a, b) {
  return a * b;
}

// ---- app.js ----
// Named imports — must use exact names, can rename with 'as'
import { PI, add, multiply as mul } from "./math.js";
console.log(PI); // 3.14159
console.log(add(2, 3)); // 5
console.log(mul(4, 5)); // 20

// Import everything as a namespace object
import * as MathUtils from "./math.js";
console.log(MathUtils.PI); // 3.14159
```

**🟡 Medium Example — Default exports**

```javascript
// Aim: Understand default vs named exports

// ---- User.js ----
// Default export — only ONE per file, import with any name
export default class User {
  constructor(name) {
    this.name = name;
  }
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
}
// Can also have named exports alongside default
export const ROLES = ["admin", "user", "guest"];

// ---- app.js ----
// Default import — no curly braces, choose any name
import MyUser from "./User.js"; // Default
import MyUser, { ROLES } from "./User.js"; // Default + named

const u = new MyUser("Kartik");
u.greet(); // "Hi, I'm Kartik"
```

**🔴 Complex Example — Dynamic imports and CommonJS**

```javascript
// Aim: Learn lazy loading and Node.js module system

// DYNAMIC IMPORT — load modules on demand (lazy loading)
// Returns a Promise, so use with await
async function loadModule() {
  // Module is only loaded when this function is called
  const { add, multiply } = await import("./math.js");
  console.log(add(10, 20)); // 30
}
// Useful for: code splitting, loading features only when needed

// Conditional dynamic import
const lang = navigator.language;
const translations = await import(`./translations/${lang}.js`);

// COMMONJS — Node.js traditional module system
// ---- utils.js (CommonJS) ----
// module.exports = { add: (a,b) => a+b };
// const { add } = require("./utils");

// Key differences:
// ES Modules: static, async, tree-shakeable, standard
// CommonJS: dynamic, synchronous, Node.js only
```

---

## 20. ✅ Regular Expressions (RegExp)

> ⚠️ **This section was NOT covered in your course files — learn it from here!**

### 20.1 Pattern Matching

Regular expressions (regex) are patterns used to match character combinations in strings.
They are incredibly powerful for: input validation, search/replace, text extraction, and parsing.

**Syntax:**

```javascript
const regex1 = /pattern/flags;         // Literal syntax (preferred)
const regex2 = new RegExp("pattern");  // Constructor syntax
```

**🟢 Easy Example — Basic patterns and test/match**

```javascript
// Aim: Learn basic regex patterns and methods

// test() — returns true/false if pattern matches
const emailRegex = /\S+@\S+\.\S+/;
console.log(emailRegex.test("kartik@gmail.com")); // true
console.log(emailRegex.test("invalid-email")); // false

// match() — returns array of matches
const text = "My number is 123-456-7890";
const numbers = text.match(/\d+/g); // \d = digit, + = one or more, g = global
console.log(numbers); // ["123", "456", "7890"]

// Common patterns:
// \d = digit, \w = word char, \s = whitespace
// . = any char, ^ = start, $ = end
// + = 1 or more, * = 0 or more, ? = 0 or 1
// {n} = exactly n, {n,m} = n to m times
```

**🟡 Medium Example — Validation patterns**

```javascript
// Aim: Use regex for common input validation

// Phone number: 10 digits
const phoneRegex = /^\d{10}$/;
console.log(phoneRegex.test("9876543210")); // true
console.log(phoneRegex.test("12345")); // false

// Password: min 8 chars, uppercase, lowercase, digit, special char
const passRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@#$!]).{8,}$/;
console.log(passRegex.test("Abc@1234")); // true

// Replace with regex
const messy = "Hello    World   JS";
const clean = messy.replace(/\s+/g, " "); // Replace multiple spaces with one
console.log(clean); // "Hello World JS"
```

**🔴 Complex Example — Groups, exec, and replaceAll with regex**

```javascript
// Aim: Advanced regex with capturing groups and exec

// CAPTURING GROUPS — extract specific parts of a match
const dateStr = "2026-02-12";
const dateRegex = /(\d{4})-(\d{2})-(\d{2})/;
const match = dateStr.match(dateRegex);
console.log(match[0]); // "2026-02-12" — full match
console.log(match[1]); // "2026" — group 1 (year)
console.log(match[2]); // "02" — group 2 (month)
console.log(match[3]); // "12" — group 3 (day)

// NAMED GROUPS (ES2018)
const namedRegex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const { groups } = dateStr.match(namedRegex);
console.log(groups.year, groups.month, groups.day); // "2026" "02" "12"

// exec() — iterates through matches one at a time
const text = "cat bat sat";
const regex = /[a-z]at/g;
let result;
while ((result = regex.exec(text)) !== null) {
  console.log(`Found "${result[0]}" at index ${result.index}`);
}
// Found "cat" at 0, "bat" at 4, "sat" at 8

// Replace with callback
const template = "Hello {name}, welcome to {place}!";
const data = { name: "Kartik", place: "JavaScript" };
const output = template.replace(
  /\{(\w+)\}/g,
  (match, key) => data[key] || match,
);
console.log(output); // "Hello Kartik, welcome to JavaScript!"
```

---

## 21. ✅ Destructuring (Advanced)

### 21.1 Array and Object Destructuring

Destructuring lets you unpack values from arrays or properties from objects into distinct variables.
It makes code cleaner and is used everywhere in modern JavaScript.

**🟢 Easy Example — Basic destructuring**

```javascript
// Aim: Learn array and object destructuring basics

// ARRAY destructuring — order matters
const [a, b, c] = [10, 20, 30];
console.log(a, b, c); // 10, 20, 30

// Skip elements with commas
const [first, , third] = [10, 20, 30];
console.log(first, third); // 10, 30

// OBJECT destructuring — name matters (not order)
const user = { name: "Kartik", age: 21, city: "Surat" };
const { name, age, city } = user;
console.log(name, age, city); // "Kartik", 21, "Surat"

// Rename during destructuring
const { name: userName, age: userAge } = user;
console.log(userName); // "Kartik"

// Swap variables — elegant one-liner!
let x = 1,
  y = 2;
[x, y] = [y, x];
console.log(x, y); // 2, 1
```

**🟡 Medium Example — Default values, rest, and nested**

```javascript
// Aim: Handle missing values and deeply nested structures

// DEFAULT VALUES — fallback if property is undefined
const { name, role = "user" } = { name: "Kartik" };
console.log(role); // "user" — used default since role wasn't in object

// REST in destructuring — collect remaining items
const [head, ...tail] = [1, 2, 3, 4, 5];
console.log(head); // 1
console.log(tail); // [2, 3, 4, 5]

const { name: n, ...rest } = { name: "K", age: 21, city: "Surat" };
console.log(rest); // { age: 21, city: "Surat" }

// NESTED destructuring
const company = {
  name: "TechCorp",
  address: { city: "Surat", state: "Gujarat" },
};
const {
  address: { city: companyCity },
} = company;
console.log(companyCity); // "Surat"
```

**🔴 Complex Example — Function parameters and practical patterns**

```javascript
// Aim: Use destructuring in function signatures and real-world patterns

// Destructuring in function parameters — very common in React, APIs
function createUser({ name, age, role = "user" }) {
  console.log(`${name} (${age}) - Role: ${role}`);
}
createUser({ name: "Kartik", age: 21 }); // "Kartik (21) - Role: user"

// API response handling
async function displayUser() {
  const response = await fetch("https://api.github.com/users/hiteshchoudhary");
  const { name, followers, public_repos: repos } = await response.json();
  console.log(`${name}: ${followers} followers, ${repos} repos`);
}

// Practical: Extract specific fields from array of objects
const users = [
  { id: 1, name: "Kartik", email: "k@g.com" },
  { id: 2, name: "Aryan", email: "a@g.com" },
];
const emails = users.map(({ email }) => email); // Only extract email
console.log(emails); // ["k@g.com", "a@g.com"]
```

---

## 22. ✅ Advanced JavaScript

### 22.1 Proxy, Generators, and Symbols

These features enable **meta-programming** — writing code that manipulates or monitors other code.

**🟢 Easy Example — Generators**

```javascript
// Aim: Learn generator functions and yield

// function* creates a generator — it can pause and resume
function* numberGenerator() {
  yield 1; // Pauses here, returns { value: 1, done: false }
  yield 2; // Pauses here on next call
  yield 3; // Pauses here on next call
}

const gen = numberGenerator();
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }

// Practical: Infinite ID generator
function* idGenerator(start = 1) {
  let id = start;
  while (true) {
    yield id++;
  } // Infinite but lazy — only generates on demand
}
const ids = idGenerator();
console.log(ids.next().value); // 1
console.log(ids.next().value); // 2
```

**🟡 Medium Example — Proxy**

```javascript
// Aim: Intercept and customize object operations

const user = { name: "Kartik", age: 21 };

const proxy = new Proxy(user, {
  get(target, property) {
    console.log(`Accessing: ${property}`);
    return property in target ? target[property] : "Property not found";
  },
  set(target, property, value) {
    if (property === "age" && typeof value !== "number") {
      throw new TypeError("Age must be a number");
    }
    target[property] = value;
    return true;
  },
});

console.log(proxy.name); // Logs "Accessing: name", returns "Kartik"
console.log(proxy.email); // "Property not found"
proxy.age = 25; // Works
// proxy.age = "old";     // TypeError!
```

**🔴 Complex Example — Symbol.iterator and custom iterables**

```javascript
// Aim: Create custom iterable objects

// Make any object iterable by implementing Symbol.iterator
const range = {
  from: 1,
  to: 5,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        return current <= last
          ? { value: current++, done: false }
          : { done: true };
      },
    };
  },
};

for (const num of range) {
  console.log(num); // 1, 2, 3, 4, 5
}
console.log([...range]); // [1, 2, 3, 4, 5] — spread works too!
```

---

## 23. ✅ Browser APIs

### 23.1 localStorage, sessionStorage, and More

Browser APIs provide JavaScript access to browser features like storage, geolocation, clipboard, and more.

**🟢 Easy Example — localStorage**

```javascript
// Aim: Store and retrieve data that persists after page refresh

// SET data — stores as strings only
localStorage.setItem("username", "Kartik");
localStorage.setItem("theme", "dark");

// GET data
console.log(localStorage.getItem("username")); // "Kartik"

// Store objects — must stringify first
const user = { name: "Kartik", age: 21 };
localStorage.setItem("user", JSON.stringify(user));
const stored = JSON.parse(localStorage.getItem("user"));
console.log(stored.name); // "Kartik"

// REMOVE and CLEAR
localStorage.removeItem("theme"); // Remove one item
localStorage.clear(); // Remove ALL items

// sessionStorage — same API but data is lost when tab closes
sessionStorage.setItem("temp", "value");
```

**🟡 Medium Example — Clipboard and History API**

```javascript
// Aim: Copy text and manage browser history

// CLIPBOARD API — requires user interaction (click event)
async function copyToClipboard(text) {
  try {
    await navigator.clipboard.writeText(text);
    console.log("Copied!");
  } catch (err) {
    console.error("Failed to copy:", err);
  }
}

// HISTORY API — navigate without page reload (SPA)
history.pushState({ page: "about" }, "About", "/about");
window.addEventListener("popstate", (e) => {
  console.log("User navigated back, state:", e.state);
});
```

**🔴 Complex Example — Geolocation and IntersectionObserver**

```javascript
// Aim: Access device location and detect element visibility

// GEOLOCATION
navigator.geolocation.getCurrentPosition(
  (pos) =>
    console.log(`Lat: ${pos.coords.latitude}, Lng: ${pos.coords.longitude}`),
  (err) => console.error("Location denied:", err.message),
);

// INTERSECTION OBSERVER — detect when elements enter viewport (lazy loading)
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.src = entry.target.dataset.src; // Load image
        observer.unobserve(entry.target); // Stop watching
      }
    });
  },
  { threshold: 0.1 },
); // Trigger when 10% visible

document.querySelectorAll("img.lazy").forEach((img) => observer.observe(img));
```

---

## 24. ✅ Design Patterns

### 24.1 Common JavaScript Patterns

Design patterns are reusable solutions to common programming problems.

**🟢 Easy Example — Module Pattern**

```javascript
// Aim: Encapsulate code and create private variables

const Calculator = (function () {
  // Private variable — not accessible outside
  let history = [];

  // Public API — returned object
  return {
    add(a, b) {
      const result = a + b;
      history.push(`${a}+${b}=${result}`);
      return result;
    },
    getHistory() {
      return [...history]; // Return copy, not reference
    },
  };
})(); // IIFE creates module

Calculator.add(2, 3); // 5
console.log(Calculator.getHistory()); // ["2+3=5"]
// console.log(Calculator.history); // undefined — private!
```

**🟡 Medium Example — Singleton Pattern**

```javascript
// Aim: Ensure only one instance of a class exists

class Database {
  constructor(connectionString) {
    if (Database.instance) {
      return Database.instance; // Return existing instance
    }
    this.connection = connectionString;
    this.connected = false;
    Database.instance = this; // Store instance
  }

  connect() {
    this.connected = true;
    console.log(`Connected to ${this.connection}`);
  }
}

const db1 = new Database("mongodb://localhost");
const db2 = new Database("mongodb://other-server");
console.log(db1 === db2); // true — same instance!
console.log(db2.connection); // "mongodb://localhost" — first connection wins
```

**🔴 Complex Example — Observer Pattern (Pub/Sub)**

```javascript
// Aim: Implement event-driven architecture

class EventEmitter {
  constructor() {
    this.events = {};
  }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(callback);
    return this; // Enable chaining
  }

  emit(event, ...args) {
    if (this.events[event]) {
      this.events[event].forEach((cb) => cb(...args));
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter((cb) => cb !== callback);
    }
  }
}

// Usage — like Node.js EventEmitter
const emitter = new EventEmitter();

const onUserLogin = (user) => console.log(`${user} logged in!`);
emitter.on("login", onUserLogin);
emitter.on("login", (user) => console.log(`Send welcome email to ${user}`));

emitter.emit("login", "Kartik");
// "Kartik logged in!"
// "Send welcome email to Kartik"
```

---

## 25. ✅ Performance & Optimization

### 25.1 Debouncing, Throttling, and Memory

**🟢 Easy Example — Debounce**

```javascript
// Aim: Delay function execution until user stops triggering

// Debounce: Execute ONLY after user stops for 'delay' ms
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

const search = debounce((query) => {
  console.log("Searching:", query);
}, 300);

// If user types "hello" quickly, only ONE search runs (after 300ms pause)
```

**🟡 Medium Example — Throttle**

```javascript
// Aim: Limit function execution to once per interval

// Throttle: Execute at most ONCE every 'limit' ms
function throttle(fn, limit) {
  let inThrottle = false;
  return function (...args) {
    if (!inThrottle) {
      fn(...args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}

// Useful for scroll events — fires at most once per 200ms
window.addEventListener(
  "scroll",
  throttle(() => {
    console.log("Scroll position:", window.scrollY);
  }, 200),
);
```

**🔴 Complex Example — Lazy loading and requestAnimationFrame**

```javascript
// Aim: Optimize performance with lazy loading and smooth animations

// LAZY LOADING images with Intersection Observer
const lazyLoad = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;
      img.classList.add("loaded");
      lazyLoad.unobserve(img);
    }
  });
});
document
  .querySelectorAll("img[data-src]")
  .forEach((img) => lazyLoad.observe(img));

// requestAnimationFrame — smooth 60fps animations
function animate(element) {
  let position = 0;
  function step() {
    position += 2;
    element.style.transform = `translateX(${position}px)`;
    if (position < 300) {
      requestAnimationFrame(step); // Schedule next frame
    }
  }
  requestAnimationFrame(step);
}

// MEMORY TIP: Remove event listeners when done
const handler = () => console.log("clicked");
button.addEventListener("click", handler);
// Later, when element is removed:
button.removeEventListener("click", handler); // Prevents memory leak
```

---

> 💡 **Tip:** Focus on the sections marked with ⚠️ "Not covered in your course" first — these are knowledge gaps. Then master the covered topics with the 3 example levels.

**Happy Learning! 🚀☕**