# Experiment 5: Fetch and Rebase

## Theory: What is Fetch and Rebase?

- **Git Fetch:** Downloads the latest changes from a remote repository (such as GitHub) without changing your current working files or local branch commits.
- **Git Rebase:** Reapplies your local commits on top of the latest commits from the remote branch, creating a linear project history.

## Aim

Fetch the latest changes from a remote repository and rebase your local branch onto the updated remote branch.

## Steps

### Step 1: Create a working folder

Open Git Bash and execute:

```bash
mkdir exp5_fetch_rebase
cd exp5_fetch_rebase
```

These commands create and enter the experiment folder.

### Step 2: Initialize a Git repository

```bash
git init
```

This initializes a new local Git repository.

Set the default branch to master:

```bash
git branch -M master
```

### Step 3: Create a file and commit it

Create a file named app.txt:

```bash
echo "Initial project code with A Commit" > app.txt
```

Stage the file:

```bash
git add app.txt
```

Commit the file:

```bash
git commit -m "Initial commit A"
```

Replace the example name and email with your own Git identity, then retry the commit.

### Step 4: Connect to the remote repository

Create an empty repository on GitHub named `exp5_fetch_rebase`. Copy its HTTPS URL.

For example, replace the URL below with your actual repository URL:

```bash
git remote add origin https://github.com/YOUR_USERNAME/exp5_fetch_rebase.git
git remote set-url origin https://github.com/YOUR_USERNAME/exp123.git
```

Check the remote connection:

```bash
git remote -v
```

Expected output format:

```text
origin  https://github.com/YOUR_USERNAME/exp5_fetch_rebase.git (fetch)
origin  https://github.com/YOUR_USERNAME/exp5_fetch_rebase.git (push)
```

Important: If you receive `'origin' does not appear to be a git repository`, check whether you added the correct GitHub URL using `git remote -v`.

### Step 5: Push the initial commit

```bash
git push -u origin master
```

This uploads your local commit to GitHub and sets the upstream tracking branch. `-u` sets the upstream branch for future pushes and pulls.

### Step 6: Make a change in the remote repository

To simulate another developer's work:

1. Open your repository on GitHub.
2. Open app.txt.
3. Click the pencil icon to edit the file.
4. Add this line:

```text
Code added by remote developer with commit C
```

5. Commit the change directly to master.

Now GitHub has a new commit that your local repository does not yet contain.

### Step 7: Make a separate local change

Return to Git Bash and execute:

```bash
echo "Code added by local developer with commit D" >> app.txt
```

Stage and commit this change:

```bash
git add app.txt
git commit -m "Add local developer code with D commit"
```

Your local branch now has its own commit, while GitHub has a separate remote commit.

### Step 8: Fetch the latest remote changes

```bash
git fetch origin
```

Explanation:

- `git fetch` downloads new commits and remote branch information.
- `origin` identifies your remote repository.
- It updates the remote-tracking branch `origin/master`.
- It does not automatically merge the changes into your current branch.

To inspect the remote branch:

```bash
git log --oneline origin/master
```

To inspect your current local branch:

```bash
git log --oneline master
```

### Step 9: Rebase your local branch

```bash
git rebase origin/master
git rebase --continue
```

(`git rebase --continue` is used to continue the rebase process after resolving a merge conflict.)

This reapplies your local commits on top of the updated remote branch. Your project history should now contain the remote developer's commit followed by your local commit.

### Step 10: Verify the result

Check the commit history:

```bash
git log --oneline --graph --all
```

It will show all commits done locally and on the remote server, i.e.:

```text
Initial commit A
Code added by remote developer with commit C
Add local developer code with D commit
```

Check the file contents:

```bash
cat app.txt
```

You should see both the remote developer's change and your local developer's change.

### Step 11: Push the rebased branch

```bash
git push origin master
```

This uploads your rebased commits to GitHub.

Because rebase rewrites local commit history, pushing may be rejected if the remote branch has advanced again. Fetch and inspect the new changes before deciding how to proceed; do not use force-push blindly.

## Command summary

| Command | Description |
|---------|-------------|
| `git remote -v` | Displays remote repository URLs |
| `git fetch origin` | Downloads remote updates |
| `git branch -a` | Lists local and remote-tracking branches |
| `git log --oneline` | Displays compact commit history |
| `git rebase origin/master` | Reapplies local commits on the updated remote branch |
| `git status` | Shows the working-tree and branch status |
| `git push origin master` | Uploads local commits to the remote branch |

> The original document contains 7 output screenshots, which are not included here.
