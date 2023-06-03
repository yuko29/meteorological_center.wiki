## Standalone: docker compose

建立 DB data folder:

```
mkdir -p db/data
```

確認 `compose.yaml` 中 mongo 部份為：
```
services:
  mongo:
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
MongoDB 在 `localhost:27017`。

關閉服務：

```
$ docker compose down
```
## Deploy on Kubernetes

### Setup

#### Kuberetes

- 使用 Docker Desktop，須啟用 kubernetes
![image](https://github.com/yuko29/meteorological_center/assets/54396044/636e057e-c1e6-42c0-932e-3210d20c9b85)

```
$ kubectl get nodes                                      
NAME             STATUS   ROLES           AGE     VERSION
docker-desktop   Ready    control-plane   6d19h   v1.25.9
```

#### Kubernetes Dashboard
Install
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```
Start local proxy server
```
kubectl proxy
```
Access the dashboard
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```
進入 dashboard 需要 Token

#### Get the token

Create Service Account

```
kubectl apply -f ./kubernetes/dashboard-adminuser.yaml
```

如果出現 namespaces not found Error:

```
Error from server (NotFound): error when creating "./kubernetes/dashboard-adminuser.yaml": namespaces "kubernetes-dashboard" not found
```

則先 create namespace 再建立 Service Account

```
kubectl create namespace kubernetes-dashboard
```

Get the token
```
kubectl -n kubernetes-dashboard create token admin-user
```

### Deployment

Add persistent data folder:

```
mkdir -p /data
# mkdir -p data
```

Build the images
```
make build
```

Run the application
Flask app 將跑在 `localhost:8000`，MongoDB 設定 expose 在 `localhost:32000`。

```
make run
```

Schedule crawling tasks:
```
make add-cronjob
```

Delete scheduled crawling tasks:
```
make delete-cronjob
```

Delete all pods and services
```
make clean
```