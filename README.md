# Gunnar's Calculator

A browser calculator in HTML, CSS and JavaScript. It evaluates the expression on the display with the four arithmetic operators, parentheses and decimals. It is a first learning project, not a scientific calculator.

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

- First learning project (September 2025), finished and not maintained, as stated in the previous README. That README also lists tutorial references.
- Evaluation uses `Function('"use strict"; return (' + expr + ')')`. That is JavaScript evaluation of the display string, not a parser.
- No history, memory, percent, or scientific functions.
- No automated tests.

## License

No licence file yet.
