# Assembler Project

A two-pass assembler written in C for an imaginary computer and assembly language. This is the final assignment (#14) of the Open University's C course (20465).

## How it works

The assembler expands macros from an `.as` source file into an `.am` intermediate file, then runs a first pass followed by a second pass.

`assembler.c` coordinates the stages; `macro.c`, `first_pass.c` and `second_pass.c` implement them. The first pass builds symbol and memory information. Supporting functions and definitions are in `assisting_functions.c`, `fixed_tables.c` and the headers.

## Build and run

The project was developed and compiled on Ubuntu. The makefile uses GCC and make. From the project directory, run `make` to build the `assembler` executable.

Put an assembly source file such as `example_project.as` in the working directory, then run `./assembler example_project`. The current entry point reads only the first filename argument; run the program separately for each source file.

Depending on the input, the assembler produces an object file (`.ob`) and entry (`.ent`) or external (`.ext`) files. The macro-expanded intermediate file has the `.am` extension.

## Examples

The [Tests](Tests) directory contains examples with macros, errors and long lines. Some include saved output files for comparison. Copy an `.as` example to the working directory before running it, so the stored files remain unchanged.

## Hardware
- CPU
- RAM (including a stack), with the size of 256 *words*.
- A *word*'s size in memory is **10 bits**.
- Uses signed *2's complement* arithmetic for integers (with no support for real numbers).

   ### Registers
   The CPU has 9 registers: 8 general registers (named r1,r2,...,r8) and a register called *PSW* (program status word).  
   The size of each register is a *word* (10 bits).  

## Instruction Structure
Every software *instruction* is encoded into a few *words* in memory (max is 5 *words*).
The first word is of the following structure:

|  9&emsp;8&emsp;7&emsp;6  |  5&emsp;4  |  3&emsp;2  |  1&emsp;0  |
| ------------------------ | ---------- | ---------- | ---------- |
|          Opcode          | Source operand addressing method | Destination operand addressing method | E, R, A

Encoding of each instruction word is done using an **imaginary** base32 as defined here:
```
0: !   
1: @
2: #
3: $
4: %
5: ^
6: &
7: *
8: <
9: >
10: a
11: b
12: c
13: d
14: e
15: f
16: g
17: h
18: i
19: j
20: k
21: l
22: m
23: n
24: o
25: p
26: q
27: r
28: s
29: t
30: u
31: v
```
so that each *word* can be encoded as 2 digits in this base (with leading ! as needed).

## Macros - preprocess pass
The macroses are declarations that, when called, will integrate the code inside the macro
e.g.

Before:
```
macr macro_name
mov r1,r2
endmacr

...
macro_name
...
```
After:
```
...
mov r1,r2
...

```
## Commands
The commands allowed in bits 6-9 are:

| Opcode (decimal) | Command Name |
| ---------------- | ------------ |
|	0	|	mov	|
|	1	|	cmp	|
|	2	|	add	|
|	3	|	sub	|
|	4	|	not	|
|	5	|	clr	|
|	6	|	lea	|
|	7	|	inc	|
|	8	|	dec	|
|	9	|	jmp	|
|	10	|	bne	|
|	11	|	red	|
|	12	|	prn	|
|	13	|	jsr	|
|	14	|	rts	|
|	15	|	stop	|

## Directives
A **_directive_** line of the following structure:

1. An **optional** preceding *label*. e.g. `PLACE1: `.
2. A _directive_: `.data`, `.string`, `.entry` or `.extern`.
3. Operands according to the type of the *directive*.

   ### `.data`
   This directive allocates memory in the data image for storing received integers later in memory (also increases the _data counter_ and updates the _symbol table_).
   The parameters of `.data` are valid integers (separated by a comma).  
   e.g. `LABEL1: .data      +7, -56, 4, 9`.
   
   ### `.string`
   This direcive receives a string as an operand and stores it in the data image. It stores all characters by their order in the string, encoded ny their *ASCII* values.
   e.g. `STRING1: .string "abcdef"` is a valid directive.
   
   ### `.entry`
   This directive outputs a received name of a *label* to the *symbol table*, so that later it will be recognized by other assembly files (and they would be able to use it).
   e.g. 
   ```
   ; file1.as
   .entry HELLO
   HELLO: add #1, r1 
   ```
   ### `.extern`
   This directive receives a name of a *label* as a parameter and declares the *label* as being external (defined in another file) and that the current file shall use it.  
   This way, the directive `.extern HELLO` in `file2.as` will match the `.entry` directive in the previous example.
