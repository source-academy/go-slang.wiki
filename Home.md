Welcome to the go-slang wiki!

This wiki serves to host the documentation of the implementation of Go.

# Go Programming Language Related Matters
The Go Programming Language Specification can be found [here](https://go.dev/ref/spec).
A Tour of Go can be found [here](https://go.dev/tour/welcome/1).
For the full language, you can install Go [here](https://go.dev/dl/).

# Architecture
This implementation of Go uses a virtual machine architecture. The initial implementation is done by Teow Hua Jun and Lim An Jun, who were students of CS4215 in AY2023/24 Semester 2 and it is open source. It can be found in [this page](https://github.com/huajun07/go-virtual-machine).
This implementation aims to extend from the initial implementation to implement more elements of the language.

In this virtual machine architecture, programs are written in Go, which will then be parsed by a parser written in [PeggyJS](https://peggyjs.org/) to obtain an Abstract Syntax Tree (AST), which comprises of tokens. Afterwards, these tokens are compiled into Virtual Machine Instructions (VMI), in which the executor will then execute these instructions from top to bottom.
The image below shows the tombstone diagram of the parsing and compilation steps on the left, and the execution steps on the right.
<img width="681" alt="tombstone" src="https://github.com/user-attachments/assets/1c265bd9-072c-4b43-b8a4-0a5d1361847e" />
