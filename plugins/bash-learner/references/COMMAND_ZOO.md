# 🦁 The Command Zoo

> Every command has a creature. Every creature has a personality.
> When you remember the animal, you remember the command.

---

## 🗺️ Zoo Map

```
                        ╔═══════════════════════════════════════╗
                        ║       THE COMMAND ZOO                 ║
                        ╚═══════════════════════════════════════╝
                        
    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                 │
    │   🔍 HUNTERS WING          │    📁 FILE HANDLERS WING          │
    │   ─────────────            │    ────────────────────           │
    │   🦅 grep (Hawk)           │    🐱 cat (Cat)                   │
    │   🐕 find (Bloodhound)     │    🐑 cp (Sheep)                  │
    │   🦊 awk (Fox)             │    🐜 mv (Ant)                    │
    │   🐙 sed (Octopus)         │    🦈 rm (Shark)                  │
    │                            │    🐢 tar (Turtle)                │
    │                            │                                   │
    ├────────────────────────────┼───────────────────────────────────┤
    │                            │                                   │
    │   🧭 NAVIGATION WING       │    🌐 NETWORK WING                │
    │   ──────────────           │    ────────────                   │
    │   🦘 cd (Kangaroo)         │    🕷️ curl (Spider)               │
    │   🦉 ls (Owl)              │    🦇 ssh (Bat)                   │
    │   🐌 pwd (Snail)           │    📡 wget (Satellite)            │
    │                            │                                   │
    ├────────────────────────────┼───────────────────────────────────┤
    │                            │                                   │
    │   👑 POWER WING            │    🔗 CONNECTOR WING              │
    │   ──────────               │    ───────────────                │
    │   👑 sudo (Crown)          │    🐍 | pipe (Snake)              │
    │   🦁 chmod (Lion)          │    🌊 > redirect (River)          │
    │   🔐 chown (Locksmith)     │    ⚡ && and (Lightning)          │
    │                            │    🌈 || or (Rainbow)             │
    │                            │                                   │
    └─────────────────────────────────────────────────────────────────┘
```

---

## 🦅 The Hawk - `grep`

```
        ,         ,
       /(  __   )\
      (  ~~  ~~  )    "I see EVERYTHING that matches!"
       \  <  >  /
        \  __  /
         ----
```

**Personality**: Laser-focused hunter. Flies over files and spots patterns instantly.

**Memory Hook**: "The Hawk **G**rabs **R**elevant **E**xpressions **P**owerfully"

**Basic Syntax**: `grep "pattern" file`

**Common Forms**:
| Command | What the Hawk does |
|---------|-------------------|
| `grep "error" log.txt` | Hunt for "error" in one file |
| `grep -r "error" .` | Hunt recursively in all files |
| `grep -i "error" .` | Hunt case-insensitively |
| `grep -n "error" file` | Hunt and show line numbers |
| `grep -v "error" file` | Hunt for lines WITHOUT pattern |
| `grep -c "error" file` | Count the catches |

**The Hawk Family**:
- `grep` - Standard hawk
- `egrep` - Extended hawk (better regex)
- `fgrep` - Fast hawk (literal strings only)
- `rgrep` - Recursive hawk (same as `grep -r`)

---

## 🐕 The Bloodhound - `find`

```
       / \__
      (    @\___    "I'll sniff through EVERY directory!"
      /         O
     /   (_____/
    /_____/   U
```

**Personality**: Tireless tracker. Will search every directory until it finds what you're looking for.

**Memory Hook**: "The Bloodhound **FIND**s files by sniffing their attributes"

**Basic Syntax**: `find WHERE -test "value"`

**Common Forms**:
| Command | What the Bloodhound sniffs |
|---------|---------------------------|
| `find . -name "*.txt"` | Find by name pattern |
| `find . -type f` | Find only files |
| `find . -type d` | Find only directories |
| `find . -mtime -7` | Find modified in last 7 days |
| `find . -size +1M` | Find files larger than 1MB |
| `find . -name "*.log" -delete` | Find AND delete (careful!) |

**Bloodhound + Hawk Combo** (Super powerful!):
```bash
find . -name "*.py" -exec grep "TODO" {} \;
```
"The Bloodhound finds .py files, then the Hawk searches inside each!"

---

## 🐱 The Cat - `cat`

```
    /\_____/\
   /  o   o  \     "Let me show you what's inside!"
  ( ==  ^  == )
   )         (
  (           )
 ( (  )   (  ) )
(__(__)___(__)__)
```

**Personality**: Curious and helpful. Opens files and shows you everything inside.

**Memory Hook**: "The **CAT** shows you the con**CAT**enated contents"

**Basic Syntax**: `cat file`

**Common Forms**:
| Command | What the Cat does |
|---------|------------------|
| `cat file.txt` | Show file contents |
| `cat file1 file2` | Show multiple files together |
| `cat -n file.txt` | Show with line numbers |
| `cat > newfile.txt` | Create file (type, then Ctrl+D) |
| `cat file1 >> file2` | Append file1 to file2 |

**Cat's Friends** (the viewer family):
- `cat` - Shows everything at once
- `less` - Shows page by page (better for big files)
- `head` - Shows first 10 lines
- `tail` - Shows last 10 lines
- `more` - Old-school pager

**Memory**: "HEAD is at the top, TAIL is at the bottom, the CAT sees ALL"

---

## 🦉 The Owl - `ls`

```
    ,___,
    [O.o]     "I see ALL files in this directory!"
    /)__)
    -"--"-
```

**Personality**: Wise observer. Sees everything in a directory, even hidden things.

**Memory Hook**: "The Owl **L**i**S**ts everything it sees"

**Basic Syntax**: `ls [options] [path]`

**Common Forms**:
| Command | What the Owl sees |
|---------|------------------|
| `ls` | Basic listing |
| `ls -l` | Long format (details) |
| `ls -a` | All files (including hidden) |
| `ls -la` | Long + All (most common!) |
| `ls -lh` | Long + Human readable sizes |
| `ls -lt` | Long + sorted by Time |
| `ls -lS` | Long + sorted by Size |

**The Owl's Vision Modes**:
```
ls        →  file1.txt  file2.txt  folder/
ls -l     →  -rw-r--r-- 1 user group 1234 Jan 23 10:00 file1.txt
ls -la    →  (shows .hidden files too)
```

---

## 🦘 The Kangaroo - `cd`

```
      __
     / _)    "Let me JUMP to that directory!"
    / /
   / /
__/ /____
\________/
```

**Personality**: Bouncy and quick. Jumps from directory to directory.

**Memory Hook**: "**C**hange **D**irectory - Kangaroo JUMPS!"

**Basic Syntax**: `cd path`

**Common Forms**:
| Command | Where the Kangaroo jumps |
|---------|-------------------------|
| `cd folder` | Jump into folder |
| `cd ..` | Jump up one level |
| `cd ../..` | Jump up two levels |
| `cd ~` | Jump HOME |
| `cd -` | Jump BACK to previous |
| `cd /` | Jump to root |

**Kangaroo's Friend** - The Snail `pwd`:
```
🐌 pwd = "Print Working Directory" 
         "Where am I right now?"
```

---

## 🐑 The Sheep - `cp`

```
  __  _
 /  \/ )    "I'll make a copy of that!"
( ° ° )
 \___/
  | |
```

**Personality**: Creates identical clones. Careful and thorough.

**Memory Hook**: "The Sheep makes **C**o**P**ies - clones!"

**Basic Syntax**: `cp source destination`

**Common Forms**:
| Command | What the Sheep clones |
|---------|----------------------|
| `cp file.txt backup.txt` | Copy file |
| `cp -r folder/ backup/` | Copy folder recursively |
| `cp -i file.txt dest/` | Interactive (ask before overwrite) |
| `cp -v file.txt dest/` | Verbose (show what's copied) |

---

## 🐜 The Ant - `mv`

```
   \o/
    |      "I'll MOVE this to its new home!"
   / \
```

**Personality**: Strong and determined. Moves things from place to place.

**Memory Hook**: "The Ant **M**o**V**es things (also renames!)"

**Basic Syntax**: `mv source destination`

**Common Forms**:
| Command | What the Ant does |
|---------|------------------|
| `mv file.txt folder/` | Move file to folder |
| `mv old.txt new.txt` | Rename file |
| `mv -i file.txt dest/` | Interactive (ask before overwrite) |
| `mv -v *.txt folder/` | Verbose move all .txt files |

---

## 🦈 The Shark - `rm`

```
       |\ 
       | \      "DANGER! I DELETE permanently!"
       |  \
   ____|   \____
  /    \   /    \
 /      \_/      \
```

**Personality**: DANGEROUS! Once it bites, there's no coming back. No recycle bin!

**Memory Hook**: "The Shark **R**e**M**oves - PERMANENTLY! 🚨"

**Basic Syntax**: `rm file`

**Common Forms**:
| Command | Danger Level | What happens |
|---------|-------------|--------------|
| `rm file.txt` | ⚠️ Medium | Delete one file |
| `rm -i file.txt` | ✅ Safe | Ask before deleting |
| `rm -r folder/` | 🚨 HIGH | Delete folder and everything inside |
| `rm -rf folder/` | ☠️ EXTREME | Force delete, no questions |

**⚠️ NEVER run**: `rm -rf /` or `rm -rf ~` (destroys everything!)

**Safe Practice**: Always use `rm -i` until you're confident!

---

## 🐢 The Turtle - `tar`

```
     _____
    /     \      "I pack things safely in my shell!"
   | () () |
    \  __  /
     |    |____
     |_________|
```

**Personality**: Protective. Packs files safely into an archive (its shell).

**Memory Hook**: "**T**ape **AR**chive - Turtle packs things in its shell"

**Mnemonic for options**: 
- **c**reate = **C**ompact into shell
- **x**tract = e**X**it from shell  
- **v**erbose = **V**ocal turtle
- **z**ip = g**Z**ip compression
- **f**ile = **F**ilename comes next

**Common Forms**:
| Command | What the Turtle does |
|---------|---------------------|
| `tar -cvzf archive.tar.gz folder/` | **C**reate archive |
| `tar -xvzf archive.tar.gz` | E**x**tract archive |
| `tar -tvzf archive.tar.gz` | Lis**t** contents |

**Memory Phrase**: 
- Create: "**C**ompact **V**erbosely, g**Z**ip the **F**ile" = `-cvzf`
- Extract: "e**X**tract **V**erbosely, un-g**Z**ip the **F**ile" = `-xvzf`

---

## 🕷️ The Spider - `curl`

```
    /\  /\
   /  \/  \     "I reach out to the WEB!"
   \      /
    \    /
     \  /
      \/
```

**Personality**: Web-crawler. Reaches out and grabs things from URLs.

**Memory Hook**: "**C**lient **URL** - Spider crawls the web"

**Common Forms**:
| Command | What the Spider does |
|---------|---------------------|
| `curl URL` | Fetch content |
| `curl -o file URL` | Save to file |
| `curl -O URL` | Save with original filename |
| `curl -I URL` | Just get headers |
| `curl -L URL` | Follow redirects |

---

## 🦇 The Bat - `ssh`

```
    /\  /\
   /  \/  \     "I tunnel secretly to remote caves!"
  /        \
  \________/
```

**Personality**: Nocturnal and secure. Creates secret tunnels to remote systems.

**Memory Hook**: "**S**ecure **SH**ell - Bat's secret tunnel"

**Common Forms**:
| Command | What the Bat does |
|---------|------------------|
| `ssh user@host` | Connect to remote |
| `ssh -p 2222 user@host` | Use different port |
| `ssh -i key.pem user@host` | Use identity file |

---

## 🦁 The Lion - `chmod`

```
    /\_/\
   ( o.o )    "I am KING of permissions!"
    > ^ <
```

**Personality**: The king. Controls who can do what with files.

**Memory Hook**: "**CH**ange **MOD**e - Lion controls the kingdom"

**The Permission Trinity**: Read (r=4), Write (w=2), Execute (x=1)

**Common Forms**:
| Command | Permission meaning |
|---------|-------------------|
| `chmod 755 file` | rwx for owner, rx for others |
| `chmod 644 file` | rw for owner, r for others |
| `chmod +x script.sh` | Add execute permission |
| `chmod -w file` | Remove write permission |

**Memory for 755**: "7-5-5 = Owner is **King** (7=rwx), others can **Visit** (5=r-x)"

---

## 👑 The Crown - `sudo`

```
    ___
   /   \      "I grant ROYAL powers!"
  |_____|
    |||
```

**Personality**: Grants temporary super-user powers. Use wisely!

**Memory Hook**: "**S**uper **U**ser **DO** - wear the Crown"

**Usage**: `sudo command` - runs command as administrator

**⚠️ With great power comes great responsibility!**

---

## 🐍 The Snake - `|` (Pipe)

```
~~~~~~~~~~~>    "I CONNECT commands together!"
```

**Personality**: Connector. Takes output from one command and feeds it to another.

**Memory Hook**: "The Snake **PIPES** data from one command to the next"

**Pattern**: `command1 | command2 | command3`

**Examples**:
```bash
cat file.txt | grep "error"           # Cat shows, Hawk hunts
ls -la | head -5                      # Owl sees, show first 5
ps aux | grep "python" | head -3      # Triple snake connection!
```

**Visual**:
```
[Command 1] ~~~🐍~~~> [Command 2] ~~~🐍~~~> [Command 3]
   output              filter               format
```

---

## 🌊 The River - `>` and `>>`

```
~~~~~>  📄    "I FLOW output to a file!"
```

**Personality**: Carries output and deposits it into a file.

**Memory Hook**: 
- `>` = "River **CREATES** new lake (overwrites)"
- `>>` = "River **ADDS** to existing lake (appends)"

**Examples**:
```bash
echo "hello" > file.txt    # Creates/overwrites
echo "world" >> file.txt   # Appends to existing
ls -la > listing.txt       # Save directory listing
```

---

## Quick Reference Card

| Creature | Command | One-liner |
|----------|---------|-----------|
| 🦅 Hawk | `grep` | Hunts patterns in files |
| 🐕 Bloodhound | `find` | Sniffs through directories |
| 🐱 Cat | `cat` | Shows file contents |
| 🦉 Owl | `ls` | Lists directory contents |
| 🦘 Kangaroo | `cd` | Jumps between directories |
| 🐌 Snail | `pwd` | Shows current location |
| 🐑 Sheep | `cp` | Clones files |
| 🐜 Ant | `mv` | Moves/renames files |
| 🦈 Shark | `rm` | Deletes permanently! |
| 🐢 Turtle | `tar` | Packs/unpacks archives |
| 🕷️ Spider | `curl` | Fetches from web |
| 🦇 Bat | `ssh` | Tunnels to remote |
| 🦁 Lion | `chmod` | Controls permissions |
| 👑 Crown | `sudo` | Grants super powers |
| 🐍 Snake | `\|` | Pipes between commands |
| 🌊 River | `>` `>>` | Redirects to files |
| 🦊 Fox | `awk` | Clever text processing |
| 🐙 Octopus | `sed` | Stream editing |
