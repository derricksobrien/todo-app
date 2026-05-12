# Todo App Session README

Date: May 11, 2026

## What Was Built

A simple todo app was created using plain HTML, CSS, and JavaScript.

### Features Implemented

- Input field to add todos
- Todo list display
- Delete button for each todo item
- Add todo by clicking the Add button
- Add todo by pressing Enter
- Todos persist using localStorage after page refresh
- Basic responsive, clean styling

## Project Files

- `index.html` - App structure and UI elements
- `styles.css` - App styling
- `script.js` - Todo add/delete behavior

## VS Code Improvements Completed

### Installed Extensions

- Live Server (`ritwickdey.liveserver`)
- Live Preview (`ms-vscode.live-server`)

### How to Preview Locally

Option 1: Live Server
- Open `index.html`
- Click **Go Live** or use **Open with Live Server**

Option 2: Live Preview (inside VS Code)
- Open `index.html`
- Run command: **Live Preview: Show Preview**

## Git Configuration Applied

Global Git identity was configured:

- user.name = derricksobrien
- user.email = info@networksetcetera.com

## Docker Check Summary

### Current Status

- Docker CLI is installed: `Docker version 29.4.3, build 055a478`
- Docker daemon access failed due to permission error on `/var/run/docker.sock`

### Recommended Fix

1. Run: `sudo usermod -aG docker $USER`
2. Log out and log back in (or reboot)
3. Verify with: `docker info`

## Run This App in Docker

Build the image:

```bash
docker build -t todo-app .
```

Run the container:

```bash
docker run --rm -p 8080:80 --name todo-app-container todo-app
```

Open in browser:

- http://localhost:8080

## Next Suggested Improvements

- Add task completion toggle (checkbox)
- Add edit capability for existing todos
- Add filter controls (All / Active / Completed)
