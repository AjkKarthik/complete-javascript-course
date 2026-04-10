# Complete JavaScript Course — Project Summary

## Overview

This repository contains the **starter and final code** for all 18 sections of the *Complete JavaScript Course* by Jonas Schmedtmann (available on Udemy). It is designed as a companion resource for students: each section includes a `starter/` folder (where students write their own code) and a `final/` folder (completed reference code matching the course videos).

The course takes learners from JavaScript fundamentals all the way to advanced topics such as asynchronous programming, object-oriented design, and modern build tooling, culminating in a full-scale MVC web application.

---

## Repository Structure

```
complete-javascript-course/
├── 01-Fundamentals-Part-1/
├── 02-Fundamentals-Part-2/
├── 03-Developer-Skills/
├── 04-HTML-CSS/
├── 05-Guess-My-Number/
├── 06-Modal/
├── 07-Pig-Game/
├── 08-Behind-the-Scenes/
├── 09-Data-Structures-Operators/
├── 10-Functions/
├── 11-Arrays-Bankist/
├── 12-Numbers-Dates-Timers-Bankist/
├── 13-Advanced-DOM-Bankist/
├── 14-OOP/
├── 15-Mapty/
├── 16-Asynchronous/
├── 17-Modern-JS-Modules-Tooling/
└── 18-forkify/
```

Each directory (except `04-HTML-CSS`) contains:
- `starter/` — blank or partially complete files for hands-on practice
- `final/` — completed code as shown in the videos

---

## Section-by-Section Breakdown

### Section 01 — JavaScript Fundamentals, Part 1
**Type:** Learning  
**Complexity:** Beginner  

Introduces the absolute basics of JavaScript:
- Variables (`let`, `const`, `var`) and data types
- Arithmetic, comparison, and logical operators
- Template literals and type coercion
- Truthy/falsy values
- `if/else` control flow

---

### Section 02 — JavaScript Fundamentals, Part 2
**Type:** Learning  
**Complexity:** Beginner  

Builds on Part 1 with more language features:
- Strict mode (`'use strict'`)
- Function declarations, expressions, and arrow functions
- Arrays and objects
- Basic array/object methods
- `for` and `while` loops, `break`, `continue`
- Ternary operator

---

### Section 03 — How to Think Like a Developer
**Type:** Learning  
**Complexity:** Beginner  

Focuses on problem-solving methodology and debugging skills:
- Breaking problems into sub-problems
- Using browser DevTools and the debugger
- Reading MDN documentation
- Using `console.log`, `console.warn`, `console.error`
- Practical example: temperature amplitude calculator

---

### Section 04 — HTML & CSS Crash Course
**Type:** Learning  
**Complexity:** Beginner  

An HTML and CSS reference section with no JavaScript content. Provides the front-end foundation needed for the DOM manipulation projects that follow.

---

### Section 05 — Guess My Number!
**Type:** Project (DOM Manipulation)  
**Complexity:** Beginner–Intermediate  

First interactive game project:
- Selecting and updating DOM elements (`querySelector`, `textContent`, `style`)
- Listening for click events
- Game state management (score, high score)
- Random number generation
- CSS manipulation from JavaScript

**Game:** The player guesses a secret number between 1 and 20, receiving "Too High" or "Too Low" feedback until they guess correctly.

---

### Section 06 — Modal Window
**Type:** Project (DOM & Events)  
**Complexity:** Intermediate  

A small but essential UI pattern:
- Opening and closing a modal dialog
- `classList.add` / `classList.remove`
- Handling multiple buttons with the same action
- Keyboard events (`keydown`, `Escape` key)

---

### Section 07 — Pig Game
**Type:** Project (Game Development)  
**Complexity:** Intermediate  

A two-player turn-based dice game:
- Multi-state game logic (current score, total scores, active player)
- Multiple event listeners on different buttons
- Switching active players and resetting state
- Game win condition detection
- DOM updates reflecting game state

---

### Section 08 — How JavaScript Works Behind the Scenes
**Type:** Learning  
**Complexity:** Intermediate  

A deep dive into the JavaScript engine and runtime:
- Execution contexts and the call stack
- Scoping and the scope chain
- Variable environments
- Hoisting and the Temporal Dead Zone (TDZ)
- The `this` keyword in different contexts

---

### Section 09 — Data Structures, Modern Operators & Strings
**Type:** Learning  
**Complexity:** Intermediate  

Modern JavaScript syntax and built-in data structures:
- Array and object destructuring
- Spread (`...`) and rest operators
- Short-circuit evaluation (`&&`, `||`)
- Nullish coalescing (`??`)
- Optional chaining (`?.`)
- Enhanced object literals
- `for...of` loops
- `Map` and `Set` data structures
- `Object.entries()`, `Object.keys()`, `Object.values()`
- String methods

---

### Section 10 — A Closer Look at Functions
**Type:** Learning  
**Complexity:** Intermediate–Advanced  

Advanced function concepts:
- Default parameters
- Value vs. reference when passing arguments
- First-class and higher-order functions
- Closures and their practical uses
- IIFEs (Immediately Invoked Function Expressions)
- `call()`, `apply()`, and `bind()`

---

### Section 11 — Working with Arrays (Bankist App)
**Type:** Learning + Project  
**Complexity:** Intermediate  

Comprehensive coverage of array methods, applied to a banking app:
- `forEach`, `map`, `filter`, `reduce`
- `find`, `findIndex`, `includes`, `some`, `every`
- `flat` and `flatMap`
- Array sorting and `Array.from()`

**Project:** The Bankist app displays account transactions, filters by type, and calculates totals/interest.

---

### Section 12 — Numbers, Dates, Intl & Timers (Bankist App)
**Type:** Learning + Project  
**Complexity:** Intermediate  

Extends the Bankist app with real-world formatting features:
- Number representation, parsing, and rounding
- The `Date` object and date calculations
- Internationalization (`Intl.DateTimeFormat`, `Intl.NumberFormat`)
- `setTimeout` and `setInterval`
- Logout session timer with countdown display

---

### Section 13 — Advanced DOM and Events (Bankist Marketing Site)
**Type:** Learning + Project  
**Complexity:** Intermediate–Advanced  

Builds a polished multi-section marketing website:
- DOM creation, insertion, and deletion
- DOM traversal (parent, child, sibling)
- Event propagation: bubbling, capturing, and delegation
- Smooth scrolling
- Tabbed component
- Sticky navigation with Intersection Observer
- Reveal-on-scroll animations
- Lazy-loaded images
- Image/testimonial slider

---

### Section 14 — Object-Oriented Programming (OOP)
**Type:** Learning  
**Complexity:** Intermediate–Advanced  

Complete coverage of OOP in JavaScript:
- Constructor functions and the `new` keyword
- Prototype chain and prototypal inheritance
- ES6 classes (`class`, `extends`, `super`)
- Encapsulation with private class fields (`#field`)
- Static methods and properties
- Getters and setters
- `Object.create()` for manual prototype setting
- Method chaining

---

### Section 15 — Mapty — Map, Geolocation, External Libraries
**Type:** Project (Complex OOP Application)  
**Complexity:** Advanced  

A real-world OOP project with external library integration:
- ES6 class hierarchy (`Workout → Running / Cycling`)
- Geolocation API for current position
- Leaflet.js for interactive map rendering
- Click-to-place workout markers on the map
- Form validation and dynamic DOM updates
- `localStorage` for data persistence across page reloads
- Project planning artifacts included (flowchart, architecture diagram)

---

### Section 16 — Asynchronous JavaScript: Promises, Async/Await
**Type:** Learning  
**Complexity:** Advanced  

Comprehensive asynchronous JavaScript coverage:
- Callbacks and callback hell
- Promises: creation, chaining, `.then()` / `.catch()` / `.finally()`
- Promise combinators: `Promise.all`, `Promise.race`, `Promise.allSettled`, `Promise.any`
- `async`/`await` syntax
- `try/catch` error handling
- Fetch API for HTTP requests
- Consuming REST APIs (REST Countries API)

---

### Section 17 — Modern JavaScript Development: Modules & Tooling
**Type:** Learning  
**Complexity:** Advanced  

Modern JavaScript development practices:
- ES6 modules (`import` / `export`, named and default)
- Module patterns and encapsulation
- npm and `package.json`
- Bundling with **Parcel** (v1)
- Transpiling modern JS with **Babel**
- Polyfilling with **core-js** and **regenerator-runtime**
- `lodash-es` as a tree-shakable utility library
- `npm start` (dev server) and `npm run build` (production bundle)

**Key dependencies:** `parcel`, `lodash-es`, `leaflet`, `core-js`, `regenerator-runtime`

---

### Section 18 — Forkify — Async JavaScript + Modern Tooling (Final Project)
**Type:** Project (Full-Scale Web Application)  
**Complexity:** Advanced  

The capstone project demonstrating professional-grade JavaScript architecture:

**Architecture:** MVC (Model–View–Controller)

```
src/js/
├── controller.js        # Application orchestrator (event handlers, init)
├── model.js             # State management and API communication
├── config.js            # App-wide constants (API URL, timeouts)
├── helpers.js           # Reusable utility functions
└── views/
    ├── View.js           # Abstract base class for all views
    ├── recipeView.js     # Recipe detail rendering
    ├── searchView.js     # Search input handling
    ├── resultsView.js    # Search results list
    ├── paginationView.js # Pagination controls
    ├── previewView.js    # Recipe preview card
    ├── bookmarksView.js  # Saved bookmarks list
    └── addRecipeView.js  # Add custom recipe form
```

**Features:**
- Search for recipes via the Forkify API
- Display full recipe details with scaled ingredients
- Adjust servings (ingredient quantities update automatically)
- Bookmark recipes (persisted in `localStorage`)
- Add custom recipes (uploaded to the API)
- Paginated search results
- URL hash-based routing (`#recipe-id`)
- Loading spinners and error messages

**Key dependencies:** `parcel` (v2), `sass`, `fractional`, `core-js`, `regenerator-runtime`

---

## Course Progression at a Glance

| Sections | Focus Area | Level |
|----------|-----------|-------|
| 01–02 | JavaScript syntax fundamentals | Beginner |
| 03 | Developer skills & debugging | Beginner |
| 04 | HTML & CSS foundation | Beginner |
| 05–07 | DOM manipulation & games | Beginner–Intermediate |
| 08–10 | JavaScript internals, advanced functions | Intermediate |
| 11–13 | Arrays, numbers, dates, advanced DOM | Intermediate |
| 14 | Object-oriented programming | Intermediate–Advanced |
| 15 | OOP project with maps & geolocation | Advanced |
| 16 | Asynchronous JavaScript | Advanced |
| 17 | Modern modules & build tooling | Advanced |
| 18 | Full MVC web application (capstone) | Advanced |

---

## Technologies & Libraries Used

| Technology | Purpose | Sections |
|-----------|---------|---------|
| Vanilla JavaScript (ES6+) | Core language | All |
| HTML5 / CSS3 | UI structure and styling | All |
| Leaflet.js | Interactive maps | 15, 17 |
| Parcel (v1 / v2) | Module bundler | 17, 18 |
| Babel | ES6+ transpilation | 17, 18 |
| core-js | Polyfills | 17, 18 |
| regenerator-runtime | async/await polyfill | 17, 18 |
| lodash-es | Utility functions | 17 |
| Sass/SCSS | CSS preprocessing | 18 |
| fractional | Fraction arithmetic | 18 |
| Forkify API | Recipe data | 18 |
| REST Countries API | Country data | 16 |
| Geolocation API | Device location | 15 |
| Intersection Observer API | Scroll effects | 13 |
| Intl API | Formatting dates/numbers | 12 |
| localStorage | Client-side persistence | 12, 15, 18 |
| Fetch API | HTTP requests | 16, 18 |

---

## Live Demo Projects

| Project | URL | Section |
|---------|-----|---------|
| Pig Game | https://pig-game-v2.netlify.app | 07 |
| Bankist App | https://bankist.netlify.app/ | 11–12 |
| Bankist Site | https://bankist-dom.netlify.app/ | 13 |
| Mapty | https://mapty.netlify.app/ | 15 |
| Forkify | https://forkify-v2.jonas.io/ | 18 |

---

## Key Learning Outcomes

By completing this course, a student will be able to:

1. **Write modern JavaScript** confidently using ES6+ syntax (destructuring, spread/rest, optional chaining, modules, classes, async/await).
2. **Manipulate the DOM** — query, traverse, create, and update elements; handle events with delegation and propagation.
3. **Apply functional programming** patterns using array methods (`map`, `filter`, `reduce`, etc.) and higher-order functions.
4. **Design with OOP** — use constructor functions, prototypal inheritance, and ES6 classes with encapsulation.
5. **Handle asynchronous code** with Promises and async/await, consume REST APIs, and manage errors gracefully.
6. **Set up a modern toolchain** — use npm, Parcel, Babel, and polyfills for a production-ready build.
7. **Architect a large application** using the MVC pattern with clear separation of concerns.
