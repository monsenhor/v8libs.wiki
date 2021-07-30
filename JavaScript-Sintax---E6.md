# ES6 (2015) idiom syntax

The 6th edition, ECMAScript 6 (ES6) and later renamed ECMAScript 2015 was finalized in June 2015. This update adds significant new syntax for writing complex applications, including class declarations.

```javascript
class Foo { ... }
```

ES6 modules like 

```javascript
import * as moduleName from "..."; 
export const Foo;
```

are declared semantically in the same terms as ECMAScript 5 strict mode.

Other new features include iterators and **for...of** loops, Python-style generators, arrow function expression 

```javascript
() => {...}
```

The **let** keyword for local declarations, **const** keyword for constant local declarations, **binary data**, **typed arrays**, new collections (**maps**, **sets** and **WeakMap**), **promises**, number and math enhancements, reflection, proxies (metaprogramming for virtual objects and wrappers) and template literals for strings. The complete list is extensive. As the first "ECMAScript Harmony" specification, it is also known as "ES6 Harmony." 

## let

The **let** keyword allows you to declare a variable with block scope.

```javascript
var x = 10;
// Here x is 10
{
  let x = 2;
  // Here x is 2
}
// Here x is 10 
```

## const

The const keyword allows you to declare a constant (a JavaScript variable with a constant value).

Constants are similar to let variables, except that the value cannot be changed.

```javascript
var x = 10;
// Here x is 10
{
  const x = 2;
  // Here x is 2
}
// Here x is 10 
```

## Arrow Functions

Arrow functions allow a short syntax for writing function expressions.

You don't need the function keyword, the return keyword, and the curly brackets.

```javascript
// ES5
var x = function(x, y) {
   return x * y;
}

// ES6
const x = (x, y) => x * y;
```

Arrow functions do not have their own *this*. They are not well suited for defining object methods.

Arrow functions are not hoisted. They must be defined before they are used.

Using const in arrow functions assignments is safer than using var because a function expression is always a constant value.

You can only omit the return keyword and the curly brackets if the function is a single statement. Because of this, it might be a good habit to always keep them:

```javascript
const x = (x, y) => { return x * y };
```

## Loops

The JavaScript **for ... of** statement loops through the values of iterable objects.

for/of lets you loop over data structures that are iterable such as **Arrays**, **Strings**, **Maps**, **NodeLists**, and more.

The for/of loop has the following syntax:
for (variable of iterable) {
  // code block to be executed
}

**variable** - For every iteration, the value of the next property is assigned to the variable. Variable can be declared with const, let, or var.

**iterable** - An object that has iterable properties.

### Looping over an Array

```javascript
const cars = ["BMW", "Volvo", "Mini"];
let text = "";

for (let x of cars) {
  text += x + " ";
}
```

### Looping over a String

```javascript
let language = "JavaScript";
let text = "";

for (let x of language) {
    text += x + " ";
}
```

