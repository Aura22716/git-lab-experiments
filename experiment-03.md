# Experiment 3: Creating and Managing Branches (Stashing)

## Theory: What is Stash?

- Temporarily keep unfinished changes aside without committing them.
- Git stash is used to temporarily save your uncommitted changes so that you can work on something else without committing those changes.
- Think of it as: 📦 Put my current work safely aside for now.

### Working of stash

You are working → Uncommitted changes → `git stash` → Changes temporarily stored → Working directory becomes clean → Do other work / switch branch → `git stash pop` → Your changes come back

## Aim

Write the commands to stash your changes, switch branches, and then apply the stashed changes.

## Steps

### 1. Setup an independent workspace and initialize a repository

```bash
mkdir exp3_stashing
cd exp3_stashing
git init
```

### 2. Create an initial commit and a target branch

```bash
git checkout master
echo "wel-come to git Lab " > app.txt
git add app.txt
git commit -m "Base commit: Add app.txt"
git branch bugfix-branch
```

### 3. Modify a file to create uncommitted work

```bash
echo "SGBIT- draft code..." >> app.txt
git status
cat app.txt
```

### 4. Stash your uncommitted changes

```bash
git stash
cat app.txt
```

(You can run `git status` after this step to confirm the working directory is now clean.)

### 5. Switch to another branch

```bash
git checkout bugfix-branch
```

### 6. Switch back to your working branch

```bash
git checkout master
```

### 7. Apply the stashed changes back to your working directory

```bash
git stash apply
```

### 8. Verify your restored working changes

```bash
git status
cat app.txt
```

## Flow summary (from the source document)

- Create empty Git repository and initialise it.
- Commit the created file and create new branch:

```bash
echo "…." > app.txt
git branch bugfix-branch
```

- Add changes to file to make uncommitted changes and switch to new branch:

```bash
echo "…..." >> app.txt
cat app.txt
git checkout bugfix-branch
```

- Stash uncommitted changes, switch branches and back to master:

```bash
git stash
cat app.txt
git checkout bugfix-branch
git checkout master
```

- Apply the stashed changes back to master:

```bash
git stash apply
git status
cat app.txt
```
