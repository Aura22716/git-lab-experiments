# Experiment 4: Collaboration and Remote Repositories — Cloning

**Course code in source document:** 1BCSL307A (Program 4)

## Aim

Clone a remote Git repository to your local machine.

## Steps

### 1. Create and enter a dedicated workspace for testing clones

(This ensures your cloned directory lands in a clean, predictable location.)

```bash
mkdir exp4_cloning
cd exp4_cloning
```

### 2. Clone an existing remote repository via HTTPS

(The `git clone` command downloads the full remote repository — including all files, commit logs, branches, and tags — into a local directory matching the repo name.)

```bash
git clone https://github.com/mdn/beginner-html-site-styled.git
```

(This project helps us to create one simple HTML web page of Mozilla Firefox.)

Or:

```bash
git clone https://github.com/octocat/Hello-World.git
```

Or:

```bash
git clone https://github.com/StartBootstrap/startbootstrap-clean-blog.git
```

### 3. Navigate into the cloned repository folder

(Cloning creates a new sub-folder containing the working tree and the `.git` metadata.)

```bash
cd Hello-World
# or: cd beginner-html-site-styled
# (cd to folder from downloaded folder)
```

Run using:

```bash
start index.html
```

### 4. Verify the remote connection details

(This lists the configured remote handles — usually named `origin` — and the URLs used for fetching and pushing data.)

```bash
git remote -v
```

### 5. Review the commit history imported from the remote

(Confirms that the repository's entire history and commit snapshots were successfully downloaded locally.)

```bash
git log --oneline -5
```

## Alternative: Simulating Remote Cloning Locally (Without Internet)

If your lab computer lacks an active internet connection, you can simulate a remote server using a local bare repository.

### 1. Create a simulated remote repository

```bash
mkdir exp4_local_remote
cd exp4_local_remote
# Initialize a central bare repository (acts like a GitHub remote)
git init --bare central_remote.git
```

### 2. Clone from the local "remote" repository

```bash
git clone central_remote.git local_copy
```

### 3. Verify the cloned copy

```bash
cd local_copy
git remote -v
```

## Alternative (detailed): Local remote without internet or GitHub

You can perform this Git experiment without an internet connection or GitHub by using one local folder as the remote repository and another folder as your working repository.

### Step 1: Create a remote repository locally

Open Git Bash and execute:

```bash
mkdir RemoteRepo
cd RemoteRepo
git init --bare
```

Explanation:

- `mkdir RemoteRepo` — creates a folder.
- `cd RemoteRepo` — enters the folder.
- `git init --bare` — creates a bare repository to act as the remote repository. It stores Git history without a normal working directory.

### Step 2: Create a local working repository

Open another Git Bash window, or return to the parent directory:

```bash
cd ..
mkdir MyProject
cd MyProject
git init
```

Create a file:

```bash
echo "Hello Git" > app.txt
```

Add and commit the file:

```bash
git add app.txt
git commit -m "Add app.txt"
```

### Step 3: Push the file to the local remote repository

While inside MyProject, run:

```bash
git branch -M main
git remote add origin ../RemoteRepo
git push -u origin main
```

Explanation:

- `git branch -M main` — names the branch main.
- `git remote add origin ../RemoteRepo` — connects the working repository to the local bare repository.
- `git push -u origin main` — pushes the commit to the local remote repository.

### Step 4: Clone the repository to another local folder

Move to the parent directory and clone:

```bash
cd ..
git clone RemoteRepo ClonedProject
```

Check the cloned file:

```bash
cd ClonedProject
cat app.txt
```

Output:

```text
Hello Git
```

Expected folder structure:

```text
GitLab/
├── RemoteRepo/       ← Bare remote repository
├── MyProject/        ← Original working repository
│   └── app.txt
└── ClonedProject/    ← Cloned working repository
    └── app.txt
```

Note: Run all commands from the same parent directory so that `../RemoteRepo` points to the correct location. The bare repository stores the pushed Git history; the cloned folder contains the actual file.

This experiment demonstrates the basic Git workflow entirely on your local machine, without internet access.

> The original document contains an image, which is not included here.
