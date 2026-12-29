# Writing a Compiler in TypeScript

![cover](./src/content/docs/welcome/images/cover.jpg)

> _“What I cannot build. I do not understand.”_ ― Richard Feynman

[**Read the full course →**](https://compiler-in-typescript.mohitkarekar.com/welcome/start/)

Have you ever wanted to build your own programming language? This guide helps you understand how compilers work and implement one yourself from scratch in a familiar language - TypeScript.

I wrote this series while working on my own toy language - Gom, and through the course we gradually build a compiler for Gom one piece at a time. We cover the full breadth of what is known as a _compiler frontend_ and then use LLVM to generate executable machine code. The following topics are covered:

1. Lexical analysis (reading the source code)
2. Parsing (building an abstract syntax tree)
3. Semantic analysis (interpreting the meaning of the code and type checking)
4. Code generation to LLVM intermediate representation (producing low-level code for execution)

This content is 100% human-written by me and I hope you find it helpful and enjoy working with it! It is built on the shoulders of giants like [Crafting Interpreters](https://craftinginterpreters.com/) and the extensive LLVM documentation.

<script
  type="text/javascript"
  src="https://cdnjs.buymeacoffee.com/1.0.0/button.prod.min.js"
  data-name="bmc-button"
  data-slug="mohitk"
  data-color="#74A217"
  data-emoji="🫖"
  data-font="Cookie"
  data-text="Buy me a tea"
  data-outline-color="#000000"
  data-font-color="#FFFFFF"
  data-coffee-color="#ffffff"
></script>