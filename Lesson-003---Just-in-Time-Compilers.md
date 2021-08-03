# The V8 Execution Workflow

## Computer Machines

Computers are machines capable of processing lists of data and instructions. These machines originally have mechanisms to store and process data, represented as numbers in binary form: zeros and ones, meaning open and closed circuits. We say it's the computer's memory. The processing unit, named CPU, changes the data, using accumulators, registers, and operational rules. That architecture was created by inspiration in Alan Turing's work. Turing, an English mathematician, provided a formalization of the concepts of algorithm and computation, a model of a general-purpose computer named Turing Machine.

A **Turing machine** is a mathematical model of computation that defines an abstract machine that manipulates symbols on a strip of tape according to a table of rules. Despite the model's simplicity, given any computer algorithm, a Turing machine capable of simulating that algorithm's logic can be constructed.

![Turing Machine](https://raw.githubusercontent.com/monsenhor/v8libs/main/images/touring-machine.png)

Each process the CPU is able to accomplish may be considered a kind of Turing Machine, implemented in binary code, or machine code. The first computers were constructed as electronic circuits, using vacuum tubes, magnetic spring memories, transistors, and magnetic tapes. Since the 1970s these circuits evolved from integrated circuits and magnetic discs to the current state-of-the-art board computers with solid-state memory. The future heads us to quantum computing technology.

## Computer Execution

Execution in computer and software engineering is the process by which a computer or virtual machine reads and acts on the instructions of a computer program. Each instruction of a program is a description of a particular action that must be carried out, in order for a specific problem to be solved. As the executing machine follows the instructions, specific effects are produced in accordance with the semantics of those instructions.

Programs for a computer may be executed in a batch process without human interaction or a user may type commands in an interactive session of an interpreter. In this case, the "commands" are simply program instructions, whose execution is chained together.

The term run is used almost synonymously. A related meaning of both "to run" and "to execute" refers to the specific action of a user starting (or launching or invoking) a program, as in "Please run the application.

## High-Level Languages

The first computers, used around 1940/1950, for ballistic calculus, were difficult to operate, big, and incredibly expensive. Only in the 1960s, the technology evolved enough to be used by private enterprises, mainly in finances and commercial operations. The unbearable technical difficulties and differences between the computer brands lead computer engineering to standardize a common high-level language, able to be understandable by humans. To facilitate this process was created the assembly language, a low-level programming language implementing very strong correspondence between named instructions and the architecture's machine code instructions.

In late 1953, John W. Backus submitted a proposal to his superiors at IBM to develop a more practical alternative to assembly language for programming their IBM 704 mainframe computer, FORTRAN. The first high-level language was born. Several computers adopted the new language and around 1970 it was ubiquitous. 

Around 1958 the ALGOL family of imperative programming languages appeared to be the standard method for algorithm description for more than thirty years, contemporary of FORTRAN, Lisp, and COBOL. It was designed to avoid some of the problems with FORTRAN and eventually gave rise to many other programming languages, including PL/I, Simula, BCPL, B, Pascal, and C.

Bell Labs presented, around 1969, the B programming language. It was developed by Ken Thompson and Dennis Ritchie, derived from BCPL, and its name may possibly be a contraction of BCPL. The B syntax and its architecture posteriorly influenced the development of C, C++, Perl, Java, and JavaScript.

## Machine Code, Bytecodes and VMs 

Prior to execution, a program must first be written. This is generally done in source code, which is then compiled at compile time (and statically linked at link time) to an executable. This executable is then invoked, most often by an operating system, which loads the program into memory (load time), possibly performs dynamic linking, and then begins execution by moving control to the entry point of the program; all these steps depend on the Application Binary Interface of the operating system. At this point execution begins and the program enters run time. The program then runs until it ends, either normal termination or a crash. 

The first computer languages were made to facilitate the hardware implementation. Posteriorly the human understanding came to more importance and the parsing and compiling concept dominated the market.



## JIT Compilers

In computing, just-in-time (JIT) compilation (also dynamic translation or run-time compilations) is a way of executing computer code that involves compilation during execution of a program (at run time) rather than before execution. Most often, this consists of source code or more commonly bytecode translation to machine code, which is then executed directly. A system implementing a JIT compiler typically continuously analyses the code being executed and identifies parts of the code where the speedup gained from compilation or recompilation would outweigh the overhead of compiling that code.

JIT compilation is a combination of the two traditional approaches to translation to machine code (ahead-of-time compilation (AOT), and interpretation) and combines some advantages and drawbacks of both.Roughly, JIT compilation combines the speed of compiled code with the flexibility of interpretation, with the overhead of an interpreter and the additional overhead of compiling and linking (not just interpreting). JIT compilation is a form of dynamic compilation, and allows adaptive optimization such as dynamic recompilation and microarchitecture-specific speedups Interpretation and JIT compilation are particularly suited for dynamic programming languages, as the runtime system can handle late-bound data types and enforce security guarantees. 





### References:

* https://en.wikipedia.org/wiki/Turing_machine
* https://github.com/chadpalmer2/javascript_turing_machine
* https://en.wikipedia.org/wiki/Assembly_language
* http://www.softwarepreservation.org/projects/FORTRAN/
* https://ntrs.nasa.gov/api/citations/19700015983/downloads/19700015983.pdf
* https://en.wikipedia.org/wiki/ALGOL
* https://en.wikipedia.org/wiki/B_(programming_language)
* https://en.wikipedia.org/wiki/Just-in-time_compilation

