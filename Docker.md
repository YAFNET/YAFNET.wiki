## 🚀 Quick Start

### Prerequisites
- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/install/)

### 🛠️ Installation

1. Install the prerequisites on your system

2. Use the Docker file for the DB you want to use
 * [docker-compose-MySql](https://raw.githubusercontent.com/YAFNET/YAFNET/refs/heads/master/yafsrc/docker-compose-MySql.yml)
 * [docker-compose-PostgreSQL](https://raw.githubusercontent.com/YAFNET/YAFNET/refs/heads/master/yafsrc/docker-compose-PostgreSQL.yml)
 * [docker-compose-Sqlite](https://raw.githubusercontent.com/YAFNET/YAFNET/refs/heads/master/yafsrc/docker-compose-Sqlite.yml)
 * [docker-compose-SqlServer](https://raw.githubusercontent.com/YAFNET/YAFNET/refs/heads/master/yafsrc/docker-compose-SqlServer.yml)

3. Edit the mail configuration in the `docker-compose.yml` in the `MailConfiguration__Host`, `MailConfiguration__Port`, `MailConfiguration__Mail` variables.

4. Replace the db passwords from `MyPass@word` with a real password

5. Build a docker image: 

```bash
$> docker-compose -f docker-compose-SqlServer.yml up --build
```
6. Run a container with: 

```bash
$> docker run --rm -it -p 8080:80 yafnet
```

Open your browser and navigate to: localhost:8080