# Linux Practice: OverTheWire Bandit

Notes on what I'm learning. No passwords or full solutions.

| Level | What I learned |
|-------|----------------|
| 0 | Logging in to a remote server with `ssh` and a custom port |
| 1 | Reading a file named `-` by giving its path (`./`) |
| 2 | Handling filenames with spaces (quotes) and leading dashes (`./`) |

## Mistakes I fixed
- `cat -` waits for keyboard input. Ctrl + C gets the shell back.
- Quotes alone don't stop `cat` reading a name starting with `--` as an option.
- Filenames must match exactly, including spaces. Tab completion helps.
