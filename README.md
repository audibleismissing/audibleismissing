# Audible is Missing

[![Build Docker Images](https://github.com/audibleismissing/audibleismissing/actions/workflows/docker-image.yml/badge.svg)](https://github.com/audibleismissing/audibleismissing/actions/workflows/docker-image.yml)

## What is this

Ok, so I made this for a couple reasons. One, It was a pain in the ass to keep track of which audiobook series had books coming out using the native audible tools. And no such functionality exists in Audiobookshelf. Second, I've never made a web app, so it was a chance to learn how to do that...I learned I don't like html.

This is still in early stages and is also a hobby project. So DO NOT serve this application to the open internet. My code is terrible and probably has lots of issues.

Disclaimer: Yes, I have used AI a little when writing some of this. I'd say it's probably 85-90% hand written and the rest was AI when I got stuck.

Index                      |  Series List
:-------------------------:|:-------------------------:
![](docs/screenshots/index.png)  |  ![](docs/screenshots/series_list.png)

Series Details             |  Book Details
:-------------------------:|:-------------------------:
![](docs/screenshots/series_details.png)  |  ![](docs/screenshots/book_details.png)

## Some Notes

- Maximum books returned by audible api is 50 (hard limit). So some series data might not be complete.
- The method used for getting books in a series sometimes decides to add invalid book asins or just omits them from the results. An example of this is book 3 in Beware of Chicken. To "kinda" fix this, I implemented a work around. See [Issue 35](https://github.com/audibleismissing/audibleismissing/issues/35). Because of this, it's possible that some series books might be missed. It largely hasn't been an issue though.
- Yes, there are probably ways I could write this to be more efficient. I'm a noob when it comes to python and programming isn't my normal career choice. Essentially, yes my code sucks but I'm learning.

## Features

### Existing

- Settings page for audible authentication and audiobookshelf authentication
- At a glance, soon to be released list based off your library. (plus a second list for upcoming releases in your series watch list)
- Series list (searchable)
- Book list page (searchable)
- Series details with list of searchable books. (has ratings, owned status, and books-in-series vs books-in-library counts)
- Book details page contains general info about a book. (cover, description, authors, narrators, genres)
- Series watch list.
- Book wish list.
- Import/Export database to json. (careful: import and "Reset database" drop all existing tables first, and import reads from a fixed `config/db_dump.json` path)
- Manual or scheduled refresh cycle. (scheduled is currently between 12am - 2am utc: audiobookshelf sync, metadata refresh, and new book check)
- Audiobookshelf library sync, which flags books you already own.
- Metadata enrichment from Audnexus/audimeta (descriptions, covers, ratings, genres).
- Dark mode toggle.
- REST API for everything under `/api/...` with interactive Swagger docs at `/docs`.

### Possible Features

Some stuff I'm considering implementing. (None of these exist yet.)

- Importing other books by existing authors for book discovery.
- Narrator and author details lists.
- Manually adding series.

## Install

### docker compose

```yaml
services:
  audibleismissing:
    container_name: audibleismissing
    image: ghcr.io/audibleismissing/audibleismissing:latest
    ports:
      - 8192:8000
    volumes:
      - ${CONFIG_PATH}:${CONFIG_DIR}
    environment:
      - ALLOWED_ORIGINS=${ALLOWED_ORIGINS}
      - CONFIG_DIR=${CONFIG_DIR}
```

Environment variables (see `docker/example.env`):

- `CONFIG_PATH` - host directory where config files are stored (settings, audible auth, sqlite db, json dump)
- `CONFIG_DIR` - config directory inside the container (e.g. `/config`)
- `ALLOWED_ORIGINS` - comma separated origins for CORS. Only needed if you're not accessing the app via localhost.

On first run a default `settings.toml` is created automatically. Finish setup on the Settings page (audiobookshelf connection + audible authentication).

## Tech Stack

- FastAPI
- SQLModel / SQLite
- APScheduler
- Jinja2 templates
- Bootstrap
- bootstrap-table
- bootstrap-icons
- jquery
- audible (python client), aiohttp, tenacity (retries)

## Dev Environment Setup

### Requirements

- Python
- uv

### Cloning

```bash
git clone https://github.com/audibleismissing/audibleismissing.git
cd audibleismissing
uv sync --extra dev
```

### Running

Dev

```bash
uv run fastapi dev main.py
```

Prod

```bash
uv run fastapi run main.py
```

### Docker dev (preferred)

`sh build.sh`

## Tests

```bash
uv run --extra dev pytest
```

E2E tests live in `tests/e2e/` and run against an in-memory database (no external services needed).

## Linting

```bash
uv run ruff format
uv run ruff check --fix   # optional
```
