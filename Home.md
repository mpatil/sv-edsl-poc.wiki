A Google query for "advantages of interpreted domain specific languages" lists several reasons why it is a good idea.
Specifically for ASIC verification, scripted tests using a DSL have additional good reasons like

  - Scripting uvm sequence composition and scheduling.
  - Portability through various levels of testbenches.
  - Test code as document of intent.
  - Runtime iterative development of tests.

# A toy language as a proof of concept

As a proof-of-concept for implementing a small imperative domain specific language in systemverilog, lets build one with a simple but useful grammar.

# Language Features

  -  C and C++ style comments.
```
// this is a comment
/*
 *  this is a block comment
 */
```
  - statements, delimited by a semicolon; statement blocks delimited by curly brackets.
  - decimal (integer and reals); hex, binary and string literals.
```
w = 0.15;
x = 0xbada0101;
y = 0b11110101;
z = "world";
```
  - variables and value assignments.
```
b = "hello";
var a = 10;
```
  - arithmetic and logical operations of binary and unary type.
```
c = a * -10;
```
  - bit part selections.
```
d = c[5:2];
```
  - looping contructs-- `for` and `while`.
```
for (i = 0; i < 10; i++) {
    e = c + i;
}
```
  - conditional construct -- `if`, `continue` and `break`.
```
if ( c < 0 ) {
    f = 2 * e;
}
```
  - `function`s and `procedure`s. `function`s support recursion.
```
procedure wait_a_bit(a) {
    wait(a * 1000);
}
wait_a_bit(10); // wait for 10000 cycles
```
  - some built-in functions and procedures.
```
r = ceil(1.0/2.0);
```
  - misc stuff like printing, delays and system calls.
```
print("r = ", hex(r));
```
  
# Development

In general the steps towards implementing the interpreter are...

  - Define a [cf file](https://raw.githubusercontent.com/mpatil/sv-edsl-poc/refs/heads/main/C.cf) for the grammar specification.
  - Run the bncf tool to generate the parser, lexer, and the interpreter files in systemverilog.
```
~/.local/bin/bnfc -m --sv -o src C.cf -l
make -C src
```
  - Modify the interpreter to add the semantic part.

## CF file

The CF file specifies the grammatical syntax of the domain specific language.
The format is quite close to the Backus Naur Form for specifying grammars but has some tool specific differences.
The user manual is [here](https://bnfc.readthedocs.io/). Its best to work through the simpler grammars and get familiar with the tool and the format.

## The interpreter

Our interpreter is a virtual machine and is implemented as a stack machine.
The parser parses a  _program_ into a syntax tree represented by the visitor design pattern.

