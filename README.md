# Text Wizard - Online Tool for Cleaning Messy Text

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/Jars44/text-wizard/blob/main/LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://jars44.github.io/text-wizard/)

## Description

Text Wizard is a single page browser tool for tidying text you paste in by hand. It strips Markdown symbols, trims stray spaces, removes separator lines, limits runs of blank lines, and can turn Markdown into plain text or reformat text for WhatsApp. The page uses HTML5 markup, Tailwind CSS for layout, vanilla JavaScript for the processing, Marked.js for Markdown parsing, and Font Awesome for the button icons. Nothing you paste gets uploaded or stored, because every step runs locally in the page, and the tool keeps working offline once the browser has cached the CDN files from the first load.

## Project Contents

- `index.html`: The whole page. Markup for the input and output areas and all five buttons, head metadata for search and social previews, CDN links, and a small inline style block. The live copy is at [Text Wizard Demo](https://jars44.github.io/text-wizard/).
- `main.js`: All text processing and button behaviour. It holds the `DEFAULT_RULES` rule engine, the `cleanText` pipeline, the Markdown to plain text conversion, the WhatsApp formatter, and the clipboard helpers.
- `README.md`: This project overview, usage notes, and description of the rule engine.
- `LICENSE`: MIT License text for this project.
- `CONTRIBUTING.md`: Fork, branch, and pull request steps for anyone who wants to send a change.
- `CODE_OF_CONDUCT.md`: Behaviour expected in issues and pull requests, plus how to report a problem.
- `SECURITY.md`: Notes on the experimental status of this project and how to report a security concern privately.
- `.github/PULL_REQUEST_TEMPLATE.md`: Checklist shown when opening a pull request.
- `.gitignore`: Local OS and editor files kept out of version control.

**The interface.** The left column holds a textarea with id `inputText` and the placeholder "Paste messy text here...", plus three buttons under it: Format Text, Markdown to Text, and Clear Text. The right column holds a div with id `outputText`, styled with `whitespace-pre-wrap` and its own vertical scroll, plus two buttons under it: Copy Raw Text (id `copyRawBtn`) and Copy for WA (id `copyWABtn`). On phone widths the two columns stack into one column. At the `md` breakpoint and wider they sit side by side in a two column grid. The textarea can be dragged taller by hand, and the output area keeps the line breaks and wrapping of the processed text.

**What each button does.**

- Format Text runs `rapihinTeks()`. It takes the current input, runs it through `cleanText` with the default rules and a limit of one consecutive blank line, and writes the result into the output area. If processing throws an error, the error goes to the browser console and the output area is cleared.
- Markdown to Text runs `markdownToText()`. It parses the input with `marked.parse`, strips the resulting HTML down to plain text with a temporary div, and shows that text in the output area. Links keep their visible text only, since the tags and attributes are removed. The supported Markdown scope is headers, bold and italic text, inline code, and basic formatting. Complicated structures can still need a manual tidy up afterwards.
- Clear Text runs `clearTeks()`. It empties both the input textarea and the output area.
- Copy Raw Text runs `copyTeks()`. It copies whatever currently sits in the output area, exactly as shown.
- Copy for WA runs `copyTeksWA()`. It does not read the output area. It runs `cleanText` on the input again, converts that result to WhatsApp formatting with `convertToWhatsApp`, and copies the converted text. Formatting the page first is not required for this button.

Copying uses `navigator.clipboard.writeText` when the browser offers it. Older fallback code copies through a temporary hidden textarea and `document.execCommand("copy")`. A successful copy flashes the button label to a tick mark confirmation for two seconds, then restores the original label and colours. If copying fails, an alert tells you to select the text and copy it by hand.

**How Format Text cleans text.** The pipeline in `cleanText` works in this order:

1. Line endings are normalized, so `\r\n` and `\r` both become `\n`.
2. Runs of two or more dashes become a line break, and runs of three or more newlines collapse to two.
3. The text splits into lines, and each line passes through the rules in `DEFAULT_RULES` in order. A rule that removes a line stops further rules for that line.
4. Runs of blank lines are limited to one consecutive blank line by `limitConsecutiveBlankLines` (the `maxConsecutiveEmpty` setting, called with `1` from the buttons).
5. The surviving lines join back together and the outer whitespace is trimmed.

**The default rules.** `DEFAULT_RULES` in `main.js` holds three rules, matched in this order:

- `remove-separators`: separator strip. A line made only of three or more dashes, plus optional trailing spaces, gets removed.
- `remove-hash-only`: separator strip. A line made only of `##` or `###`, plus optional trailing spaces, gets removed. Real heading lines with words after the hashes survive this rule.
- `trim-reduce-md-preview`: Markdown symbol removal and space trim, applied to any line that contains a non space character. The line gets trimmed at both ends, runs of two or more spaces collapse to a single space, and the symbols `**`, `*`, `_`, `__`, `~`, and single backticks are removed. Lines starting with a code fence are only trimmed, so fenced code keeps its interior spacing and symbols.

**Extending the rule engine.** Each rule is an object with an `id`, a `match`, and an `action`. The match is either an object with `type: "regex"` and a `pattern`, or a function called with the line, its index, and all lines; a function that throws counts as no match. The shipped actions are `remove` (drop the line), `removeSpaces` (delete all whitespace in the line), `trimReduce` (the trim and symbol strip described above), and `addEmptyAfter` (keep the line and insert a blank line after it). The last two of those actions exist in the engine even though the default rules do not use `removeSpaces` or `addEmptyAfter`. An unrecognized action leaves the line unchanged. To change formatting, edit `DEFAULT_RULES` in `main.js`, add a regex rule or a function rule, then open the page locally and test the change by hand. Rules ship predefined, and the code is open for anyone who wants to adjust them.

```javascript
const DEFAULT_RULES = [
  { id: "remove-separators", match: { type: "regex", pattern: /^-{3,}\s*$/ }, action: "remove" },
  { id: "remove-hash-only", match: { type: "regex", pattern: /^#{2,3}\s*$/ }, action: "remove" },
  { id: "trim-reduce-md-preview", match: { type: "regex", pattern: /\S/ }, action: "trimReduce" },
];
```

**WhatsApp formatting.** `convertToWhatsApp` first sets fenced code blocks aside so their contents pass through untouched. Heading lines from `#` through `######` become a single asterisk wrapped title line. Double asterisk bold becomes single asterisk bold, and inline code in backticks becomes tilde wrapped text, which is how WhatsApp renders that style. Underscore italic markers stay as they are. The protected code blocks are restored at the end, and lines that match none of these patterns pass through unchanged.

**Page loading and layout.** The head of `index.html` carries the page title, description and keyword meta tags, a canonical link to the live page, Open Graph and Twitter card tags pointing at a `preview.png` social image on the live site, and a JSON-LD block describing the app as a free WebApplication. A viewport meta tag (`width=device-width, initial-scale=1.0`) drives the phone layout. Styles and scripts come from CDNs: Tailwind CSS from `cdn.tailwindcss.com` and from jsDelivr at version 2.2.19, Marked.js from jsDelivr, and Font Awesome 6.0.0 from cdnjs. An inline style block adds a fade in animation on the card and a hover lift on the buttons. Once those CDN files are cached, the page works with no internet connection, and your pasted text never leaves the browser tab.

## Project Structure

```text
.
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── .gitignore
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
├── index.html
└── main.js
```

## Running the Project

Prerequisites:

- A modern web browser (Chrome, Firefox, Safari, Edge). Versions listed in the original notes are Chrome 70+, Firefox 65+, Safari 12+, and Edge 79+.
- An internet connection for CDN resources on first load. The connection is optional for offline use once the browser has cached those files.

Clone the repository and open the page:

```bash
git clone https://github.com/Jars44/text-wizard.git
cd text-wizard
```

Open `index.html` in your browser. No build process or server is required, and the page runs entirely in the browser with no setup beyond that. Skipping the clone works too, since the live copy is at [Text Wizard Demo](https://jars44.github.io/text-wizard/).

If something misbehaves: text that will not format usually means a JavaScript error in the browser console. Copy buttons that do nothing point at clipboard permissions being turned off, and the fallback alert asks you to copy by hand. Odd styling often clears after wiping the browser cache or opening the page in a private window. Phone layout depends on the viewport meta tag in `index.html`, which the shipped page includes. Bug reports are welcome as GitHub issues with steps to reproduce plus your browser and operating system details.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
