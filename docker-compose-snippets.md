# docker compose

- [Run one-off command and exist](#run-one-off-command-and-exist)
- [MinIO](#minio)

## Run one-off command and exist

```yaml
mssqlserver-setup:
    image: mcr.microsoft.com/mssql/server:2019-latest
    container_name: mssqlserver-setup
    restart: "no"
    depends_on:
      - "${MSSQL_CONTAINER_NAME}"
    entrypoint:
      - /bin/bash
      - -c
      - |
        echo "$$(date) Creating MS SQL Server DB in 10s ..."
        sleep 10
        cat /etc/db-migrate/create-database.sql | /opt/mssql-tools/bin/sqlcmd -S ${MSSQL_CONTAINER_NAME} -U SA -P "${MSSQL_DB_PASSWORD}"
        echo "$$(date) Creared MS SQL Server DB successfully"
    volumes:
      - ./db/create-database.sql:/etc/db-migrate/create-database.sql
```

Note worthy extras: 
- `restart: "no"` make sure that container ends once command is completed
- Variables like `${MSSQL_CONTAINER_NAME}` are loaded from `.env` file which sits next to the docker compose file 
- `$` can be escaped by `$$` like `$$(date)`
- also shows how to create a database on MS SQL Server

## MinIO

```yaml
  minio:
    image: minio/minio
    command: server /data
    ports:
      - 9000:9000
    environment:
      MINIO_ACCESS_KEY: AKIAIOSFODNN7EXAMPLE
      MINIO_SECRET_KEY: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s

 createbuckets:
    image: minio/mc
    depends_on:
      - minio
    entrypoint: >
      /bin/sh -c "
      until (/usr/bin/mc config host add myminio http://minio:9000 ${MINIO_ACCESS_KEY} ${MINIO_SECRET_KEY}) do echo '...waiting...' && sleep 1; done;
      /usr/bin/mc mb myminio/${bucketname};
      /usr/bin/mc policy download myminio/${bucketname};
      /usr/bin/mc mb myminio/${attachment_bucketname};
      /usr/bin/mc policy download myminio/${attachment_bucketname};
      exit 0;
      "
```