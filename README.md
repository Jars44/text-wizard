# Text Wizard - Online Tool for Cleaning Messy Text

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/Jars44/text-wizard/blob/main/LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://jars44.github.io/text-wizard/)

## Description

Text Wizard cleans messy pasted text in the browser. Paste text into the input area, run Format Text or Markdown to Text, then copy the raw cleaned output or a WhatsApp formatted version. The page pairs HTML5 markup with Tailwind CSS for layout, vanilla JavaScript for the text processing, Marked.js for Markdown parsing, and Font Awesome icons, and all of that work happens on the client side.

## Project Contents

- `index.html`: Page markup with the input and output areas, Format Text, Markdown to Text, Clear Text, Copy Raw Text, and Copy for WA buttons, the viewport meta tag for phone screens, and CDN links for Tailwind CSS, Marked.js, and Font Awesome. Works on desktop and mobile screens, and the live copy sits at [Text Wizard Demo](https://jars44.github.io/text-wizard/).
- `main.js`: Text cleaning pipeline and rule engine. It removes Markdown symbols such as `*`, `_`, `~`, and backticks, trims extra spaces, limits consecutive empty lines, strips separator lines made only of hash symbols or dashes, converts Markdown to plain text while keeping the structure readable, converts text to WhatsApp formatting, and handles copy and reset actions.
- `README.md`: This project overview, usage notes, and rule engine description.
- `LICENSE`: MIT License text for this project.
- `CONTRIBUTING.md`: Fork, branch, and pull request steps for anyone who wants to send a change.
- `CODE_OF_CONDUCT.md`: Behaviour expected in issues and pull requests, plus how to report a problem.
- `SECURITY.md`: Notes on the experimental status of this project and how to report a security concern privately.
- `.github/PULL_REQUEST_TEMPLATE.md`: Checklist shown when opening a pull request.
- `.gitignore`: Local OS and editor files kept out of version control.

Using the tool takes four steps. Paste messy text into the input area. Click Format Text to clean and format it, Markdown to Text to convert Markdown into plain text, or Clear Text to reset the input and output areas. Read the processed text in the output area. Copy the result with Copy Raw Text for the plain cleaned version or Copy for WA for WhatsApp compatible formatting.

Processing runs through a small pipeline in `main.js`. Line endings are normalized to Unix format, each line passes through the configured rules, long runs of blank lines get limited, and the WhatsApp step rewrites Markdown syntax into forms WhatsApp accepts. The default rules remove separator lines (`---`, `##`, `###`), trim each line and reduce repeated internal spaces, and leave fenced code blocks untouched during processing. Each rule carries an `id`, a `match` that is either a regex pattern or a custom function, and an `action` such as `remove`, `removeSpaces`, `trimReduce`, or `addEmptyAfter`. To change the formatting, edit `DEFAULT_RULES` in `main.js`, use a regex for simple matching or a function for harder logic, then open the page locally and test the change by hand.

```javascript
const DEFAULT_RULES = [
  { id: "remove-separators", match: { type: "regex", pattern: /^-{3,}\s*$/ }, action: "remove" },
  { id: "remove-hash-only", match: { type: "regex", pattern: /^#{2,3}\s*$/ }, action: "remove" },
  { id: "trim-reduce-md-preview", match: { type: "regex", pattern: /\S/ }, action: "trimReduce" },
];
```

Once the page has loaded, it keeps working without an internet connection because the browser caches the CDN files. Your text stays on your device, since all processing happens in your browser and nothing gets stored anywhere. Rules ship predefined, although the source is open for anyone who wants to adjust them. Markdown support covers headers, bold and italic text, inline code, and basic formatting, while complicated structures can still need a manual tidy up. If formatting stops working, check the browser console for JavaScript errors. Copy problems usually mean clipboard permissions are turned off. Styling problems often clear after wiping the browser cache or opening the page in a private window, and phone layout depends on the viewport meta tag in `index.html`. Bug reports are welcome as GitHub issues with steps to reproduce plus your browser and operating system details.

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

Open `index.html` in your browser. No build process or server is required, and the page runs entirely in the browser with no setup beyond that.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
