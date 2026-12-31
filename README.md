<h1 align="center">📚 Book Review App on Docker Compose</h1>

<p align="center">
  A three-tier web application, containerised and deployed on AWS EC2 with a single command.
</p>

<p align="center">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-EC2-232F3E?style=for-the-badge">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
</p>

![Architecture](Screenshots/architecture.png)

## Overview

I took an existing full-stack application and built everything needed to run it reliably in containers on a cloud server: Dockerfiles, the Compose stack, configuration, secrets handling, networking, persistence and testing.

The application code comes from a fork of [pravinmishraaws/book-review-app](https://github.com/pravinmishraaws/book-review-app). The containerisation, deployment, fixes and documentation in this repository are my work.

## What this project shows

| Skill | What I did |
|---|---|
| **Containerisation** | Wrote Dockerfiles for a Next.js frontend and a Node.js API |
| **Orchestration** | Defined three services, a network and a volume in one Compose file |
| **Reliability** | Made the API wait for a healthy database, and added restart policies |
| **Security** | Kept MySQL private, moved secrets out of Git, upgraded a vulnerable framework |
| **Cloud** | Launched and configured EC2, security groups and EBS storage |
| **Troubleshooting** | Fixed a full disk, low memory, broken API routes and CORS setup |
| **Verification** | Tested the app end to end and proved data survives a restart |

## How a request flows

1. The browser loads the frontend from port `3000`.
2. JavaScript in the browser calls the API on port `3001`. CORS only allows the frontend's address.
3. The API reaches the database at `mysql:3306` using Docker's built-in DNS.
4. MySQL stores its data in the `mysql_data` volume.

## Design decisions

- **No published database port.** Only other containers on the Compose network can reach MySQL.
- **Real health check.** `depends_on` alone only controls start order, so the API waits for `service_healthy`.
- **Check over TCP.** The health check uses `127.0.0.1`, so MySQL's temporary setup server is not mistaken for ready.
- **API URL at build time.** Next.js bakes `NEXT_PUBLIC_*` values into the browser code, so it is passed as a build argument.
- **Repeatable installs.** `npm ci` installs exactly what the lock file lists.

## Recreate it yourself

### 1. Launch a server

| Setting | Value |
|---|---|
| Image | Ubuntu Server 24.04 LTS |
| Type | `t3.small` recommended (`t3.micro` works with swap) |
| Storage | 30 GiB gp3 |
| Port 22 | Your IP only |
| Ports 3000 and 3001 | Anywhere |
| Port 3306 | Do not open |

### 2. Install Docker

```bash
sudo apt update && sudo apt install -y git
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
exit
```

Log in again so the group change applies.

### 3. Add swap (for small servers)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 4. Clone and configure

```bash
git clone https://github.com/ayomikunphilip/book-review-docker-compose.git
cd book-review-docker-compose
cp .env.example .env

IP=$(curl -s https://checkip.amazonaws.com)
DBPW=$(openssl rand -hex 16)
sed -i "s|^MYSQL_ROOT_PASSWORD=.*|MYSQL_ROOT_PASSWORD=$(openssl rand -hex 16)|" .env
sed -i "s|^MYSQL_PASSWORD=.*|MYSQL_PASSWORD=$DBPW|" .env
sed -i "s|^DB_PASS=.*|DB_PASS=$DBPW|" .env
sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -hex 32)|" .env
sed -i "s|<VM_PUBLIC_IP>|$IP|g; s|<FRONTEND_PORT>|3000|; s|<BACKEND_PORT>|3001|" .env
```

### 5. Build and start

```bash
docker compose up -d --build
docker compose ps
docker compose logs mysql backend --tail=50
```

Open `http://<VM_PUBLIC_IP>:3000`, register, log in and post a review.

### 6. Test persistence

```bash
docker compose down
docker compose up -d
```

Your account and reviews should still be there. Avoid `docker compose down -v`, which deletes the database volume.

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| Build failed with `no space left on device` | The server disk was too small | Expanded the EBS volume, then `growpart` and `resize2fs` |
| Risk of running out of memory | About 1 GB of RAM | Added a 2 GB swap file |
| Register and login would fail | Frontend calls were missing `/api` | Corrected the API base URL |
| Publicly exposed security flaw | Outdated Next.js | Upgraded to 15.5.31 |
| Secrets and dependencies tracked in Git | Missing ignore rules | Added ignore files and an `.env.example` |

## Proof it works

### Running containers
![Running containers](Screenshots/a6-s10.png)

### Successful API call, no CORS errors
![API request](Screenshots/a6-s14.png)

### Restart without data loss
![Restart](Screenshots/a6-s16.png)

![Data after restart](Screenshots/a6-s17.png)

<details>
<summary><b>Build and configuration screenshots</b></summary>

#### Environment and ignore files
![Environment files](Screenshots/a6-s2.png)

#### Frontend Dockerfile
![Frontend Dockerfile](Screenshots/a6-s3.png)

#### Backend Dockerfile
![Backend Dockerfile](Screenshots/a6-s4.png)

#### Image build
![Build](Screenshots/a6-s5.png)

#### MySQL service
![MySQL service](Screenshots/a6-s6.png)

#### Backend service
![Backend service](Screenshots/a6-s7.png)

#### Frontend service
![Frontend service](Screenshots/a6-s8.png)

#### Named volume
![Volume](Screenshots/a6-s9.png)

#### Startup logs
![Logs](Screenshots/a6-s11.png)

</details>

## What I would add next

- HTTPS with a domain and a reverse proxy
- A CI/CD pipeline to build and deploy on every push
- A smaller, multi-stage frontend image running as a non-root user
- A managed database and a secrets manager
- Automated backups and monitoring

## About me

**Ayomikun Philip Ajayi**, DevOps and cloud enthusiast based in Lagos, Nigeria. I am open to entry-level opportunities.

[LinkedIn](https://linkedin.com/in/ayomikunphilip) · [GitHub](https://github.com/ayomikunphilip) · [Medium](https://medium.com/@ayomikunajayi98)
Original application by [Pravin Mishra](https://github.com/pravinmishraaws/book-review-app).
