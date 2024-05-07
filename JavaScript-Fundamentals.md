# Welcome to the JavaScript fundamentals wiki!
<!-- toc -->
- [What differentiates JavaScript from any other programming language?](#section-1)
- [What are some JS data types?](#section-2)
- [What are the three String functions in JS?](#section-3)
- [What is a conditional?](#section-4)
- [What is a ternary operator?](#section-5)
- [What is the difference between a function declaration and a function expression?](#section-6)
- [What is the "this" keyword in JS?](#section-7)
## What differentiates JavaScript from any other programming language? <a name="section-1"></a>
JavaScript is a high-level, dynamic, and interpreted programming language that is primarily used for client-side scripting on the web. What sets it apart from other languages is its ability to run on both the client-side (in web browsers) and server-side (using technologies like Node.js). This unique feature makes JavaScript a versatile language for building a wide range of applications.
## What are some JS data types? <a name="section-2"></a>
JavaScript has several built-in data types that can be used to store and manipulate values. The following are some of the most common ones:

### `number`
A numeric value, which can be an integer or a floating-point number.

```javascript
let x = 10; // integer
let y = 3.14; // float
```

In JavaScript, numbers are represented as 64-bit floating-point numbers. This means that even if you declare a variable as an integer, it will still be stored as a floating-point number under the hood.

### `string`
A sequence of characters, such as words or phrases.

```javascript
let phrase = "Hello World!";
```

In JavaScript, strings are represented as sequences of Unicode characters. You can use single quotes (') or double quotes (") to enclose your string literals.

### `boolean`
A true or false value.

```javascript
let isAdmin = true;
```

In JavaScript, booleans are represented as a special type of number, where 0 represents false and any other value represents true.

### `Array`
An ordered collection of values.

```javascript
let colors = ["red", "green", "blue"];
```

In JavaScript, arrays are dynamic and can grow or shrink at runtime. You can access array elements using their index (starting from 0).

### `Object`
An unordered collection of key-value pairs.

```javascript
let person = { name: "John", age: 30 };
```

In JavaScript, objects are also dynamic and can grow or shrink at runtime. You can access object properties using their keys.

### `null` and `undefined`
Two special values that are not considered data types in the classical sense.

```javascript
let x = null; // represents an empty reference
let y = undefined; // represents an uninitialized variable
```

In JavaScript, `null` represents an empty reference or a missing value, while `undefined` represents an uninitialized variable. These values can be useful when working with conditional statements and default values.

### `Symbol`
A unique and immutable primitive value that can be used as a key in objects.

```javascript
let sym1 = Symbol("My Symbol");
let obj = { [sym1]: "Value" };
```

In JavaScript, symbols are new in ECMAScript 2015 (ES6) and provide a way to create unique identifiers for use in objects. Symbols can be used as keys in objects or as property names.

### `Date`
  A date and time value that represents a specific moment in time.

```javascript
let today = new Date();
```

In JavaScript, dates are represented as instances of the Date class. You can access various properties like year, month, day, hour, minute, and second to work with dates.

### RegExp
A regular expression pattern that can be used for matching and searching strings.

```javascript
let pattern = /\w+/; // matches one or more word characters
```

In JavaScript, regular expressions are represented as instances of the RegExp class. You can use them to search and match patterns in strings.
## What are the three String functions in JS? <a name="section-3"></a>
## What is a conditional? <a name="section-4"></a>
## What is a ternary operator? <a name="section-5"></a>
## What is the difference between a function declaration and a function expression? <a name="section-6"></a>
## What is the "this" keyword in JS? <a name="section-7"></a>

