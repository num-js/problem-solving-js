# JS Core Interview Preparation Roadmap

Welcome to your JavaScript core concepts roadmap! This document covers essential topics for interviews. Each section includes explanations and code examples to help you understand and practice.
## 1. Hoisting

**Explanation:** Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their scope before code execution. This means you can use variables and functions before they're declared, but only the declarations are hoisted, not the initializations.

**Code Example:**
```javascript
console.log(a); // undefined (declaration hoisted, but not initialization)
var a = 5;

hoistedFunction(); // "Hello from hoisted function!"
function hoistedFunction() {
  console.log("Hello from hoisted function!");
}
```

## 2. Temporal Dead Zone (TDZ)

**Explanation:** The Temporal Dead Zone is the period between entering a scope and the variable being declared. It's specific to `let` and `const` variables. Accessing them before declaration throws a ReferenceError.

**Code Example:**
```javascript
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 10;

console.log(c); // ReferenceError: Cannot access 'c' before initialization
const c = 20;
```

## 3. Type Coercion

**Explanation:** Type coercion is the automatic conversion of values from one type to another. JavaScript does this implicitly in operations. It can lead to unexpected results, so understanding it is crucial.

**Code Examples:**
```javascript
'5' + 2  // '52' (string concatenation)
'5' - 2  // 3 (string converted to number for subtraction)

console.log(1 + '2'); // '12'
console.log(1 - '2'); // -1
console.log(true + 1); // 2
console.log(false + 1); // 1
```

## 4. Arrow Functions

**Explanation:** Arrow functions are a concise way to write function expressions. They don't have their own `this` context and are often used for shorter syntax. They inherit `this` from the enclosing scope.

**Code Example:**
```javascript
// Traditional function
function add(a, b) {
  return a + b;
}

// Arrow function
const addArrow = (a, b) => a + b;

console.log(add(2, 3)); // 5
console.log(addArrow(2, 3)); // 5

// With this context
const obj = {
  name: 'Alice',
  greet: function() {
    setTimeout(() => {
      console.log(`Hello, ${this.name}`); // Arrow function uses obj's this
    }, 1000);
  }
};
obj.greet();
```

## 5. this Keyword

**Explanation:** `this` refers to the object that is executing the current function. Its value depends on how the function is called: globally, as a method, with `call`/`apply`/`bind`, or in constructors.

**Code Example:**
```javascript
// Global context
console.log(this); // Window (in browser)

// As a method
const person = {
  name: 'Bob',
  sayName: function() {
    console.log(this.name);
  }
};
person.sayName(); // 'Bob'

// Constructor
function Person(name) {
  this.name = name;
}
const p = new Person('Charlie');
console.log(p.name); // 'Charlie'
```

## 6. Execution Context & Call Stack 🔥

**Explanation:** Execution context is the environment where JavaScript code runs. There are global and function execution contexts. The call stack manages function calls in a Last-In-First-Out (LIFO) manner.

- **Global Execution Context:** Created when the script starts, contains global variables and functions.
- **Function Execution Context:** Created when a function is called, has its own scope.
- **Call Stack Behavior:** Functions are pushed onto the stack when called and popped when they return.

**Code Example:**
```javascript
function first() {
  console.log('First function');
  second();
}

function second() {
  console.log('Second function');
  third();
}

function third() {
  console.log('Third function');
}

first();
// Output:
// First function
// Second function
// Third function
```

## 7. Closures 🔥

**Explanation:** A closure is a function that has access to variables in its outer (enclosing) scope, even after the outer function has returned. It's created every time a function is created, at function creation time.

**Code Example:**
```javascript
function outer() {
  let count = 0;
  return function inner() {
    count++;
    return count;
  };
}

const counter = outer();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3

// Another example: Private variables
function createCounter() {
  let privateCount = 0;
  return {
    increment: function() {
      privateCount++;
      return privateCount;
    },
    decrement: function() {
      privateCount--;
      return privateCount;
    }
  };
}

const myCounter = createCounter();
console.log(myCounter.increment()); // 1
console.log(myCounter.increment()); // 2
console.log(myCounter.decrement()); // 1
```

## 8. Objects & Arrays
**Object methods**:

>  Object.keys(), values(), entries()

**Array methods**:

> map, filter, reduce, forEach, find

## 9. Prototypes & Inheritance

## 10. Events:
> **Event bubbling**
> 
>  **Event capturing**
> 
>  **Event delegation**


## 11. Event Loop

## 12. Promises

## 13. Async/Await

## 14. try, catch, finally

## 15. Module
> import / export

## 16. Debouncing

## 17.Throttling

## 18. Currying

## 19. Memoization

## 






---

**Tips for Interview Preparation:**
- Practice explaining these concepts in simple terms.
- Run the code examples in your browser console or Node.js.
- Understand edge cases and common pitfalls.
- Good luck with your interviews! 🚀

