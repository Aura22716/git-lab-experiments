# Experiment 9: Analysing and Changing Git History — View a Specific Commit

**Course code in source document:** 1BCSL307A (Program 9)

## Aim

Given a commit ID, how would you use Git to view the details of that specific commit, including the author, date, and commit message?

## Program

### Step 1: Setup an independent workspace and initialize a repository

(Creates a fresh, isolated directory so the experiment runs completely independently.)

```bash
mkdir exp9_view_commit
cd exp9_view_commit
git init
```

### Step 2: Configure local author details for this test repository

(Ensures the commit author and email metadata are explicitly recorded for this exercise.)

```bash
git config user.name "Student Author"
git config user.email "student@example.com"
```

### Step 3: Create a sample commit

(Generates an actual commit object containing author metadata, timestamp, commit message, and file diff.)

```bash
echo "Important project configuration data" > config.json
git add config.json
git commit -m "feat(config): add primary system configuration file"
```

### Step 4: Retrieve the target commit ID

(Lists the commit hash so you can use it in the inspection command.)

```bash
git log --oneline
```

### Step 5: View the full details of that specific commit using its ID

(The `git show` command outputs the commit hash, author name, author email, timestamp, full commit message, and the exact diff/patch introduced by that commit — lines added or deleted in files modified.)

```bash
git show <commit-id>
```

### Step 6: Inspect metadata only without the diff (optional variation)

(If you want to view solely the author, date, and message while suppressing the file content diff, use the `--stat` or `-s` flag.)

```bash
git show -s <commit-id>
```
