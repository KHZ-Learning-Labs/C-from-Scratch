<p align="center"><img src="assets/c-mark.svg" width="72" height="72" alt=""></p>

<h1 align="center">C from Scratch</h1>

<p align="center"><strong>Learn C by watching what each line does.</strong><br>Arabic · English · Simplified Chinese<br><a href="https://c-from-scratch.pages.dev/">Open the learning platform</a></p>

## The learning problem

A beginner can read a C program and see its final output without seeing how execution reached it. C from Scratch makes that intermediate state visible. Its lessons connect syntax to control flow, variable values, memory and output so learners can predict what code will do and check their reasoning.

## Learning experience

| Feature | How learners use it |
| --- | --- |
| Execution and memory traces | Step through examples and inspect the current line, variable values and output as they change. |
| Practice | Work through interactive coding exercises and quizzes. The browser sends live compiler requests to Compiler Explorer when a connection is available. |
| Games and flashcards | Reinforce concepts through learning games and revisit cards using spaced review. |
| Three languages | Switch among Arabic, English and Simplified Chinese. |
| Offline reading | After an online visit, the service worker can reopen the cached app and previously loaded lesson content. Live compiler requests require internet access. |

## Screenshots

![Arabic home page with the introductory C execution and memory demonstration](assets/home-ar.png)

![English introductory lesson with its learning objectives and link to the interactive example](assets/lesson-en.png)

## Architecture

Python tools generate lessons, search data and static lesson pages. The deployed application is a static HTML, CSS and JavaScript site on Cloudflare Pages. A versioned service worker caches core assets and lesson content in the browser. The interactive runtime sends live compilation requests to Compiler Explorer.

```mermaid
flowchart LR
    Author[Lesson content and C examples] --> Build[Python generation and GCC checks]
    Build --> Pages[Static files on Cloudflare Pages]
    Pages --> Browser[Browser lessons and practice]
    Browser <--> Cache[Service worker and browser cache]
    Browser --> Compiler[Compiler Explorer for live compilation]
    classDef accent fill:#0d55af,stroke:#397fda,color:#fff
    class Build,Browser accent
```

## Testing and verification

- **Content generation.** The development pipeline compiles C examples with GCC, compares program output with lesson expectations and checks reference solutions and exercise starters. It also uses sanitizers where the exercise requires them.
- **Browser regression coverage.** The project includes checks for language and viewport rendering, exercise and game interactions, offline navigation, accessibility and PDF output.
- **V1.9.8 baseline.** For this case study, both local release archives passed ZIP integrity and SHA-256 verification. All 919 deployed-site files matched their counterparts in the source package byte for byte. The release consistency check and flashcard scheduling test passed. Chromium rendered the introductory lesson and games in all three languages, then reopened the cached app and an English lesson offline.

## Course source

The content is organized according to the course High-Level Language Programming, taught by Associate Professor Yu Zhang, Faculty of Computing, Harbin Institute of Technology (Fall 2026). The chapters, examples, homework assignments and labs are based on her lecture notes, assignments and other course materials, which are used for educational purposes with acknowledgment. The explanations, translations, step-by-step traces and site design were prepared by Khalid Alzahrani.

## About this repository

This public showcase contains documentation and selected screenshots. The complete source, build tools and internal tests are kept private.

Created by [Khalid Alzahrani](https://github.com/kxx07) at [KHZ Learning Labs](https://github.com/KHZ-Learning-Labs). [LinkedIn](https://www.linkedin.com/in/khalid-zahrani-/) · [Personal website](https://kzahrani.com/).
