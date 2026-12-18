# BunPad

Desktop text and code editor built with Electrobun (Bun), React, TypeScript, Tailwind CSS, and CodeMirror 6. Includes built-in developer utilities, workspace presets, Markdown preview, and multi-language syntax highlighting.

## Features

- **CodeMirror 6 Editor**: Syntax highlighting, autocomplete, code folding, and keyboard-first editing.
- **Electrobun Runtime**: Native desktop shell powered by Bun and Vite without Electron bundle bloat.
- **Developer Tools Suite**: Built-in formatting, snippet helpers, complexity metrics, and workspace session presets.

## Requirements

- [Bun](https://bun.sh/) and Node.js `>= 20`

## Development & Build

```bash
git clone https://github.com/T58574/bunpad.git
cd bunpad

npm install

# Run Vite frontend dev server
npm run dev

# Launch Electrobun desktop app in dev mode
npm run electrobun

# Build frontend bundle / Windows executable
npm run build
npm run build:exe
```

## License

MIT. See [LICENSE](LICENSE).
