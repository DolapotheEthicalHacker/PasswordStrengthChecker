# DolapoTester — Password Strength Checker 

# DolapoTester — Password Strength Checker (v2)

A command-line tool that checks how strong a password actually is — not just whether it "looks" strong.

Most password checkers only run a checklist: *does it have a capital letter? a number? a symbol?* That's easy to game. A password like `P@ssw0rd!` ticks every box on a basic checklist but is one of the most commonly guessed passwords on the internet. DolapoTester goes further by combining that checklist with **real entropy math**, **pattern detection**, and a **10,000-entry leaked-password list**, so the verdict you get actually means something.

Built as part of the DecodeLabs Cybersecurity Internship (2026 Batch) Industrial Training Kit.

**Author:** Adewumi Dolapo Sunday
**Signature:** DolapotheEthicalHacker

---

## Table of Contents

- [What It Does](#what-it-does)
- [Why It's Different From a Basic Checklist](#why-its-different-from-a-basic-checklist)
- [Requirements](#requirements)
- [Installation](#installation)
- [Files in the Project](#files-in-the-project)
- [Usage](#usage)
  - [Interactive Mode](#interactive-mode-default)
  - [Batch Mode](#batch-mode)
  - [File Mode](#file-mode)
- [Understanding the Output](#understanding-the-output)
  - [Checklist](#checklist)
  - [Entropy Score](#entropy-score)
  - [Pattern Warnings](#pattern-warnings)
  - [Verdict Logic](#verdict-logic)
- [Example Run](#example-run)
- [Customizing the Wordlist](#customizing-the-wordlist)
- [Roadmap / Ideas for v3](#roadmap--ideas-for-v3)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What It Does

DolapoTester takes one or more candidate passwords and tells you:

1. **Checklist score** — length, character variety, and whether it's a known leaked password
2. **Entropy** — a real number (in bits) representing how hard the password actually is to guess
3. **Pattern warnings** — whether it contains sequences, keyboard walks, repeated characters, or leetspeak versions of common words
4. **A final verdict** — Weak, Medium, or Strong, based on all of the above combined, not just the checklist

It can check one password interactively, take several candidates at once and rank them, or read a whole list from a file.

## Why It's Different From a Basic Checklist

A checklist alone can't tell the difference between a genuinely random password and a predictable one that just happens to satisfy every rule. For example:

| Password | Passes basic checklist? | Actually strong? |
|---|---|---|
| `P@ssw0rd!` | Yes — has upper, lower, number, symbol, 8+ chars | No — it's a leetspeak version of "password," a well-known pattern |
| `xK9#mQ2$vL7p` | Yes | Yes — high entropy, no recognizable pattern |

DolapoTester catches the first case by calculating actual entropy and scanning for leetspeak substitutions of common words, so a password can't reach a "Strong" verdict just by gaming the checklist.

## Requirements

- Python 3.7 or later
- No third-party packages required — uses only the Python standard library (`argparse`, `getpass`, `math`, `re`, `string`, `pathlib`, `sys`)

## Installation

```bash
# Clone the repository
git clone https://github.com/DolapotheEthicalHacker/dolapotester.git
cd dolapotester

# (Optional but recommended) confirm your Python version
python3 --version
```

No `pip install` needed — the script runs out of the box once you have Python 3.7+.

## Files in the Project

```
dolapotester/
├── dolapotester.py       # the main script
├── passwordlists.txt     # 10,000-entry common/leaked password list (SecLists)
└── README.md
```

> **Important:** `passwordlists.txt` must sit in the **same folder** as `dolapotester.py`. If you rename it or move it, update the `COMMON_PASSWORDS_FILE` path near the top of the script to match. If the file is missing entirely, the script still runs — it just falls back to a small built-in list of 10 well-known bad passwords instead of the full 10,000.

## Usage

DolapoTester has three modes: interactive (default), batch, and file.

### Interactive Mode (default)

Check one password at a time. Your input is hidden as you type (like a login prompt), and you can check as many passwords as you like without restarting the script.

```bash
python3 dolapotester.py
```

You'll be prompted to enter a password, see its full report, then asked if you want to check another.

### Batch Mode

Enter several candidate passwords in one sitting — useful when you're trying to pick the strongest option out of a shortlist. Input is shown as you type (not hidden), since the point here is comparing options, not logging into something.

```bash
python3 dolapotester.py --batch
```

or the short form:

```bash
python3 dolapotester.py -b
```

Type one password per line, and press **Enter on a blank line** when you're done. You'll get a full report for each candidate, followed by a ranked table showing the strongest option first.

**Optional — save your candidates as you type them:**

```bash
python3 dolapotester.py --batch --save my_candidates.txt
```

This writes each password to `my_candidates.txt` as you enter it, so you can re-check the same list later with File Mode instead of retyping everything.

### File Mode

Check a list of passwords you already have saved in a text file (one password per line).

```bash
python3 dolapotester.py --file my_candidates.txt
```

or:

```bash
python3 dolapotester.py -f my_candidates.txt
```

Every line in the file is checked and reported individually, then ranked together at the end.

## Understanding the Output

### Checklist

Seven yes/no checks:

- At least 8 characters
- 12+ characters (bonus)
- Contains an uppercase letter
- Contains a lowercase letter
- Contains a number
- Contains a symbol
- Not found in the 10,000-entry leaked-password list

### Entropy Score

Entropy is calculated as:

```
entropy (bits) = length × log2(character_pool_size)
```

The character pool size grows based on which categories actually appear in the password (lowercase adds 26, uppercase adds 26, digits add 10, symbols add up to 32, spaces add 1). Longer passwords drawing from a wider pool score higher.

Ratings:

| Bits | Rating |
|---|---|
| Below 28 | Very Weak |
| 28–35 | Weak |
| 36–59 | Reasonable |
| 60–127 | Strong |
| 128+ | Very Strong |

### Pattern Warnings

The tool flags predictable structures that a checklist alone would miss:

- **Repeated-character runs** — e.g. `aaaa`, `1111`
- **Sequences** — ascending or descending runs of 4+ characters, e.g. `abcd`, `4321`
- **Keyboard walks** — adjacent-key patterns like `qwerty`, `asdf`, `qazwsx`
- **Leetspeak substitutions of common words** — e.g. `P@ssw0rd` is recognized as a disguised version of "password"

### Verdict Logic

The final verdict blends all three signals so nothing can be gamed on its own:

- **Weak** — the password is in the leaked-password list, OR entropy is below 28 bits
- **Medium** — otherwise, if any pattern warnings were flagged, OR entropy is below 60 bits, OR the checklist score is more than 1 point short of perfect
- **Strong** — none of the above apply: no leak match, no patterns, high entropy, and a near-perfect checklist score

## Example Run

```
$ python3 dolapotester.py --batch

=== Batch mode: enter candidate passwords, one per line ===
(Press Enter on a blank line when done)

Candidate 1: P@ssw0rd!
Candidate 2: xK9#mQ2$vL7p
Candidate 3:

--- Password Analysis: Candidate 1 ---
Length:              9 characters
[x] At least 8 characters
[ ] 12+ characters (bonus)
[x] Contains uppercase letter
[x] Contains lowercase letter
[x] Contains a number
[x] Contains a symbol
[x] Not a common leaked password

Entropy:             55.6 bits (Reasonable)
Pattern warnings:
  ! Looks like a common word with leetspeak substitutions (e.g. 'P@ssw0rd')

Checklist Score:     6/7
Verdict:             Medium
----------------------------------------

=== Ranked Results (strongest first) ===
Password                Verdict   Entropy     Checklist Patterns
------------------------------------------------------------------
x***********p           Strong    78.5        7/7       no
P********!               Medium    55.6        6/7       yes

Best candidate: x***********p — Strong (78.5 bits)
```

*(Passwords are masked in the ranked table — only the first character is shown — so nothing sensitive lingers on screen or in scrollback.)*

## Customizing the Wordlist

`passwordlists.txt` ships with 10,000 entries pulled from SecLists' common/leaked password collections. You can swap it out for a different or larger list:

1. Replace `passwordlists.txt` with your own list (one password per line, plain text)
2. Or point the script at a different file by editing this line near the top of `dolapotester.py`:

```python
COMMON_PASSWORDS_FILE = SCRIPT_DIR / "passwordlists.txt"
```

## Roadmap / Ideas for v3

- Optional `--json` output flag for piping results into other tools
- Estimated crack-time display (based on offline/online attack speed assumptions)
- Support for checking against custom "do not use" lists (e.g. company name, common local names)
- Colorized terminal output for verdicts

Contributions and suggestions are welcome — feel free to open an issue or a pull request.

## Disclaimer

DolapoTester is an educational tool for evaluating password strength. It does not store, transmit, or log the passwords you test (aside from the optional `--save` flag, which writes locally to a file you choose). Always use it on your own systems and with passwords you own or are authorized to test.

## License

This project is open for educational and personal use. Add your preferred license (e.g. MIT) here if you plan to distribute it publicly on GitHub.

---

*Built by Adewumi Dolapo Sunday — DolapotheEthicalHacker*
