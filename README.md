# Nurah - Static Site CI/CD (GitHub Actions -> Docker Hub -> VMware Kali)

## Flow
push to `main` -> GitHub builds + tests image -> pushes to Docker Hub -> self-hosted runner on Kali pulls and runs it -> open `http://<KALI_IP>:8081`

## One-time setup
1. Create a new GitHub repo, push this folder.
2. Repo -> Settings -> Secrets and variables -> Actions -> add:
   - `DOCKERHUB_USERNAME`
   - `DOCKERHUB_TOKEN` (Docker Hub -> Account Settings -> Security -> New Access Token)
3. On Kali, install a runner for THIS repo in a new folder (Settings -> Actions -> Runners -> New self-hosted runner).
4. Push to `main`, watch the Actions tab.
