# The Fibonacci series:

## Test-Driven Development

In Computer Science always we deal with a problem to solve. The TDD technique currently is ubiquitous, used by almost all developers, as it creates automated tests assuring the code written will return a correct solution. 

In the TDD technique we must:

1. Design the algorithm and define what shall be the correct answers.
2. Prepare the test that will cover the code to be written.
3. Write the code.
4. Run the test. If pass, it is done, otherwise rewrite the code until it passes.



The Fibonacci series is made by creating the next number with the sum of the last 2 numbers, beginning with the numbers 0, and 1.

So the first numbers in the series are 0, and 1:

__0, 1__

The next number in the series will be the sum of 0 and 1, it's 1. In the sequence will be the sum of 1 and 1, it's 2. After the sum of 1 and 2, it's 3 Next it shall be the sum of 2 and 3, it's 5. And so on.

__0, 1, 1, 2, 3, 5, 8, ...__

So, let's do this coding in JavaScript. 

- We assume this code will run in Node.js

- We must define the type of parameters and answer we will have. Our function will return the Fibonacci number at parameter "n". It's the function interface.

- As a computer is a finite machine, we need to define what will be the answer range. For this example, we will use only the 10 first numbers.

- We must assure you this will work for any numbers in the range. First, we will make a test using the interface we defined.

See the **Tests** section below for the test implementation.

The first algorithm that we can think of is a recursive approach, as the problem is defined as a recursive operation.

```pseudocode
if the number is 1 returns 0
else if the number is 2 returns 1
else returns the sum of the last 2 numbers
```

As the command _return_ finishes the function, we don't need to use _elses_.

Create the file fibonacci.js
```javascript
const fibonacci = (n) => {
    if (n === 1) return 0;
    if (n === 2) return 1;
    if (n > 2) return fibonacci(n-1) + fibonacci(n-2);
};

module.exports = fibonacci;
```

Well, if it sounds mysterious to you, let's analyze it step by step.

We will try with the number 4. What are the 4 first numbers in the Fibonacci series?

```
In the first iteration, we will have 0.
The second iteration has 1.
The third iteration has 1, as 1 + 0 is 1. 
The third iteration has 2, as 1 + 1 is 2. 
And so on.
```


In fact, if we run the test we see it works perfectly.

```bash
node test.js
```

But now let us create a different approach, using a loop.

In this case, we will use 3 auxiliary variables to store the current Fibonacci number and the last and penultimate values. The for loop just walks for all numbers from 3 to _n_, the parameter for the Fibonacci function.

```javascript
const fibonacci = (n) => {
    if (n < 1) throw "n must be greater than 1"; 
    if (n === 1) return 0;  // by definition
    if (n === 2) return 1;  // by definition
    // Well, n > 2, We must loop for all numbers from 3 to n
    let last  = 1;          // store the last fibo
    let penul = 0;          // store the penul fibo
    let fibo;               // we will calculate it now
    for (let i = 3; i <= n; i++){
        fibo = last+penul;  // fibonacci is the sum of the last 2 numbers
        penul = last;       // reset aux var
        last = fibo;        // reset aux var
    }
    return fibo;
};

module.exports = fibonacci;
```

## Tests

Like every sequence defined by a linear recurrence with constant coefficients, the Fibonacci numbers have a closed-form expression. It has become known as Binet's formula, named after French mathematician Jacques Philippe Marie Binet, though it was already known by Abraham de Moivre and Daniel Bernoulli.

![Binet's formula](https://wikimedia.org/api/rest_v1/media/math/render/svg/80f3adaabc7795348c3647d253891b5790ef6dd7) 

where 

![BInet's formula](https://wikimedia.org/api/rest_v1/media/math/render/svg/de8aaf6a6b60f0f58cc274515efd7f177bd65802) 

and

![Binet's formula](https://wikimedia.org/api/rest_v1/media/math/render/svg/a531a6c08c01aacc84fb8ab1311ab471c6b22820)

We will use Binet's formula to test our solutions. It will work for any number, limited only by the computer's processing capacity.

See the file __test.js__:

```javascript
const assert = require('assert');
const fibonacci = require('./fibonacci.js');

var a;                 // Define the var a as an array
var begin = 1;         // First number
var max = 300;         // Define the range from begin to max

for (let i=begin; i<=max; i++) {   //Loop for all numbers in range
    a = fibonacci(i); 
    assert(a === fibonacci_binet(i), "Not a correct value for "+i+": "+a);
} 

// The Binet's formula
const fibonacci_binet = function (num) {
  num --;
  let goldenRatio = 1.618034;
  let fibo = (Math.pow(goldenRatio, num) - Math.pow((1 - goldenRatio), num)) / Math.sqrt(5);
  return Math.trunc(fibo);
};
```

Other possible test can be made using the very values one by one:

See the file __manualtest.js__:

```javascript
const assert = require('assert');
const fibonacci = require('./fibonacci.js');

var a;                 // Define the var a as an array
var begin = 1;         // First number
var max = 10;          // Define the range from begin to max

for (let i=begin; i<=max; i++) {   //Loop for all numbers in range
    a = fibonacci(i); 
    switch(i) {
        case 1:
          assert(a === 0, "Not a correct value for "+i+": "+a);
          break;
        case 2:
          assert(a === 1, "Not a correct value for "+i+": "+a);
          break;
        case 3:
          assert(a === 1, "Not a correct value for "+i+": "+a);
          break;
        case 4:
          assert(a === 2, "Not a correct value for "+i+": "+a);
          break;
        case 5:
          assert(a === 3, "Not a correct value for "+i+": "+a);
          break;
        case 6:
          assert(a === 5, "Not a correct value for "+i+": "+a);
          break;
        case 7:
          assert(a === 8, "Not a correct value for "+i+": "+a);
          break;
        case 8:
          assert(a === 13, "Not a correct value for "+i+": "+a);
          break;
        case 9:
          assert(a === 21, "Not a correct value for "+i+": "+a);
          break;
        case 10:
          assert(a === 34, "Not a correct value for "+i+": "+a);
          break;
        default:
          assert(i <= max, "Out of range!!!");
    }
} 
console.log("All tests passed.");
```

## More on Fibonacci series

You may scratch the Fibonacci numbers in the directory __fibonacci/fibonacci_numbers__ here or in the sandbox in the link below:

https://codesandbox.io/s/fibonacci-numbers-zgzpi

More information may be seen in Wikipedia:

https://en.wikipedia.org/wiki/Fibonacci_number