# cc-vn-typing

Patches Claude Code's minified `cli.js` so Vietnamese IMEs that send backspaces (OpenKey, Unikey) type correctly.

- Variable names change with every Claude Code version: match on structure, never on names (`TECHNICAL.md`).
- `restore` must give back the original file; try `patch`, `status` and `restore` against the installed version.
- Use Bun, with no extra packages.
