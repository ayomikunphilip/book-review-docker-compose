# Book Review App with Docker Compose

A full-stack Book Review App deployed on AWS EC2 with one Docker Compose file.
Built as Assignment 6 of the DevOps Micro Internship (DMI).

## Architecture

```
Browser ---> Frontend (Next.js, port 3000)
Browser ---> Backend  (Node.js/Express, port 3001) ---> MySQL 8.4 (private)
                                                          |
                                                     mysql_data volume
```

## What I did
- Wrote Dockerfiles for the frontend and backend
- Added a MySQL health check so the backend waits for a ready database
- Kept MySQL private, with no published port
- Moved secrets into a local `.env` file that is not committed
- Set up CORS and the browser-facing API URL
- Proved data survives `docker compose down` and `up`

## How to run
Needs an Ubuntu VM with Docker and Docker Compose, with ports 3000 and 3001 open.

```bash
git clone https://github.com/ayomikunphilip/book-review-docker-compose.git
cd book-review-docker-compose
cp .env.example .env
nano .env    # replace every placeholder
docker compose up -d --build
docker compose ps
```

Open `http://<VM_PUBLIC_IP>:3000`.

`DB_USER`, `DB_PASS` and `DB_NAME` must match `MYSQL_USER`, `MYSQL_PASSWORD` and `MYSQL_DATABASE`.

## Problems I solved
| Problem | Fix |
|---|---|
| `no space left on device` during build | Increased the EBS volume and extended the filesystem |
| Small VM memory | Added 2 GB of swap |
| Frontend API calls missed `/api` | Corrected the base URL |
| Vulnerable Next.js version | Upgraded to 15.5.31 |
| `.env` and `node_modules` were committed | Removed them from Git |

## Stopping the app
- `docker compose down` keeps the database
- `docker compose down -v` deletes the database

## Screenshots
![App](Screenshots/a6-s13.png)
![Containers](Screenshots/a6-s10.png)

## Credits
Original application by [Pravin Mishra](https://github.com/pravinmishraaws/book-review-app).
