# Test Based Development - TBD

The Agile mindset, ubiquitous nowadays, works simplifying, optimizing, and automatizing the development workflow. It is supported, among other techniques, by the __Unit Tests__. These kinds of tests have this nomenclature because they test a unitary, simple functionality of the app at each time. So, to develop using the TBD methodology properly, will be necessary to write a bunch of tests, one for each answer, functionality, or response in the app, that will be automatically performed when the app is integrated deployed. We name this process __CI/CD__, for _Continuous Integration/Continuous Deployment_.

We need to list a Backlog, with a quick description of each valuable functionality to be in the app. Choose the most valuable, the most important, and separate as a work to be done. The _Agile Best Practices_ says to choose some functionalities feasible in a small amount of time, normally 2 weeks or less. We personally recommend choosing a maximum of 10 valuable items per 2-weeks timebox.

Don't try to implement all functionalities in the Backlog. Only implement the most valuable. Reduce the work, 

For each valuable functionality, follow the steps:

1. Write a story to define the functionality, using the _user story_ template:
```
As a ___ I need ___ so I will ___.
``` 
2. Define an Interface to obtain the answer to the problem or that is proper to implement this functionality, write how it can be written in code:
```javascript
let result = operation(params);
```
3. Write one or more tests to prove the function works properly, with some comment about the test:
```javascript
assert ( operation(params_0) === result_0, "Passed with param_0");
assert ( operation(params_1) === result_1, "Passed with param_1");
assert ( operation(params_2) === result_2, "Passed with param_2");
```
4. Write the code implementing some algorithm that solves the problem.
```javascript
function operation(params) {
    // write the algorithm
    // it is an empty template
}
```
The first time the tests run, it will fail as the template is empty. Try to write the most appropriate solution for the problem. Writing the correct code will make the tests pass. The code and Unit Tests can be deployed to the app.

## Unit Test Tools

JavaScript has some Unit Test kits. We recommend having knowledge of some. It's your duty to choose one that works well for your use case. We may, otherwise, generalize the characteristics a good Unit Test kit should have to really help your work, depending on the app:

1. __Must be Ease of setup__: Getting up and running with your tests should take a minimal amount of effort.
1. __Easy to Learn__: You have to be comfortable with the documentation and have communities to get help.
1. __Valuable feature sets__: Beyond the simple assert, the kit must offer tools to facilitate your specific job, like an async test, matches, mocking, UI tests, etc.
1. __Efficiency__: Some kinds of apps need to test performance, so in these cases, the test kit must assure efficiency. 
1. __Readable, clear reports__: It's the heart of a good test kit. Expressivity. You have to understand quickly what to do.
1. __Good integration__: The reason to use tests is just the CI/CD workflow, so your job will strive.

Based on the [State of JavaScript](https://stateofjs.com) research, **Jest**, **Mocha**, and **Testing Library** are the most interesting ones.

We will focus this lesson on __Jest__, used by numerous professionals, and with great satisfaction indices.

To simplify our study we will focus on a simple app that receives data series from an electrical sensor and traces curves on this data.

This project (Else, for Electromagnetic Sensor) is hosted on another repo and can be seen [here - To Be Done](https://github.com/monsenhor/else)

## Backlog

## Functionalities to implement (most valuable first)

## Interfaces

## Tests

