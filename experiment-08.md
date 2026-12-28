# Experiment 8: Advanced Git Operations — Cherry-Pick a Range of Commits

**Course code in source document:** 1BCSL307A (Program 8)

## Aim

Write the command to cherry-pick a range of commits from "source-branch" to the current branch.

## Steps

### Step 1: Setup an independent workspace and initialize a repository

(Creates an isolated directory so the experiment can be executed independently from scratch.)

```bash
mkdir exp8_cherry_pick
cd exp8_cherry_pick
git init
```

### Step 2: Create an initial base commit on master

(Provides a common ancestor baseline for both branches.)

```bash
git checkout -B master
echo "First base code in master branch" > base.txt
git add base.txt
git commit -m "Initial commit on master"
```

### Step 3: Create and switch to source-branch

(Starts a new branch where multiple commits will be created.)

```bash
git checkout -b source-branch
```

### Step 4: Add multiple distinct commits to source-branch

(Generates a sequential chain of commits to pick from.)

```bash
echo "Feature part 1" > part1.txt
git add part1.txt
git commit -m "Feat: Add part 1"

echo "Feature part 2" > part2.txt
git add part2.txt
git commit -m "Feat: Add part 2"

echo "Feature part 3" > part3.txt
git add part3.txt
git commit -m "Feat: Add part 3"
```

### Step 5: View the commit log to identify target commit hashes

(Lists the commit IDs on source-branch so you can choose the start and end commits for the range.)

```bash
git log --oneline
```

### Step 6: Switch back to your receiving target branch (master)

(You must stand on the branch where you want the copied commits to be applied.)

```bash
git checkout master
```

### Step 7: Cherry-pick the range of commits onto your current branch

(The `^..` syntax ensures both the starting commit and ending commit are included in the operation. If you omit the caret `^`, Git cherry-picks exclusively of the start commit.)

```bash
git cherry-pick <start-commit-id>^..<end-commit-id>
```

### Step 8: Verify the cherry-picked commits on master

(Confirms that the selected commits from source-branch have been reapplied with new commit hashes onto master.)

```bash
git log --oneline --graph
ls
```

Example from the source document:

```bash
git cherry-pick 2979d03^..82aae73
```
