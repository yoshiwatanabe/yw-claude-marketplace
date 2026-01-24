# 🔗 Common Patterns & Options

> Just like "trans-" in English (transfer, transit, translate), 
> bash options share patterns across commands!

---

## 🎯 The Universal Options

These options work the same way across MANY commands. Learn them once, use them everywhere!

```
╔════════════════════════════════════════════════════════════════════╗
║                    UNIVERSAL OPTIONS                               ║
╠════════╦══════════════════════╦════════════════════════════════════╣
║ Option ║ Meaning              ║ Memory Hook                        ║
╠════════╬══════════════════════╬════════════════════════════════════╣
║  -r    ║ Recursive            ║ 🐰 "Rabbit hole" - goes DEEP       ║
║  -R    ║ Recursive (same)     ║ 🐰 Same rabbit, capital letter     ║
║  -v    ║ Verbose              ║ 📢 "Very talkative"                ║
║  -i    ║ Interactive          ║ ❓ "I ask first"                   ║
║  -f    ║ Force                ║ 💪 "Full speed ahead!"             ║
║  -n    ║ Number / Dry-run     ║ 🔢 "Numbered list"                 ║
║  -l    ║ Long / List          ║ 📋 "Long story"                    ║
║  -a    ║ All                  ║ 🌍 "Absolutely everything"         ║
║  -h    ║ Human / Help         ║ 🙋 "Help me understand"            ║
║  -q    ║ Quiet                ║ 🤫 "Quiet please!"                 ║
║  -s    ║ Silent / Sort        ║ 🔇 "Shhh..."                       ║
║  -o    ║ Output               ║ 📤 "Output here"                   ║
║  -e    ║ Expression / Error   ║ 📝 "Expression follows"            ║
╚════════╩══════════════════════╩════════════════════════════════════╝
```

---

## 🐰 The `-r` / `-R` Pattern (Recursive)

**Meaning**: Go into subdirectories, process everything nested

```
Directory Structure:          With -r, command processes ALL:
                             
project/                      project/
├── file1.txt      ───────►   ├── file1.txt       ✓
├── src/                      ├── src/
│   ├── code.py    ───────►   │   ├── code.py     ✓
│   └── utils/                │   └── utils/
│       └── help.py ──────►   │       └── help.py ✓
└── docs/                     └── docs/
    └── readme.md  ───────►       └── readme.md   ✓
```

**Where it works**:
| Command | Without -r | With -r |
|---------|------------|---------|
| `grep "TODO" .` | Error (can't search dir) | Searches ALL files in ALL subdirs |
| `cp folder/ dest/` | Error | Copies folder AND contents |
| `rm folder/` | Error | Deletes folder AND contents |
| `chmod 755 folder/` | Only folder | Folder AND all contents |

**Memory**: 🐰 "Going down the Rabbit hole into every nested folder"

---

## 📢 The `-v` Pattern (Verbose)

**Meaning**: Show detailed output of what's happening

```bash
# Without -v (quiet)
cp file.txt backup/
# (no output, just does it)

# With -v (verbose)
cp -v file.txt backup/
# 'file.txt' -> 'backup/file.txt'
```

**Where it works**:
| Command | What -v shows |
|---------|---------------|
| `cp -v` | Files being copied |
| `mv -v` | Files being moved |
| `rm -v` | Files being deleted |
| `tar -v` | Files being archived |
| `grep -v` | ⚠️ EXCEPTION: means INVERT! |

**⚠️ Watch out**: In `grep`, `-v` means "invert match" (show lines WITHOUT pattern)

**Memory**: 📢 "Verbose = Very talkative about what it's doing"

---

## ❓ The `-i` Pattern (Interactive)

**Meaning**: Ask before doing something destructive

```bash
# Without -i (dangerous!)
rm important.txt
# (gone instantly, no confirmation)

# With -i (safe!)
rm -i important.txt
# rm: remove regular file 'important.txt'? y/n
```

**Where it works**:
| Command | What -i does |
|---------|-------------|
| `rm -i` | "Delete this file?" |
| `cp -i` | "Overwrite existing file?" |
| `mv -i` | "Overwrite existing file?" |
| `grep -i` | ⚠️ EXCEPTION: Case **I**nsensitive! |

**⚠️ Watch out**: In `grep`, `-i` means case-**I**nsensitive search

**Memory**: ❓ "Interactive = I ask before I act"

---

## 💪 The `-f` Pattern (Force)

**Meaning**: Don't ask, just do it (override protections)

```bash
# Normal (might fail or ask)
rm protected.txt
# rm: remove write-protected file 'protected.txt'?

# With -f (forces through)
rm -f protected.txt
# (deleted without asking)
```

**Where it works**:
| Command | What -f does |
|---------|-------------|
| `rm -f` | Delete without confirmation |
| `cp -f` | Overwrite without asking |
| `mv -f` | Overwrite without asking |
| `ln -f` | Overwrite existing link |

**⚠️ DANGER**: `-f` skips safety confirmations! Use carefully.

**Memory**: 💪 "Force = Full power, no questions asked"

---

## 🔢 The `-n` Pattern (Number / Dry-run)

**Meaning varies**: Show line numbers OR "just pretend" (don't actually do it)

```bash
# As line numbers
cat -n file.txt
#  1  First line
#  2  Second line
#  3  Third line

grep -n "error" log.txt
# 42: error: something went wrong
# 156: error: connection failed
```

```bash
# As dry-run (some commands)
rsync -n source/ dest/    # Shows what WOULD be copied
```

**Where it works**:
| Command | What -n means |
|---------|--------------|
| `cat -n` | Show line **N**umbers |
| `grep -n` | Show line **N**umbers |
| `head -n 5` | First **N** lines (5) |
| `tail -n 5` | Last **N** lines (5) |

**Memory**: 🔢 "N = Numbers please!"

---

## 📋 The `-l` Pattern (Long / List)

**Meaning**: Show detailed/long format OR list only (filenames)

```bash
# Long format (detailed)
ls -l
# -rw-r--r-- 1 user group 1234 Jan 23 10:00 file.txt

# List only filenames (grep)
grep -l "error" *.log
# app.log
# server.log
```

**Where it works**:
| Command | What -l means |
|---------|--------------|
| `ls -l` | **L**ong format (details) |
| `grep -l` | **L**ist only filenames (not content) |
| `wc -l` | Count **L**ines |

**Memory**: 📋 "L = Long story (more details)"

---

## 🌍 The `-a` Pattern (All)

**Meaning**: Include everything, even hidden items

```bash
# Normal (hides dotfiles)
ls
# file.txt  folder/

# With -a (shows ALL including hidden)
ls -a
# .  ..  .hidden  .config  file.txt  folder/
```

**Where it works**:
| Command | What -a means |
|---------|--------------|
| `ls -a` | Show **A**ll files (including .hidden) |
| `ps -a` | Show **A**ll users' processes |

**Memory**: 🌍 "A = Absolutely everything"

---

## 🙋 The `-h` Pattern (Human / Help)

**Meaning**: Human-readable format OR show help

```bash
# Human readable sizes
ls -lh
# -rw-r--r-- 1 user group 1.2M Jan 23 file.txt   (not 1234567)
# -rw-r--r-- 1 user group 4.5K Jan 23 small.txt  (not 4567)

# Help
grep --help
# (shows usage information)
```

**Where it works**:
| Command | What -h means |
|---------|--------------|
| `ls -h` | **H**uman readable sizes (KB, MB, GB) |
| `du -h` | **H**uman readable disk usage |
| `df -h` | **H**uman readable disk free |
| `--help` | Show **H**elp (most commands) |

**Memory**: 🙋 "H = Human-friendly, help me understand"

---

## 🔗 Pattern Combinations

The magic happens when you combine these patterns!

### The Power Combo: `-la` (List + All)
```bash
ls -la
# Shows: long format + all files (including hidden)
# This is probably the MOST COMMON ls usage!
```

### The Safe Combo: `-ri` (Recursive + Interactive)
```bash
rm -ri folder/
# Recursively delete, but ASK for each file
# Safer than rm -rf
```

### The Info Combo: `-lh` (Long + Human)
```bash
ls -lh
# Shows: detailed info with readable sizes
# Much better than seeing "1234567890" bytes!
```

### The Debug Combo: `-rv` (Recursive + Verbose)
```bash
cp -rv folder/ backup/
# Copy everything AND show each file being copied
# Great for monitoring long operations
```

### The Search Combo: `-rni` (Recursive + Numbers + Insensitive)
```bash
grep -rni "error" .
# Search all files, show line numbers, ignore case
# The ultimate search command!
```

---

## 📊 Quick Reference Matrix

Which options work with which commands?

| Command | -r | -v | -i | -f | -n | -l | -a | -h |
|---------|----|----|----|----|----|----|----|----|
| `ls` | - | - | - | - | - | ✅ Long | ✅ All | ✅ Human |
| `cp` | ✅ Recurse | ✅ Verbose | ✅ Interactive | ✅ Force | - | - | - | - |
| `mv` | - | ✅ Verbose | ✅ Interactive | ✅ Force | - | - | - | - |
| `rm` | ✅ Recurse | ✅ Verbose | ✅ Interactive | ✅ Force | - | - | - | - |
| `grep` | ✅ Recurse | ⚠️ Invert! | ⚠️ iCase! | - | ✅ Numbers | ✅ List | - | - |
| `chmod` | ✅ Recurse | ✅ Verbose | - | ✅ Force | - | - | - | - |
| `cat` | - | - | - | - | ✅ Numbers | - | - | - |

---

## 🎨 Visual Pattern Memory

```
┌─────────────────────────────────────────────────────────────┐
│                    THE OPTION ZOO                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   🐰 -r  Rabbit     Goes deep (recursive)                   │
│   📢 -v  Megaphone  Talks a lot (verbose)                   │
│   ❓ -i  Question   Asks first (interactive)                │
│   💪 -f  Muscle     Forces through (force)                  │
│   🔢 -n  Numbers    Shows numbers                           │
│   📋 -l  List       Long details                            │
│   🌍 -a  Globe      All of everything                       │
│   🙋 -h  Hand       Human help                              │
│   🤫 -q  Shush      Quiet mode                              │
│                                                             │
│   "The Rabbit goes deep, the Megaphone talks loud,         │
│    the Question asks first, the Muscle pushes through"      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🧠 Memory Techniques

### Sentence Mnemonics

**R-V-I-F**: "**R**abbits **V**ery **I**ntelligently **F**ind carrots"
- **R**ecursive, **V**erbose, **I**nteractive, **F**orce

**L-A-H**: "**L**ook **A**t **H**umans"
- **L**ong format, **A**ll files, **H**uman readable

### The "Safety Dance"

When deleting, always consider:
```
rm         ← Basic (one file)
rm -i      ← Interactive (asks first) ✅ SAFER
rm -r      ← Recursive (folders)
rm -ri     ← Recursive + Interactive ✅ RECOMMENDED
rm -rf     ← Recursive + Force ⚠️ DANGEROUS
```

### The "Search Stack"

Building up grep power:
```
grep "pattern" file      ← Basic
grep -i "pattern" file   ← + case Insensitive
grep -in "pattern" file  ← + line Numbers
grep -rin "pattern" .    ← + Recursive (ultimate!)
```

---

## 🎯 Practice Exercises

1. What does `ls -lah` show?
   <details>
   <summary>Answer</summary>
   Long format + All files (hidden) + Human readable sizes
   </details>

2. What's the difference between `rm -r` and `rm -rf`?
   <details>
   <summary>Answer</summary>
   `-r` is recursive (asks for protected files), `-rf` forces through without asking
   </details>

3. What does `grep -rni "error" .` do?
   <details>
   <summary>Answer</summary>
   Recursively search for "error" (case insensitive) in all files, showing line numbers
   </details>

4. Why use `cp -rv` instead of just `cp -r`?
   <details>
   <summary>Answer</summary>
   `-v` shows each file being copied, useful for monitoring progress
   </details>
