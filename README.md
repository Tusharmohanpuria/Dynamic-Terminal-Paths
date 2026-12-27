# Dynamic Terminal Paths

A VS Code extension that makes file paths in the integrated terminal clickable, including paths with spaces. I wrote it in TypeScript.

## What you can do

- Ctrl or Cmd click a path in Git output, test logs or stack traces to open the file in an editor tab.
- Jump to the line and column when the path ends in `:12:5` or `(12,5)`.
- Define your own patterns as regular expressions in `settings.json`.
- Make a match open a file, open a link or run a VS Code command.
- Give one pattern several actions and pick one from a list when you click.

## How it works

- VS Code hands each terminal line to the extension, which runs your patterns against it. The first pattern to claim a piece of text wins.
- A file is looked up only when you click. It tries the path as given, then the terminal's current folder, then the pattern's `base` folder, then the workspace folders.
- The terminal's current folder comes from VS Code shell integration. Without it, the other places are still tried.
- Long lines are skipped and the number of links per line is capped, so a slow pattern has limits.

## Settings

- `dynamicTerminalPaths.matchers`: the list of patterns. It ships with defaults.
- `dynamicTerminalPaths.maxLineLength`: default 5000. Set 0 to turn detection off.
- `dynamicTerminalPaths.maxMatchesPerLine`: default 100.

Example:

```jsonc
"dynamicTerminalPaths.matchers": [
  {
    "name": "Quoted paths",
    "regex": "[\"']([^\"'\\n]+\\.[A-Za-z0-9_]+)[\"']",
    "action": "openFile"
  }
]
```

Each pattern can also set `flags`, `group`, `tooltip`, `base`, `uri`, `external`, `command`, `args`, `openFirst` and `actions`. In `base`, `uri` and `args` you can use capture groups such as `$1` and variables such as `${workspaceFolder}`, `${cwd}`, `${file}` and `${env:NAME}`. Add `:enc` inside the braces to URL encode a value.

All settings with more examples are in [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Run it

It is run from source. You need Node.js and VS Code 1.125 or newer.

```sh
npm install
npm run compile
```

Then press `F5` in VS Code to open a window with the extension loaded.

To check the code:

```sh
npm run lint
npm test
```

## License

MIT, see [LICENSE](LICENSE).
