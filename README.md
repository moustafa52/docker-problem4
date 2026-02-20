# Problem 4 – Nginx Static Website & Commit Image

## Run Nginx Container

```bash
docker run -d --name mynginx -p 8080:80 nginx
```

## Create Static HTML File

```bash
echo "<h1>Hello Moustafa - Docker Lab</h1>" > index.html
```

## Copy File to Container

```bash
docker cp index.html mynginx:/usr/share/nginx/html/index.html
```

## Access Website

Open in browser:
```
http://localhost:8080
```

## Commit Container to New Image

```bash
docker commit mynginx mynginx-custom
```
