# Deployment

This is a desktop application. It runs locally only; there is no CI workflow, release build or hosted version. A [video demo](https://www.youtube.com/watch?v=PrwN3nVvUKE) shows it running.

## Docker (build environment)

[`.tools/docker/`](https://github.com/dawidolko/ATM-System-Java-Swing/tree/main/.tools/docker) contains a Dockerfile, a compose file and a README in Polish.

- **Dockerfile**: compiles `public/src` with `javac` on `eclipse-temurin:21-jdk`, downloads MySQL Connector/J 8.4.0 from Maven Central at build time, and runs `Main` on `eclipse-temurin:21-jre` with X11 libraries as a non-root user.
- **docker-compose.yml**: a `mysql:8.0` service with database `atm` on host port **3308**, initialised from the three dumps in `database/`, plus the `app` service with `network_mode: host` and the X11 socket mounted.

```bash
cd .tools/docker
docker compose up --build    # needs an X server on the host
docker compose build app     # compile only
docker compose down -v       # stop and drop the database volume
```

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `DISPLAY` | Dockerfile, compose | X server for the Swing window (default `:0`) |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | compose `db` service | MySQL container initialisation |

The Java code reads no environment variables. See [[FAQ]] for why the containerised app does not reach the compose database as configured.
