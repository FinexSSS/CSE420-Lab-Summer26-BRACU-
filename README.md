# CSE420 Lab Guide: Compiler Visual Teaching App

An interactive study guide for the CSE420 (Compiler Design) lab at BRAC University, Summer 2026.
Lab 1 builds a lexical and syntax analyser with Flex and Bison. This app explains that code line by
line and animates how the parser actually works.

The app is in [`Lab 1/visual-teaching-app`](Lab%201/visual-teaching-app).

**Open it:** https://finexsss.github.io/CSE420-Lab-Summer26-BRACU-/ (deployed from `main` by GitHub Actions)

## What's inside

| Section | What it shows |
| --- | --- |
| Theory & Basics | Plain-English explanation of compilers, lexers and parsers |
| How To Compile | The build pipeline: yacc → flex → g++ |
| Lexer (`lexer.l`) | Every line of the Flex file is clickable, with an explanation |
| Parser (`parser.y`) | Every line of the Bison grammar is clickable, with an explanation |
| Header / Runner | `symbol_info.h` (the C++ token class) and `script.sh` |
| Input Visualizer | How a sample input program is broken into tokens |
| Stack Animation | Step-by-step LALR(1) shift / reduce animation |
| Syntax Tree Explorer | The parse tree for the sample input |
| Viva Flashcards | 30+ questions: theory, operator precedence, dangling-else, memory leaks |

Works on phones too: explanation panels become swipe-up drawers.

## Built with

- React 19 and JavaScript (JSX), Vite
- Framer Motion for the animations, Lucide icons
- Plain CSS
- `generateData.cjs`: a Node script that reads the real `.l` / `.y` files and generates the
  line-by-line explanation data
- oxlint for linting, deployed on Vercel

## Run it

```bash
cd "Lab 1/visual-teaching-app"
npm install
npm run dev
```
