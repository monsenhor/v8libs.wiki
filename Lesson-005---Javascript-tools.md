# Javascript tools

Beyond methodologies, language syntax, modeling, etc, the process of developing a piece of software demands the use of tools, specifically used to secure, automate, and facilitate code writing, linting, profiling, and assure coding best practices.

1. . Agile demands having a functional product in less than 2 weeks. Use a prototype, bootstrapped in some framework. 
1. . Maintaining repositories and project versions with a Source Code Management like Git.
1. . Every major web browser has built-in web development tools, including a JavaScript debugger.
1. . Static program analysis tools, such as ESLint, JSHint, and JSLint, scan JavaScript code for conformance to a set of standards and guidelines.
1. . Some browsers have built-in profilers. Stand-alone profiling libraries have also been created, such as benchmark.js and jsbench.
1. . Many text editors have syntax highlighting support for JavaScript code.

The V8 Engine, beyond those, uses its own tools. See the link bellow to know more:

[V8 Tools](https://v8.github.io/tools/head/)

## SCM tools
The most used SCM tool is Git nowadays.

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

Git is easy to learn and has a tiny footprint with lightning fast performance. It outclasses SCM tools like Subversion, CVS, Perforce, and ClearCase with features like cheap local branching, convenient staging areas, and multiple workflows.

You may find several courses and documentation about Git in the web. We recommend the official documentation:

[https://git-scm.com/doc](https://git-scm.com/doc)

The V8 project and Google use a toolchain for Git, DepotTools:

[DepotTools](https://dev.chromium.org/developers/how-tos/depottools)

## Scaffolding, Bootstraps, and Frameworks
Agile, Extreme Programming(XP), and modern mindsets demand delivering a prototype quickly. It's really important to use frameworks and quick generators for your first prototype.

**Yeoman** helps you to kickstart new projects, prescribing best practices and tools to help you stay productive.

To do so, it provides a generator ecosystem. A generator is basically a plugin that can be run with the _yo_ command to scaffold complete projects or useful parts.

A good tool, used by almost every web designer is **CodePen**. You will find thousands of project starters, prototypes, and examples there. Similar tools are **CodeSandbox**, **Expo**, and **Stackblitz**.

Frameworks like **Vue**, **React**, **Bootstrap**, and **Angular** also offer prototype tools. 

## Source Code Management (SCM)

Currently, Git is the most used SCM. We strongly recommend using it. GitHub and Gitlab are complete Agile and DevOps tools as well.
Using an SCM is important not only for having a place where users may download the project but also as a control tool, allowing the developers to roll back to previous versions, realize work metrics, allow quick releases, small commits, and perform test automation, continuous integration, and continuous deployment.

Other notable SCMs, without all features found in Git, are CVS and Subversion.

## Package Manager

JavaScript has two main package managers in the use nowadays: __npm__ and __yarn__.

A __package__ is a reusable piece of software downloadable from a global registry into a developer’s local environment. Each package can depend on other packages. Normally a package Manager has the ability to solve these dependencies.

_Package Manager_ is a piece of software to manage the dependencies (external code written) that your project uses as libraries.

Most package managers juggle the following pieces of your project:

1. The Code
It's the code in your project, normally hosted in some repository, like Git.

1. The Manifest file
In JavaScript, it is the _package.json_ file, containing the dependencies and other metadata for your project.

1. The lock file
This file is written automatically by the package manager, containing information needed to reproduce the dependency tree, like dependencies URL, and correct versions.

Yarn uses a lock file, while npm doesn’t. It may head to problems if you mix using different package managers in the development. It's a best practice using always the same tool, otherwise, some extra care must be taken.

4. The libraries (dependencies)
The dependencies, also named libraries, or modules, are external code your project needs to perform. These pieces of code may change over time so it's important to define precisely what version your project uses. It's not a good practice changing the dependencies code. If you need to do it, talk to the dependency project developers, or in the worst-case scenario, make a fork.

### npm example:
To initialize a new package with npm, create a new directory, go inside the directory, and run npm init.

[![asciicast](https://asciinema.org/a/Ny3f3WoMPxWnaGTyiGCKb0GEK.svg)](https://asciinema.org/a/Ny3f3WoMPxWnaGTyiGCKb0GEK?speed=4&cols=85)

### yarn example
To initialize a new package with yarn, create a new directory, go inside the directory, and run npm init.

[![asciicast](https://asciinema.org/a/jXwSMlmzq4QCwZ5HGUjmxJjlg.svg)](https://asciinema.org/a/jXwSMlmzq4QCwZ5HGUjmxJjlg?speed=4&cols=85)


## Lint, Code analysis

JSLint is a static code analysis tool used in software development for checking if JavaScript source code complies with coding rules. It is provided primarily as a browser-based web application accessible through the domain jslint.com, but there are also command-line adaptations

JSHint is a community-driven tool that detects errors and potential problems in JavaScript code. Since JSHint is so flexible, you can easily adjust it in the environment you expect your code to execute. JSHint is publicly available and will always stay this way.

### jshint example

[![asciicast](https://asciinema.org/a/YPdmhKZapB3GgrQp5cFXhcpyq.svg)](https://asciinema.org/a/YPdmhKZapB3GgrQp5cFXhcpyq)


## Profiling Tools

Benchmark.js is a benchmarking library that supports high-resolution timers & returns statistically significant results.

JSBench.me is a JavaScript performance benchmarking playground based on Benchmark.js and influenced by JSPerf.

To understand how to optimize codes for the V8 Machine, you will need a profiling tool.

## Building Tools
Its common javascript code has to be built before you can use it, like bundling the project in one single file to be loaded in the browser, compressing it, or pre-processing from related languages, for example, typescript. The building tool also may automate tests, create distributions, etc.

### Webpack
__Webpack__ is a module bundler. Its main purpose is to bundle JavaScript files for usage in a browser. Besides, it is also capable of transforming, bundling, or packaging just about any resource or asset. Furthermore,  It is made primarily for JavaScript. Although, it can transform front-end assets such as HTML, CSS, and images if the corresponding loaders are included. Moreover, webpack takes modules with dependencies and generates static assets representing those modules.

### Grunt
The single best aspect of Grunt is its ease of use. It enables programmers to develop build flows using JavaScript almost effortlessly. All that’s required is searching for the appropriate plugin, reading its documentation, and then installing and configuring it. This ease of use means that members of large development teams, who are often of varying skill levels, don’t have any trouble tweaking the build flow to meet the latest needs of the project. The team doesn’t need to be fluent in Node either, they need to add properties to the configuration object, and task names to the different arrays that make up the build flow.

### Gulp
Gulp is similar to Grunt in that it relies on plugins and it’s cross-platform, supporting Windows users as well. Gulp is a code-driven build tool, in contrast with Grunt’s declarative approach to task definition, making your task definitions a bit easier to read. Gulp is also similar to npm run in that it uses Node streams to read files and pipe data through functions that transform it into output that will end up being written to disk. This means that Gulp doesn’t have the disk-intensive I/O issues that you may observe in using Grunt. It’s also faster than Grunt for the same reason, less time spent in I/O.

### npm, yarn
npm and yarn are also building tools. To use npm as a build tool, you’ll need a package.json file and npm itself. Defining tasks for npm is as easy as adding properties to a scripts object in your package manifest. The name of the property will be used as the task name, and the value will be the command you want to execute. The example shown below uses the JSHint command-line interface to run a linter through our JavaScript files and check for errors. You can run any shell command that you need.

```json
{
  "scripts": {
    "lint": "jshint . --exclude node_modules",
    "unit": "tape test/*",
    "test": "npm run lint && npm run unit"
  },
  "devDependencies": {
    "jshint": "^2.5.1",
    "tape": "~2.10.2"
  }
}
```
### Google Ninja

V8 and Google Chromium projects use gn, see the link bellow for more info:

[Google Ninja Quick Start](https://gn.googlesource.com/gn/+/HEAD/docs/quick_start.md)