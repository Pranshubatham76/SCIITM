# The Mastery Guide: Linux Redirections & Pattern Matching

This guide will teach you exactly how to manipulate command outputs (Redirections) and search for specific text patterns (`grep` and Regular Expressions). After reading this, you will be able to confidently handle these tools in practical scenarios.

---

## Part 1: Redirections & Combining Commands

Every command in Linux has three "File Descriptors" (invisible streams of data):
1. **Standard Input (`stdin` - 0):** Input coming into the command (usually from the keyboard).
2. **Standard Output (`stdout` - 1):** The normal result of the command (usually prints to the screen).
3. **Standard Error (`stderr` - 2):** The error messages if a command fails (also usually prints to the screen).

Redirections allow us to change where these streams go.

### 1. Output Redirection (`>` and `>>`)
*   **Overwrite (`>`):** Sends standard output to a file. If the file exists, it wipes it clean first.
    *   *Example:* `ls /usr/bin > output.txt` 
    *   *Result:* The terminal stays blank, and the output of `ls` goes directly into `output.txt`.
*   **Append (`>>`):** Adds standard output to the bottom of a file without deleting what's already there.
    *   *Example:* `date >> output.txt`
    *   *Result:* The current date is added to the bottom of `output.txt`.

### 2. Error Redirection (`2>`)
Sometimes a command throws errors that you want to save (or hide).
*   **Save Errors:** `ls /blah 2> errors.txt`
    *   *Result:* Because `/blah` doesn't exist, the error message goes into `errors.txt` instead of messing up your screen.
*   **Save Both Separately:** `ls $HOME /blah > output.txt 2> error.txt`
    *   *Result:* The valid `$HOME` output goes to `output.txt`, and the `/blah` error goes to `error.txt`.
*   **Save Both Together (`2>&1`):** `ls $HOME /blah > all.txt 2>&1`
    *   *Result:* This points `stderr` (2) to wherever `stdout` (1) is currently pointing (which is `all.txt`). Both output and errors are captured in the same file.
*   **The Black Hole (`/dev/null`):** `ls /blah 2> /dev/null`
    *   *Result:* `/dev/null` destroys anything sent to it. This hides the error completely.

### 3. Input Redirection (`<`)
Feed a file into a command instead of typing.
*   *Example:* `wc -l < data.txt`
    *   *Result:* The `wc` command counts the lines inside `data.txt`.

### 4. Pipes (`|`) and `tee`
*   **Pipes (`|`):** Connects the `stdout` of the left command straight into the `stdin` of the right command.
    *   *Example:* `ls /usr/bin | wc -l`
    *   *Result:* Takes the massive output of `ls` and feeds it into `wc -l`, which counts the lines. You just get a number on the screen.
*   **Tee (`tee`):** Think of a T-junction pipe. It takes the output and splits it: one stream goes to the screen (or the next pipe), and the other goes into a file.
    *   *Example:* `ls | tee output.txt | wc -l`
    *   *Result:* Saves the `ls` output in `output.txt` AND passes it to `wc -l` to count it.

### 5. Combining Commands (`;`, `&&`, `||`)
*   **Run regardless (`;`):** `cmd1 ; cmd2` (Runs cmd1, then cmd2, no matter what).
*   **Logical AND (`&&`):** `cmd1 && cmd2` (Runs cmd2 **ONLY IF** cmd1 succeeds without errors).
*   **Logical OR (`||`):** `cmd1 || cmd2` (Runs cmd2 **ONLY IF** cmd1 fails). 
    *   *Example:* `ls /blah || echo "Folder not found!"`

---

## Part 2: Pattern Matching (`grep` and Regex)

`grep` is a tool used to search through files line-by-line for a specific pattern (Regular Expression or Regex). 

There are two engines:
1. **BRE (Basic Regular Expressions):** The default engine. 
2. **ERE (Extended Regular Expressions):** Accessed using `egrep` or `grep -E`. It allows for slightly easier, more advanced syntax.

### 1. The Core Anchors and Wildcards
*   **`.` (Dot):** Matches ANY single character. 
    *   *Example:* `grep 'S.n' file.txt` matches "Son", "Sun", "Sin".
*   **`*` (Asterisk):** Matches ZERO or MORE of the preceding character.
    *   *Example:* `grep 'a*b' file.txt` matches "b", "ab", "aab", "aaab".
*   **`^` (Caret):** Matches the start of the line.
    *   *Example:* `grep '^Hello' file.txt` matches lines starting with "Hello".
*   **`$` (Dollar):** Matches the end of the line.
    *   *Example:* `grep 'World$' file.txt` matches lines ending in "World".
*   **`^$` (Empty Line):** `grep '^$' file.txt` matches completely empty lines.

### 2. Character Classes `[]`
*   **Specific Choices:** `grep 'M[AE]' file.txt` matches "MA" or "ME".
*   **Ranges:** `grep '[0-9]' file.txt` matches any line with a digit.
*   **Negation (`^` inside brackets):** `grep '[^0-9]' file.txt` matches any character that is NOT a digit.
*   **POSIX Classes:** Ready-made classes you can drop inside brackets:
    *   `[[:alnum:]]` (letters and numbers)
    *   `[[:alpha:]]` (just letters)
    *   `[[:digit:]]` (just numbers)
    *   `[[:space:]]` (whitespace)
    *   *Example:* `grep '^[[:digit:]]' file.txt` (Matches lines starting with a number).

### 3. Word Boundaries (`\b`)
Matches the edge of a word (spaces, punctuation, or start/end of a line).
*   *Example:* `grep '\bam\b' file.txt` matches the exact word "am". It will NOT match "spam" or "amp".

### 4. Occurrences / Repetitions
**In BRE (Standard `grep`):** You must escape curly braces with `\`.
*   `grep 'a\{2,4\}'` matches 'a' between 2 and 4 times (aa, aaa, aaaa).

**In ERE (`egrep` or `grep -E`):** No backslashes needed. Plus you get `+` and `?`.
*   `egrep 'a{2,4}'` (Same as above)
*   **`+` (One or more):** `egrep 'M+'` matches "M", "MM", "MMM" (at least one).
*   **`?` (Zero or one):** `egrep 'colou?r'` matches "color" or "colour" (the 'u' is optional).

### 5. Grouping and Alternation (`|`)
Used mostly with ERE (`egrep`).
*   **Alternation (OR):** `egrep '(Anu|Raman)' file.txt` matches lines containing "Anu" OR "Raman".
*   **Grouping:** `egrep '(ma)+' file.txt` matches "ma", "mama", "mamama". 

### 6. Backreferences (Advanced but Easy!)
If you wrap a pattern in parenthesis, the computer remembers it. You can refer back to it using `\1`.
*   *Example:* `grep '\(hello\).*\1' file.txt`
    *   `\(hello\)` matches "hello" and saves it as memory slot 1.
    *   `.*` matches any random text in the middle.
    *   `\1` demands that "hello" appears again.
    *   *Match:* "hello to the world hello"

### 7. Super Useful `grep` Flags
*   `-i` : Case insensitive (ignores upper/lowercase). `grep -i 'hello'`
*   `-v` : Invert match (shows lines that DO NOT match). `grep -v 'error'`
*   `-c` : Count the matching lines. `grep -c 'success'`
*   `-l` : Only show the filename that contains the match, not the matched text itself.

---
## Practical Recap
If you see a command like this:
`ls -l /etc 2> /dev/null | egrep '^d.*[0-9]+' > directories.txt`

You now know how to read it:
1. Run `ls -l` on `/etc`.
2. Throw away any permission denied errors to `/dev/null`.
3. Pipe (`|`) the successful output into `egrep`.
4. Search for lines starting with 'd' (`^d` = directory), followed by anything (`.*`), containing at least one number (`[0-9]+`).
5. Save the final list into `directories.txt` (`>`).
   