## Standalone: docker compose

將 `compose.yaml` 中 mongo 部份改回：
```
services:
  mongo:
    build:
      context: db
      target: DB
    image: "mongo:latest"
    restart: unless-stopped
    container_name: mongodb
    ports:
      - 27017:27017
    volumes:
      - ./db/data:/data/db
```
啟動服務：
```
$ docker compose up 
```
將啟動兩個 container:
- Flask app:`meteorological_center-web-1` 
- Database: `mongodb`
```
$ docker compose ps
NAME                          IMAGE                       COMMAND                  SERVICE             CREATED             STATUS              PORTS
meteorological_center-web-1   meteorological_center-web   "/bin/sh -c /app/lau…"   web                 7 seconds ago       Up 6 seconds        0.0.0.0:5000->5000/tcp
mongodb                       mongo:latest                "docker-entrypoint.s…"   mongo               7 seconds ago       Up 6 seconds        0.0.0.0:27017->27017/tcp
```

Flask app 將跑在 `localhost:5000`。

關閉服務：

```
$ docker compose down
```
