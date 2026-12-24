# Linux notes

- `tail -n 3 file`: shows the last 3 lines
- `>` overwrites a file, `>>` adds to it
- `find /`: searches the whole system from the root; options like `-user`, `-group` or `-size` filter the results

# Linux Command Notes

My personal notes as I learn Linux for cybersecurity. Last update: 2026-12-24.

## Packages
| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes the list of available packages |
| `sudo apt upgrade` | Upgrades installed packages |
| `sudo apt install ./tool.deb` | Installs a local .deb file with its dependencies |
| `sudo dpkg -i tool.deb` | Installs a .deb file without fetching dependencies |
| `pip3 install name` | Installs a Python package (best in a virtual environment) |

## Files and text
| Command | What it does |
|---|---|
| `tail -n 3 file` | Shows the last 3 lines |
| `grep "word" file` | Shows lines containing a word |
| `sort file \| uniq -u` | Shows lines that appear only once |
| `find / -name "file" 2>/dev/null` | Searches the whole system and hides errors |

`find` can also filter with options such as `-user`, `-group` and `-size`.

## Redirections and pipes
| Symbol | What it does |
|---|---|
| `>` | Overwrites a file |
| `>>` | Adds to the end of a file |
| `\|` | Sends the output of one command to the next |
| `2>/dev/null` | Throws away error messages |

## Practice
- OverTheWire Bandit (no passwords or solutions shared here)
