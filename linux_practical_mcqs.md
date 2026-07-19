# Practical Linux MCQs: Pattern Matching & Redirection

This set of 30 multiple-choice questions tests your practical knowledge of Linux commands. It focuses heavily on predicting the output of commands utilizing Basic Regular Expressions (BRE), Extended Regular Expressions (ERE), `grep`, and various I/O redirectors (`>`, `>>`, `|`, `2>&1`, etc.).

---

## The Questions

**1. What will be the output of `grep '^A.*Z$' file.txt`?**
A) Matches lines starting with A and ending with Z -
B) Matches lines containing A and Z anywhere
C) Matches lines starting with A and followed by Z immediately
D) Matches lines ending with A and starting with Z

**2. What is the output of `command > output.txt 2>&1`?**
A) Standard output is written to `output.txt` and standard error is displayed on the screen.
B) Standard error is written to `output.txt` and standard output is discarded.
C) Both standard output and standard error are written to `output.txt`. -
D) Standard output and standard error are written to the screen.

**3. What does the command `egrep 'colou?r' file.txt` do?**
A) Matches only "colour"
B) Matches only "color"
C) Matches both "color" and "colour" -
D) Matches "colouur"

**4. What will `grep '\.' data.txt` match?**
A) Any single character -
B) Only lines containing a literal period (.)
C) Empty lines
D) Lines ending with a period

**5. Which command redirects standard error to `error.log` and standard output to `output.log`?**
A) `command > output.log > error.log`
B) `command 1> output.log 2> error.log` -
C) `command 2> output.log 1> error.log`
D) `command &> output.log error.log`

**6. What is the output of `cat file.txt | grep 'am\b'`?**
A) Lines where "am" is at the beginning of a word.
B) Lines where "am" is at the end of a word (word boundary). - 
C) Lines where "am" is surrounded by spaces.
D) Lines starting with "am".

**7. What does `grep -i '^e' file.txt` do?**
A) Matches lines ending with 'e' (case-insensitive).
B) Matches lines starting with 'e' or 'E'. - 
C) Matches lines containing 'e' or 'E'.
D) Matches exact word 'e' or 'E'.

**8. Consider the command `command1 | tee file1.txt | command2`. What happens to the output of `command1`?**
A) It is saved in `file1.txt` and no output goes to `command2`.
B) It is passed as input to `command2` and is NOT saved in `file1.txt`.
C) It is saved in `file1.txt` AND passed as standard input to `command2`. - 
D) It overwrites `command2`.

**9. What does the BRE pattern `\(hello\).*\1` match in a line?**
A) A line containing the word "hello" followed by exactly one character.
B) A line containing the word "hello" followed by a literal "\1".
C) A line containing the word "hello", some characters, and then the word "hello" again. -
D) A line containing either "hello" or "\1".

**10. What will `ls /nonexistent 2> /dev/null` output if the directory does not exist?**
A) An error message on the screen.
B) It will crash the terminal.
C) Nothing will be displayed on the screen. -  
D) It will print "0".

**11. What will `grep '[^a-zA-Z]' file.txt` match?**
A) Lines containing only alphabets.
B) Lines containing at least one non-alphabet character (like numbers or symbols).
C) Lines starting with an alphabet.
D) Empty lines. -    

**12. If you execute `echo "Hello" > file.txt && echo "World" >> file.txt`, what is the final content of `file.txt`?**
A) Hello
B) World 
C) HelloWorld -
D) Hello on the first line, World on the second line

**13. What does the ERE pattern `(foo)+` match?**
A) Zero or more occurrences of "foo"
B) One or more occurrences of "foo" - 
C) Exactly one occurrence of "foo"
D) Lines starting with "foo"

**14. What is the outcome of `command >> log.txt 2>> log.txt`?**
A) It overwrites `log.txt` with stdout, then appends stderr.
B) It appends both stdout and stderr to `log.txt` (though outputs might be interleaved). -
C) It raises a syntax error.
D) It sends stdout to `log.txt` and stderr to the screen.

**15. What will `grep -E 'apple|banana' file.txt` output?**
A) Lines containing both "apple" and "banana".
B) Lines containing either "apple" or "banana". -      
C) Lines containing the literal string "apple|banana".
D) Lines containing neither "apple" nor "banana".

**16. Consider `grep '^[0-9]' file.txt`. What does it match?**
A) Lines ending with a digit.
B) Lines containing a digit anywhere.
C) Lines starting with a digit (0 through 9). -
D) Lines containing exactly one digit.

**17. What does the command `command1 2>&1 | command2` do?**
A) Sends only stdout of `command1` to `command2`.
B) Sends only stderr of `command1` to `command2`.
C) Sends both stdout and stderr of `command1` as input to `command2`. - 
D) Writes stdout and stderr to a file named `command2`.

**18. What does the BRE pattern `a\{2,4\}` match?**
A) Between 2 and 4 occurrences of the letter 'a' (e.g., "aa", "aaa", "aaaa").
B) The literal string "a{2,4}".
C) Any character between 'a', '2', and '4'.
D) 'a' followed by '2' or '4'.

**19. What will be the output of `cat file.txt | grep -v 'success'`?**
A) All lines containing the word 'success'.
B) Only the first line containing 'success'.
C) All lines that DO NOT contain the word 'success'.
D) A count of the word 'success'.

**20. What will `grep 'S.*[mn]' file.txt` match?**
A) Lines containing 'S' immediately followed by 'm' or 'n'.
B) Lines containing an 'S' followed by any number of characters, ending with either 'm' or 'n'.
C) Lines starting with 'S' and ending with '[mn]'.
D) Lines containing 'S', '.', '*', 'm', and 'n'.

**21. You run `ls -l > out.txt < in.txt`. What happens to `in.txt`?**
A) Its contents are appended to `out.txt`.
B) Its contents are used as standard input for `ls`, but since `ls` ignores standard input, its contents are essentially ignored while stdout goes to `out.txt`.
C) It is overwritten by `ls -l`.
D) It produces an error.

**22. What does `grep -c "error" log.txt` output?**
A) All lines containing "error" colored in red.
B) Only the first occurrence of "error".
C) The numerical count of lines containing the word "error".
D) The line numbers where "error" appears.

**23. What does the character class `[[:punct:]]` match in a `grep` command?**
A) Any punctuation character.
B) Any whitespace character.
C) Any alphanumeric character.
D) Any uppercase letter.

**24. What will `echo "12345" | grep -E '^.{3}$'` output?**
A) 123
B) 345
C) Nothing (it requires a line of exactly 3 characters, but the string has 5).
D) 12345

**25. What is the effect of `command < input.txt > output.txt`?**
A) `command` reads from `output.txt` and writes to `input.txt`.
B) `command` reads from `input.txt` and writes its standard error to `output.txt`.
C) `command` reads from `input.txt` and writes its standard output to `output.txt`.
D) Both files are executed as scripts.

**26. What does the command `grep '^$' file.txt` match?**
A) Lines containing the word "$".
B) Lines containing a caret "^".
C) Completely empty lines (no spaces, no tabs).
D) Lines containing a dollar amount.

**27. What will `find . -name "*.txt" | grep "test"` do?**
A) Search inside all `.txt` files for the word "test".
B) Find `.txt` files whose filename/path contains the word "test".
C) Find a file named exactly "test.txt".
D) Output an error.

**28. If `file.txt` contains a single line `abcabc`, what does the ERE pattern `(abc){2}` do?**
A) Matches the line because it contains "abc" repeated exactly twice.
B) Matches nothing, as `{}` are not supported in ERE.
C) Matches "a", "b", and "c" two times individually.
D) Raises a syntax error.

**29. How do you pipe the standard output of `cmd1` to `cmd2` and redirect the standard error of `cmd1` to `error.log`?**
A) `cmd1 2> error.log | cmd2`
B) `cmd1 | cmd2 > error.log`
C) `cmd1 > cmd2 2> error.log`
D) `cmd1 < cmd2 2> error.log`

**30. What will `grep 'a.\{2\}b' file.txt` match in BRE?**
A) 'a' followed by exactly 2 of any character, followed by 'b' (e.g., "axyb").
B) 'a' followed by the literal string ".{2}b".
C) 'a' followed by any character, then '2', then 'b'.
D) 'a' followed by '2' two times, then 'b'.

---
---

## Answer Key

1.  **A** (Anchors `^` for start and `$` for end)
2.  **C** (`2>&1` redirects stderr to wherever stdout is currently pointing)
3.  **C** (`?` in ERE means zero or one occurrence of the preceding char 'u')
4.  **B** (`\` escapes the period so it matches a literal period instead of "any character")
5.  **B** (`1>` redirects stdout, `2>` redirects stderr)
6.  **B** (`\b` represents a word boundary)
7.  **B** (`-i` makes it case-insensitive, `^e` means starts with e)
8.  **C** (`tee` splits the output to both a file and the pipeline)
9.  **C** (`\1` is a backreference to whatever matched inside `\( \)`)
10. **C** (Errors are redirected to `/dev/null`, the Linux black hole)
11. **B** (`[^a-zA-Z]` means any character that is NOT an upper or lower case letter)
12. **D** (`>>` appends the second output to a new line)
13. **B** (`+` in ERE means one or more occurrences)
14. **B** (Both are appended, though `2>&1` is usually safer to avoid interleaving issues)
15. **B** (`|` in ERE acts as a logical OR)
16. **C** (`^[0-9]` anchors a digit to the very start of the line)
17. **C** (Combines both streams before sending them down the pipe)
18. **A** (`\{2,4\}` in BRE denotes a repetition range)
19. **C** (`-v` inverts the match)
20. **B** (`.*` matches anything, `[mn]` matches either m or n at the end of that sequence)
21. **B** (Redirection is set up, but `ls` doesn't consume stdin, so it does nothing with it)
22. **C** (`-c` counts the number of matching lines)
23. **A** (POSIX character class for punctuation)
24. **C** (`^.{3}$` mandates exactly 3 characters on the line)
25. **C** (`<` redirects stdin, `>` redirects stdout)
26. **C** (Matches the start immediately followed by the end)
27. **B** (`find` outputs paths, `grep` filters those paths)
28. **A** (`()` groups "abc", and `{2}` expects it twice in a row)
29. **A** (Stderr is redirected to the log, while stdout continues through the pipe)
30. **A** (`.` is any character, `\{2\}` means exactly two of them)
