# Experiment 11: Analysing and Changing Git History — Last Five Commits

**Course code in source document:** 1BCSL307A (Program 11)

## Aim

Write the command to display the last five commits in the repository's history.

## Program

### Step 1: Setup an independent workspace and initialize a repository

(Creates a fresh, isolated directory so this experiment can be executed without dependencies on prior labs.)

```bash
mkdir exp11_last_commits
cd exp11_last_commits
git init
```

### Step 2: Generate a series of sample commits

(Creates 7 distinct commits so you can clearly observe the log limit behavior when restricting output to the most recent 5.)

```bash
for i in {1..7}; do
echo "Log entry $i" > "file.txt"
git add "file.txt"
git commit -m "Commit number $i: Add file.txt"
done
```

### Step 3: Display the last five commits with full details

(The `-n` or `-<number>` flag limits the commit output to the specified count, showing author, date, and commit message for only the 5 most recent commits.)

```bash
git log -n 5
```

### Step 4: Display the last five commits in compact one-line format

(This formats each commit onto a single line containing only its short SHA hash and subject line, which is ideal for quick terminal scanning.)

```bash
git log --oneline -5
```
