# 📚 JavaScript Mastery Roadmap — Chai aur Javascript

> A complete checklist of JavaScript topics to become an expert.  
> ✅ = Covered in files | ⚠️ = **Not covered — needs learning!**

---

## 📂 Folder Structure Overview

| #   | Folder                | Files                                                                                                                                                                                           |
| --- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `01_Basics`           | `01_variables.js`, `02_dataTypes.js`, `03_conversionOperation.js`, `04_comparision.js`, `05_strings.js`, `06_nums_and_maths.js`, `07_dates_in_js.js`, `dataTypes-summary.js`, `test.js`         |
| 2   | `02_Basics`           | `01_arrays.js`, `02_arrays.js`, `03_objects.js`, `04_objects.js`                                                                                                                                |
| 3   | `03_Basics`           | `01_functions.js`, `02_scopes.js`, `03_arrow.js`, `04_iife.js`                                                                                                                                  |
| 4   | `04_Iterations`       | `for_each_loop.js`, `for_in_loop.js`, `for_of_loop.js`, `map_reduce.js`                                                                                                                         |
| 5   | `06_dom`              | `one.html`, `two.html`, `three.html`, `four.html`                                                                                                                                               |
| 6   | `07_events`           | `one.html`, `two.html`, `three.html`                                                                                                                                                            |
| 7   | `08_advance_one`      | `promises.js`, `ApiRequest.html`                                                                                                                                                                |
| 8   | `09_classes_and_oops` | `oop.js`, `object.js`, `prototype.js`, `myClasses.js`, `inheritance.js`, `call.js`, `bind.html`, `getter_setter.js`, `staticprop.js`, `mathpi.js`, `properties_get_set.js`, `object_get_set.js` |
| 9   | `10_fun_with_js`      | `closure.html`                                                                                                                                                                                  |

> **Note:** Folder `05` is missing from the directory (no `05_*` folder exists).

---

## 1️⃣ Basics — Variables & Data Types

### ✅ Covered Topics

| Topic                                                                                   | File                                      | Folder      |
| --------------------------------------------------------------------------------------- | ----------------------------------------- | ----------- |
| `const`, `let`, `var` declarations                                                      | `01_variables.js`                         | `01_Basics` |
| Variable without keyword (implicit global)                                              | `01_variables.js`                         | `01_Basics` |
| `console.table()`                                                                       | `01_variables.js`                         | `01_Basics` |
| `"use strict"` mode                                                                     | `02_dataTypes.js`                         | `01_Basics` |
| Primitive types: `Number`, `String`, `Boolean`, `null`, `undefined`, `Symbol`, `BigInt` | `02_dataTypes.js`, `dataTypes-summary.js` | `01_Basics` |
| Reference types: `Array`, `Object`, `Function`                                          | `dataTypes-summary.js`                    | `01_Basics` |
| `typeof` operator                                                                       | `02_dataTypes.js`, `dataTypes-summary.js` | `01_Basics` |
| `typeof null` quirk (returns `"object"`)                                                | `02_dataTypes.js`                         | `01_Basics` |
| Stack memory (Primitive) vs Heap memory (Non-Primitive)                                 | `dataTypes-summary.js`                    | `01_Basics` |
| JavaScript is dynamically typed                                                         | `dataTypes-summary.js`                    | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                               | Why Important                                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------------------ |
| **`var` vs `let` vs `const` hoisting differences**  | `var` is hoisted with `undefined`, `let`/`const` have Temporal Dead Zone (TDZ) |
| **`NaN` and `isNaN()` / `Number.isNaN()`**          | Common gotcha in type checking                                                 |
| **`typeof` for all types (comprehensive examples)** | Understanding every return value of typeof                                     |
| **Immutability of primitive values (deep concept)** | Understanding why strings/numbers are immutable                                |
| **Shallow copy vs Deep copy**                       | Critical for working with objects and arrays                                   |
| **Structured Clone (`structuredClone()`)**          | Modern deep cloning method                                                     |
| **WeakRef and FinalizationRegistry**                | Advanced memory management                                                     |

---

## 2️⃣ Type Conversion & Operations

### ✅ Covered Topics

| Topic                                                                                   | File                        | Folder      |
| --------------------------------------------------------------------------------------- | --------------------------- | ----------- |
| `Number()` conversion (`"33"` → `33`, `true` → `1`, `null` → `0`, `"abc"` → `NaN`)      | `03_conversionOperation.js` | `01_Basics` |
| `Boolean()` conversion (`""` → `false`, `"text"` → `true`, `0` → `false`, `1` → `true`) | `03_conversionOperation.js` | `01_Basics` |
| Arithmetic operators: `+`, `-`, `*`, `/`, `%`, `**`                                     | `03_conversionOperation.js` | `01_Basics` |
| String concatenation with `+`                                                           | `03_conversionOperation.js` | `01_Basics` |
| Type coercion in mixed operations (`"1" + 2` → `"12"`, `1 + 2 + "2"` → `"32"`)          | `03_conversionOperation.js` | `01_Basics` |
| Unary `+` operator (`+true` → `1`, `+""` → `0`)                                         | `03_conversionOperation.js` | `01_Basics` |
| Prefix/Postfix increment (`++counter`, `counter++`)                                     | `03_conversionOperation.js` | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                                        | Why Important                                          |
| ------------------------------------------------------------ | ------------------------------------------------------ |
| **`String()` conversion**                                    | Converting other types to string explicitly            |
| **`parseInt()` / `parseFloat()`**                            | Parsing numbers from strings with more control         |
| **Implicit vs Explicit coercion (in depth)**                 | Understanding when JS auto-converts types              |
| **Bitwise operators (`&`, `\|`, `^`, `~`, `<<`, `>>`)**      | Used in flags, permissions, performance tricks         |
| **Nullish coalescing operator (`??`)**                       | Modern alternative to `\|\|` for null/undefined checks |
| **Logical assignment operators (`??=`, `\|\|=`, `&&=`)**     | ES2021 shorthand assignments                           |
| **Optional chaining with function calls (`obj.method?.()`)** | Safe method calling                                    |

---

## 3️⃣ Comparison Operators

### ✅ Covered Topics

| Topic                                            | File                | Folder      |
| ------------------------------------------------ | ------------------- | ----------- |
| Comparison operators: `>`, `>=`, `<`, `==`, `!=` | `04_comparision.js` | `01_Basics` |
| Type coercion in comparisons (`"2" > 1`)         | `04_comparision.js` | `01_Basics` |
| `null` comparisons (quirky behavior)             | `04_comparision.js` | `01_Basics` |
| `undefined` comparisons                          | `04_comparision.js` | `01_Basics` |
| Strict equality `===` (no type coercion)         | `04_comparision.js` | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                        | Why Important                                     |
| ---------------------------- | ------------------------------------------------- |
| **`Object.is()` comparison** | Even stricter than `===` (handles `NaN`, `+0/-0`) |
| **Ternary operator (`? :`)** | Shorthand for conditionals                        |
| **`switch` statement**       | Multi-branch conditional                          |

---

## 4️⃣ Strings

### ✅ Covered Topics

| Topic                                                              | File            | Folder      |
| ------------------------------------------------------------------ | --------------- | ----------- |
| Template literals (`` `Hello ${name}` ``)                          | `05_strings.js` | `01_Basics` |
| String constructor (`new String()`)                                | `05_strings.js` | `01_Basics` |
| `__proto__` on strings                                             | `05_strings.js` | `01_Basics` |
| String methods: `length`, `toUpperCase()`, `indexOf()`, `charAt()` | `05_strings.js` | `01_Basics` |
| `substring()` and `slice()` (including negative index)             | `05_strings.js` | `01_Basics` |
| `trim()`                                                           | `05_strings.js` | `01_Basics` |
| `replace()`                                                        | `05_strings.js` | `01_Basics` |
| `split()`                                                          | `05_strings.js` | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                          | Why Important                                             |
| ---------------------------------------------- | --------------------------------------------------------- |
| **`includes()`, `startsWith()`, `endsWith()`** | Modern string search methods                              |
| **`repeat()`**                                 | Repeat a string N times                                   |
| **`padStart()` / `padEnd()`**                  | Padding strings to a certain length                       |
| **`replaceAll()`**                             | Replace all occurrences (ES2021)                          |
| **`matchAll()` with RegExp**                   | Advanced pattern matching                                 |
| **Raw strings (`String.raw`)**                 | Template tag for raw strings                              |
| **`at()` method**                              | Modern way to access characters (supports negative index) |

---

## 5️⃣ Numbers & Math

### ✅ Covered Topics

| Topic                                                       | File                   | Folder      |
| ----------------------------------------------------------- | ---------------------- | ----------- |
| `Number()` constructor                                      | `06_nums_and_maths.js` | `01_Basics` |
| `toString()`, `toFixed()`, `toPrecision()`                  | `06_nums_and_maths.js` | `01_Basics` |
| `toLocaleString()` (with locale `"en-IN"`)                  | `06_nums_and_maths.js` | `01_Basics` |
| `Math.abs()`, `Math.round()`, `Math.ceil()`, `Math.floor()` | `06_nums_and_maths.js` | `01_Basics` |
| `Math.random()`                                             | `06_nums_and_maths.js` | `01_Basics` |
| Random number in range formula                              | `06_nums_and_maths.js` | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                                                   | Why Important                                |
| ----------------------------------------------------------------------- | -------------------------------------------- |
| **`Math.max()`, `Math.min()`**                                          | Finding max/min values                       |
| **`Math.pow()`, `Math.sqrt()`, `Math.cbrt()`**                          | Power and root functions                     |
| **`Math.trunc()`**                                                      | Removes decimal part without rounding        |
| **`Number.isInteger()`, `Number.isFinite()`, `Number.isSafeInteger()`** | Numeric validation methods                   |
| **`Number.MAX_SAFE_INTEGER`, `Number.EPSILON`**                         | Understanding JS number limits               |
| **Floating point precision issues (`0.1 + 0.2`)**                       | Critical JS gotcha every developer must know |

---

## 6️⃣ Dates

### ✅ Covered Topics

| Topic                                                               | File                | Folder      |
| ------------------------------------------------------------------- | ------------------- | ----------- |
| `new Date()` constructor (current date)                             | `07_dates_in_js.js` | `01_Basics` |
| Date with year/month/day arguments (month is 0-indexed)             | `07_dates_in_js.js` | `01_Basics` |
| Date from string (`"2023-01-14"`, `"01-14-2023"`)                   | `07_dates_in_js.js` | `01_Basics` |
| `toString()`, `toDateString()`, `toISOString()`, `toJSON()`         | `07_dates_in_js.js` | `01_Basics` |
| `toLocaleDateString()`, `toLocaleString()`, `toLocaleTimeString()`  | `07_dates_in_js.js` | `01_Basics` |
| `Date.now()` (timestamp in ms)                                      | `07_dates_in_js.js` | `01_Basics` |
| `getTime()`, `getDate()`, `getDay()`, `getMonth()`, `getFullYear()` | `07_dates_in_js.js` | `01_Basics` |
| `toLocaleString()` with formatting options (`weekday`, `dateStyle`) | `07_dates_in_js.js` | `01_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                                           | Why Important                                      |
| --------------------------------------------------------------- | -------------------------------------------------- |
| **`setDate()`, `setMonth()`, `setFullYear()` (setter methods)** | Modifying dates programmatically                   |
| **Date comparison techniques**                                  | Comparing two dates reliably                       |
| **Date libraries (Day.js, date-fns) awareness**                 | Real-world apps use libraries for complex date ops |
| **`Intl.DateTimeFormat`**                                       | Modern internationalization for dates              |

---

## 7️⃣ Arrays

### ✅ Covered Topics

| Topic                                              | File           | Folder      |
| -------------------------------------------------- | -------------- | ----------- |
| Array declaration (literal `[]` and `new Array()`) | `01_arrays.js` | `02_Basics` |
| `push()`, `pop()`, `unshift()`, `shift()`          | `01_arrays.js` | `02_Basics` |
| `includes()`, `indexOf()`                          | `01_arrays.js` | `02_Basics` |
| `join()`                                           | `01_arrays.js` | `02_Basics` |
| `slice()` vs `splice()` (key difference!)          | `01_arrays.js` | `02_Basics` |
| `concat()`                                         | `02_arrays.js` | `02_Basics` |
| Spread operator (`...`) for merging arrays         | `02_arrays.js` | `02_Basics` |
| `flat()` with depth parameter                      | `02_arrays.js` | `02_Basics` |
| `Array.isArray()`                                  | `02_arrays.js` | `02_Basics` |
| `Array.from()`                                     | `02_arrays.js` | `02_Basics` |
| `Array.of()`                                       | `02_arrays.js` | `02_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                     | Why Important                               |
| ----------------------------------------- | ------------------------------------------- |
| **`find()` and `findIndex()`**            | Find first matching element/index           |
| **`findLast()` and `findLastIndex()`**    | ES2023 — find from end                      |
| **`some()` and `every()`**                | Check if any/all elements match condition   |
| **`sort()` and custom comparator**        | Sorting arrays (tricky with numbers!)       |
| **`reverse()` and `toReversed()`**        | Reversing arrays (mutating vs non-mutating) |
| **`toSorted()`, `toSpliced()`, `with()`** | ES2023 non-mutating array methods           |
| **`fill()` and `copyWithin()`**           | Less common but useful methods              |
| **Array destructuring**                   | `const [a, b, ...rest] = arr`               |
| **`at()` method**                         | Modern element access with negative index   |

---

## 8️⃣ Objects

### ✅ Covered Topics

| Topic                                                  | File                             | Folder      |
| ------------------------------------------------------ | -------------------------------- | ----------- |
| Object literals `{}`                                   | `03_objects.js`, `04_objects.js` | `02_Basics` |
| Singleton objects (`new Object()` vs `{}`)             | `04_objects.js`                  | `02_Basics` |
| Dot notation & bracket notation                        | `03_objects.js`                  | `02_Basics` |
| Symbol as object key (`[mySym]: "value"`)              | `03_objects.js`                  | `02_Basics` |
| `Object.freeze()`                                      | `03_objects.js`                  | `02_Basics` |
| Adding methods to objects                              | `03_objects.js`                  | `02_Basics` |
| `this` keyword in object methods                       | `03_objects.js`                  | `02_Basics` |
| Nested objects                                         | `04_objects.js`                  | `02_Basics` |
| Optional chaining (`?.`)                               | `04_objects.js`                  | `02_Basics` |
| `Object.assign()`                                      | `04_objects.js`                  | `02_Basics` |
| Spread operator for objects (`{...obj1, ...obj2}`)     | `04_objects.js`                  | `02_Basics` |
| `Object.keys()`, `Object.values()`, `Object.entries()` | `04_objects.js`                  | `02_Basics` |
| `hasOwnProperty()`                                     | `04_objects.js`                  | `02_Basics` |
| Object destructuring (with renaming)                   | `04_objects.js`                  | `02_Basics` |
| JSON structure understanding                           | `04_objects.js`                  | `02_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                               | Why Important                                   |
| --------------------------------------------------- | ----------------------------------------------- |
| **`Object.seal()` vs `Object.freeze()` difference** | Seal allows modification but no add/delete      |
| **`Object.fromEntries()`**                          | Convert entries back to object                  |
| **`JSON.stringify()` / `JSON.parse()`**             | Serialization/deserialization — used everywhere |
| **Computed property names `{ [expr]: val }`**       | Dynamic key creation                            |
| **Object shorthand properties `{ name, age }`**     | ES6 shorthand when key = variable name          |
| **`Object.groupBy()` (ES2024)**                     | Grouping array items into object                |

---

## 9️⃣ Functions

### ✅ Covered Topics

| Topic                                                          | File                              | Folder      |
| -------------------------------------------------------------- | --------------------------------- | ----------- |
| Function declaration                                           | `01_functions.js`, `02_scopes.js` | `03_Basics` |
| Function expression                                            | `02_scopes.js`                    | `03_Basics` |
| Rest parameters (`...args`)                                    | `01_functions.js`                 | `03_Basics` |
| Passing objects to functions                                   | `01_functions.js`                 | `03_Basics` |
| Passing arrays to functions                                    | `01_functions.js`                 | `03_Basics` |
| Arrow functions (`() => {}`)                                   | `03_arrow.js`                     | `03_Basics` |
| Arrow function implicit return (`=> expr` and `=> (expr)`)     | `03_arrow.js`                     | `03_Basics` |
| Returning object from arrow function (`=> ({})`)               | `03_arrow.js`                     | `03_Basics` |
| `this` keyword in arrow functions vs regular functions         | `03_arrow.js`                     | `03_Basics` |
| IIFE (Immediately Invoked Function Expression) — named & arrow | `04_iife.js`                      | `03_Basics` |

### ⚠️ Missing Topics — NOT in files

| Topic                                           | Why Important                                       |
| ----------------------------------------------- | --------------------------------------------------- |
| **Default parameters (`function fn(a = 10)`)**  | Setting fallback values                             |
| **Callback functions pattern**                  | Foundation of async JS                              |
| **Higher-order functions concept**              | Functions that take/return functions                |
| **Recursion**                                   | Function calling itself — essential for trees, etc. |
| **`arguments` object**                          | Legacy way to access all arguments                  |
| **Function currying**                           | Creating specialized functions                      |
| **Memoization**                                 | Caching function results for performance            |
| **Generator functions (`function*` / `yield`)** | Creating iterators, lazy evaluation                 |

---

## 🔟 Scope & Hoisting

### ✅ Covered Topics

| Topic                                                               | File           | Folder           |
| ------------------------------------------------------------------- | -------------- | ---------------- |
| Function scope (nested functions accessing outer variables)         | `02_scopes.js` | `03_Basics`      |
| Lexical scoping                                                     | `closure.html` | `10_fun_with_js` |
| Function declaration hoisting (can call before definition)          | `02_scopes.js` | `03_Basics`      |
| Function expression NOT hoisted (error if called before definition) | `02_scopes.js` | `03_Basics`      |

### ⚠️ Missing Topics — NOT in files

| Topic                                   | Why Important                                      |
| --------------------------------------- | -------------------------------------------------- |
| **Block scope (`let`/`const` in `{}`)** | Understanding `let` vs `var` in blocks             |
| **Temporal Dead Zone (TDZ)**            | Why `let`/`const` can't be used before declaration |
| **Global scope vs Module scope**        | How `var` pollutes global, modules isolate         |
| **Variable shadowing**                  | When inner variable hides outer one                |
| **Scope chain (in detail)**             | How JS resolves variables up the chain             |

---

## 1️⃣1️⃣ Iterations & Loops

### ✅ Covered Topics

| Topic                                                | File                               | Folder          |
| ---------------------------------------------------- | ---------------------------------- | --------------- |
| `forEach()` with callback                            | `for_each_loop.js`                 | `04_Iterations` |
| `forEach()` with named function reference            | `for_each_loop.js`                 | `04_Iterations` |
| `forEach()` with `(item, index, array)` parameters   | `for_each_loop.js`                 | `04_Iterations` |
| `forEach()` on array of objects                      | `for_each_loop.js`                 | `04_Iterations` |
| `forEach()` does NOT return values                   | `map_reduce.js`                    | `04_Iterations` |
| `for...of` loop (arrays, strings)                    | `for_of_loop.js`                   | `04_Iterations` |
| `for...of` with `Map` (destructuring `[key, value]`) | `for_of_loop.js`                   | `04_Iterations` |
| `for...of` does NOT work on plain objects            | `for_of_loop.js`                   | `04_Iterations` |
| `for...in` loop (objects, arrays)                    | `for_in_loop.js`                   | `04_Iterations` |
| `for...in` does NOT work on `Map`                    | `for_in_loop.js`                   | `04_Iterations` |
| `Map` data structure (`.set()`, `.get()`)            | `for_of_loop.js`, `for_in_loop.js` | `04_Iterations` |
| `filter()`                                           | `map_reduce.js`                    | `04_Iterations` |
| `map()`                                              | `map_reduce.js`                    | `04_Iterations` |
| Method chaining (`.map().map().filter()`)            | `map_reduce.js`                    | `04_Iterations` |
| `reduce()` with accumulator and initial value        | `map_reduce.js`                    | `04_Iterations` |
| `reduce()` on array of objects (shopping cart total) | `map_reduce.js`                    | `04_Iterations` |

### ⚠️ Missing Topics — NOT in files

| Topic                                      | Why Important                                     |
| ------------------------------------------ | ------------------------------------------------- |
| **`for` loop (basic `for(let i=0; ...)`)** | Fundamental loop — surprisingly not in files!     |
| **`while` loop**                           | Loop with pre-condition check                     |
| **`do...while` loop**                      | Loop with post-condition check                    |
| **`break` and `continue`**                 | Only `continue` shown briefly in `for_of_loop.js` |
| **Labeled statements**                     | Breaking out of nested loops                      |
| **`Set` data structure**                   | Unique values collection                          |
| **`WeakMap` and `WeakSet`**                | Garbage-collection-friendly collections           |
| **Iterators & Iterables protocol**         | Custom iteration with `Symbol.iterator`           |

---

## 1️⃣2️⃣ DOM Manipulation

### ✅ Covered Topics

| Topic                                                                      | File                                 | Folder                      |
| -------------------------------------------------------------------------- | ------------------------------------ | --------------------------- |
| `document.querySelector()`                                                 | `one.html`, `two.html`, `four.html`  | `06_dom`                    |
| `document.getElementById()`                                                | `one.html` (implied), `closure.html` | `06_dom` / `10_fun_with_js` |
| DOM element properties: `id`, `className`, `innerHTML`, `textContent`      | `one.html`                           | `06_dom`                    |
| Accessing children: `.children`, `.children[i]`, `.firstElementChild`      | `two.html`                           | `06_dom`                    |
| Iterating over children with `for` loop                                    | `two.html`                           | `06_dom`                    |
| Changing styles via JS (`.style.color = "orange"`)                         | `two.html`                           | `06_dom`                    |
| `document.createElement()`                                                 | `four.html`                          | `06_dom`                    |
| `appendChild()`                                                            | `four.html`                          | `06_dom`                    |
| `document.createTextNode()` (optimized approach)                           | `four.html`                          | `06_dom`                    |
| `replaceWith()`                                                            | `four.html`                          | `06_dom`                    |
| `outerHTML`                                                                | `four.html`                          | `06_dom`                    |
| `.remove()`                                                                | `four.html`                          | `06_dom`                    |
| CSS selectors in JS (`li:nth-child(2)`, `li:first-child`, `li:last-child`) | `four.html`                          | `06_dom`                    |

### ⚠️ Missing Topics — NOT in files

| Topic                                                                  | Why Important                     |
| ---------------------------------------------------------------------- | --------------------------------- |
| **`querySelectorAll()` and NodeList vs HTMLCollection**                | Selecting multiple elements       |
| **`getElementsByClassName()` / `getElementsByTagName()`**              | Older but still used methods      |
| **`classList` API (`add`, `remove`, `toggle`, `contains`)**            | Modern class manipulation         |
| **`setAttribute()` / `getAttribute()` / `dataset`**                    | Working with HTML attributes      |
| **`parentNode` / `parentElement` / `nextSibling` / `previousSibling`** | Full DOM traversal                |
| **`insertBefore()` / `insertAdjacentHTML()`**                          | More insertion methods            |
| **`cloneNode()`**                                                      | Cloning DOM elements              |
| **`DocumentFragment`**                                                 | Performance: batch DOM insertions |
| **`MutationObserver`**                                                 | Watch for DOM changes             |
| **`window` object properties (`innerWidth`, `scrollY`, etc.)**         | Browser window API                |
| **`localStorage` / `sessionStorage`**                                  | Client-side data storage          |

---

## 1️⃣3️⃣ Events

### ✅ Covered Topics

| Topic                                                                                                                                          | File                                 | Folder                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------ |
| `addEventListener("click", callback)`                                                                                                          | `one.html`, `two.html`, `three.html` | `07_events`                    |
| `onclick` property                                                                                                                             | `one.html`, `closure.html`           | `07_events` / `10_fun_with_js` |
| Event object properties: `type`, `timestamp`, `target`, `clientX`, `clientY`, `screenX`, `screenY`, `altkey`, `ctrlkey`, `shiftkey`, `keyCode` | `one.html`                           | `07_events`                    |
| `e.preventDefault()`                                                                                                                           | `one.html`                           | `07_events`                    |
| `e.stopPropagation()`                                                                                                                          | `one.html`                           | `07_events`                    |
| Event bubbling vs Event capturing (3rd parameter `true`/`false`)                                                                               | `one.html`                           | `07_events`                    |
| Event delegation pattern (listening on parent `#images`)                                                                                       | `one.html`                           | `07_events`                    |
| `e.target.tagName` for filtering events                                                                                                        | `one.html`                           | `07_events`                    |
| `parentNode.remove()` (removing parent via event)                                                                                              | `one.html`                           | `07_events`                    |
| `setTimeout()` and `clearTimeout()`                                                                                                            | `two.html`                           | `07_events`                    |
| `setInterval()` and `clearInterval()`                                                                                                          | `three.html`                         | `07_events`                    |

### ⚠️ Missing Topics — NOT in files

| Topic                                                               | Why Important                         |
| ------------------------------------------------------------------- | ------------------------------------- |
| **Keyboard events (`keydown`, `keyup`, `keypress`)**                | Form input handling                   |
| **Form events (`submit`, `change`, `input`, `focus`, `blur`)**      | Essential for form handling           |
| **Mouse events (`mouseover`, `mouseout`, `mousemove`, `dblclick`)** | Interactive UI elements               |
| **Scroll events & `IntersectionObserver`**                          | Infinite scroll, lazy loading         |
| **Touch events (mobile)**                                           | `touchstart`, `touchmove`, `touchend` |
| **Custom events (`new CustomEvent()`)**                             | Creating your own events              |
| **`removeEventListener()`**                                         | Cleanup to prevent memory leaks       |
| **Debouncing and Throttling**                                       | Performance patterns for events       |
| **`requestAnimationFrame()`**                                       | Smooth animations                     |

---

## 1️⃣4️⃣ Asynchronous JavaScript

### ✅ Covered Topics

| Topic                                                | File              | Folder           |
| ---------------------------------------------------- | ----------------- | ---------------- |
| `new Promise(resolve, reject)`                       | `promises.js`     | `08_advance_one` |
| `.then()` chaining                                   | `promises.js`     | `08_advance_one` |
| `.catch()` for error handling                        | `promises.js`     | `08_advance_one` |
| `.finally()`                                         | `promises.js`     | `08_advance_one` |
| Passing data through `resolve()`                     | `promises.js`     | `08_advance_one` |
| `.then()` chain returning values                     | `promises.js`     | `08_advance_one` |
| `async` / `await`                                    | `promises.js`     | `08_advance_one` |
| `try` / `catch` with async/await                     | `promises.js`     | `08_advance_one` |
| `fetch()` API                                        | `promises.js`     | `08_advance_one` |
| `response.json()`                                    | `promises.js`     | `08_advance_one` |
| `XMLHttpRequest` (XHR)                               | `ApiRequest.html` | `08_advance_one` |
| `xhr.open()`, `xhr.send()`, `xhr.onreadystatechange` | `ApiRequest.html` | `08_advance_one` |
| `xhr.readyState === 4` check                         | `ApiRequest.html` | `08_advance_one` |
| `JSON.parse()` for XHR responses                     | `ApiRequest.html` | `08_advance_one` |

### ⚠️ Missing Topics — NOT in files

| Topic                                       | Why Important                                          |
| ------------------------------------------- | ------------------------------------------------------ |
| **`Promise.all()`**                         | Run multiple promises in parallel, fail if any fails   |
| **`Promise.allSettled()`**                  | Wait for all promises regardless of result             |
| **`Promise.race()`**                        | First settled promise wins                             |
| **`Promise.any()`**                         | First fulfilled promise wins                           |
| **Microtask queue vs Macrotask queue**      | Understanding event loop priority                      |
| **Event Loop (detailed)**                   | Call stack, task queue, microtask queue — foundational |
| **`AbortController` with `fetch()`**        | Cancelling HTTP requests                               |
| **Error handling patterns (custom errors)** | `class CustomError extends Error`                      |
| **`for await...of`**                        | Async iteration                                        |
| **Web Workers**                             | Running JS in background threads                       |
| **Service Workers**                         | Offline-first apps, PWA foundation                     |

---

## 1️⃣5️⃣ OOP — Object-Oriented Programming

### ✅ Covered Topics

| Topic                                                       | File                        | Folder                |
| ----------------------------------------------------------- | --------------------------- | --------------------- |
| Object literals with methods                                | `oop.js`                    | `09_classes_and_oops` |
| Constructor functions (with `new` keyword)                  | `oop.js`, `object.js`       | `09_classes_and_oops` |
| How `new` keyword works (behind the scenes)                 | `object.js`                 | `09_classes_and_oops` |
| `instanceof` operator                                       | `oop.js`, `inheritance.js`  | `09_classes_and_oops` |
| `.constructor` property                                     | `oop.js`                    | `09_classes_and_oops` |
| `prototype` property on functions                           | `object.js`                 | `09_classes_and_oops` |
| Adding methods via `.prototype`                             | `object.js`, `prototype.js` | `09_classes_and_oops` |
| Prototypal inheritance (`__proto__`)                        | `prototype.js`              | `09_classes_and_oops` |
| `Object.setPrototypeOf()`                                   | `prototype.js`              | `09_classes_and_oops` |
| `Object.prototype` — adding to all objects                  | `prototype.js`              | `09_classes_and_oops` |
| `Array.prototype` — adding to all arrays                    | `prototype.js`              | `09_classes_and_oops` |
| `String.prototype` — adding custom method (`trueLength`)    | `prototype.js`              | `09_classes_and_oops` |
| ES6 `class` syntax                                          | `myClasses.js`              | `09_classes_and_oops` |
| `constructor()` method in classes                           | `myClasses.js`              | `09_classes_and_oops` |
| Class methods                                               | `myClasses.js`              | `09_classes_and_oops` |
| Class vs Constructor function (behind the scene comparison) | `myClasses.js`              | `09_classes_and_oops` |
| `extends` (class inheritance)                               | `inheritance.js`            | `09_classes_and_oops` |
| `super()` to call parent constructor                        | `inheritance.js`            | `09_classes_and_oops` |
| `call()` method (borrowing functions)                       | `call.js`                   | `09_classes_and_oops` |
| `bind()` method (preserving `this` in event handlers)       | `bind.html`                 | `09_classes_and_oops` |
| `static` methods (class-only, not on instances)             | `staticprop.js`             | `09_classes_and_oops` |
| Getters and Setters in classes (`get` / `set`)              | `getter_setter.js`          | `09_classes_and_oops` |
| Getters and Setters via `Object.defineProperty()`           | `properties_get_set.js`     | `09_classes_and_oops` |
| Getters and Setters in object literals                      | `object_get_set.js`         | `09_classes_and_oops` |
| `Object.create()`                                           | `object_get_set.js`         | `09_classes_and_oops` |
| `Object.getOwnPropertyDescriptor()`                         | `mathpi.js`                 | `09_classes_and_oops` |
| `Object.defineProperty()` (writable, enumerable flags)      | `mathpi.js`                 | `09_classes_and_oops` |
| Property descriptors concept                                | `mathpi.js`                 | `09_classes_and_oops` |

### ⚠️ Missing Topics — NOT in files

| Topic                                        | Why Important                                   |
| -------------------------------------------- | ----------------------------------------------- |
| **`apply()` method**                         | Similar to `call()` but with array of arguments |
| **Private class fields (`#field`)**          | True encapsulation in ES2022                    |
| **Private methods (`#method()`)**            | ES2022 private class methods                    |
| **`static` fields**                          | Class-level data                                |
| **Abstract classes pattern**                 | Simulating abstract classes in JS               |
| **Mixins pattern**                           | Combining behaviors from multiple sources       |
| **Prototype chain (deep understanding)**     | How property lookup travels up the chain        |
| **`Object.getPrototypeOf()`**                | Modern way to get prototype                     |
| **`Symbol.toPrimitive`, `Symbol.iterator`**  | Customizing object behavior                     |
| **Encapsulation, Abstraction, Polymorphism** | Core OOP principles in depth                    |

---

## 1️⃣6️⃣ Closures

### ✅ Covered Topics

| Topic                                                         | File           | Folder           |
| ------------------------------------------------------------- | -------------- | ---------------- |
| Lexical scoping (inner function accessing outer variable)     | `closure.html` | `10_fun_with_js` |
| Closure concept (returned function remembers outer scope)     | `closure.html` | `10_fun_with_js` |
| Practical closure: `clickHandler(color)` returning a function | `closure.html` | `10_fun_with_js` |

### ⚠️ Missing Topics — NOT in files

| Topic                                                  | Why Important                                  |
| ------------------------------------------------------ | ---------------------------------------------- |
| **Closure with loops (classic `var` in loop problem)** | Very common interview question                 |
| **Data privacy with closures (module pattern)**        | Creating private variables                     |
| **Closure memory implications**                        | Understanding when closures cause memory leaks |
| **Counter / Factory pattern using closures**           | Practical use cases                            |

---

## 1️⃣7️⃣ Topics Completely Missing (No folder/file at all)

These are critical JavaScript topics that have **NO folder or file** in your course:

### 🔴 Control Flow

| Topic                                 | Why Important                                  |
| ------------------------------------- | ---------------------------------------------- |
| **`if / else if / else`**             | Basic conditional branching — not in any file! |
| **`switch` statement**                | Multi-case branching                           |
| **`for` loop**                        | Most fundamental loop — not in any file!       |
| **`while` / `do...while`**            | Conditional loops                              |
| **Ternary operator**                  | Shorthand conditionals                         |
| **`try / catch / finally` (general)** | Only shown in async context                    |

### 🔴 Error Handling

| Topic                                                                       | Why Important                    |
| --------------------------------------------------------------------------- | -------------------------------- |
| **`throw` statement**                                                       | Throwing custom errors           |
| **Error types: `TypeError`, `ReferenceError`, `SyntaxError`, `RangeError`** | Understanding different errors   |
| **Custom Error classes**                                                    | `class MyError extends Error {}` |

### 🔴 Modules (ES Modules)

| Topic                                       | Why Important                                    |
| ------------------------------------------- | ------------------------------------------------ |
| **`import` / `export`**                     | Modern module system — essential for any project |
| **`export default`**                        | Default exports                                  |
| **Dynamic imports (`import()`)**            | Lazy loading modules                             |
| **CommonJS (`require` / `module.exports`)** | Node.js module system                            |

### 🔴 Regular Expressions (RegExp)

| Topic                                                     | Why Important           |
| --------------------------------------------------------- | ----------------------- |
| **RegExp syntax (`/pattern/flags`)**                      | Pattern matching        |
| **`test()`, `match()`, `exec()`, `replace()` with regex** | Common regex operations |
| **Character classes, quantifiers, groups**                | Building patterns       |

### 🔴 Destructuring (Advanced)

| Topic                                          | Why Important                    |
| ---------------------------------------------- | -------------------------------- |
| **Array destructuring (`const [a, b] = arr`)** | Only object destructuring shown  |
| **Nested destructuring**                       | Deep unpacking                   |
| **Destructuring with default values**          | Fallback values in destructuring |
| **Swap variables (`[a, b] = [b, a]`)**         | Elegant swap pattern             |

### 🔴 Spread & Rest (Advanced Usage)

| Topic                                                   | Why Important             |
| ------------------------------------------------------- | ------------------------- |
| **Spread in function calls (`fn(...args)`)**            | Dynamic argument passing  |
| **Object rest properties (`const {a, ...rest} = obj`)** | Extracting specific props |

### 🔴 `this` Keyword (Deep Dive)

| Topic                                                     | Why Important         |
| --------------------------------------------------------- | --------------------- |
| **`this` in global context (browser vs Node.js)**         | Only briefly touched  |
| **`this` in strict mode**                                 | Different behavior    |
| **`this` in nested functions**                            | Common confusion      |
| **Explicit binding (`call`, `apply`, `bind`) comparison** | `apply()` not covered |

### 🔴 Advanced JavaScript

| Topic                                                | Why Important                                    |
| ---------------------------------------------------- | ------------------------------------------------ |
| **Proxy and Reflect**                                | Intercepting object operations, meta-programming |
| **Symbols (advanced usage)**                         | Well-known symbols, `Symbol.iterator`, etc.      |
| **WeakMap, WeakSet**                                 | Garbage-collection-friendly collections          |
| **Iterators and Generators**                         | `function*`, `yield`, custom iterables           |
| **Tagged template literals**                         | Custom string processing                         |
| **Typed Arrays (`Int8Array`, `Float32Array`, etc.)** | Binary data handling                             |
| **`eval()` and why to avoid it**                     | Security implications                            |

### 🔴 Browser APIs

| Topic                                 | Why Important              |
| ------------------------------------- | -------------------------- |
| **`localStorage` / `sessionStorage`** | Persisting data in browser |
| **`History` API**                     | SPA navigation             |
| **`Geolocation` API**                 | Location-based features    |
| **`Notification` API**                | Push notifications         |
| **`WebSocket`**                       | Real-time communication    |
| **`Canvas` API**                      | Drawing graphics           |
| **`Drag and Drop` API**               | Interactive UI             |
| **`Clipboard` API**                   | Copy/paste functionality   |
| **`Performance` API**                 | Measuring performance      |

### 🔴 Design Patterns

| Topic                          | Why Important                     |
| ------------------------------ | --------------------------------- |
| **Module pattern**             | Encapsulation using closures/IIFE |
| **Singleton pattern**          | Only mentioned, not implemented   |
| **Observer pattern (Pub/Sub)** | Event-driven architecture         |
| **Factory pattern**            | Object creation                   |
| **Strategy pattern**           | Interchangeable algorithms        |

### 🔴 Modern JavaScript Features (ES6+)

| Topic                                                 | Why Important                                |
| ----------------------------------------------------- | -------------------------------------------- |
| **`Map` (advanced: chaining, conversion)**            | Only basic usage shown                       |
| **`Set`**                                             | Unique value collection — not covered at all |
| **`for await...of`**                                  | Async iteration                              |
| **Top-level `await`**                                 | Using await outside async functions          |
| **Optional chaining with methods (`obj.method?.()`)** | Safe method calls                            |
| **`globalThis`**                                      | Cross-environment global reference           |
| **`queueMicrotask()`**                                | Scheduling microtasks                        |

### 🔴 Testing

| Topic                                         | Why Important           |
| --------------------------------------------- | ----------------------- |
| **Unit testing basics (Jest, Vitest, Mocha)** | Code quality            |
| **Test-Driven Development (TDD)**             | Development methodology |
| **Mocking and Spying**                        | Isolating tests         |

### 🔴 Performance & Optimization

| Topic                                        | Why Important              |
| -------------------------------------------- | -------------------------- |
| **Debouncing & Throttling (implementation)** | Optimizing event handlers  |
| **Lazy loading**                             | Performance optimization   |
| **Memory management & garbage collection**   | Only Stack vs Heap covered |
| **`requestAnimationFrame()`**                | Smooth animations          |

---

## 📊 Summary — Coverage Score

| Category                     | Covered | Missing | Score  |
| ---------------------------- | ------- | ------- | ------ |
| Variables & Data Types       | 10      | 7       | 59%    |
| Type Conversion & Operations | 7       | 7       | 50%    |
| Comparisons                  | 5       | 3       | 63%    |
| Strings                      | 8       | 7       | 53%    |
| Numbers & Math               | 6       | 6       | 50%    |
| Dates                        | 8       | 4       | 67%    |
| Arrays                       | 11      | 9       | 55%    |
| Objects                      | 15      | 6       | 71%    |
| Functions                    | 10      | 8       | 56%    |
| Scope & Hoisting             | 4       | 5       | 44%    |
| Iterations & Loops           | 16      | 8       | 67%    |
| DOM Manipulation             | 13      | 11      | 54%    |
| Events                       | 11      | 9       | 55%    |
| Async JavaScript             | 14      | 11      | 56%    |
| OOP                          | 28      | 10      | 74%    |
| Closures                     | 3       | 4       | 43%    |
| **Control Flow**             | **0**   | **6**   | **0%** |
| **Modules**                  | **0**   | **4**   | **0%** |
| **RegExp**                   | **0**   | **3**   | **0%** |
| **Error Handling**           | **0**   | **3**   | **0%** |
| **Design Patterns**          | **0**   | **5**   | **0%** |
| **Testing**                  | **0**   | **3**   | **0%** |

---

## 🎯 Recommended Learning Order for Missing Topics

1. ✊ **Control Flow** — `if/else`, `for`, `while`, `switch`, ternary (fundamentals!)
2. ❌ **Error Handling** — `try/catch/finally`, custom errors
3. 📦 **Modules** — `import/export`, CommonJS
4. 🔍 **RegExp** — pattern matching
5. 🧩 **Destructuring & Spread (Advanced)** — array destructuring, nested, defaults
6. 🔗 **`this` Deep Dive** — all contexts, `apply()`
7. 📦 **`Set`, `WeakMap`, `WeakSet`** — collections
8. 🔄 **Promise combinators** — `Promise.all()`, `race()`, `allSettled()`, `any()`
9. ⚡ **Event Loop** — microtask vs macrotask queue
10. 🏗️ **Design Patterns** — Module, Singleton, Observer
11. 🌐 **Browser APIs** — `localStorage`, `WebSocket`, `Canvas`
12. 🔬 **Testing** — Jest/Vitest basics
13. 🚀 **Advanced** — Proxy, Reflect, Generators, Symbols

---

> 💡 **Tip:** Focus on the **🔴 red sections** first — these are complete blind spots in your learning materials. Then revisit **⚠️ missing sub-topics** within the sections you've already started.

**Happy Learning! 🚀☕**
