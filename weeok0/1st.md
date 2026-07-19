# Complete Bash Scripting Guide

A full theory reference for Bash, ordered the way you should actually learn it — starting from what a shell even is, building up through control flow and data structures, and finishing with the advanced features professional scripts rely on.

---

## Table of Contents

1. [Introduction to Bash](#1-introduction-to-bash)
2. [Variables](#2-variables)
3. [Comments](#3-comments)
4. [Printing Output and Quoting](#4-printing-output-and-quoting)
5. [Arithmetic Operations](#5-arithmetic-operations)
6. [Parameter Expansion](#6-parameter-expansion)
7. [Brace Expansion](#7-brace-expansion)
8. [Command Line Arguments](#8-command-line-arguments)
9. [Reading User Input](#9-reading-user-input)
10. [Conditional Statements](#10-conditional-statements)
11. [Case Statements](#11-case-statements)
12. [Loops](#12-loops)
13. [Functions](#13-functions)
14. [Arrays](#14-arrays)
15. [File Handling and File Tests](#15-file-handling-and-file-tests)
16. [Redirection and Pipes](#16-redirection-and-pipes)
17. [Command Substitution](#17-command-substitution)
18. [Text Processing Tools](#18-text-processing-tools)
19. [Regular Expressions](#19-regular-expressions)
20. [Environment Variables](#20-environment-variables)
21. [Exit Status / Exit Codes](#21-exit-status--exit-codes)
22. [Error Handling](#22-error-handling)
23. [Process Management](#23-process-management)
24. [Cron Jobs](#24-cron-jobs)
25. [Debugging Scripts](#25-debugging-scripts)
26. [Useful Linux Commands Reference](#26-useful-linux-commands-reference)
27. [Real-World Script Examples](#27-real-world-script-examples)
28. [Advanced Topics](#28-advanced-topics)
29. [Recommended Learning Order](#29-recommended-learning-order)

---

## 1. Introduction to Bash

### What a Shell Actually Is

A shell is a program that sits between you and the Linux kernel. When you type a command, the shell parses it, figures out what you mean (expanding variables, wildcards, etc.), launches the right program, and shows you the result. **Bash** ("Bourne Again Shell") is one specific shell — the default on most Linux distributions and the most widely used for scripting.

A **script** is just a text file full of the same commands you'd type interactively, saved so you can run them repeatedly without retyping them.

```bash
pwd
```

```
/home/pranshu
```

`pwd` ("print working directory") shows where you currently are in the filesystem — useful because almost everything else (relative file paths, scripts) depends on it.

### Creating and Running a Script

```bash
nano hello.sh
```

```bash
#!/bin/bash

echo "Hello World"
```

```bash
chmod +x hello.sh
./hello.sh
```

```
Hello World
```

There are three ways to execute a script, and they behave slightly differently:

| Method | Behavior |
|---|---|
| `./script.sh` | Requires execute permission (`chmod +x`); uses the shebang line to pick the interpreter |
| `bash script.sh` | Doesn't require execute permission; explicitly forces Bash regardless of the shebang |
| `source script.sh` or `. script.sh` | Runs the script in the *current* shell session instead of a new subshell — variables it sets remain available afterward |

### The Shebang Line

```bash
#!/bin/bash
```

This is called a **shebang** (`#!`). It must be the very first line of the file. It tells the operating system exactly which interpreter to hand the rest of the file to. `#!/bin/bash` means "run this with Bash specifically." If you omit it and run the script with `./script.sh`, the system may default to a more limited shell (like `dash` on some Debian-based systems), and Bash-only features will silently fail or behave differently.

---

## 2. Variables

A variable is a named container for a piece of data. Bash is **untyped** — there's no `int`, `string`, or `float` declaration. Everything is stored as text internally; it's only treated as a number when used inside an arithmetic context like `$(( ))`.

### Creating a Variable

```bash
name="Pranshu"
age=22
price=99.99
```

The assignment rule that trips up almost every beginner: **no spaces around the `=`**.

```bash
name = "Pranshu"   # ❌ Bash interprets this as: run a command called "name" with arguments "=" and "Pranshu"
name="Pranshu"      # ✅ Correct
```

### Accessing a Variable

You retrieve a variable's value by prefixing it with `$`:

```bash
name="Pranshu"
echo $name
echo ${name}
```

```
Pranshu
Pranshu
```

Both forms behave identically here. The braces (`${ }`) become **mandatory** once another character would otherwise merge into the variable name:

```bash
echo "${name}123"   # Pranshu123 — correct, braces clearly mark where the name ends
echo "$name123"      # Bash looks for a variable literally called "name123", which doesn't exist
```

### Variable Naming Rules

- Must start with a letter or underscore, not a digit.
- Can contain letters, digits, and underscores only.
- Are case-sensitive (`Name` and `name` are different variables).
- By convention, environment variables are UPPERCASE (`PATH`, `HOME`) and script-local variables are lowercase, though Bash doesn't enforce this.

### Read-Only Variables

```bash
readonly PI=3.14159
PI=3   # error: PI: readonly variable
```

Use `readonly` for constants you never want accidentally overwritten later in a script.

### Removing a Variable

```bash
unset name
echo ${name:-"name is now unset"}
```

---

## 3. Comments

```bash
# This is a comment
name="Pranshu"   # inline comments are also valid
echo $name
```

Bash has no true block-comment syntax, but two common workarounds exist:

```bash
: '
Everything in here is ignored.
The colon is a no-op command; the quoted string
becomes an argument to it that is simply discarded.
'
```

```bash
<<'COMMENT_BLOCK'
This text is also ignored — it's treated
as a here-document with no command reading it.
COMMENT_BLOCK
```

For everyday scripting, stick to `#` per line — it's clearer and avoids edge cases with the workarounds above.

---

## 4. Printing Output and Quoting

### `echo`

```bash
echo "Hello"
```

```
Hello
```

Useful `echo` flags:

```bash
echo -e "Line1\nLine2"   # -e enables interpretation of escape sequences like \n, \t
echo -n "No newline"     # -n suppresses the trailing newline
```

### `printf`

`printf` gives you more predictable, C-style formatting and is preferred over `echo` in scripts where exact formatting matters:

```bash
printf "Name: %s, Age: %d\n" "Pranshu" 22
```

```
Name: Pranshu, Age: 22
```

### Quoting Rules

This is one of the most important concepts in Bash and a frequent source of bugs.

| Quote type | Behavior |
|---|---|
| `"double quotes"` | Variables and command substitutions ARE expanded inside |
| `'single quotes'` | Nothing is expanded — completely literal text |
| `` `backtick`/`\` `` | Backslash escapes a single special character |

```bash
name="Pranshu"

echo "Hello $name"   # Hello Pranshu   (expansion happens)
echo 'Hello $name'   # Hello $name     (no expansion — literal)
echo "Price: \$50"   # Price: $50      (escaped $ so it's printed literally, even in double quotes)
```

As a habit, **always quote your variables** (`"$name"` rather than `$name`) when using them in conditions or commands — it prevents word-splitting bugs when a variable contains spaces or is empty.

---

## 5. Arithmetic Operations

### `$(( ))` — The Standard Way

```bash
a=10
b=5

echo $((a+b))   # 15
echo $((a-b))   # 5
echo $((a*b))   # 50
echo $((a/b))   # 2  — integer division, the remainder is discarded
echo $((a%b))   # 0  — modulo (remainder)
```

### Increment / Decrement and Compound Assignment

```bash
count=1
((count++))      # count is now 2
((count--))      # count is now 1 again
((count+=5))     # count is now 6
```

### `let` and `expr` (Older Alternatives)

```bash
let result=10+5
echo $result   # 15

result=$(expr 10 + 5)   # note the required spaces with expr
echo $result             # 15
```

`$(( ))` is the modern, preferred syntax; `let` and `expr` mostly appear in older scripts.

### Important Limitation: No Floating Point

Bash arithmetic only works with **integers**. For decimal math you need an external tool:

```bash
echo $((10/3))           # 3 — truncated, not 3.33
echo "10/3" | bc -l       # 3.33333333333333333333  — bc handles decimals
awk "BEGIN {print 10/3}"  # 3.33333  — awk is another common option
```

### Full Calculator Example

```bash
#!/bin/bash

a=10
b=20

sum=$((a+b))
sub=$((a-b))
mul=$((a*b))

echo "Sum = $sum"
echo "Sub = $sub"
echo "Mul = $mul"
```

```
Sum = 30
Sub = -10
Mul = 200
```

---

## 6. Parameter Expansion

Parameter expansion is the umbrella term for all the `${...}` forms that let you read, default, validate, transform, or inspect a variable's value, without needing a separate command like `sed` for simple cases.

### 6.1 Default Value — `${var:-default}`

Returns `default` if `var` is unset or empty, but does **not** modify `var` itself.

```bash
unset name
echo ${name:-Guest}   # Guest
name="Pranshu"
echo ${name:-Guest}   # Pranshu
```

### 6.2 Assign Default — `${var:=default}`

Same logic, but it also **permanently assigns** `default` into `var`.

```bash
unset name
echo ${name:=Guest}   # Guest
echo $name             # Guest — now actually stored
```

### 6.3 Error if Missing — `${var:?message}`

Immediately stops script execution and prints `message` to standard error if `var` is unset or empty. This is the standard way to enforce "this variable is required."

```bash
unset DB_PASSWORD
echo ${DB_PASSWORD:?Password required}
# bash: DB_PASSWORD: Password required
```

### 6.4 Alternate Value — `${var:+alt}`

The inverse logic of `:-`. Produces `alt` only if `var` IS set and non-empty; otherwise produces nothing.

```bash
name="Pranshu"
echo ${name:+User exists}   # User exists

name=""
echo ${name:+User exists}   # (nothing)
```

### 6.5 Substring Extraction — `${var:start:length}`

```bash
name="PranshuGupta"
echo ${name:0:7}   # Pranshu  — 7 characters starting at index 0
echo ${name:7}     # Gupta    — from index 7 to the end (length omitted)
echo ${name: -5}   # Gupta    — negative offset counts from the end (note the required space before the minus)
```

### 6.6 String Length — `${#var}`

```bash
name="Pranshu"
echo ${#name}   # 7
```

This also works on arrays: `${#array[@]}` gives the number of elements.

### 6.7 Remove Prefix — `#` (shortest) and `##` (longest)

```bash
file="/home/user/docs/report.pdf"

echo ${file#*/}    # home/user/docs/report.pdf  — removes the shortest match from the front
echo ${file##*/}   # report.pdf                  — removes the longest match from the front
```

`${file##*/}` is the idiomatic way to extract a filename from a full path.

### 6.8 Remove Suffix — `%` (shortest) and `%%` (longest)

```bash
file="report.final.pdf"

echo ${file%.*}    # report.final  — removes the shortest match from the end (last extension only)
echo ${file%%.*}   # report        — removes the longest match from the end (everything after the first dot)
```

### 6.9 Search and Replace — `${var/old/new}` and `${var//old/new}`

```bash
msg="I like Java"
echo ${msg/Java/Python}   # I like Python   — replaces the FIRST match only

msg="cat cat cat"
echo ${msg//cat/dog}      # dog dog dog     — double slash replaces ALL matches
```

You can also anchor the replacement:

```bash
msg="catfish cat scatter"
echo ${msg/#cat/dog}   # only replaces "cat" if it's at the very START of the string
echo ${msg/%cat/dog}   # only replaces "cat" if it's at the very END of the string
```

### 6.10 Case Conversion

```bash
name="pranshu"
echo ${name^}    # Pranshu  — capitalize first letter only
echo ${name^^}   # PRANSHU  — uppercase everything

name="PRANSHU"
echo ${name,,}   # pranshu  — lowercase everything
echo ${name,}    # pRANSHU  — lowercase first letter only
```

### 6.11 Indirect Expansion — `${!var}`

```bash
var="name"
name="Pranshu"
echo ${!var}   # Pranshu
```

Read this as: "take the *value* of `var` (which is the string `name`), treat that value as a variable name, and give me the value of THAT variable." This is the basis of simple dynamic-variable lookups in Bash.

### 6.12 The 8 Core Forms to Memorize

| Syntax | Meaning |
|---|---|
| `${var}` | Value of variable |
| `${var:-x}` | Use x if empty (doesn't change var) |
| `${var:=x}` | Assign x if empty |
| `${var:?msg}` | Error and exit if empty |
| `${var:+x}` | Use x only if variable is set/non-empty |
| `${#var}` | Length |
| `${var:start:length}` | Substring |
| `${var/old/new}` | Replace text |

These eight cover roughly 90% of real-world parameter expansion usage; the prefix/suffix-removal and case-conversion forms cover most of the rest.

### 6.13 Real-Life Example

```bash
#!/bin/bash

echo "Welcome ${USER_NAME:-Guest}"
```

If `USER_NAME="Pranshu"` is exported before running: `Welcome Pranshu`. If it's never set: `Welcome Guest`.

---

## 7. Brace Expansion

Brace expansion generates a sequence of strings *before* the command even runs — it's a text-generation mechanism, not a loop.

```bash
echo {1..5}
# 1 2 3 4 5
```

### With a Step Value

```bash
echo {0..20..5}
# 0 5 10 15 20
```

### Character Ranges

```bash
echo {a..e}
# a b c d e
```

### Combined With Text

```bash
echo file{1..3}.txt
# file1.txt file2.txt file3.txt
```

### Comma Lists (No Range Needed)

```bash
echo {apple,banana,mango}.txt
# apple.txt banana.txt mango.txt
```

Brace expansion is most often used to generate `for` loop ranges (`for i in {1..10}`) or to create/copy multiple similarly-named files in one line (`touch file{1..5}.txt`).

---

## 8. Command Line Arguments

Arguments let a script receive input at the moment it's invoked, rather than hardcoding values inside it.

```bash
#!/bin/bash

echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
```

```bash
./script.sh hello world
```

```
First argument: hello
Second argument: world
Total arguments: 2
```

### Special Variables

| Variable | Meaning |
|---|---|
| `$0` | The script's own name |
| `$1`, `$2`, … | Positional arguments |
| `$#` | Number of arguments passed |
| `$@` | All arguments, each preserved as a separate word |
| `$*` | All arguments joined into a single string |
| `$?` | Exit status of the last executed command |
| `$$` | Process ID (PID) of the current script |

### `$@` vs `$*` — Why It Matters

```bash
set -- "first arg" "second arg"

for a in "$@"; do echo "[$a]"; done
# [first arg]
# [second arg]

for a in "$*"; do echo "[$a]"; done
# [first arg second arg]
```

When quoted, `"$@"` keeps each argument intact even if it contains spaces; `"$*"` flattens everything into one string. Almost always prefer `"$@"` when looping over arguments.

### `shift`

`shift` discards `$1` and moves every other argument down by one position — useful for processing arguments one at a time in a loop.

```bash
while [ "$#" -gt 0 ]; do
    echo "Processing: $1"
    shift
done
```

---

## 9. Reading User Input

```bash
read -p "Enter your name: " name
echo "Hello $name"
```

`-p` displays a prompt before waiting for input.

### Useful `read` Flags

```bash
read -s -p "Enter password: " pass   # -s (silent) hides typed characters — for passwords
echo
read -t 5 -p "Quick, answer in 5s: " answer   # -t adds a timeout in seconds
read -a words -p "Enter several words: "       # -a reads input into an array
read first last -p "First and last name: "     # multiple variable names splits input on whitespace
```

`read` splits incoming text using the `IFS` (Internal Field Separator) variable, which defaults to space/tab/newline — this is why multiple variable names work as shown above.

---

## 10. Conditional Statements

### 10.1 `[ ]` vs `[[ ]]`

```bash
if [ "$age" -ge 18 ]; then echo "Adult"; fi     # POSIX-compatible test command
if [[ "$age" -ge 18 ]]; then echo "Adult"; fi   # Bash-only, more powerful test
```

`[[ ]]` is generally preferred in Bash scripts because it supports `&&`/`||` directly inside the brackets, doesn't word-split unquoted variables, and supports pattern matching (`==` with wildcards) and regex (`=~`).

### 10.2 Basic `if`

```bash
age=20

if [ "$age" -ge 18 ]; then
    echo "Adult"
fi
```

### 10.3 `if / else`

```bash
if [ "$age" -ge 18 ]; then
    echo "Adult"
else
    echo "Minor"
fi
```

### 10.4 `if / elif / else`

```bash
marks=75

if [ $marks -ge 90 ]; then
    echo "A"
elif [ $marks -ge 75 ]; then
    echo "B"
else
    echo "C"
fi
```

### 10.5 Numeric Comparison Operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

```bash
[ 10 -gt 5 ]
```

Note: `-eq`, `-gt`, etc. are for numbers. For numeric comparisons you can alternatively use the more familiar `(( ))` arithmetic syntax: `if (( age >= 18 )); then ...`.

### 10.6 String Comparison Operators

```bash
[ "$a" = "$b" ]    # equal
[ "$a" != "$b" ]   # not equal
[[ "$a" > "$b" ]]  # alphabetical comparison (Bash only, inside [[ ]])
```

### 10.7 String Length / Existence Tests

```bash
-z "$var"   # true if the string IS empty
-n "$var"   # true if the string is NOT empty
```

### 10.8 Logical Operators

```bash
# Inside [ ]:
[ "$a" -gt 5 -a "$b" -lt 10 ]   # -a = AND  (older style)
[ "$a" -gt 5 -o "$b" -lt 10 ]   # -o = OR

# Preferred modern style, combining separate tests:
[ "$a" -gt 5 ] && [ "$b" -lt 10 ]
[ "$a" -gt 5 ] || [ "$b" -lt 10 ]

# Inside [[ ]], && and || work directly:
[[ "$a" -gt 5 && "$b" -lt 10 ]]
```

---

## 11. Case Statements

`case` is a cleaner alternative to long `if/elif` chains when you're comparing one variable against several fixed patterns.

```bash
read choice

case $choice in
    1)
        echo "Add"
        ;;
    2)
        echo "Delete"
        ;;
    *)
        echo "Invalid"
        ;;
esac
```

### Multiple Patterns Per Branch

```bash
case $fruit in
    apple|mango)
        echo "Common fruit"
        ;;
    kiwi|dragonfruit)
        echo "Exotic fruit"
        ;;
    *)
        echo "Unknown"
        ;;
esac
```

### Wildcard Patterns

```bash
case $filename in
    *.txt)
        echo "Text file"
        ;;
    *.jpg|*.png)
        echo "Image file"
        ;;
    *)
        echo "Unknown type"
        ;;
esac
```

`;;` ends a branch normally. `;&` (falls through to the next block without testing it) and `;;&` (continues testing subsequent patterns) are Bash-specific variants used less often.

---

## 12. Loops

### 12.1 `for` Loop — List Form

```bash
for i in 1 2 3 4 5
do
    echo $i
done
```

### 12.2 `for` Loop — Range Form (Brace Expansion)

```bash
for i in {1..10}
do
    echo $i
done
```

### 12.3 `for` Loop — C-Style

```bash
for ((i=0; i<5; i++))
do
    echo $i
done
```

### 12.4 `while` Loop

```bash
count=1

while [ $count -le 5 ]
do
    echo $count
    ((count++))
done
```

### 12.5 `until` Loop

`until` is the mirror image of `while` — it runs as long as the condition is **false**.

```bash
count=1

until [ $count -gt 5 ]
do
    echo $count
    ((count++))
done
```

### 12.6 Infinite Loop

```bash
while true
do
    echo "Running... press Ctrl+C to stop"
    sleep 1
done
```

### 12.7 Looping Over Command Output

```bash
for file in $(ls *.txt)
do
    echo "Found: $file"
done
```

(In practice, a `while read` loop is safer than `for $(...)` for filenames that might contain spaces — see section 15.)

### 12.8 `break` and `continue`

```bash
for i in {1..10}
do
    if [ $i -eq 5 ]; then
        break
    fi
    echo $i
done
```

```bash
for i in {1..5}
do
    if [ $i -eq 3 ]; then
        continue
    fi
    echo $i
done
```

```
1
2
4
5
```

### 12.9 `select` — Quick Menus

```bash
select option in "Start" "Stop" "Exit"
do
    case $option in
        "Start") echo "Starting..." ;;
        "Stop") echo "Stopping..." ;;
        "Exit") break ;;
    esac
done
```

`select` automatically numbers the options and re-prompts until the loop is broken — handy for quick interactive menus.

---

## 13. Functions

Functions group commands into a single reusable, named block.

```bash
greet() {
    echo "Hello $1"
}

greet "Pranshu"
```

```
Hello Pranshu
```

Arguments inside a function work exactly like script-level arguments (`$1`, `$2`, `$#`, `$@`) — but they refer to what was passed to the *function*, not the script.

### Returning Values

Bash functions don't return arbitrary data the way functions do in other languages. There are two mechanisms, used for different purposes:

```bash
# 1. "Return" a numeric exit status (0–255), checked via $?
is_even() {
    if (( $1 % 2 == 0 )); then
        return 0   # success / true
    else
        return 1   # failure / false
    fi
}

is_even 4
echo $?   # 0

# 2. "Return" actual data by echoing it, captured via command substitution
add() {
    echo $(($1+$2))
}

result=$(add 10 20)
echo $result   # 30
```

### Local Variables

By default, variables set inside a function are **global** — they leak out and can clash with variables elsewhere in the script. Use `local` to scope a variable to just that function:

```bash
counter() {
    local count=0
    ((count++))
    echo $count
}
```

### Recursion

Functions can call themselves, just like in any language with function support:

```bash
factorial() {
    if (( $1 <= 1 )); then
        echo 1
    else
        local prev=$(factorial $(( $1 - 1 )))
        echo $(( $1 * prev ))
    fi
}

factorial 5   # 120
```

---

## 14. Arrays

### Indexed Arrays

```bash
fruits=("apple" "banana" "mango")
```

```bash
echo ${fruits[0]}   # apple
echo ${fruits[1]}   # banana
echo ${fruits[-1]}  # mango  — negative index for the last element
```

### Looping Through an Array

```bash
for fruit in "${fruits[@]}"
do
    echo $fruit
done
```

### Array Length

```bash
echo ${#fruits[@]}   # 3 — number of elements
echo ${#fruits[0]}    # 5 — length of the string "apple" specifically
```

### Adding and Removing Elements

```bash
fruits+=("kiwi")        # append a new element
unset fruits[1]          # remove the element at index 1 (leaves a "hole" in the indices)
fruits=("${fruits[@]}")  # re-index the array to close any gaps
```

### Slicing

```bash
echo ${fruits[@]:1:2}   # prints 2 elements, starting from index 1
```

### Associative Arrays (Preview)

Indexed arrays use numbers; associative arrays use arbitrary string keys. They're covered in full in [Section 28](#281-associative-arrays) since `declare -A` is a slightly more advanced feature.

---

## 15. File Handling and File Tests

### Checking If a File Exists

```bash
if [ -f "data.txt" ]; then
    echo "File exists"
fi
```

### Checking If a Directory Exists

```bash
if [ -d mydir ]; then
    echo "Directory exists"
fi
```

### Full Table of File Test Operators

| Flag | Meaning |
|---|---|
| `-e` | Path exists (file OR directory) |
| `-f` | Is a regular file |
| `-d` | Is a directory |
| `-s` | File exists and is NOT empty |
| `-r` | Readable |
| `-w` | Writable |
| `-x` | Executable |
| `-L` | Is a symbolic link |
| `f1 -nt f2` | f1 is newer than f2 |
| `f1 -ot f2` | f1 is older than f2 |

### Reading a File Line by Line

```bash
while read line
do
    echo $line
done < file.txt
```

This pattern (`while read ... done < file`) is the safe way to process a file line-by-line, including lines containing spaces — unlike looping over `$(cat file.txt)`, which would split on whitespace.

### Writing to a File With a Here-Document

```bash
cat > config.txt << EOF
host=localhost
port=8080
EOF
```

This writes both lines directly into `config.txt`, with variables (if any were used) expanded. See [Section 28.5](#285-here-documents) for the full theory on here-documents, including the quoted variant that disables expansion.

---

## 16. Redirection and Pipes

### Standard File Descriptors

Every running process has three open by default:

| FD number | Name | Default destination |
|---|---|---|
| `0` | stdin | keyboard |
| `1` | stdout | terminal |
| `2` | stderr | terminal |

### Output Redirection

```bash
echo "Hello" > file.txt    # overwrite the file
echo "World" >> file.txt   # append to the file
```

### Redirecting Errors Separately

```bash
ls /nonexistent 2> errors.log     # send only stderr to a file
ls /nonexistent 1> output.log     # send only stdout to a file
ls /nonexistent &> all.log        # send BOTH stdout and stderr to the same file
ls /nonexistent 2>/dev/null        # discard error messages entirely
```

### Input Redirection

```bash
sort < file.txt
```

### Pipes

A pipe (`|`) feeds the **stdout** of one command directly into the **stdin** of the next, without an intermediate file.

```bash
ls | grep ".txt"
cat file.txt | grep error
```

### `tee` — Output to a File AND the Screen

```bash
echo "Logging this" | tee log.txt
```

`tee` is handy when you want to both watch output live and save it for later.

---

## 17. Command Substitution

Command substitution captures the **output** of a command and stores it as a string, using `$( )`.

```bash
today=$(date)
echo $today
```

### Backticks (Legacy Syntax)

```bash
today=`date`
```

This older backtick syntax does the same thing but doesn't nest cleanly and is harder to read; `$( )` is preferred in all modern scripts.

### Nesting

```bash
echo "Filename: $(basename $(pwd)).txt"
```

`$( )` nests without any special escaping, which is one of its main advantages over backticks.

---

## 18. Text Processing Tools

### `grep` — Search Text

```bash
grep "error" app.log
grep -i error app.log     # -i: case-insensitive
grep -c "ERROR" app.log    # -c: count matching lines instead of printing them
grep -v "error" app.log    # -v: invert match — show lines that DON'T match
grep -n "error" app.log    # -n: show line numbers alongside matches
grep -r "error" /var/log   # -r: search recursively through a directory
grep -E "[0-9]+" file.txt  # -E: enable extended regular expressions
```

### `sed` — Stream Editor (Find and Replace)

```bash
echo "hello world" | sed 's/world/bash/'
```

```
hello bash
```

```bash
sed 's/Java/Python/g' file.txt        # g: replace ALL occurrences per line, not just the first
sed -i 's/Java/Python/g' file.txt     # -i: edit the file IN PLACE instead of printing to screen
sed -n '2,4p' file.txt                # print only lines 2 through 4
sed '3d' file.txt                      # delete line 3
```

### `awk` — Column / Field Processing

`awk` treats each line as a record split into fields (by whitespace by default).

```bash
echo "Pranshu 22" | awk '{print $1}'
```

```
Pranshu
```

Key built-in `awk` variables:

| Variable | Meaning |
|---|---|
| `$0` | The entire current line |
| `$1`, `$2`, … | Individual fields on the line |
| `NR` | Current record (line) number |
| `NF` | Number of fields on the current line |
| `FS` | Field separator (default: whitespace) |
| `OFS` | Output field separator |

```bash
awk -F, '{print $2}' data.csv          # -F, sets the field separator to a comma for CSV files
awk '{print NR, $0}' file.txt           # prepend each line with its line number
awk '$3 > 75 {print $1}' students.txt   # print column 1 only for rows where column 3 exceeds 75
```

### Supporting Commands

```bash
sort file.txt            # sort lines alphabetically
sort -n numbers.txt       # sort numerically instead of as text
uniq file.txt             # remove adjacent duplicate lines (often combined with sort first)
cut -d',' -f2 data.csv    # extract the 2nd comma-separated field
wc -l file.txt             # count lines in a file
```

---

## 19. Regular Expressions

Regular expressions describe text *patterns* rather than literal text, and they power the matching behavior inside `grep`, `sed`, and `awk`.

### Basic vs Extended Regular Expressions

`grep` defaults to **Basic Regular Expressions (BRE)**, where some characters like `+` and `?` need escaping. Adding `-E` switches to **Extended Regular Expressions (ERE)**, which behaves more like the regex syntax used in most other languages.

### Common Tokens

| Token | Meaning |
|---|---|
| `.` | Any single character |
| `*` | Zero or more of the preceding character |
| `+` | One or more (ERE only, or `\+` in BRE) |
| `?` | Zero or one (ERE only, or `\?` in BRE) |
| `^` | Start of line |
| `$` | End of line |
| `[abc]` | Any one of a, b, or c |
| `[^abc]` | Any character EXCEPT a, b, or c |
| `[0-9]` | Any digit |
| `(...)` | Grouping (ERE) |
| `\|` | Alternation / OR (ERE) |

### Examples

```bash
# Match a 10-digit phone number
grep "^[0-9]\{10\}$" users.txt

# Match an email-like string using extended regex
grep -E "[a-zA-Z0-9._]+@[a-zA-Z0-9]+\.[a-z]+" file.txt

# Match lines starting with "Error" OR "Warning"
grep -E "^(Error|Warning)" app.log
```

Inside `[[ ]]`, Bash also supports regex matching directly with `=~`:

```bash
if [[ "$email" =~ ^[a-zA-Z0-9._]+@[a-zA-Z0-9]+\.[a-z]+$ ]]; then
    echo "Valid format"
fi
```

---

## 20. Environment Variables

### Shell Variables vs Environment Variables

A plain variable (`name="Pranshu"`) only exists inside the current shell. An **environment variable** is exported so that any *child process* the shell launches (including scripts and programs you run from it) can see it too.

```bash
name="Pranshu"     # shell variable only
export name        # now it's an environment variable too

# or in one line:
export name="Pranshu"
```

### Common Built-In Environment Variables

```bash
echo $HOME   # your home directory, e.g. /home/pranshu
echo $USER   # your username
echo $PATH   # colon-separated list of directories the shell searches for commands
echo $PWD    # current working directory
echo $SHELL  # path to your default shell
```

### Viewing All Environment Variables

```bash
env
printenv
```

### Persisting Variables Across Sessions

Variables set directly in the terminal disappear when you close it. To make a variable available every time you open a new shell, add the `export` line to `~/.bashrc` (for interactive shells) or `~/.bash_profile` / `~/.profile` (for login shells).

---

## 21. Exit Status / Exit Codes

Every command, when it finishes, returns a numeric exit status to the shell, accessible via `$?`. By convention, **0 means success** and **any non-zero value means some kind of failure** (different non-zero numbers can mean different specific errors, depending on the program).

```bash
mkdir test
echo $?   # 0 — success
```

```bash
mkdir test
mkdir test
echo $?   # 1 — failure, because the directory already exists
```

### Setting a Custom Exit Code From Your Own Script

```bash
#!/bin/bash

if [ ! -f "config.txt" ]; then
    echo "Config file missing!"
    exit 1
fi

echo "All good"
exit 0
```

Anything calling your script (another script, a CI pipeline, a cron job) can check this exit code with `$?` to decide whether your script succeeded.

---

## 22. Error Handling

By default, Bash scripts keep running even after a command fails — which can let a script silently do the wrong thing. The standard fix is to make failures explicit and fatal where appropriate.

```bash
set -euo pipefail
```

Breaking each flag down individually:

```bash
set -e   # exit the script immediately if ANY command returns a non-zero exit status
set -u   # treat the use of an undefined variable as an error and exit
set -o pipefail   # in a pipeline (cmd1 | cmd2), fail if ANY command in it fails, not just the last one
```

### Why `pipefail` Matters

Without it, a pipeline like `grep "pattern" missingfile.txt | sort` would report success (because `sort` itself succeeded), even though `grep` failed to find the file. `pipefail` makes the whole pipeline's exit status reflect the first failure.

### Handling Expected Failures Gracefully

Sometimes you genuinely expect a command might fail and don't want `set -e` to kill the whole script for that one line:

```bash
rm somefile.txt || true   # "|| true" swallows the failure so set -e doesn't trigger here
```

### Custom Error Messages

```bash
error_exit() {
    echo "Error: $1" >&2
    exit 1
}

[ -f "config.txt" ] || error_exit "config.txt is missing"
```

`>&2` redirects the message to stderr, which is the correct stream for error output (so it doesn't get mixed into data being piped from stdout).

---

## 23. Process Management

### Foreground vs Background

```bash
sleep 100         # runs in the foreground — you can't type anything else until it finishes
sleep 100 &       # the trailing & runs it in the background, returning control immediately
```

### Listing Processes

```bash
ps aux
```

Common columns: `PID` (process ID), `%CPU`, `%MEM`, `COMMAND`. Pipe it through `grep` to find a specific process: `ps aux | grep nginx`.

### Killing Processes

```bash
kill PID        # sends SIGTERM — politely asks the process to terminate
kill -9 PID     # sends SIGKILL — forcefully terminates it immediately, no cleanup
kill -l         # lists all available signal names/numbers
```

### Job Control Basics

```bash
jobs   # list background jobs started from THIS shell session
fg     # bring the most recent background job to the foreground
bg     # resume a stopped job in the background
```

(Full job control syntax, including `%1`-style job references and `disown`, is covered in [Section 28.7](#287-job-control).)

### Running a Process That Survives Logout

```bash
nohup ./long_script.sh &
```

`nohup` ("no hang up") prevents the process from being killed when your terminal session ends — useful for long-running scripts on a remote server.

---

## 24. Cron Jobs

Cron is the standard Linux scheduler for running scripts automatically at fixed times or intervals.

```bash
crontab -e   # open your personal crontab file for editing
crontab -l   # list your current scheduled cron jobs
```

### Crontab Syntax

```
* * * * * /path/to/script.sh
| | | | |
| | | | +---- day of week (0–7, both 0 and 7 are Sunday)
| | | +------ month (1–12)
| | +-------- day of month (1–31)
| +---------- hour (0–23)
+------------ minute (0–59)
```

### Examples

```
0 2 * * *      /home/user/backup.sh        # every day at 2:00 AM
*/15 * * * *   /home/user/healthcheck.sh   # every 15 minutes
0 9 * * 1      /home/user/weekly_report.sh # every Monday at 9:00 AM
@reboot        /home/user/startup.sh       # once, every time the system boots
@daily         /home/user/daily_task.sh    # shorthand for "0 0 * * *"
```

### Logging Cron Output

Cron jobs run without a terminal attached, so anything printed isn't visible unless you redirect it:

```
0 2 * * * /home/user/backup.sh >> /home/user/backup.log 2>&1
```

---

## 25. Debugging Scripts

### Trace Mode

```bash
bash -x script.sh
```

This prints every command (after expansion) right before Bash executes it, which is invaluable for seeing exactly what a variable expanded to or which branch of an `if` was taken.

You can also turn tracing on/off from inside the script itself, around just the section you're debugging:

```bash
set -x   # turn tracing ON
# ... suspect code here ...
set +x   # turn tracing OFF
```

### Verbose Mode

```bash
bash -v script.sh
```

`-v` prints each line of the script as it's read, before any expansion — useful for spotting syntax issues, as opposed to `-x` which is more useful for spotting logic/value issues.

### Syntax Check Without Running

```bash
bash -n script.sh
```

`-n` parses the script for syntax errors (unmatched quotes, missing `done`/`fi`, etc.) without actually executing any of it.

### Customizing the Trace Prompt

```bash
export PS4='+ ${BASH_SOURCE}:${LINENO}: '
bash -x script.sh
```

This makes `-x` output include the filename and line number for every traced command, which is much more useful in large scripts than the default `+` prefix.

---

## 26. Useful Linux Commands Reference

A working knowledge of these commands underpins almost everything else in this guide:

```
ls    cd    pwd   mkdir  rm    cp    mv    touch
cat   less  head  tail   find  grep  sed   awk
sort  uniq  wc    cut    tar   zip   curl  wget
ssh   scp
```

---

## 27. Real-World Script Examples

### 27.1 Backup Script

```bash
#!/bin/bash

SOURCE="/home/pranshu/project"
DEST="/backup"

tar -czf "$DEST/project.tar.gz" "$SOURCE"

echo "Backup completed"
```

### 27.2 Log Analyzer

```bash
#!/bin/bash

grep "ERROR" app.log
grep -c "ERROR" app.log   # count of errors
```

### 27.3 Website Health Check

```bash
#!/bin/bash

curl -s https://google.com > /dev/null

if [ $? -eq 0 ]; then
    echo "Website is up"
else
    echo "Website is down"
fi
```

---

## 28. Advanced Topics

These features aren't used in every script, but they show up regularly in real production code, and understanding them is what separates "I can write a script" from "I can read and maintain anyone's script."

### 28.1 Associative Arrays

A regular (indexed) array maps numbers to values. An **associative array** maps arbitrary string keys to values — essentially a dictionary/hashmap.

```bash
declare -A prices

prices[apple]=50
prices[banana]=20
prices[mango]=80

echo ${prices[apple]}   # 50
```

You must `declare -A` an associative array before using it; otherwise Bash treats `prices[apple]` as a regular (numeric-indexed) array, which won't behave as expected.

```bash
# Loop through all keys
for fruit in "${!prices[@]}"; do
    echo "$fruit costs ${prices[$fruit]}"
done

# Loop through all values
for cost in "${prices[@]}"; do
    echo "$cost"
done

# Check if a key exists
if [[ -v prices[kiwi] ]]; then
    echo "kiwi is in the list"
else
    echo "kiwi is not in the list"
fi
```

`${!array[@]}` (the `!` prefix) is the same indirect-expansion idea from Section 6.11, applied here to get an array's *keys* instead of its values.

### 28.2 Traps

`trap` lets a script run a specific command automatically when it receives a signal, or when it exits — most commonly used for cleanup.

```bash
cleanup() {
    echo "Cleaning up temporary files..."
    rm -f /tmp/myscript_temp_*
}

trap cleanup EXIT
```

With this in place, `cleanup` runs no matter HOW the script ends: it finishes normally, hits an error with `set -e`, or is interrupted with Ctrl+C — guaranteeing temp files don't get left behind.

You can also trap specific signals individually:

```bash
trap 'echo "Interrupted! Exiting safely."; exit 1' INT
trap 'echo "Terminated."; exit 1' TERM
```

### 28.3 Signals

A signal is a way the operating system (or another process) communicates an event to a running process. Scripts can listen for and react to these via `trap`.

| Signal | Number | Typical Meaning |
|---|---|---|
| `SIGHUP` | 1 | Terminal disconnected / "hang up" |
| `SIGINT` | 2 | Interrupt — sent when you press Ctrl+C |
| `SIGKILL` | 9 | Forceful, immediate termination — cannot be trapped or ignored |
| `SIGTERM` | 15 | Polite request to terminate (the default signal `kill` sends) |
| `EXIT` | — | Not a real OS signal; a Bash-specific pseudo-signal that fires whenever the script exits, for any reason |

The key distinction: `SIGTERM` and `SIGINT` can be intercepted by a script (via `trap`) to clean up before quitting. `SIGKILL` cannot be intercepted at all — it terminates the process immediately, which is why `kill -9` should be a last resort.

### 28.4 Named Pipes (FIFOs)

A regular pipe (`|`) only connects two commands that are part of the same single command line, and it disappears once that line finishes. A **named pipe** (FIFO — "first in, first out") is a special file on disk that behaves like a pipe but persists, and can be used to connect two *unrelated* processes, even running in separate terminals.

```bash
mkfifo mypipe
```

In one terminal:

```bash
echo "Hello through the pipe" > mypipe
```

In another terminal:

```bash
cat < mypipe
# Hello through the pipe
```

The writer blocks until a reader connects (and vice versa), which makes FIFOs useful for simple inter-process communication without needing network sockets.

### 28.5 Process Substitution

Process substitution lets you treat the *output of a command* as if it were a file, using `<(command)` (for reading) or `>(command)` (for writing). This is different from command substitution (`$(...)`, Section 17), which captures output as a *string* rather than presenting it as a file-like input.

```bash
diff <(ls dir1) <(ls dir2)
```

This compares the directory listings of `dir1` and `dir2` directly, without you needing to manually save each listing to a temporary file first.

### 28.6 Here Documents

A here-document feeds a multi-line block of text directly into a command's standard input, without needing a separate file.

```bash
cat << EOF
Hello
This is a multi-line block
Variables expand: $USER
EOF
```

If you don't want variables to expand (you want completely literal text), quote the delimiter:

```bash
cat << 'EOF'
This $variable will NOT be expanded.
It prints literally.
EOF
```

`<<-` is a variant that also strips leading tab characters, which lets you indent the here-document body to match your script's indentation without that indentation ending up in the output:

```bash
if true; then
    cat <<- EOF
	This line can be indented with tabs
	and the tabs get stripped on output.
	EOF
fi
```

### 28.7 Here Strings

A here-string (`<<<`) is a shorthand for feeding a single string into a command's stdin, without the multi-line `<<EOF...EOF` ceremony.

```bash
grep "error" <<< "$log_line"
```

This is equivalent to `echo "$log_line" | grep "error"`, but avoids spawning an extra `echo` process.

### 28.8 Job Control

Beyond the basic `jobs`/`fg`/`bg` from Section 23, Bash lets you reference specific background jobs by number:

```bash
sleep 100 &     # starts as job [1]
sleep 200 &     # starts as job [2]

jobs            # [1] Running  sleep 100 &
                # [2] Running  sleep 200 &

fg %1           # bring job 1 specifically to the foreground
kill %2         # terminate job 2 specifically
```

```bash
disown %1
```

`disown` detaches a background job from the current shell session, so it keeps running even after you close the terminal — similar in effect to `nohup`, but applied to a job that's already running rather than one you're about to start.

### 28.9 Bash Completion

Programmable completion is what lets you press Tab and have the shell intelligently suggest command names, filenames, or even custom values specific to a particular program (like git branch names after `git checkout `).

```bash
complete -W "start stop restart status" myservice
```

This tells Bash that whenever you type `myservice ` and press Tab, it should suggest `start`, `stop`, `restart`, or `status`. Most real completion scripts (like the one Git installs) are far more elaborate, dynamically generating suggestions by running other commands — but they're built on this same `complete` mechanism, usually loaded automatically from `/etc/bash_completion.d/` or similar.

### 28.10 ShellCheck

ShellCheck is a static analysis tool — it reads your script without running it and flags likely bugs: unquoted variables that could word-split unexpectedly, unreachable code, incorrect use of `[ ]` vs `[[ ]]`, and dozens of other common mistakes.

```bash
shellcheck myscript.sh
```

Example of the kind of issue it catches:

```bash
# ShellCheck would warn about this:
if [ $name = "Pranshu" ]; then ...

# because if $name is empty or contains spaces, this can break.
# It suggests:
if [ "$name" = "Pranshu" ]; then ...
```

Running ShellCheck on scripts before relying on them in production (or before submitting them for code review) catches a large fraction of the bugs that are otherwise only discovered when a script fails in a live environment.

### 28.11 POSIX Shell Scripting

**POSIX** is a standard that defines a common baseline of shell behavior that *every* POSIX-compliant shell (Bash, `dash`, `ash`, `ksh`, and others) must support. Bash supports POSIX behavior plus a large set of its own extensions.

The practical implication: a script that uses Bash-only features will fail (or silently behave differently) if it's ever run with `sh` instead of `bash` — which happens more often than you'd expect, since `#!/bin/sh` on many Linux distributions actually points to `dash`, not Bash.

Bash-specific features that are **not** POSIX and won't work under plain `sh`:

```
[[ ]]                 — use [ ] instead
Arrays (regular AND associative)
Brace expansion {1..5}
String manipulation via ${var//search/replace} and similar
(( )) arithmetic syntax in some contexts — POSIX prefers $(( ))
"local" keyword inside functions
```

If you need a script to run identically across different systems and shells (a common requirement for system-level install scripts, for example), write it against the POSIX subset, use `#!/bin/sh` as the shebang, and test it with a shell other than Bash (running it through `dash` is a common way to verify portability) before shipping it.

---

## 29. Recommended Learning Order

For practical, professional use (DevOps, Linux administration, CI/CD, automation), work through the sections of this guide in this order:

1. Introduction & Variables
2. Comments and Output/Quoting
3. Arithmetic
4. User Input (`read`)
5. Command Line Arguments (`$1`, `$@`, `$#`)
6. Conditionals (`if` / `elif` / `else`, `[[ ]]`)
7. Case Statements
8. Loops (`for`, `while`, `until`, `break`, `continue`)
9. Functions
10. Arrays (indexed, then associative)
11. Files and File Tests
12. Parameter Expansion (revisit it now that you've seen where it's actually used)
13. Pipes and Redirection
14. Command Substitution
15. `grep`, `sed`, `awk`, and Regular Expressions
16. Environment Variables
17. Exit Status and Error Handling (`set -euo pipefail`, `trap`)
18. Process Management and Cron Jobs
19. Debugging (`bash -x`, ShellCheck)
20. Real Projects — and only once those feel solid, the rest of the Advanced Topics section (named pipes, process substitution, job control internals, POSIX portability)

After working through these in order, you should be able to read and write the large majority of Bash scripts used in Linux administration, DevOps, CI/CD pipelines, Docker entrypoints, and general automation work.






## PRACTICE PROBLEMS
====================

# Bash Scripting Practice Problems

This problem set is built directly from the topics in your **Complete Bash Scripting Guide**. Each problem lists the theory concept(s) it's meant to make you practice. Work through Easy → Medium → Hard in order — later problems assume you're comfortable with everything before them.

No solutions are included on purpose — write the script, run it, and check the output yourself. That's the only way the syntax actually sticks.

---

## How to Use This List

For every problem:
1. Create a new `.sh` file.
2. Add the shebang `#!/bin/bash` at the top.
3. `chmod +x filename.sh` before running it.
4. Test it with at least 2–3 different inputs, not just one.

---

## Level 1 — Easy

### E1. Variable Basics
**Concept:** Variables, printing output
Create a script that stores your name, age, and city in three variables, then prints a single sentence using all three, e.g. `My name is X, I am Y years old, and I live in Z.`

### E2. Quoting Behavior
**Concept:** Double quotes vs single quotes
Store a variable `city="Lucknow"`. Print it once inside double quotes and once inside single quotes, and write a comment explaining the difference you observe.

### E3. Simple Arithmetic
**Concept:** Arithmetic operations `$(( ))`
Take two numbers as variables and print their sum, difference, product, and quotient.

### E4. Comment Practice
**Concept:** Comments
Take your script from E3 and add a comment above each calculation explaining what it does.

### E5. Default Value Expansion
**Concept:** `${var:-default}`
Write a script with an unset variable `CITY`. Print `Welcome to ${CITY:-Unknown}` and confirm it falls back correctly. Then set `CITY="Delhi"` and run it again.

### E6. String Length
**Concept:** `${#var}`
Ask the user to enter a word (using `read`) and print how many characters it contains.

### E7. Substring Extraction
**Concept:** `${var:start:length}`
Store your full name in one variable. Print only the first 4 characters, then print everything from the 5th character to the end.

### E8. Brace Expansion
**Concept:** Brace expansion `{start..end}`
Print the numbers 10 to 20 using brace expansion, then generate the filenames `log1.txt` through `log5.txt` the same way.

### E9. Command Line Arguments
**Concept:** `$1`, `$2`, `$#`
Write a script that accepts two numbers as command-line arguments and prints their sum. Also print how many total arguments were passed.

### E10. Reading User Input
**Concept:** `read`
Ask the user for their favorite programming language and print `"X is a great choice!"` using their answer.

### E11. Basic If Statement
**Concept:** `if`, numeric comparison operators
Ask the user to enter a number. Print `"Positive"` if it's greater than 0, otherwise print `"Not positive"`.

### E12. File Existence Check
**Concept:** File test `-f`
Write a script that checks whether a file called `notes.txt` exists in the current directory and prints an appropriate message.

---

## Level 2 — Medium

### M1. Extract Filename From Path
**Concept:** `${var##*/}`
Store a full file path like `/home/user/docs/report.pdf` in a variable. Extract and print just `report.pdf`.

### M2. Remove File Extension
**Concept:** `${var%.*}` and `${var%%.*}`
Store `archive.final.tar.gz` in a variable. Print the result of removing just the last extension, and separately the result of removing everything after the first dot. Explain the difference in a comment.

### M3. Find and Replace in a String
**Concept:** `${var/old/new}`, `${var//old/new}`
Store the sentence `"I love Java and Java is fun"`. Replace only the first occurrence of "Java" with "Python", then replace all occurrences.

### M4. Case Conversion Tool
**Concept:** `${var^}`, `${var^^}`, `${var,,}`
Ask the user to enter their name in any case. Print it three ways: with only the first letter capitalized, fully uppercase, and fully lowercase.

### M5. Multiplication Table
**Concept:** `for` loop, arithmetic
Ask the user for a number and print its multiplication table from 1 to 10 using a `for` loop.

### M6. Countdown Timer
**Concept:** `while` loop
Write a script that counts down from 10 to 1 and then prints `"Liftoff!"`.

### M7. Skip and Stop
**Concept:** `break`, `continue`
Loop through numbers 1 to 20. Skip (continue) any number divisible by 3, and stop (break) completely once you reach 18.

### M8. Reusable Add Function
**Concept:** Functions, return values via `echo`
Write a function `add()` that takes two numbers and returns their sum. Call it three times with different number pairs and print each result.

### M9. Greeting Function With a Default
**Concept:** Functions + `${var:-default}`
Write a function `greet()` that takes a name as an argument. If no argument is given, it should greet `"Guest"` instead of failing.

### M10. Fruit Basket Array
**Concept:** Arrays
Create an array of 5 fruits. Print the total number of fruits (`${#array[@]}`), print the first and last fruit by index, then loop through and print all of them.

### M11. Menu-Driven Script
**Concept:** `case` statement
Build a script that shows a menu (1. Add, 2. Delete, 3. Update, 4. Exit), reads the user's choice, and prints which action was selected using `case`.

### M12. File Permission Checker
**Concept:** File tests `-f`, `-r`, `-w`, `-x`
Write a script that takes a filename as a command-line argument and reports whether the file exists, and if so, whether it's readable, writable, and executable.

### M13. Append Log Entries
**Concept:** Redirection `>`, `>>`, command substitution
Write a script that appends the current date/time and a custom message to a file called `activity.log` every time it runs (without erasing previous entries).

### M14. Timestamped Filename
**Concept:** Command substitution `$( )`
Use `$(date +%Y-%m-%d)` to create a variable, then use it to create a file named like `backup-2026-06-18.txt`.

### M15. Search a Log File
**Concept:** `grep`
Given a file `app.log` with several lines, some containing the word "ERROR", write a script that prints only the matching lines and a count of how many there are.

### M16. Find and Replace in a File
**Concept:** `sed`
Use `sed` to replace every occurrence of the word "Java" with "Python" inside a text file, without manually editing the file.

### M17. Indirect Variable Reference
**Concept:** `${!var}`
Create three variables `color1`, `color2`, `color3`. Create a variable `choice="color2"`. Use indirect expansion to print the value that `choice` points to.

---

## Level 3 — Hard

### H1. Strict Mode Validator
**Concept:** `set -euo pipefail`, `${var:?message}`
Write a script that requires two environment variables, `DB_USER` and `DB_PASSWORD`, to be set. If either is missing, the script should immediately error out with a clear message (using `:?`), and `set -euo pipefail` should be active at the top of the script.

### H2. Column Extractor With awk
**Concept:** `awk`
Given a file `students.txt` where each line is formatted as `Name Age Marks`, write a script using `awk` that prints only the names of students who scored above 75.

### H3. Email and Phone Validator
**Concept:** Regular expressions, `grep -E`
Write a script that reads a line of text from the user and checks (using extended regex) whether it looks like a valid email address. Do the same for a 10-digit phone number.

### H4. Full Backup Script
**Concept:** Command substitution, parameter expansion, `tar`, exit status
Write a backup script that: takes a source folder as a command-line argument, generates a timestamped archive name automatically, compresses the folder with `tar`, and prints `"Backup successful"` or `"Backup failed"` based on the exit status (`$?`) of the `tar` command.

### H5. Log Analyzer Report
**Concept:** `grep`, `awk`, functions, arrays
Given a log file with lines tagged `ERROR`, `WARNING`, and `INFO`, write a script that counts each category separately and prints a small summary report, e.g. `ERROR: 4, WARNING: 9, INFO: 21`.

### H6. Website Health Checker
**Concept:** `curl`, exit status, `if`
Write a script that takes a URL as an argument, checks if it's reachable using `curl`, and based on `$?` prints `"UP"` or `"DOWN"`. Run it on a loop every few seconds for a basic uptime monitor (use `while true` + `sleep`).

### H7. Associative Array Price List
**Concept:** Associative arrays `declare -A`
Create an associative array mapping fruit names to prices (e.g. `apple=50`, `banana=20`). Ask the user to enter a fruit and a quantity, then print the total cost. Handle the case where the fruit isn't in the list.

### H8. Cleanup on Exit
**Concept:** `trap`
Write a script that creates a temporary file, does some work with it, and uses `trap` to guarantee the temp file is deleted whether the script finishes normally, fails, or is interrupted with Ctrl+C.

### H9. Mini User Registration System
**Concept:** `read`, validation with `:?`/`if`, file tests, redirection, functions
Build a script that asks for a username and age, validates that age is a number and greater than 0, checks if that username already exists in a `users.txt` file (don't allow duplicates), and if not, appends the new user to the file.

### H10. Debug This Script
**Concept:** Debugging (`bash -x` / `set -x`), general syntax review
Take any 15–20 line script you wrote earlier in this list, intentionally introduce 3 bugs into a copy of it (e.g. remove a quote, misuse `=` vs `-eq`, forget `done`), then use `bash -x script.sh` to trace through and fix each one. Note in a comment what each bug was and how the debug trace revealed it.

### H11. Process Monitor
**Concept:** `ps`, `grep`, `wc`, pipes
Write a script that takes a process name as an argument and prints how many running processes match that name, using a pipeline of `ps aux | grep | wc -l`.

### H12. Deployment-Style Script
**Concept:** Combines almost everything — functions, arrays, loops, conditionals, parameter expansion, error handling
Write a script that simulates a basic deployment: it loops through an array of "services" (just strings), for each one checks if a corresponding file exists (simulating a build artifact), prints success/failure per service, and at the end prints a final summary of how many succeeded vs failed. Use `set -euo pipefail` correctly so the script doesn't behave unexpectedly if a command fails mid-loop.

---

## Suggested Pace

Treat Easy as warm-ups you should finish quickly — they map almost one-to-one to single theory sections. Medium problems usually combine two concepts, so if one feels hard, go back and re-read that specific section before retrying. Hard problems are intentionally close to real scripts you'd actually write on the job — expect to spend real time debugging them, and that's the point.