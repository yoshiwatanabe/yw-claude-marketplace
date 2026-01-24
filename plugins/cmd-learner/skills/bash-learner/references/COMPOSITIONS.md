# 🔗 Command Compositions

> Single commands are words. Compositions are sentences.
> This is where bash becomes truly powerful!

---

## 🐍 The Pipe `|` - Connecting Commands

The pipe takes OUTPUT from one command and feeds it as INPUT to the next.

```
┌───────────┐         ┌───────────┐         ┌───────────┐
│ Command 1 │ ──🐍──► │ Command 2 │ ──🐍──► │ Command 3 │
│  (data)   │  pipe   │ (filter)  │  pipe   │ (format)  │
└───────────┘         └───────────┘         └───────────┘
```

### Basic Pipe Patterns

```bash
# Pattern: GENERATE | FILTER
cat file.txt | grep "error"
#    │              │
#    │              └── Hawk hunts for "error"
#    └── Cat shows contents

# Pattern: GENERATE | FILTER | LIMIT
cat file.txt | grep "error" | head -5
#    │              │             │
#    │              │             └── Only first 5 matches
#    │              └── Filter for "error"
#    └── Show contents

# Pattern: LIST | FILTER | COUNT
ls -la | grep ".txt" | wc -l
#   │          │          │
#   │          │          └── Count lines (wc = word count)
#   │          └── Filter for .txt files
#   └── List all files
```

### The Pipeline Assembly Line

Think of it as a factory:

```
Raw Materials → Machine 1 → Machine 2 → Machine 3 → Final Product

┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  cat    │──►│  grep   │──►│  sort   │──►│  head   │
│ (read)  │   │(filter) │   │ (order) │   │ (limit) │
└─────────┘   └─────────┘   └─────────┘   └─────────┘
   📄 file      🦅 hunt       📊 sort       ✂️ cut
```

### Practical Pipe Examples

```bash
# Find the 10 largest files in a directory
ls -lhS | head -10
#    │        │
#    │        └── First 10 lines
#    └── List sorted by Size (human readable)

# Count how many Python files you have
find . -name "*.py" | wc -l
#           │            │
#           │            └── Count lines
#           └── Find all .py files

# Find processes using lots of memory
ps aux | sort -k4 -rn | head -10
#   │         │            │
#   │         │            └── Top 10
#   │         └── Sort by column 4 (memory), reverse numeric
#   └── All processes

# Search and show context
grep -r "TODO" . | head -20
#        │            │
#        │            └── Limit to 20 results
#        └── Find all TODOs

# List unique file extensions in a project
find . -type f | sed 's/.*\.//' | sort | uniq -c | sort -rn
#      │              │            │        │          │
#      │              │            │        │          └── Sort by count
#      │              │            │        └── Count unique
#      │              │            └── Sort alphabetically
#      │              └── Extract extension (after last .)
#      └── Find all files
```

---

## 🌊 Redirects - Flowing to Files

### Output Redirects

```
┌─────────────────────────────────────────────────────────────┐
│                      OUTPUT REDIRECTS                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   >   Write (creates new / overwrites)                      │
│       command > file.txt                                    │
│       🌊 ═══════════════════► 📄 (fresh file)               │
│                                                             │
│   >>  Append (adds to end)                                  │
│       command >> file.txt                                   │
│       🌊 ═══════════════════► 📄 (adds to existing)         │
│                                            ↓                │
│                                     [old content]           │
│                                     [new content]           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Examples

```bash
# Create/overwrite a file
echo "Hello World" > greeting.txt
# greeting.txt now contains: Hello World

# Append to file
echo "How are you?" >> greeting.txt  
# greeting.txt now contains:
# Hello World
# How are you?

# Save command output
ls -la > directory_listing.txt
date > timestamp.txt

# Create a log
echo "=== Log started ===" > log.txt
echo "Step 1 complete" >> log.txt
echo "Step 2 complete" >> log.txt

# Combine: pipe AND redirect
grep "error" app.log | sort | uniq > unique_errors.txt
```

### Input Redirect `<`

```bash
# Read input from file (less common, but useful)
sort < unsorted.txt > sorted.txt
#      │                   │
#      │                   └── Write sorted output
#      └── Read from this file

# Some commands prefer this
mysql database < backup.sql
```

### Special Redirects

```bash
# Redirect stderr (error messages) to file
command 2> errors.txt

# Redirect both stdout and stderr
command > output.txt 2>&1
command &> output.txt        # Shorthand (bash)

# Discard output (send to black hole)
command > /dev/null          # Discard stdout
command 2> /dev/null         # Discard stderr
command &> /dev/null         # Discard both
```

### Visual: The Flow Diagram

```
                    STDOUT (normal output)
                    ┌──────────────────────┐
    ┌─────────┐     │  > file   (write)    │──► 📄
    │ Command │─────│  >> file  (append)   │──► 📄
    │         │     │  | cmd    (pipe)     │──► 🐍
    └─────────┘     └──────────────────────┘
         │          STDERR (errors)
         │          ┌──────────────────────┐
         └──────────│  2> file  (errors)   │──► 📄
                    │  2>&1     (combine)  │
                    └──────────────────────┘
```

---

## ⚡ Logic Operators

### `&&` - AND (do next if success)

```
command1 && command2
    │          │
    │          └── Only runs if command1 SUCCEEDS
    └── Run this first
```

```bash
# Create directory AND enter it (if creation worked)
mkdir new_project && cd new_project

# Update AND upgrade (if update worked)
sudo apt update && sudo apt upgrade

# Compile AND run (if compile worked)
gcc program.c -o program && ./program

# Multiple steps with dependencies
mkdir build && cd build && cmake .. && make
```

**Memory**: ⚡ "Lightning chain - only continues if the path is clear"

### `||` - OR (do next if failure)

```
command1 || command2
    │          │
    │          └── Only runs if command1 FAILS
    └── Try this first
```

```bash
# Try to find file, or print message
find . -name "config.yaml" || echo "Config not found!"

# Try to cd, or stay and warn
cd /some/path || echo "Path doesn't exist, staying here"

# Fallback pattern
which python3 || which python || echo "No Python found!"
```

**Memory**: 🌈 "Rainbow after storm - only appears if first option fails"

### `;` - Sequence (always do both)

```
command1 ; command2
    │          │
    │          └── ALWAYS runs (regardless of command1 result)
    └── Run this first
```

```bash
# Do both, no matter what
echo "Starting..." ; long_command ; echo "Done!"

# Even if first fails, second runs
rm nonexistent.txt ; echo "Continuing anyway..."
```

**Memory**: 📝 "Semicolon = Sequential steps, no conditions"

### Combining Logic

```bash
# Complex logic
mkdir build && cd build || echo "Failed to setup build"
#     │           │            │
#     │           │            └── If mkdir OR cd fails
#     │           └── If mkdir succeeds
#     └── Try to create

# Practical example: Setup or bail
git clone repo && cd repo && npm install || exit 1
```

### Visual: Logic Flow

```
        ┌─────────────────────────────────────────┐
        │              && (AND)                   │
        │  ┌───────┐    ✅    ┌───────┐          │
        │  │ cmd1  │───────►│ cmd2  │           │
        │  └───────┘         └───────┘          │
        │      │                                 │
        │      ❌ (stops, doesn't run cmd2)      │
        └─────────────────────────────────────────┘
        
        ┌─────────────────────────────────────────┐
        │              || (OR)                    │
        │  ┌───────┐    ❌    ┌───────┐          │
        │  │ cmd1  │───────►│ cmd2  │           │
        │  └───────┘         └───────┘          │
        │      │                                 │
        │      ✅ (stops, doesn't run cmd2)      │
        └─────────────────────────────────────────┘
        
        ┌─────────────────────────────────────────┐
        │              ; (SEQUENCE)               │
        │  ┌───────┐  always  ┌───────┐          │
        │  │ cmd1  │────────►│ cmd2  │           │
        │  └───────┘          └───────┘          │
        │  (runs cmd2 no matter what)            │
        └─────────────────────────────────────────┘
```

---

## 🎭 Command Substitution `$()`

Insert the OUTPUT of a command INTO another command.

```bash
# Basic: Get today's date in a filename
touch "backup_$(date +%Y%m%d).txt"
# Creates: backup_20240123.txt

# Store in variable
current_dir=$(pwd)
echo "You are in: $current_dir"

# Use in conditions
file_count=$(ls | wc -l)
echo "This folder has $file_count files"

# Nested commands
echo "Disk usage: $(df -h | grep '/dev/sda1' | awk '{print $5}')"
```

### Old Style: Backticks `` `command` ``

```bash
# Old style (still works, but harder to nest)
current_date=`date`

# Modern style (preferred, easier to nest)
current_date=$(date)
```

---

## 🔄 Common Composition Recipes

### Recipe 1: Find and Do Something

```bash
# Find and delete all .tmp files
find . -name "*.tmp" -delete

# Find and count
find . -name "*.py" | wc -l

# Find and display with context
find . -name "*.log" | xargs head -5
```

### Recipe 2: Search and Process

```bash
# Search and only show filenames
grep -l "TODO" *.py

# Search and count occurrences per file
grep -c "error" *.log

# Search in specific file types
find . -name "*.py" | xargs grep "import"
```

### Recipe 3: List and Filter

```bash
# List only directories
ls -la | grep "^d"

# List only files larger than 1MB
ls -lh | awk '$5 ~ /M|G/'

# List recently modified
ls -lt | head -10
```

### Recipe 4: Process and Save

```bash
# Sort and save unique lines
sort file.txt | uniq > sorted_unique.txt

# Extract and save column
awk '{print $1}' data.txt > first_column.txt

# Transform and save
cat file.txt | tr 'a-z' 'A-Z' > uppercase.txt
```

### Recipe 5: Monitor and Alert

```bash
# Watch a log file
tail -f app.log | grep --line-buffered "error"

# Check if process is running
ps aux | grep "myapp" | grep -v grep && echo "Running" || echo "Not running"
```

---

## 📊 Composition Complexity Levels

### Level 1: Single Pipe
```bash
cat file | grep pattern
ls -la | head
```

### Level 2: Multiple Pipes
```bash
cat file | grep pattern | sort | uniq
ps aux | grep python | awk '{print $2}'
```

### Level 3: Pipes + Redirects
```bash
cat file | grep error | sort > errors.txt
find . -name "*.log" | xargs grep "warning" >> warnings.txt
```

### Level 4: Logic + Pipes + Redirects
```bash
mkdir output && cat input.txt | sort | uniq > output/sorted.txt
test -f config.yaml && cat config.yaml | grep "port" || echo "No config"
```

### Level 5: Full Orchestration
```bash
# Backup script one-liner
tar -czf "backup_$(date +%Y%m%d).tar.gz" data/ && \
  echo "Backup created" >> backup.log || \
  echo "Backup FAILED" >> backup.log
```

---

## 🧠 Mental Models

### The Assembly Line
```
Raw Input → Filter → Transform → Filter → Output
   📄    →   🦅   →    🔧    →   ✂️   →   📄
```

### The River System
```
                    ┌─── > file (dam/lake)
Source ─── | ── | ──┤
                    └─── | next (continues flowing)
```

### The Decision Tree
```
           command1
              │
        ┌─────┼─────┐
        ▼     │     ▼
   (success)  │  (failure)
       ▼      │      ▼
     && cmd   │   || cmd
              │
              ▼
            ; cmd
         (always)
```

---

## 🎯 Practice Challenges

1. **Easy**: List all .txt files and count them
   <details>
   <summary>Solution</summary>
   
   ```bash
   ls *.txt | wc -l
   # or
   find . -name "*.txt" | wc -l
   ```
   </details>

2. **Medium**: Find all Python files containing "import" and save to a file
   <details>
   <summary>Solution</summary>
   
   ```bash
   grep -l "import" *.py > files_with_imports.txt
   # or recursive:
   find . -name "*.py" | xargs grep -l "import" > files_with_imports.txt
   ```
   </details>

3. **Hard**: Create a dated backup folder, copy all .log files there, then confirm
   <details>
   <summary>Solution</summary>
   
   ```bash
   mkdir "backup_$(date +%Y%m%d)" && \
   cp *.log "backup_$(date +%Y%m%d)/" && \
   echo "Backed up $(ls backup_$(date +%Y%m%d) | wc -l) files"
   ```
   </details>

4. **Expert**: Find the 5 most recently modified Python files and show their first 3 lines
   <details>
   <summary>Solution</summary>
   
   ```bash
   find . -name "*.py" -type f -printf '%T@ %p\n' | \
   sort -rn | head -5 | cut -d' ' -f2 | \
   xargs -I {} sh -c 'echo "=== {} ===" && head -3 {}'
   ```
   </details>
