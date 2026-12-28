# Experiment 2: Creating and Managing Branches

**Course code in source document:** BCS358C (Program 2)

## Theory: What are Branches in Git?

- A branch in Git is a separate line of development in a project. It allows you to work on new features or make changes without affecting the main project.
- Creating a branch is like making a copy of your project work where you can experiment safely.

```text
feature-branch
master --------●----------------/
```

### Why do we use branches?

- Develop new features without disturbing the main code.
- Fix bugs separately.
- Allow multiple developers to work simultaneously.
- Test changes before adding them to the main project.
- Keep the main branch stable.

## Aim

Create a new branch named "feature-branch". Switch to the "master" branch. Merge the "feature-branch" into "master".

## Steps

### 1. Create directory and switch to directory

```bash
mkdir XYZ
cd XYZ
```

### 2. Initialise git

```bash
git init
touch login.txt
git add login.txt
git commit -m "stable code committed"
```

### 3. Create a new branch named "feature-branch"

```bash
git branch feature-branch
```

### 4. Switch to the new branch

```bash
git checkout feature-branch
```

### 5. Create payment file in feature branch

```bash
touch payment.txt
git add payment.txt
git commit -m "feature branch committed"
```

### 6. Switch to the "master" branch

```bash
git checkout master
ls
```

### 7. Merge "feature-branch" into "master"

```bash
git merge feature-branch
# or
git branch --merged master
```

### 8. Commit the changes

```bash
git commit -m "Merge feature-branch into master"
```

### 9. After the merge

Now, the changes from "feature-branch" are merged into the "master" branch. If you no longer need the "feature-branch", you can delete it:

```bash
git log --oneline --graph
ls
# if you want to delete feature-branch
git branch -D feature-branch
```

### 10. Resolve any conflicts (if needed) and commit the merge

If there are conflicts, Git will mark the conflicted files. Open each conflicted file, resolve the conflicts, and then commit.

If there are no conflicts, Git will automatically perform a fast-forward merge. If there are conflicts, Git will prompt you to resolve them before completing the merge. If you used `git checkout -b feature-branch` to create and switch to the new branch, you can switch back to master and merge:

```bash
git checkout master
git merge feature-branch
git branch --merged master
```

(`git branch --merged master` checks whether master is merged with feature-branch.)

This assumes that the changes in "feature-branch" do not conflict with changes in the "master" branch.
