# Experiment 6: Merge with a Custom Commit Message

## Theory: What are branches?

- A **branch in Git is a separate line of development** in a project (master/main).
- Feature branch: It allows you to work on new features or make changes **without affecting the main project**.
- Creating a feature branch is like making a **copy of your project work** where you can experiment safely.

Suppose your company has a web-based project:

```text
master
|
|---index.html
```

Assume the company gives you a task to apply colouring properties to this index.html file. Now you can work on the feature branch:

```text
master
|
|---index.html
|
└── feature-branch
    |
    |--- index.html (we can make changes with existing file)
    |--- Color.css (or we can create another file)
```

### Merge "feature-branch" into "master" with a custom commit message

```bash
git merge feature-branch --no-ff -m "Merge branch 'feature-branch' into master: Integrated CSS with html"
```

- `--no-ff` – Forces Git to create a separate merge commit.
- `-m` – Specifies a custom merge commit message.
- Conclusion: The `--no-ff -m` option merges the feature branch into master and creates a separate merge commit with your specified message.

### Why do we use branches?

- **Develop new features** without disturbing the main code.
- **Fix bugs** separately.
- Allow **multiple developers to work simultaneously**.
- Test changes before adding them to the main project.
- Keep the main branch stable.

## Aim

Write the command to merge "feature-branch" into "master" while providing a custom commit message for the merge.

## Steps

### Step 1: Setup an independent workspace and initialize a repository

(Creates a clean local directory so this experiment runs without dependencies on earlier tasks.)

```bash
mkdir merge-exp
cd merge-exp
git init
```

### Step 2: Create an initial commit on the master branch

(Establishes the main branch and baseline code history.)

```bash
git checkout -B master
echo "<p>WEL-COME TO GIT PROJECT MANAGEMENT WITH GIT-III(A)DIV<P>" > index.html
```

Or:

```bash
touch index.html
```

index.html:

```html
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" href="color.css">
</head>
<body>
<p1>Welcome to 3rd semester (A)-PROJECT MANAGEMENT WITH GIT<p1>
<p2>This is my first html file</p2>
</body>
</html>
```

```bash
git add index.html
git commit -m " first html code"
```

### Step 3: Create and switch to "feature-branch"

(Creates a separate development line to work on a feature independently.)

```bash
git checkout -b feature-branch
```

### Step 4: Add changes and commit to "feature-branch"

(Introduces new work on the feature branch that will later be merged into master.)

```bash
echo "p{ color:Red;}" > COL.css
```

Or:

```bash
touch color.css
```

color.css:

```css
p1{ color:Red;
font-style: italic;
}
P2{
color:blue;
}
```

```bash
git add color.css
git commit -m "Feature-branch: create colouring CSS file "
```

### Step 5: Switch back to the "master" branch

(You must always checkout the destination branch where the incoming changes should land.)

```bash
git checkout master
```

### Step 6: Merge "feature-branch" into "master" with a custom commit message

(The `--no-ff` flag prevents Git from performing a fast-forward merge, forcing a dedicated merge commit so that your custom `-m` message is recorded.)

```bash
git merge feature-branch --no-ff -m "Merge branch 'feature-branch' into master: Integrated CSS with html of master branch"
```

### Step 7: Verify the custom merge commit in the history

(Inspects the commit tree to confirm your custom message is attached directly to the merge point.)

```bash
git log --oneline --graph -n 3
```
