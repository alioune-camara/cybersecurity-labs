## Goals
- show how long a word appears in a file and show how many times a word appears
- show the word that appears the most
- and show the words which contain "an"

## Problem
- I first wrote a word with space after and sort -u was showing a word twice 
- I also got a problem with the pipe ( | ).


## Solution 
- filter the file with sort first , uniq and grep  for better understand how
to show the number and which appears the most.
- My final commands were
```bash
sort notes.txt | uniq -c
```
 for the first task
and 
```bash
sort notes.txt | uniq -c | sort -nr | head -n 1
```
 for the second.
- For the third task it was easy I just did
```bash
grep "an" notes.txt
```

## Proof

Command:

```bash
sort notes.txt | uniq -c | sort -nr | head -n 1
```

Output:

```text
      3 pomme
```

I tested it on another file where `banane` appeared 4 times:

```text
      4 banane
```

## How I searched
- The most interesting thing was ``` man ```
 and ``` apropos ```
that was helping me find a new command with "apropos" and learn what
the command does with "man + the command".

## What I Learned 
- I learned that for my first problem with the space I should use ``` cat -A ```
- I also learned that for using a pipe correctly you shouldn't write the filename at the right side of the pipe after a command
.If B (the right side of the pipe)
got a filename B will read the file and ignore what A is sending
