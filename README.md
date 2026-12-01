# AoC_Cli_Bash
my Advent Of Code cli written in bash

## Install

Put `aoc` on your PATH and `chmod +x` it, e.g. `cp aoc /usr/local/bin/aoc`.

## Usage

| Command | What it does |
|---|---|
| `aoc setup [year]` | Creates `AoC_<year>/`: git repo, README, `.gitignore`, `Makefile`, pre-commit hook and the `aoc-readme` skill (README auto-updates on commit via `claude` or `pi`) |
| `aoc day <n>` | Creates `NN/` with `solution.py`, `sample.txt`, `input.txt` (run from the repo root) |
| `aoc run [sample\|input] [1\|2]` | Runs `solution.py` in the current day folder, else the latest `NN/` |
| `aoc bench` | Times both parts on `input.txt` (same folder lookup) |

```bash
aoc setup 2027 && cd AoC_2027
aoc day 1 && cd 01
```

Agent for the README hook is set in `local.mk` (`AGENT=claude|pi`, see the generated README).
