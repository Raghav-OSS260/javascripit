# Variables in JavaScript

A **variable** is a named container used to store data in JavaScript. Variables allow us to store and manipulate values such as numbers, strings, booleans, arrays, and objects. JavaScript provides three keywords to declare variables: `var`, `let`, and `const`.

### 1. var
- Introduced in the older version of JavaScript.
- Has **function scope**, not block scope.
- Allows redeclaration and reassignment.
- Hoisted and initialized with `undefined`.

```javascript
var a = 10;
var a = 20; // Redeclaration allowed
a = 30;     // Reassignment allowed
```

### 2. let
- Introduced in ES6 (2015).
- Has **block scope**.
- Does not allow redeclaration in the same scope.
- Allows reassignment.
- Hoisted but remains in the Temporal Dead Zone (TDZ) until declaration is evaluated.

```javascript
let a = 10;
a = 20; // Allowed
// let a = 30; // Not allowed in the same scope
```

### 3. const
- Introduced in ES6 (2015).
- Has **block scope**.
- Does not allow redeclaration or reassignment.
- Must be initialized at the time of declaration.
- For objects and arrays, their contents can still be modified, even though the variable cannot be reassigned.

```javascript
const a = 10;
// a = 20; // Not allowed

const student = { name: "Raghav" };
student.name = "Rahul"; // Allowed
```

### Difference Between var, let and const

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclaration | Yes | No | No |
| Reassignment | Yes | Yes | No |
| Hoisting | Yes | Yes (TDZ) | Yes (TDZ) |
| Initialization required | No | No | Yes |

### Important Concepts

**1. Dynamically Typed Language**

JavaScript is dynamically typed, meaning a variable can hold values of different data types during execution.

```javascript
let a = 10;
a = "Raghav";
a = true;
```

**2. Variable Naming Rules**
- Names can contain letters, digits, `_` and `$`.
- Names cannot start with a digit.
- JavaScript keywords cannot be used as variable names.
- Variable names are case-sensitive.
- Use meaningful names and follow camelCase convention.

```javascript
let studentName = "Raghav";
let studentAge = 20;
```

**3. Best Practices**
- Prefer `const` when reassignment is not required.
- Use `let` when the value needs to change.
- Avoid using `var` in modern JavaScript.
- Always use meaningful variable names.

**Remember:** `var` is function-scoped, whereas `let` and `const` are block-scoped.