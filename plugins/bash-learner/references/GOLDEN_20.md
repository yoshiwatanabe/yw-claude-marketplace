# 🏆 The Golden 20 Commands

> Master these 20 commands and you'll handle 80% of daily bash tasks.

---

## 📊 The Golden 20 at a Glance

```
╔═══════════════════════════════════════════════════════════════════════╗
║                        THE GOLDEN 20                                  ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  🧭 NAVIGATION        📁 FILES            👁️ VIEWING                 ║
║  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            ║
║  │ 1. cd        │    │ 5. cp        │    │ 9.  cat      │            ║
║  │ 2. ls        │    │ 6. mv        │    │ 10. less     │            ║
║  │ 3. pwd       │    │ 7. rm        │    │ 11. head     │            ║
║  │ 4. mkdir     │    │ 8. touch     │    │ 12. tail     │            ║
║  └──────────────┘    └──────────────┘    └──────────────┘            ║
║                                                                       ║
║  🔍 SEARCH            ⚙️ SYSTEM           ✏️ TEXT                     ║
║  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            ║
║  │ 13. grep     │    │ 16. sudo     │    │ 19. echo     │            ║
║  │ 14. find     │    │ 17. chmod    │    │ 20. sed      │            ║
║  │ 15. which    │    │ 18. ps       │    │              │            ║
║  └──────────────┘    └──────────────┘    └──────────────┘            ║
║                                                                       ║
║  🔗 CONNECTORS (Bonus - essential glue!)                             ║
║  ┌───────────────────────────────────────────────────────┐           ║
║  │ |  (pipe)    >  (write)    >>  (append)    &&  (and)  │           ║
║  └───────────────────────────────────────────────────────┘           ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

## 🧭 Navigation Commands (1-4)

### 1. `cd` - Change Directory 🦘

```bash
cd folder          # Jump into folder
cd ..              # Jump up one level
cd ~               # Jump home
cd -               # Jump to previous location
cd /path/to/dir    # Jump to absolute path
```

**Memory**: Kangaroo JUMPS between directories

---

### 2. `ls` - List Contents 🦉

```bash
ls                 # Basic list
ls -l              # Long format (details)
ls -a              # All (including hidden)
ls -la             # Long + All (MOST COMMON!)
ls -lh             # Long + Human readable sizes
ls -lt             # Long + sorted by Time
```

**Memory**: Owl SEES everything in the directory

**Pro combo**: `ls -lah` (long, all, human-readable)

---

### 3. `pwd` - Print Working Directory 🐌

```bash
pwd                # Where am I right now?
```

**Output**: `/home/username/projects/myapp`

**Memory**: Snail knows exactly where it is (it's slow but precise!)

---

### 4. `mkdir` - Make Directory 🏗️

```bash
mkdir foldername           # Create one folder
mkdir -p path/to/folder    # Create nested folders
mkdir folder1 folder2      # Create multiple folders
```

**Memory**: The Builder constructs new directories

**The `-p` flag**: "**P**ath" - creates **P**arent directories too!

---

## 📁 File Operations (5-8)

### 5. `cp` - Copy 🐑

```bash
cp file.txt backup.txt         # Copy file
cp file.txt folder/            # Copy to folder
cp -r folder/ backup/          # Copy folder recursively
cp -i file.txt dest/           # Interactive (ask before overwrite)
```

**Memory**: Sheep CLONES things

**The `-r` flag**: **R**ecursive - goes into subfolders

---

### 6. `mv` - Move/Rename 🐜

```bash
mv file.txt folder/            # Move to folder
mv old.txt new.txt             # Rename
mv *.txt documents/            # Move all .txt files
mv -i file.txt dest/           # Interactive
```

**Memory**: Ant MOVES things (also renames!)

**Tip**: Moving and renaming are the same operation!

---

### 7. `rm` - Remove 🦈

```bash
rm file.txt                    # Delete file
rm -i file.txt                 # Interactive (SAFER!)
rm -r folder/                  # Delete folder recursively
rm -rf folder/                 # Force delete (DANGEROUS!)
```

**Memory**: Shark BITES and it's GONE forever!

**⚠️ WARNING**: No recycle bin! Consider using `rm -i` always.

---

### 8. `touch` - Create/Update Timestamp

```bash
touch newfile.txt              # Create empty file
touch existing.txt             # Update timestamp
touch file1.txt file2.txt      # Create multiple files
```

**Memory**: Gently "touch" a file into existence

---

## 👁️ Viewing Commands (9-12)

### 9. `cat` - Show Contents 🐱

```bash
cat file.txt                   # Show entire file
cat file1.txt file2.txt        # Show multiple files
cat -n file.txt                # Show with line numbers
```

**Memory**: Cat shows you what's inside

**Best for**: Small files

---

### 10. `less` - Paginated Viewer

```bash
less file.txt                  # View with navigation
```

**Navigation inside less**:
- `Space` or `f` = Next page
- `b` = Previous page
- `/pattern` = Search
- `q` = Quit

**Memory**: "Less is MORE" (improved version of `more`)

**Best for**: Large files

---

### 11. `head` - View Top

```bash
head file.txt                  # First 10 lines
head -20 file.txt              # First 20 lines
head -n 5 file.txt             # First 5 lines
```

**Memory**: HEAD is at the TOP

---

### 12. `tail` - View Bottom

```bash
tail file.txt                  # Last 10 lines
tail -20 file.txt              # Last 20 lines
tail -f file.txt               # FOLLOW (live updates!) 
```

**Memory**: TAIL is at the BOTTOM

**The `-f` flag**: SUPER useful for watching logs in real-time!

---

## 🔍 Search Commands (13-15)

### 13. `grep` - Search Content 🦅

```bash
grep "pattern" file.txt        # Search in file
grep -r "pattern" .            # Recursive search
grep -i "pattern" file         # Case insensitive
grep -n "pattern" file         # Show line numbers
grep -v "pattern" file         # Invert (lines WITHOUT pattern)
grep -c "pattern" file         # Count matches
```

**Memory**: Hawk HUNTS for patterns

**Super combo**: `grep -rni "pattern" .` (recursive, line numbers, case insensitive)

---

### 14. `find` - Search Files 🐕

```bash
find . -name "*.txt"           # Find by name
find . -type f                 # Find files only
find . -type d                 # Find directories only
find . -mtime -7               # Modified in last 7 days
find . -size +1M               # Larger than 1MB
find . -name "*.log" -delete   # Find and delete
```

**Memory**: Bloodhound SNIFFS through directories

**Pattern**: `find WHERE -test "value"`

---

### 15. `which` - Find Command Location

```bash
which python                   # Where is python?
which node                     # Where is node?
```

**Output**: `/usr/bin/python`

**Memory**: "WHICH path leads to this command?"

---

## ⚙️ System Commands (16-18)

### 16. `sudo` - Super User 👑

```bash
sudo command                   # Run as admin
sudo apt update                # Update packages (Debian/Ubuntu)
sudo !!                        # Repeat last command with sudo
```

**Memory**: Wear the CROWN for admin powers

**Tip**: `sudo !!` is a lifesaver when you forget to sudo!

---

### 17. `chmod` - Change Permissions 🦁

```bash
chmod +x script.sh             # Make executable
chmod 755 file                 # rwx for owner, rx for others
chmod 644 file                 # rw for owner, r for others
chmod -R 755 folder/           # Recursive
```

**Memory**: Lion CONTROLS who can do what

**Quick reference**:
- 7 = rwx (read + write + execute)
- 6 = rw- (read + write)
- 5 = r-x (read + execute)
- 4 = r-- (read only)

---

### 18. `ps` - Process Status

```bash
ps                             # Your processes
ps aux                         # ALL processes (detailed)
ps aux | grep "python"         # Find python processes
```

**Memory**: "**P**rocess **S**tatus" check

**Combo**: `ps aux | grep "name"` to find specific processes

---

## ✏️ Text Commands (19-20)

### 19. `echo` - Print Text

```bash
echo "Hello World"             # Print text
echo $PATH                     # Print variable
echo "text" > file.txt         # Write to file
echo "text" >> file.txt        # Append to file
```

**Memory**: ECHO repeats what you say

---

### 20. `sed` - Stream Editor 🐙

```bash
sed 's/old/new/' file          # Replace first occurrence per line
sed 's/old/new/g' file         # Replace ALL occurrences
sed -i 's/old/new/g' file      # Edit file in place
sed '5d' file                  # Delete line 5
```

**Memory**: Octopus with many arms for text manipulation

**The pattern**: `s/search/replace/flags`

---

## 🔗 Essential Connectors

### Pipe `|` - Connect Commands 🐍

```bash
cat file | grep "error"        # Chain commands
ls -la | head -5               # First 5 lines of listing
ps aux | grep "node" | wc -l   # Count node processes
```

**Memory**: Snake CONNECTS commands, output flows through

---

### Redirect `>` and `>>` - Write to Files 🌊

```bash
echo "hello" > file.txt        # Write (overwrite)
echo "world" >> file.txt       # Append
ls -la > listing.txt           # Save output to file
```

**Memory**: River FLOWS into a file

---

### Logic `&&` and `||`

```bash
command1 && command2           # Run 2 only if 1 succeeds
command1 || command2           # Run 2 only if 1 fails
mkdir test && cd test          # Create and enter
```

**Memory**: 
- `&&` = "AND THEN" (both must work)
- `||` = "OR ELSE" (backup plan)

---

## 🎯 Quick Reference Table

| # | Command | Zoo | One-liner |
|---|---------|-----|-----------|
| 1 | `cd` | 🦘 | Change directory |
| 2 | `ls` | 🦉 | List contents |
| 3 | `pwd` | 🐌 | Print current location |
| 4 | `mkdir` | 🏗️ | Make directory |
| 5 | `cp` | 🐑 | Copy files |
| 6 | `mv` | 🐜 | Move/rename |
| 7 | `rm` | 🦈 | Remove (careful!) |
| 8 | `touch` | 👆 | Create empty file |
| 9 | `cat` | 🐱 | Show file contents |
| 10 | `less` | 📖 | Paginated viewer |
| 11 | `head` | ⬆️ | View top lines |
| 12 | `tail` | ⬇️ | View bottom lines |
| 13 | `grep` | 🦅 | Search in content |
| 14 | `find` | 🐕 | Search for files |
| 15 | `which` | 🔍 | Find command path |
| 16 | `sudo` | 👑 | Run as admin |
| 17 | `chmod` | 🦁 | Change permissions |
| 18 | `ps` | 📊 | Process status |
| 19 | `echo` | 🔊 | Print text |
| 20 | `sed` | 🐙 | Stream edit |

---

## 🚀 Learning Path

**Week 1**: Navigation (cd, ls, pwd, mkdir)
**Week 2**: File Ops (cp, mv, rm, touch)
**Week 3**: Viewing (cat, less, head, tail)
**Week 4**: Search (grep, find, which)
**Week 5**: System (sudo, chmod, ps)
**Week 6**: Text + Connectors (echo, sed, |, >, &&)

Master one category per week, and you'll own the Golden 20 in 6 weeks! 🏆
