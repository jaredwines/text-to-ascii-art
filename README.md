# Text to ASCII Art Generator

A small, client-side web application that converts text into seven-row ASCII art using JavaScript and a bundled character font.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`index.html`](index.html) | Text input, output, and controls |
| [`assets/scripts/main.js`](assets/scripts/main.js) | ASCII art generation and clipboard behavior |
| [`assets/fonts/font1.js`](assets/fonts/font1.js) | Bundled character art |
| [`assets/css/style.css`](assets/css/style.css) | Application styling |

## Installation

Open `index.html` in a web browser from a local copy of the repository. There is no build step or application server required. The page references externally hosted Google Fonts and Normalize.css; their availability may affect styling.

## Usage

1. Enter text in the input field.
2. Press Enter or select the generate button.
3. Use the copy button to copy the generated art.

The generator indexes a fixed character table. Characters outside the supported range may not render correctly. Clipboard copying uses a legacy browser API, so behavior may vary by browser.

## Validation Status

The repository structure and generation and clipboard logic were reviewed against the HTML and JavaScript sources. Browser execution, external stylesheet availability, clipboard compatibility and the live deployment were not tested during this documentation review.

## License

See [LICENSE](LICENSE).
