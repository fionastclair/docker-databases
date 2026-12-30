# Docker Databases

My reusable setup for running three databases on my own laptop with one command.

## What this does

Installing MySQL, PostgreSQL and MongoDB one by one is a pain. This repo has a file called `compose.yaml` that tells Docker to download and run all three for me.

```
   My Python code / Jupyter / VS Code
                  |
              localhost
     _____________|_____________
    |             |             |
  MySQL       PostgreSQL     MongoDB
  :3306         :5432         :27017
    |             |             |
 mysqldata   postgresdata   mongodata     <- my saved data
```

Each database runs in its own container, but my code talks to them as if they were installed normally.

## Docker words in plain English

| Word | What it means | Think of it as |
|---|---|---|
| **Image** | The downloaded software | An installer |
| **Container** | A running copy of an image | The app while it's open |
| **Volume** | Where my data is saved | The fridge: the food stays when the kitchen closes |
| **Port** | The number my code uses to find a database | An apartment number |
| **Compose** | Starts everything together | A composer getting all the instruments to play |

## Which database do I use?

| Database | Good for |
|---|---|
| **PostgreSQL** | My default. Tables, SQL and analysis |
| **MySQL** | Also tables and SQL. Good when a job or project uses it |
| **MongoDB** | Data that isn't neat rows and columns, like JSON from an API |

## What's in here

| File | What it's for |
|---|---|
| `compose.yaml` | The recipe that sets up all three databases |
| `requirements.txt` | Python packages for connecting to them |
| `db_tests.ipynb` | Checks that all three connections work |
| `data/` | Practice NBA data from the 2025-26 season |
| `.env` | My passwords. Only on my laptop, never on GitHub |

**The practice data** (these files are *not* loaded into the databases automatically):

| File | One row is | Rows |
|---|---|---|
| `teams.csv` | a team | 30 |
| `players.csv` | a player | 582 |
| `games.csv` | a game | 1,322 |
| `team_game.csv` | one team's stats in one game | 2,644 |
| `player_game.csv` | one player's stats in one game | 28,716 |

They join together using `game_id`, `team_id` and `player_id`. In `games.csv`, the team columns are `home_team_id` and `away_team_id`.

## First-time setup

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and open it.
2. In a terminal, go to this folder and install the Python packages:
   ```
   pip install -r requirements.txt
   ```
3. Create a file named `.env` in this folder. Pick my own passwords, and avoid symbols like `@` and `#`:
   ```
   POSTGRES_PASSWORD=choose_a_password
   MYSQL_ROOT_PASSWORD=choose_a_password
   MYSQL_DATABASE=db
   MONGO_INITDB_ROOT_USERNAME=mongo
   MONGO_INITDB_ROOT_PASSWORD=choose_a_password
   ```
4. Start everything with `docker compose up -d`.
5. Run every cell in `db_tests.ipynb`. No errors means it works.

## Everyday use

Open Docker Desktop first, then run these from this folder:

| I want to... | Command |
|---|---|
| Start the databases | `docker compose up -d` |
| See what's running | `docker compose ps` |
| See error messages | `docker compose logs` |
| Stop, keep my data | `docker compose down` |
| **Delete all my data** | `docker compose down -v` |

> **Remember:** the `-v` stands for volumes, but think "**v**anish."

## Connecting

The host is always `localhost`.

| Database | Port | Username | Password (from `.env`) |
|---|---|---|---|
| MySQL | 3306 | `root` | `MYSQL_ROOT_PASSWORD` |
| PostgreSQL | 5432 | `postgres` | `POSTGRES_PASSWORD` |
| MongoDB | 27017 | `mongo` | `MONGO_INITDB_ROOT_PASSWORD` |

PostgreSQL example:

```python
import os
import dotenv
import psycopg

dotenv.load_dotenv()

conn = psycopg.connect(
    host="localhost",
    port=5432,
    user="postgres",
    password=os.getenv("POSTGRES_PASSWORD"),
)
```

## Starting a new project

I don't need a new repo or new containers each time. I can make a new database inside the one that's already running. Using the connection above:

```python
conn.autocommit = True
conn.execute("CREATE DATABASE my_new_project")
```

Then I add `dbname="my_new_project"` when I connect.

## If something breaks

- **"Docker daemon" error:** Docker Desktop isn't open.
- **Port already in use:** another copy of that database is running on my laptop.
- **Wrong password after editing `.env`:** the old password is saved in the volume. Changing `.env` doesn't change it.
- **My data disappeared:** I may have renamed this folder. Docker labels volumes using the folder name, so a new name means new, empty volumes. The old ones should still show up in `docker volume ls`.
- **A database won't start after an update:** the images use `latest`, so a new version may not open old data. Don't delete the volume. Check the logs first.

This is for learning and projects on my own laptop, not for a live website or private data.

## Origins

This started as [ds6001databases](https://github.com/jkropko/ds6001databases), created by [jkropko](https://github.com/jkropko) (Dr. Kropko) for DS 6001 at the University of Virginia. I used it when I took the course in Fall 2026.

The Docker setup, the test notebook and the original instructions are his work. I added the NBA data files during the course, then renamed the repo and rewrote this README so I can use the setup for my own projects.

The original is under the MIT License, copyright (c) 2024 jkropko. See [LICENSE](LICENSE).
