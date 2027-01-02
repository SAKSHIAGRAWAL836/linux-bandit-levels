# Linux Practice: OverTheWire Bandit

Notes on what I'm learning. No passwords or full solutions.

| Level | What I learned |
|-------|----------------|
| 0 | Logging in to a remote server with `ssh` and a custom port |
| 1 | Reading a file named `-` by giving its path (`./`) |
| 2 | Handling filenames with spaces (quotes) and leading dashes (`./`) |
| 3 | Finding hidden files with `ls -a` |
| 4 | Using `file` to find the readable (ASCII text) file among binary ones |
| 5 | Using `find` with `-type`, `-size` and `-executable` to narrow down many files |
| 6 | Searching by owner and group (`-user`, `-group`) and hiding errors with `2>/dev/null` |

## Mistakes I fixed
- `cat -` waits for keyboard input. Ctrl + C gets the shell back.
- Quotes alone don't stop `cat` reading a name starting with `--` as an option.
- Filenames must match exactly, including spaces. Tab completion helps.
- Level 4: I typed all ten filenames by hand, then learned `file ./*` does it in one go.
- Level 5: I didn't know how to find one file among so many, until a video helped me understand `find`.
- Level 6: It felt overwhelming because I didn't know about `-user`, `-group` or `2>/dev/null`.
