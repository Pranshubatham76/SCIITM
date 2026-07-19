# The Mastery Guide Quiz: Practical Command Execution

Based directly on the **Mastery Guide for Linux Redirections & Pattern Matching**, here are 40 highly practical, scenario-based questions. For each command provided, you must identify exactly what the command will do. 

The questions are broken down into **Easy (30%)**, **Medium (35%)**, and **Hard (35%)**. The answer key is at the bottom. Good luck!

---

## Level 1: Easy (12 Questions)

**1. What does the command `grep '^hello' file.txt` do?**
A) Matches lines containing the word "hello" anywhere.
B) Matches lines that end with the word "hello".
C) Matches lines that start exactly with the word "hello".
D) Replaces "hello" with a blank string.

**2. What is the effect of `ls > files.txt`?**
A) It appends the output of `ls` to `files.txt`.
B) It overwrites `files.txt` completely with the output of `ls`.
C) It displays the output of `ls` on the screen and saves it to `files.txt`.
D) It uses `files.txt` as an input to the `ls` command.

**3. What happens when you run `date >> log.txt`?**
A) The current date replaces all content inside `log.txt`.
B) The current date is added to the bottom of `log.txt` without deleting existing content.
C) The file `log.txt` is executed as a script.
D) The terminal displays an error about redirection.

**4. What does `grep 'world$' file.txt` match?**
A) Lines that start with "world".
B) Lines containing the word "world" wrapped in dollar signs.
C) Lines that end exactly with "world".
D) Lines containing a variable named "world".

**5. What is the purpose of the `-i` flag in `grep -i 'error' system.log`?**
A) It inverts the match, hiding all lines with "error".
B) It counts the number of times "error" appears.
C) It makes the search case-insensitive (matches "Error", "ERROR", "error").
D) It only prints the filename.

**6. What does `grep '^$' config.txt` find?**
A) Lines containing a dollar sign and a caret.
B) Completely empty lines.
C) Lines with variables.
D) Lines containing special characters.

**7. In the command `ls /blah 2> errors.log`, what does `2>` do?**
A) Sends the normal output (stdout) to `errors.log`.
B) Runs the command twice.
C) Sends standard error (stderr) to `errors.log`.
D) Appends both stdout and stderr to the file.

**8. What does `grep -c 'failed' auth.log` output?**
A) The lines containing "failed" in red text.
B) A single number representing the count of matching lines.
C) The filenames containing "failed".
D) Everything except the lines with "failed".

**9. How does `cmd1 ; cmd2` execute?**
A) Runs `cmd1`, and if it succeeds, runs `cmd2`.
B) Runs `cmd1`, and if it fails, runs `cmd2`.
C) Runs `cmd1` and `cmd2` at the exact same time.
D) Runs `cmd1`, then runs `cmd2` immediately after, regardless of whether `cmd1` succeeded or failed.

**10. What does `grep '[0-9]' file.txt` match?**
A) Lines containing the literal string "[0-9]".
B) Lines starting with a number.
C) Lines containing at least one digit anywhere in the line.
D) Lines containing exactly 9 digits.

**11. What is the effect of `wc -l < data.txt`?**
A) It overwrites `data.txt` with the output of `wc -l`.
B) It feeds the contents of `data.txt` into the `wc -l` command as standard input.
C) It checks if `data.txt` is less than `wc -l`.
D) It counts the files inside `data.txt`.

**12. What does `grep 'S.n' file.txt` match in BRE?**
A) Exactly the string "S.n".
B) An 'S', followed by any single character, followed by an 'n' (e.g., Son, Sun).
C) Lines starting with S and ending with n.
D) An 'S' followed by a period and then an 'n'.

---

## Level 2: Medium (14 Questions)

**13. What is the effect of `ls /root 2> /dev/null`?**
A) It saves the directory listing to a file named `null`.
B) It runs `ls`, but completely throws away/hides any error messages.
C) It creates an empty directory in `/dev/null`.
D) It crashes the terminal.

**14. What does `grep -v 'warning' messages.txt` do?**
A) Highlights the word "warning" in red.
B) Inverts the match, showing all lines EXCEPT those containing "warning".
C) Counts the lines containing "warning".
D) Opens the file in the `vi` text editor.

**15. In `cmd1 && cmd2`, when will `cmd2` run?**
A) Only if `cmd1` fails (throws an error).
B) At the same time as `cmd1`.
C) Only if `cmd1` succeeds without errors (exit code 0).
D) It will always run after `cmd1`.

**16. What does `egrep 'colou?r' doc.txt` match?**
A) Lines containing "colouur".
B) Lines containing "color" or "colour", because the 'u' is optional (zero or one occurrence).
C) Only lines containing exactly "colour".
D) Lines containing "colou?r".

**17. What does `grep '[^a-zA-Z]' file.txt` match?**
A) Lines containing only letters.
B) Lines starting with a letter.
C) Lines containing at least one character that is NOT a letter (e.g., a number or punctuation).
D) Lines containing the caret symbol `^`.

**18. What does the pipeline `ls -l | wc -l` do?**
A) Compares the output of `ls` and `wc`.
B) Takes the output of `ls -l` and sends it as input to `wc -l`, effectively counting the number of files/lines.
C) Displays the output of both commands side-by-side.
D) Appends the output of `wc` to `ls`.

**19. What does `grep '\bam\b' text.txt` match?**
A) Lines starting with "am".
B) Lines containing the exact, standalone word "am" (will not match "spam" or "amp").
C) Lines containing "am" anywhere.
D) Lines ending in "am".

**20. What does `egrep 'M+' file.txt` match?**
A) Zero or more occurrences of "M".
B) Exactly one occurrence of "M".
C) One or more consecutive occurrences of "M" (e.g., M, MM, MMM).
D) An "M" followed by a plus sign.

**21. What does the POSIX class pattern `grep '^[[:digit:]]' file.txt` find?**
A) Lines containing a digit anywhere.
B) Lines ending with a digit.
C) Lines starting exactly with a digit.
D) Lines that contain no digits.

**22. What does `ls | tee output.txt | wc -l` accomplish?**
A) It fails because you cannot pipe after `tee`.
B) It takes the `ls` output, splits it to save a copy inside `output.txt`, AND passes the output to `wc -l` to be counted.
C) It saves the output of `wc -l` into `output.txt`.
D) It counts the characters inside `output.txt`.

**23. When will `cmd1 || echo "Failed"` print "Failed"?**
A) Only if `cmd1` succeeds.
B) Only if `cmd1` fails (throws an error).
C) It will always print "Failed" after `cmd1` runs.
D) It will print "Failed" before `cmd1` runs.

**24. What does `ls /etc > out.txt 2> err.txt` do?**
A) Sends both normal output and errors into `out.txt`.
B) Sends both normal output and errors into `err.txt`.
C) Sends normal output to `out.txt` and errors to `err.txt` separately.
D) Interleaves output and errors across both files.

**25. What is the function of the `-l` flag in `grep -l 'password' *.txt`?**
A) It prints a long listing format of the match.
B) It outputs only the filenames that contain a match, rather than the matching text itself.
C) It limits the search to the first line of each file.
D) It converts the match to lowercase.

**26. What does `grep 'M[AE]' file.txt` match?**
A) Lines containing "M" followed by "A" and then "E" (MAE).
B) Lines containing either "MA" or "ME".
C) Lines containing "M", "A", or "E" individually.
D) Lines containing "M[AE]".

---

## Level 3: Hard (14 Questions)

**27. What is the effect of `ls $HOME /blah > all.log 2>&1`?**
A) Standard output goes to `all.log`, and standard error goes to `&1`.
B) Both standard output and standard error are combined and sent to `all.log`.
C) Standard error overwrites standard output in `all.log`.
D) Standard error is sent to the terminal, stdout to `all.log`.

**28. Using alternation in ERE, what does `egrep '(Anu|Raman)' names.txt` match?**
A) Lines containing both "Anu" and "Raman" consecutively.
B) Lines containing either the exact string "Anu" OR the exact string "Raman".
C) Lines starting with Anu and ending with Raman.
D) Lines containing the literal string "(Anu|Raman)".

**29. What does the backreference pattern `grep '\(hello\).*\1' file.txt` match?**
A) Lines where the word "hello" appears exactly once.
B) Lines where the word "hello" is immediately followed by a "1".
C) Lines where the word "hello" appears, followed by anything, and then the word "hello" appears a second time on the same line.
D) Lines starting with "hello" and ending with "1".

**30. What does `egrep '(ma)+' file.txt` match?**
A) The literal string "(ma)+".
B) "m" followed by one or more "a"s (ma, maa, maaa).
C) One or more consecutive occurrences of the group "ma" (e.g., ma, mama, mamama).
D) Exactly two occurrences of "ma".

**31. In BRE, how does `grep 'a\{2,4\}' file.txt` evaluate?**
A) It matches the letter 'a' appearing consecutively between 2 and 4 times (aa, aaa, aaaa).
B) It matches the letter 'a' followed by the numbers 2 or 4.
C) It matches a string between 2 and 4 characters long.
D) It throws a syntax error because brackets are missing.

**32. Decode this pipeline: `ls -l /etc 2> /dev/null | egrep '^d.*[0-9]+' > dirs.txt`**
A) It lists `/etc`, hides errors, filters for lines starting with 'd' that contain at least one digit, and saves the result to `dirs.txt`.
B) It lists `/etc`, saves errors to `/dev/null`, and filters for empty directories.
C) It finds all directories containing exactly 9 files and saves them to `dirs.txt`.
D) It runs `ls` in the background and pipes process IDs to `dirs.txt`.

**33. What will be the output on the screen for the command `cmd1 > file.txt 2>&1 | wc -l`?**
A) The number of lines outputted by `cmd1`.
B) `0`, because all standard output and standard error from `cmd1` were redirected into `file.txt`, leaving nothing to pass through the pipe.
C) An error about conflicting pipes.
D) The contents of `file.txt`.

**34. What does the pattern `grep '^[[:space:]]*$' file.txt` match?**
A) Lines containing the word "space".
B) Completely blank lines, or lines containing absolutely nothing but spaces/tabs.
C) Lines starting with a visible character.
D) Lines that do not contain spaces.

**35. What does `egrep '\b[0-9]{3}\b' text.txt` match?**
A) Any number greater than 3.
B) Exactly 3-digit standalone numbers (e.g., 123, 999, but not 1234).
C) Lines containing the number 3.
D) Lines containing 3 consecutive spaces.

**36. What does `cmd1 2>&1 | tee error_and_out.log | wc -l` accomplish?**
A) Combines stdout and stderr, saves them to a file via `tee`, and then pipes that combined output into `wc -l` to be counted.
B) Pipes only stdout to `tee`, leaving stderr on the screen.
C) Saves errors to `error_and_out.log` and outputs stdout to `wc -l`.
D) Creates an infinite loop.

**37. What does the BRE pattern `grep '\(.\)\1' file.txt` match?**
A) Any line containing a parenthesis.
B) Any line where the exact same character appears twice adjacently (e.g., "book", "apple", "11").
C) A line starting with '1'.
D) Any single character.

**38. What does `grep '[[:punct:]]$' file.txt` match?**
A) Lines ending with a punctuation mark.
B) Lines starting with punctuation.
C) Lines containing only punctuation.
D) Lines ending with a blank space.

**39. What does the inverted regex `egrep '^[^0-9]*$' file.txt` strictly match?**
A) Lines containing only numbers.
B) Lines that contain absolutely NO digits from start to finish.
C) Lines starting with a digit.
D) Lines ending with a digit.

**40. Analyze `cmd1 < input.txt > output.txt 2> error.txt`. What does it do?**
A) Executes three scripts in order.
B) Feeds `input.txt` into `cmd1` as input, saves its normal output to `output.txt`, and isolates any errors into `error.txt`.
C) Compares `input.txt` and `output.txt` and writes differences to `error.txt`.
D) Sends the contents of `input.txt`, `output.txt`, and `error.txt` to `cmd1`.

---

## Answer Key

**Easy:**
1. C
2. B
3. B
4. C
5. C
6. B
7. C
8. B
9. D
10. C
11. B
12. B

**Medium:**
13. B
14. B
15. C
16. B
17. C
18. B
19. B
20. C
21. C
22. B
23. B
24. C
25. B
26. B

**Hard:**
27. B
28. B
29. C
30. C
31. A
32. A
33. B
34. B
35. B
36. A
37. B
38. A
39. B
40. B
