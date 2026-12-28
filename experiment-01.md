# Experiment 1: Setting Up and Basic Commands

**Course code in source document:** BCS358C (Program 1)

The source document also lists the theory headings: What is GIT? Features of GIT. What is GITHUB. Features of GITHUB.

## Aim

Initialize a new Git repository in a directory. Create a new file and add it to the staging area and commit the changes with an appropriate commit message.

## Steps

### 1. Initialize a new Git repository

```bash
mkdir your_project_directory
cd your_project_directory
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init
```

### 2. Create a new file

```bash
touch your_new_file.txt
```

(U = untracked file)

### 3. Add the file to the staging area

```bash
git add your_new_file.txt
```

(Added, tracked or staged file.)

If you want to add all new and modified files to the staging area, you can use:

```bash
git add .
```

### 4. Commit the changes with a message

```bash
git commit -m "Initial commit - adding a new file"
```

## Flow chart (from the source document)

START → Create/Open a project directory (`mkdir exp-01`, `cd exp-01`) → Initialize Git repository (`git init`) → Create a new file, e.g. `index.html` (`touch index.html`) → Add file to staging area (`git add index.html`) → Commit the changes (`git commit -m "my first commit"`) → Repository contains the committed file → END

> The original document contains an output/flow-chart image, which is not included here.
