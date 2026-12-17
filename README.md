# Docker Training: Todo App

My working copy of the official Docker *Getting Started* tutorial. It is a Node.js/Express todo app taken from a single container to a multi-container stack with MySQL, volumes, networks and Docker Compose.

![Node.js](https://img.shields.io/badge/Node.js-12-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-UI-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-5.7-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-tests-C21325?logo=jest&logoColor=white)

## Overview

This is a 2021 learning repository. The application code comes from Docker's [getting-started](https://github.com/docker/getting-started) tutorial. I worked through it end to end, and `src/commands.txt` keeps the full log of the Docker commands I ran at each stage (Linux and Windows/PowerShell variants).

## What It Covers

- **Containerising a Node app**: a `Dockerfile` on `node:12-alpine` with a cached `yarn install` layer
- **Persistence**: a named volume (`todo-db`) for the SQLite file, and a bind mount for live-reload development with `nodemon`
- **Multi-container networking**: a user-defined network (`todo-app`) with a MySQL container reached by its network alias, plus DNS checks with `nicolaka/netshoot`
- **Pluggable storage**: the app uses MySQL when `MYSQL_HOST` is set and SQLite otherwise. It also supports `*_FILE` variables for Docker secrets.
- **Docker Compose**: `docker-compose.yml` runs the app plus MySQL 5.7 with a persistent volume
- **Image tooling**: tagging and pushing to Docker Hub, `docker scan`, `docker image history`

## Tech Stack

| Area | Technology |
|---|---|
| Backend | Node.js 12, Express 4, body-parser, uuid |
| Front end | React (prebuilt, served statically), React-Bootstrap, Font Awesome |
| Storage | SQLite (default), MySQL 5.7 |
| Tests | Jest (route and persistence specs) |
| Tooling | Docker, Docker Compose, nodemon, Prettier |

## Project Structure

```
├── Dockerfile
├── docker-compose.yml
├── src/
│   ├── index.js            # Express app + graceful shutdown
│   ├── routes/             # get/add/update/delete item handlers
│   ├── persistence/        # sqlite.js, mysql.js, auto-selected in index.js
│   ├── static/             # React front end
│   └── commands.txt        # Docker commands log from the tutorial
└── spec/                   # Jest tests
```

## Getting Started

```bash
# single container (SQLite)
docker build -t getting-started .
docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started

# app + MySQL with Compose (dev mode, live reload)
docker compose up -d
```

Then open http://localhost:3000.

Without Docker: `yarn install && yarn dev`. Run tests with `yarn test`.

## API

| Method | Path | Description |
|---|---|---|
| GET | `/items` | List todo items |
| POST | `/items` | Add an item |
| PUT | `/items/:id` | Update an item (name / completed) |
| DELETE | `/items/:id` | Delete an item |

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
