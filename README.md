# Gunnar's Calculator

A browser calculator in HTML, CSS and JavaScript. It evaluates the expression on the display with the four arithmetic operators, parentheses and decimals. It is a first learning project, not a scientific calculator. Parts follow the tutorials listed under References.

## Highlights

- **Buttons and keyboard.** Digits, `+`, `-`, `*`, `/`, `.`, `(`, `)` go through `appendToDisplay`. Enter or `=` calls `calculate`. Escape clears. Backspace deletes the last character.
- **Display symbols.** The divide and multiply buttons insert `/` and `*`. The labels show ÷ and ×.
- **Simple input guards.** A leading operator other than minus is ignored. A second operator replaces the previous one, except minus. A number segment may contain only one `.`.
- **Errors stay on the display.** `calculate` wraps evaluation in `try/catch` and writes `Error` if evaluation throws.
- **Read-only field.** The display input is `readonly`. Direct typing into it is blocked on `keydown`.

## Architecture

`index.html` holds the display and the button grid. `styles.css` lays the page out with Flexbox and the keys with CSS Grid. `index.js` owns the display string, the input guards, keyboard handling and evaluation. There is no second process and no stored history.

## Quick start

No build step and no dependencies.

1. Clone or download the repository.
2. Open `index.html` in a browser.

| Key | Action |
| --- | --- |
| `0`-`9`, `+`, `-`, `*`, `/`, `.`, `(`, `)` | Append through `appendToDisplay` |
| `Enter` or `=` | Evaluate |
| `Escape` | Clear the display |
| `Backspace` | Delete the last character |

## Limits

- First learning project (September 2025), finished and not maintained.
- Evaluation uses `Function('"use strict"; return (' + expr + ')')`. That is JavaScript evaluation of the display string, not a parser.
- No history, memory, percent, or scientific functions.
- No automated tests.

## References

1. [hegdepavankumar/Calculator-using-javascript](https://github.com/hegdepavankumar/Calculator-using-javascript)
2. [freeCodeCamp's JavaScript calculator built in Elm (dev.to)](https://dev.to/dwayne/freecodecamp-s-javascript-calculator-project-built-in-elm-6c6)
3. [JS calculator, my first project (r/learnjavascript)](https://www.reddit.com/r/learnjavascript/comments/hht8du/js_calculator_my_first_project_any/)
4. [How to build a calculator using JavaScript (Plain English)](https://plainenglish.io/blog/how-to-build-a-calculator-using-javascript)
5. [Building a simple calculator using React TypeScript (Stackademic)](https://blog.stackademic.com/building-a-simple-calculator-using-react-typescript-188b3a393b23)
6. [JavaScript calculator project with testable user stories (freeCodeCamp forum)](https://forum.freecodecamp.org/t/javascript-calculator-project-with-testable-user-stories-guinea-pigs-needed/58941)
7. [StackBlitz example](https://stackblitz.com/edit/js-m5cnjg)
8. [Calculator using JavaScript (Frontend Mentor)](https://www.frontendmentor.io/solutions/calculator-using-javascript-VQIji0aH3)
9. [README or I'll devour you (dev.to)](https://dev.to/pachicodes/readme-or-ill-devour-you-how-to-write-a-good-readme-592n)
10. [freeCodeCamp's JavaScript calculator in Elm (Elm Discourse)](https://discourse.elm-lang.org/t/freecodecamps-javascript-calculator-project-built-in-elm/3975)

## License

No licence file yet.
