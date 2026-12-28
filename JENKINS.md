# Jenkins setup

This repository includes a Jenkins pipeline:

- `Jenkinsfile` — declarative pipeline that checks Experiments 1–6 and 8–11
  exist, verifies the README links to each one, and archives the Markdown
  files as build artifacts.
- `docker-compose.yml` — runs a Jenkins controller locally with Docker.

## Run Jenkins with Docker

```bash
docker compose up -d
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Open <http://localhost:8080>, paste the initial admin password, install the
suggested plugins (including Pipeline and Git), and create your admin user.

## Create the pipeline job

1. In Jenkins, choose **New Item**, name it `git-lab-experiments`, and select
   **Pipeline**.
2. Under **Pipeline**, choose **Pipeline script from SCM**.
3. SCM: **Git**, repository URL:
   `https://github.com/Aura22716/git-lab-experiments.git`
4. Branch: `*/main`, script path: `Jenkinsfile`.
5. Save, then **Build Now**.

For builds to start automatically on every push, add a GitHub webhook pointing
to `http://<your-jenkins-host>:8080/github-webhook/` and enable
**GitHub hook trigger for GITScm polling** in the job. That requires Jenkins
to be reachable from the internet; on a laptop, use **Build Now** or SCM
polling instead.
