# MangoCode

A deliberately unassisted, zero-dependency coding interview text editor built to practice **MANGO** (**M**eta, **A**nthropic, **N**vidia, **G**oogle, **O**penAI) and classic FAANG technical interviews.

---

## Why MangoCode?

Modern IDEs (VS Code, Cursor, JetBrains) give you autocomplete, auto-closing brackets, real-time syntax squiggles, and instant formatters.

In real technical interviews—especially at **Google** (custom Google Interview doc-style editor) and **Meta** (CoderPad with autocomplete and execution disabled), as well as unassisted rounds at **Nvidia**, **Anthropic**, and **OpenAI**—those crutches are turned off. Candidates who only practice inside full IDEs often trip over:
- Recalling standard library APIs and syntax from memory
- Matching parentheses, quotes, and indentation cleanly
- Manually dry-running test cases line by line
- Explicitly stating **Time** and **Space Complexity** before wrapping up

**MangoCode** reproduces those exact constraints in a clean, distraction-free browser pad.

---

## Features

- **Zero Autocomplete & Zero Linter Squiggles:** Write code purely from first principles.
- **No Auto-Closing Pairs:** Brackets, braces, and quotes are never auto-inserted.
- **Clean Indentation Ergonomics:** `Tab` inserts 4 spaces (or indents selected blocks), `Shift+Tab` unindents, and `Enter` preserves the current line's leading whitespace.
- **Dedicated Time & Space Complexity Bar:** Two explicit input fields pinned at the bottom of the editor so you build the habit of recording your Big-O time and space complexity for every solution.
- **45-Minute Countdown Timer:** Matches the standard interview slot, turning red in the final 5 minutes.
- **Collapsible Interview Scratchpad:** Separate space for clarifying questions, edge cases, and manual dry-run trace tables.
- **Multi-Language Starter Templates:** Python 3, C++ 20, Java 21, Go, JavaScript, and Empty Canvas.
- **Zero Dependencies:** Pure HTML, CSS, and JavaScript in a single file—works offline and deploys directly to GitHub Pages.

---

## Quickstart

### Run locally
Open `index.html` directly in your browser, or start a local server:

```bash
python3 -m http.server 8080
```

### Deploy to GitHub Pages
1. Push this repository to `https://github.com/alexaverdunk/MangoCode`.
2. Open **Settings** > **Pages**.
3. Set **Source** to `Deploy from a branch` (`main` / `/ (root)`) and save.
4. Access your pad at `https://alexaverdunk.github.io/MangoCode/`.

---

## License

MIT