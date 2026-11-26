# Technical Notes & Lessons Learned

## 1. Biggest Docker Challenge & How I Solved It
- **Challenge:** After successfully building the multi-stage Docker image, I ran into two issues when starting the container: a naming conflict from an earlier test container, and a port mismatch where the application would not open when mapping host port `5173` to container port `5173`.
- **Solution:** By checking the production stage in the `Dockerfile`, I noticed that **Nginx** serves the built application on internal port `80` rather than Vite's default port `5173`. I resolved both issues by removing the old container (`docker rm -f studyflow-container`) and mapping the ports properly using `-p 5173:80`.

## 2. Key Lesson Learned with Git & GitHub
- **Lesson:** Organizing a repository cleanly from the beginning—separating source code (`src/`), documentation (`docs/`), and ignore rules (`.gitignore`, `.dockerignore`)—makes the project easy to understand and reproduce for any developer. Writing clear, structured commit messages (such as `feat:`, `docker:`, and `docs:`) also creates a meaningful history that reflects real development progress.

## 3. Deployment Notes — Assignment 

## Environment & Troubleshooting
- **Target VPS Environment:** Linux Docker environment via **iximiuz Labs** (`docker-01`), node `6b071ed4a61f3103c04c1e6d-488c18.node-eu-10a1.iximiuz.com`.
- **Issue Encountered:** Faced a DNS resolution error (`DNS_PROBE_FINISHED_NXDOMAIN`) when attempting to access `run.claw.cloud`, so **iximiuz Labs** was used as a reliable Linux/Docker environment to complete and verify the container deployment.

## Deployment & Verification Steps
1. Cloned the `StudyFlow-Board-react` repository and verified `git` and `docker` versions.
2. Built the Docker image using `docker build -t studyflow-react:1.0 .`.
3. Started the container with `docker run -d -p 8080:80 --name studyflow-app studyflow-react:1.0`.
4. Confirmed the container status (`Up`) using `docker ps` and verified HTTP response (`200 OK`) using `curl -I http://localhost:8080`.
5. Exposed port `8080` in **iximiuz Labs** to inspect the running web application in the browser.

## Screenshots & Session Note
- All verification screenshots are saved under `docs/screenshot/`.
- Because playground lab sessions are temporary once the session timer ends, the deployment proof is documented through the screenshots in `docs/screenshot/`, the node/port details in `README.md`, and the final PDF report.
