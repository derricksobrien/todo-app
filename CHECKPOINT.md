# Checkpoint

Date: 2026-05-11
Project: todo-app

## Current Status

The app is functional and containerized, but Docker commands currently fail due to daemon socket permissions for the current user.

## Completed Work

- Created a vanilla todo app with:
  - Add todo input
  - List rendering
  - Delete button per item
  - Enter key support
- Added localStorage persistence (todos survive refresh)
- Added Docker support with Nginx:
  - Dockerfile created
  - .dockerignore created
- Installed VS Code extensions:
  - Live Server (`ritwickdey.liveserver`)
  - Live Preview (`ms-vscode.live-server`)
- Configured global Git identity:
  - user.name = derricksobrien
  - user.email = info@networksetcetera.com

## Important Files

- index.html
- styles.css
- script.js
- Dockerfile
- .dockerignore
- README.md

## Known Blocker

Docker daemon permission error:

permission denied while trying to connect to the docker API at unix:///var/run/docker.sock

## Resume Steps After Restart

1. Fix Docker permissions:

```bash
sudo usermod -aG docker $USER
```

2. Log out and back in (or reboot).

3. From project root, build and run container:

```bash
docker build -t todo-app .
docker run --rm -p 8080:80 --name todo-app-container todo-app
```

4. Open app:

- http://localhost:8080

## Optional Next Improvements

- Add task completion toggle
- Add edit todo feature
- Add filters (All / Active / Completed)
- Add docker-compose.yml for one-command start

## Quick Verification Commands

```bash
# Confirm git identity
git config --global user.name
git config --global user.email

# Confirm docker access
docker info
```
