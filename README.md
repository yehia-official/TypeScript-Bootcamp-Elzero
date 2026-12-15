<div align="center">

# TypeScript Bootcamp — Elzero Web School

**A structured collection of TypeScript practice assignments and notes by Yehia Mohammed.**

[![GitHub Stars](https://img.shields.io/github/stars/yehia-official/TypeScript-Bootcamp-Elzero?style=for-the-badge&logo=github&label=Stars)](https://github.com/yehia-official/TypeScript-Bootcamp-Elzero)
[![Last Commit](https://img.shields.io/github/last-commit/yehia-official/TypeScript-Bootcamp-Elzero?style=for-the-badge)](https://github.com/yehia-official/TypeScript-Bootcamp-Elzero/commits/main)
![TypeScript](https://img.shields.io/badge/TypeScript-practice-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

</div>

---

## About

This repository keeps my practical work from the TypeScript bootcamp by [Elzero Web School](https://elzero.org/). It is a learning archive: assignments are separated into folders so each exercise can be reviewed independently.

The code covers the concepts I practiced during the course, from TypeScript fundamentals to functions, object-oriented programming, generics, and more advanced language features.

## What you'll find

- Assignment-based TypeScript examples.
- Separate project configuration in the assignment folders.
- Practice with types, interfaces, functions, classes, and generics.
- Small examples that can be revisited as a personal reference.

This is a study repository, not a published TypeScript library or production application.

## Topics covered

| Topic | What I practiced |
| --- | --- |
| Type system | Primitive types, arrays, tuples, unions, and type annotations |
| Inference | When TypeScript can infer a type and when to make it explicit |
| Functions | Typed parameters, return values, and function signatures |
| Objects | Object types, interfaces, and type aliases |
| OOP | Classes, inheritance, and access modifiers |
| Generics | Reusable, type-safe functions and structures |
| Language features | Modules, namespaces, and other concepts represented in the assignments |

The exact exercises are organized in the numbered folders; use the folder contents as the source of truth for what is currently included.

## Repository structure

Each assignment is kept in its own directory. Most assignment folders include their own package.json, pnpm-lock.yaml, and tsconfig.json; some assignments contain an additional nested project folder.

```text
TypeScript-Bootcamp-Elzero/
├── assignment-1/
├── assignment-2/
├── assignment-3/
├── assignment-4/
│   ├── assignment-1/
│   ├── assignment-2/
│   └── ...
├── assignment-10/
├── assignment-11/
├── ...
├── assignment-26/
├── License
└── README.md
```

## Run an assignment

There is no root-level package manifest. Install and run dependencies from the specific assignment folder you want to study.

Example:

```bash
git clone https://github.com/yehia-official/TypeScript-Bootcamp-Elzero.git
cd TypeScript-Bootcamp-Elzero/assignment-1
pnpm install
pnpm start
```

The first assignment defines a start script that runs the TypeScript compiler and then executes the compiled output.

Other folders may define different scripts. Before running one, check its local package.json and tsconfig.json.

```bash
cd ../assignment-10
pnpm install
pnpm exec tsc --project tsconfig.json
```

## Tech stack

- **TypeScript** — typed examples and assignment solutions.
- **Node.js** — runtime for compiled JavaScript.
- **TypeScript compiler (tsc)** — compile and type-check the exercises.
- **pnpm** — package manager used by the assignment folders.

## Learning source

The exercises are based on the TypeScript learning path from [Elzero Web School](https://elzero.org/).

## Author

**Yehia Mohammed**

- GitHub: [@yehia-official](https://github.com/yehia-official)
- LinkedIn: [Yehia Mohammed](https://www.linkedin.com/in/yehia-mohammed-1518a1222/)

---

This repository documents practice and learning. The implementation details and completion status of each exercise are reflected by the files in its assignment folder.